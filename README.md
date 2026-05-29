# AKS on Azure Local + MetalLB + Istio + Smallstep CA + cert-manager — Setup Guide

This document describes how to install and configure all components used in this demo
on an **AKS cluster running on Azure Local** (AKS enabled by Azure Arc), and explains
the manifests in this folder. The control plane runs on your Azure Local cluster;
the cluster is Arc-connected, so Azure cluster extensions (including cert-manager) can
be installed the same way as on cloud AKS.

## Prerequisites

- AKS cluster on **Azure Local** provisioned (resource group `aks`, cluster name `aks`),
  Arc-connected (`Microsoft.Kubernetes/connectedClusters`)
- **MetalLB** installed in the cluster to provide `LoadBalancer` Services (Azure Local
  has no native cloud Load Balancer; see §2)
- `kubectl` connected to the cluster
- `helm` ≥ 3.x
- `az` CLI logged in to the correct subscription, with the `k8s-extension` and
  `connectedk8s` extensions installed (`az extension add --name k8s-extension`,
  `az extension add --name connectedk8s`)

---

## 1. Architecture overview

The goal of this setup is to expose applications running on AKS-on-Azure-Local over
HTTPS **without anyone ever touching a certificate file**. Every cert is issued,
renewed and rotated automatically; operators only declare *intent* in YAML
("this hostname is served by this Service over TLS") and the platform takes
care of the rest.

```
              Clients (LAN / Internet via NAT)
                 |
                 v
        +-------------------+
        | MetalLB Speaker   |   advertises Service ExternalIP on the
        | (L2 mode, ARP)    |   physical / VLAN network of Azure Local
        +---------+---------+
                  |
                  v (HTTP 80 / HTTPS 443)
        +-------------------+
        | Istio ingress     |   auto-created by the Gateway-API
        | gateway Pod       |   controller from a Gateway resource
        | (istio-ingress    |   - terminates TLS using Secrets
        |  namespace)       |     produced by cert-manager
        +---------+---------+
                  |
                  v (HTTPRoute matching)
        +-------------------+
        | App Services      |   nginx-web, apache-web ...
        | in default ns     |
        +-------------------+

   Out-of-band, on the control plane:

        Gateway (annotated)  --watched by-->  cert-manager
              |                                    |
              | one Certificate per HTTPS listener |
              v                                    v
        cert-manager  --ACME HTTP-01 via Gateway-->  step-ca
              |                                    |
              | stores signed cert as Secret       | signs with
              v                                    v intermediate CA
        Secret nginx-web-tls / apache-web-tls   root + intermediate CA
```

### Component responsibilities

| Component | Role |
|---|---|
| **AKS on Azure Local** | Kubernetes distribution managed on Azure Local (Arc-enabled). Provides the Kubernetes API, node identity, CSI drivers, and the connection to Azure for cluster extensions. |
| **MetalLB** | Replaces the cloud Load Balancer that AKS in Azure ships with. Installed as an Azure Arc cluster extension on AKS on Azure Local. Allocates external IPs from a configured pool and advertises them on the local network via ARP (L2 mode) or BGP. Turns Istio's `LoadBalancer` Service into something reachable from outside the cluster. |
| **Gateway API CRDs** | Vendor-neutral north-south traffic API (`Gateway`, `HTTPRoute`). Replaces the legacy `Ingress` resource. |
| **Istio** | Implements the `istio` GatewayClass. When you create a `Gateway`, Istio's controller spins up an ingress gateway Pod and a `LoadBalancer` Service for you — and MetalLB assigns an external IP to that Service. |
| **cert-manager** | Watches `Gateway`/`Ingress`/`Certificate` resources and drives the ACME (or CA) protocol to obtain X.509 certs. Stores results in Kubernetes Secrets and renews them before expiry. |
| **step-ca (Smallstep)** | In-cluster private CA. Exposes an ACME directory so cert-manager can request certs the same way it would from Let's Encrypt. |
| **trust-manager** *(bundled with the cert-manager extension)* | Distributes the root CA cert as a `Bundle` (ConfigMap) to any namespace that needs to trust it. |

### Why this combination

- **Gateway API over Ingress** — it's the future-proof standard; supports multiple
  listeners per Gateway, typed routes, and cross-namespace references via
  `ReferenceGrant`.
- **Istio as the Gateway implementation** — the same proxy can later be reused for
  east-west mTLS, traffic shifting, and observability without introducing a
  second data plane.
- **cert-manager** — the de-facto standard for automated TLS on Kubernetes. Installing
  it as an Azure Arc **cluster extension** keeps it patched by Azure without manual
  Helm upgrades; on AKS-on-Azure-Local this works exactly like the cluster extension
  on cloud AKS.
- **step-ca with ACME** — lets cert-manager use the *exact same code path* it would
  use for Let's Encrypt. You can swap the issuer URL later and nothing else changes.
- **MetalLB instead of a cloud LB** — Azure Local has no native `LoadBalancer`
  implementation, so MetalLB fills that role using standard Kubernetes Service
  semantics. Like cert-manager, it ships as an Azure Arc cluster extension on
  AKS on Azure Local, so Azure manages its lifecycle. Istio does not need to
  know it is there.

### Certificate issuance flow (HTTP-01)

1. You apply a `Gateway` with annotation `cert-manager.io/cluster-issuer: step-ca-issuer`
   and one or more HTTPS listeners.
2. cert-manager generates a `Certificate` per HTTPS listener (one Secret per listener).
3. cert-manager creates a temporary `HTTPRoute` on the same Gateway exposing
   `/.well-known/acme-challenge/<token>` on the HTTP listener.
4. step-ca's ACME server fetches the token over plain HTTP via the Gateway,
   validates the domain, and returns a signed certificate.
5. cert-manager writes the cert + key into the Secret referenced by the listener.
   Istio hot-reloads it; clients now get a valid cert on the next TLS handshake.
6. cert-manager renews automatically at 2/3 of the certificate lifetime.

> Because the HTTP-01 challenge needs the **HTTP** listener to be reachable from
> step-ca, every HTTPS hostname in this setup gets a paired HTTP listener.
> Production deployments that want to enforce HTTPS should redirect HTTP→HTTPS
> at the route level (`HTTPRoute` filter `RequestRedirect`) *except* on the ACME
> challenge path — or use the DNS-01 challenge instead (see best practices below).

### Best practices for automated TLS on Kubernetes

- **Never put private keys in Git.** All keys live inside the cluster (step-ca PVC,
  or Kubernetes Secrets). Back them up via Velero / Azure Backup, not git.
- **Use a `ClusterIssuer`, not per-namespace `Issuer`s**, unless you have a strong
  tenancy boundary. One issuer for all apps keeps the topology simple.
- **One Certificate per hostname**, not a SAN cert covering everything. Independent
  rotation, smaller blast radius, and matches how the Gateway-API listener model
  works (one Secret per listener).
- **Short certificate lifetimes** (24h–90d). Forces the renewal path to run
  often, surfacing breakage early. step-ca defaults are sensible (24h leaf certs).
- **Distribute the root CA via trust-manager**, not by baking it into every image.
  A `Bundle` resource projects the trust anchor into a ConfigMap in any namespace
  that opts in via a label selector.
- **Keep the root CA key offline** if your threat model allows it. Sign an
  intermediate that lives in step-ca; revoke and re-issue the intermediate if it
  is ever compromised.
- **Monitor cert-manager metrics** (`certmanager_certificate_expiration_timestamp_seconds`)
  and alert when a cert is < 7 days from expiry without a successful renewal.
- **Reserve a dedicated IP range for MetalLB** in your Azure Local network plan,
  outside any DHCP scope, and make sure those IPs are routable / reachable from your
  clients. See §3 for the `IPAddressPool` configuration.
- **Prefer DNS-01 challenges in production** when the HTTP listener is not always
  reachable from step-ca (private clusters, isolated VLANs) — see alternative 2 below.

### Alternative architectures

The combination above is one of several valid choices. The trade-offs:

#### Alternative 1 — Let's Encrypt instead of step-ca

Replace `step-ca-issuer` with a `ClusterIssuer` of type `ACME` pointing at
`https://acme-v02.api.letsencrypt.org/directory`. **Pros:** publicly trusted
certs, zero CA infrastructure to operate. **Cons:** every hostname must be
publicly resolvable and Let's Encrypt's HTTP-01 servers must be able to reach
your ingress, or you must use DNS-01 with an Azure DNS service principal /
workload identity. Rate limits apply (50 certs / registered domain / week).

#### Alternative 2 — Public CA with DNS-01 (Azure DNS)

Same as alternative 1 but use the `azuredns` solver. cert-manager writes
`_acme-challenge.<host>` TXT records via the Azure DNS API. **Pros:** works for
private clusters, internal load balancers, and wildcard certificates (`*.example.com`).
**Cons:** requires an Azure RBAC role assignment (`DNS Zone Contributor`) and
workload identity / federated credential setup; slightly slower issuance (DNS
propagation).

#### Alternative 3 — cert-manager `CA` issuer with an enterprise issuing CA

Skip step-ca entirely; give cert-manager the enterprise issuing CA cert and key
directly in a Secret. **Pros:** one fewer component, no ACME server to run.
**Cons:** the issuing CA key sits in a Kubernetes Secret (etcd) and is reachable
from anyone with `get secret` in `cert-manager`; no ACME means non-Kubernetes
clients cannot request certs themselves. Documented end-to-end in §7.

#### Alternative 4 — Azure Key Vault as the certificate store

Use the [Azure Key Vault provider for Secrets Store CSI driver](https://learn.microsoft.com/azure/aks/csi-secrets-store-driver) plus
[`akv2k8s`](https://akv2k8s.io/) or [`cert-manager-csi-driver`](https://github.com/cert-manager/csi-driver) to mount Key Vault
certs directly into the gateway pods. Renewal happens in Key Vault (with an
integrated public CA or DigiCert / GlobalSign). **Pros:** corporate compliance,
HSM-backed keys, central audit trail. **Cons:** Key Vault is the source of truth
— you give up the declarative "Certificate CR" model and tie renewal to a
non-Kubernetes system.

#### Alternative 5 — Application Gateway Ingress Controller (AGIC) with Key Vault

Replace Istio + LB with Azure Application Gateway as the ingress. Certificates
are loaded from Azure Key Vault directly by AppGW. **Pros:** managed L7,
WAF available out of the box. **Cons:** no service mesh integration, vendor
lock-in, more expensive at low traffic volumes.

#### Alternative 6 — Istio + SDS with SPIFFE for workload identity

For *east-west* (pod-to-pod) mTLS, Istio already issues short-lived SPIFFE
identities via its own Citadel CA — you do **not** need cert-manager for that.
cert-manager and step-ca in this guide are only for *north-south* (browser-to-pod)
TLS. Many production setups use both layers together.

#### Quick decision matrix

| Need | Recommended choice |
|---|---|
| Public-facing app on a public domain | Let's Encrypt (HTTP-01 or DNS-01) |
| Private cluster, internal hostnames | step-ca + ACME (this guide) **or** cert-manager `CA` issuer |
| Existing enterprise PKI, no ACME | cert-manager `CA` issuer (§7) |
| Wildcard certificates | Public CA + DNS-01 |
| Corporate HSM / compliance requirement | Key Vault + CSI driver |
| Workload (pod-to-pod) identity | Istio SDS / SPIFFE — not in scope here |

---

## 2. cert-manager (Arc cluster extension)

cert-manager is installed as a first-party **Azure Arc cluster extension**, the same
way it is installed on cloud AKS — only the cluster type changes from `managedClusters`
to `connectedClusters` because AKS on Azure Local is surfaced to Azure as an
Arc-connected Kubernetes cluster.

```bash
az k8s-extension create \
  --resource-group aks \
  --cluster-name aks \
  --cluster-type connectedClusters \
  --name azure-cert-management \
  --extension-type microsoft.azure.certmanager \
  --release-namespace cert-manager
```

> The extension type name for Arc-connected clusters is
> `microsoft.azure.certmanager`. The classic cloud-AKS extension type
> (`Microsoft.CertificateManager`, invoked via `az aks extension create`) targets
> `managedClusters` and does not apply here. Verify the current extension name
> with `az k8s-extension extension-types list --location <region>` if the install
> fails — Microsoft occasionally renames Arc extensions.

Verify:

```bash
kubectl get pods -n cert-manager
az k8s-extension show \
  --resource-group aks --cluster-name aks --cluster-type connectedClusters \
  --name azure-cert-management
```

> The extension installs cert-manager + cainjector + webhook and trust-manager into
> the `cert-manager` namespace.

---

## 3. MetalLB (Arc cluster extension)

MetalLB provides the `LoadBalancer` Service implementation that cloud AKS gets from
the Azure Standard Load Balancer. Without it, Istio's ingress Service stays `Pending`
and never receives an external IP.

On AKS on Azure Local, MetalLB is installed as a first-party **Azure Arc cluster
extension** — same mechanism as cert-manager in §2, just a different
`--extension-type`.

### 3.1 Install

```bash
az k8s-extension create \
  --resource-group aks \
  --cluster-name aks \
  --cluster-type connectedClusters \
  --name metallb \
  --extension-type microsoft.metallb \
  --release-namespace metallb-system
```

Verify:

```bash
kubectl get pods -n metallb-system
az k8s-extension show \
  --resource-group aks --cluster-name aks --cluster-type connectedClusters \
  --name metallb
```

You should see one `controller` Deployment and one `speaker` DaemonSet pod per node.

> If the install fails with "extension type not found", confirm the current name
> with `az k8s-extension extension-types list --location <region>`. Microsoft
> occasionally renames Arc extensions; the CRDs and resource shapes below stay
> the same regardless of the extension name.

### 3.2 Configure an IP pool (L2 mode)

Pick a range of free IPs on the same subnet as the AKS-on-Azure-Local nodes — these
IPs must **not** be served by DHCP and must be reachable by your clients. Apply:

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.0.2.240-192.0.2.250   # <-- replace with your reserved range
---
apiVersion: metallb.io/v1beta1
kind: L2Advertisement
metadata:
  name: default-l2
  namespace: metallb-system
spec:
  ipAddressPools:
    - default-pool
```

For multi-rack or routed setups, use BGP mode (`BGPPeer` + `BGPAdvertisement`)
instead of `L2Advertisement` — see the [MetalLB BGP docs](https://metallb.io/configuration/#bgp-configuration).

### 3.3 What MetalLB hands the Istio Gateway

When you apply `03-gateway.yaml`, Istio creates a `LoadBalancer` Service in the
`istio-ingress` namespace. MetalLB picks the next free IP from `default-pool`,
assigns it as the Service's `EXTERNAL-IP`, and the speaker on the elected node
starts answering ARP for that IP. Point your DNS records at that IP.

```bash
kubectl get svc -n istio-ingress
# NAME              TYPE           CLUSTER-IP    EXTERNAL-IP     PORT(S)
# public-gateway    LoadBalancer   10.0.123.45   192.0.2.240     80:30080/TCP,443:30443/TCP
```

---

## 4. Gateway API CRDs

The Kubernetes Gateway API CRDs are **not bundled with Istio's Helm charts** and must
be installed separately before Istio. Istio's controller will fail to start if the
CRDs are missing.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml
```

This installs the Standard channel CRDs (v1.2.1), which includes:
- `GatewayClass`
- `Gateway`
- `HTTPRoute`
- `GRPCRoute`
- `ReferenceGrant`

Verify:

```bash
kubectl get crd | grep gateway.networking.k8s.io
```

> The Standard channel is sufficient for this setup. The Experimental channel adds
> additional route types (`TCPRoute`, `TLSRoute`, etc.) not needed here.

---

## 5. Istio (Helm)

Istio is installed using the official Helm charts from the `istio` repo, pointing at
the AKS-mirrored image registry (`mcr.microsoft.com/oss/istio`).

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update

# CRDs and cluster-wide resources
helm install istio-base istio/base \
  --namespace istio-system \
  --create-namespace \
  --version 1.25.0

# Control plane
helm install istiod istio/istiod \
  --namespace istio-system \
  --version 1.25.0 \
  --set global.hub=mcr.microsoft.com/oss/istio \
  --set global.tag=1.25.0 \
  --wait
```

Verify:

```bash
kubectl get pods -n istio-system
kubectl get gatewayclass
```

The `istio` GatewayClass should appear as `Accepted: True`.

> No dedicated ingress gateway deployment is created manually — Istio's Gateway
> controller creates one automatically when a `Gateway` resource is applied
> (see `03-gateway.yaml`). MetalLB then assigns an external IP to that Service.

---

## 6. Smallstep CA (Helm)

Smallstep step-ca is installed as an in-cluster private CA. It exposes an ACME
provisioner used by cert-manager to automatically issue and renew certificates.

```bash
helm repo add smallstep https://smallstep.github.io/helm-charts
helm repo update

kubectl create namespace step-ca

helm install step-certificates smallstep/step-certificates \
  --namespace step-ca \
  --version 1.30.1 \
  --set-string 'ca.bootstrap.postInitHook=jq ".authority.provisioners += [{\"type\":\"ACME\",\"name\":\"acme\",\"forceCN\":false}]" /home/step/config/ca.json > /tmp/ca.json && mv /tmp/ca.json /home/step/config/ca.json'
```

Or equivalently with a values file (`step-ca-values.yaml`):

```yaml
ca:
  bootstrap:
    # Patch ca.json after step ca init to add the ACME provisioner.
    # The bootstrap init container has jq available.
    # Without this, only the default JWK (admin) provisioner is created and
    # cert-manager cannot issue certificates via ACME.
    postInitHook: |
      jq '.authority.provisioners += [{"type":"ACME","name":"acme","forceCN":false}]' \
        /home/step/config/ca.json > /tmp/ca.json \
        && mv /tmp/ca.json /home/step/config/ca.json
```

```bash
helm install step-certificates smallstep/step-certificates \
  --namespace step-ca \
  --version 1.30.1 \
  --values step-ca-values.yaml
```

During the first install, the Helm bootstrap job:

1. Runs `step ca init` — creates root CA, intermediate CA, and the default JWK provisioner (`admin`).
2. Runs `postInitHook` — patches `ca.json` to append the **ACME provisioner** named `acme`.
3. Stores the resulting config in ConfigMaps and passwords in Secrets.

> **Why `postInitHook` is needed:** The chart's default `step ca init` only creates the
> JWK provisioner. The ACME provisioner must be added to `ca.json` before the CA pod
> starts. `step ca provisioner add` cannot be used here because it requires a running CA.
> Patching the JSON file with `jq` in the init hook is the supported approach.

After install, retrieve the **provisioner password** (needed to add further
provisioners with `step ca provisioner`):

```bash
kubectl get secret step-certificates-provisioner-password \
  -n step-ca \
  -o jsonpath='{.data.password}' | base64 -d
```

Verify:

```bash
kubectl get pods -n step-ca
kubectl logs -n step-ca step-certificates-0
```

The CA is available at:
`https://step-certificates.step-ca.svc.cluster.local/acme/acme/directory`

---

## 7. Manifests in this folder

Apply in order:

```bash
kubectl apply -f test/00-namespace.yaml
kubectl apply -f test/02-clusterissuer.yaml
kubectl apply -f test/03-gateway.yaml
kubectl apply -f test/04-nginx-web.yaml
kubectl apply -f test/05-apache-web.yaml
```

> Do **not** run `kubectl apply -f test/` against the whole folder: `step-ca-values.yaml`
> is a Helm values file, not a Kubernetes manifest, and will fail validation.

| File | Resource | Notes |
|---|---|---|
| `00-namespace.yaml` | `Namespace` `istio-ingress` | Required before the Gateway can be created. No injection label needed — the Istio Gateway-API controller manages the gateway pod for us. |
| `02-clusterissuer.yaml` | `ClusterIssuer` `step-ca-issuer` | ACME issuer pointing at the internal step-ca; HTTP-01 challenge served through `public-gateway` |
| `03-gateway.yaml` | `Gateway` `public-gateway` | Shared ingress gateway. HTTP + HTTPS listener pairs for `www.my-cloud-lab.com` and `apache.my-cloud-lab.com`; cert-manager annotation triggers auto-TLS for each HTTPS listener. Contains Azure-LB-probe annotations that are **no-ops on MetalLB** (see §9) — leave them or remove them. |
| `04-nginx-web.yaml` | `Deployment` + `Service` + `HTTPRoute` `nginx-web` | Sample nginx app on `www.my-cloud-lab.com` |
| `05-apache-web.yaml` | `Deployment` + `Service` + `HTTPRoute` `apache-web` | Sample httpd app on `apache.my-cloud-lab.com` |
| `step-ca-values.yaml` | _Helm values_ | Values file for the step-ca chart (see §5). Not a Kubernetes manifest. |

The `Certificate` and TLS `Secret`s (`nginx-web-tls`, `apache-web-tls`) are
created automatically by cert-manager when it detects the
`cert-manager.io/cluster-issuer` annotation on the Gateway — one Certificate per
HTTPS listener. No manual certificate manifest is needed.

---

## 8. Alternative: enterprise issuing CA directly in cert-manager (no step-ca)


If you already have an enterprise issuing CA certificate and private key, you can
skip step-ca entirely and configure cert-manager to sign certificates directly.

cert-manager has a built-in `CA` issuer type that reads the signing cert and key
from a Kubernetes Secret. The overall flow becomes:

```
cert-manager  →  signs with enterprise issuing CA key  →  stores cert as Secret nginx-web-tls
```

### 7.1 Create the Secret

The key must be unencrypted PEM. Store it in cert-manager's
`--cluster-resource-namespace` (defaults to `cert-manager`, which is also where
the cert-manager extension runs in this setup).

```bash
kubectl create secret tls enterprise-ca \
  --namespace cert-manager \
  --cert=issuing-ca.crt \
  --key=issuing-ca.key
```

Or as a manifest (values must be base64-encoded PEM):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: enterprise-ca
  namespace: cert-manager
type: kubernetes.io/tls
data:
  tls.crt: <base64-of-issuing-ca.crt>
  tls.key: <base64-of-issuing-ca.key>
```

### 7.2 Create the ClusterIssuer

Replace `02-clusterissuer.yaml` with:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: enterprise-ca-issuer
spec:
  ca:
    secretName: enterprise-ca
```

### 7.3 Update the Gateway annotation

In `03-gateway.yaml`, change the issuer annotation:

```yaml
annotations:
  cert-manager.io/cluster-issuer: enterprise-ca-issuer
```

### 7.4 Trust anchor for clients

Clients and the cert-manager `ClusterIssuer` do not need the root CA key — only the
root CA certificate, so that clients can validate the chain. Distribute your
enterprise root CA cert to clients via your organisation's normal trust store
mechanism (e.g., Windows/Linux system trust stores, or a ConfigMap mounted into pods
via trust-manager).

### Comparison: step-ca vs. cert-manager CA issuer

| | step-ca + ACME | cert-manager CA issuer |
|---|---|---|
| Requires step-ca StatefulSet | yes | **no** |
| Issuing CA key stored in | step-ca pod volume | Kubernetes Secret |
| ACME compatibility (other clients) | yes | no |
| Setup complexity | moderate | **minimal** |
| Key rotation | manual | manual |

Use the cert-manager `CA` issuer when you already have an enterprise issuing CA and
only need Kubernetes workload certificates. Use step-ca when you need a full
in-cluster ACME server for broader use-cases.

---

## 9. MetalLB vs. Azure LB health probes

On cloud AKS, `cloud-provider-azure` programs the Azure Standard Load Balancer to
actively probe backend pods with HTTP/HTTPS GETs. Because Istio binds listeners to
specific hostnames, a probe with no `Host` header returns `404` and an HTTPS probe
with no SNI fails TLS, so Azure marks every node unhealthy. The classic workaround
is to redirect the probes to Istio's status port (`15021` / `/healthz/ready`) via
`service.beta.kubernetes.io/port_<n>_health-probe_*` annotations on the
`LoadBalancer` Service.

**On AKS on Azure Local with MetalLB this issue does not exist.** MetalLB does not
perform L7 health probes; it relies on Kubernetes endpoint readiness and (in L2
mode) on a single elected speaker per Service to ARP for the VIP. As long as the
Istio gateway pods are `Ready`, traffic flows.

The `spec.infrastructure.annotations` block kept in `03-gateway.yaml`:

```yaml
infrastructure:
  annotations:
    service.beta.kubernetes.io/port_80_health-probe_protocol: http
    service.beta.kubernetes.io/port_80_health-probe_port: "15021"
    service.beta.kubernetes.io/port_80_health-probe_request-path: /healthz/ready
    service.beta.kubernetes.io/port_443_health-probe_protocol: http
    service.beta.kubernetes.io/port_443_health-probe_port: "15021"
    service.beta.kubernetes.io/port_443_health-probe_request-path: /healthz/ready
```

is a **no-op on MetalLB** — MetalLB ignores `service.beta.kubernetes.io/*` cloud
annotations. You can leave them in place (useful if the same manifest is ever
reused on cloud AKS) or strip them. They are not harmful.

What you may want to tune on MetalLB instead:

- **`externalTrafficPolicy: Local`** on the Istio gateway Service preserves the
  client source IP and keeps MetalLB's ARP responder pinned to a node that has
  a Ready gateway pod. Add it via
  `service.beta.kubernetes.io/external-traffic-policy: Local` in the
  `infrastructure.annotations` block, or by patching the generated Service.
- **Speaker node selection** — by default the speaker runs on every node; if you
  want to constrain it to a subset (e.g. only nodes on the load-balancer VLAN),
  configure `speaker.nodeSelector` via the extension's `--configuration-settings`
  flag (`az k8s-extension update ... --configuration-settings speaker.nodeSelector.kubernetes\\.io/role=lb`).
  Do **not** edit the speaker DaemonSet directly — the extension reconciler will
  overwrite your changes on the next sync.
