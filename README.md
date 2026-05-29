# AKS + Istio + Smallstep CA + cert-manager — Setup Guide

This document describes how to install and configure all components used in this demo,
and explains the manifests in this folder.

## Prerequisites

- AKS cluster provisioned (resource group `aks`, cluster name `aks`)
- `kubectl` connected to the cluster
- `helm` ≥ 3.x
- `az` CLI logged in to the correct subscription

---

## 1. Architecture overview

The goal of this setup is to expose applications running on AKS over HTTPS
**without anyone ever touching a certificate file**. Every cert is issued,
renewed and rotated automatically; operators only declare *intent* in YAML
("this hostname is served by this Service over TLS") and the platform takes
care of the rest.

```
              Internet
                 |
                 v
        +-------------------+
        | Azure Load        |   public IP, health-probed on :15021
        | Balancer (Std)    |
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
| **AKS** | Managed Kubernetes; provides the Standard Load Balancer, node identity, and CSI drivers. |
| **Gateway API CRDs** | Vendor-neutral north-south traffic API (`Gateway`, `HTTPRoute`). Replaces the legacy `Ingress` resource. |
| **Istio** | Implements the `istio` GatewayClass. When you create a `Gateway`, Istio's controller spins up an ingress gateway Pod and a `LoadBalancer` Service for you. |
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
- **cert-manager** — the de-facto standard for automated TLS on Kubernetes. The
  AKS extension keeps it patched without manual Helm upgrades.
- **step-ca with ACME** — lets cert-manager use the *exact same code path* it would
  use for Let's Encrypt. You can swap the issuer URL later and nothing else changes.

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
- **Pin the Gateway probe port** to Istio's status port (`15021`) on Azure LB to
  avoid the 404/TLS-failure trap described in §8.
- **Prefer DNS-01 challenges in production** when the HTTP listener is not always
  internet-reachable (private clusters, internal LBs) — see alternative 2 below.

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

## 2. cert-manager (AKS Extension)

cert-manager is installed as a first-party **AKS cluster extension**, which keeps it
lifecycle-managed by Azure and avoids manual Helm upgrades.

```bash
az aks extension create \
  --cluster-name aks \
  --resource-group aks \
  --name azure-cert-management \
  --extension-type Microsoft.CertificateManager \
  --release-namespace cert-manager
```

Verify:

```bash
kubectl get pods -n cert-manager
```

> The extension installs cert-manager + cainjector + webhook and trust-manager into
> the `cert-manager` namespace.

---

## 3. Gateway API CRDs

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

## 4. Istio (Helm)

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
> (see `03-gateway.yaml`).

---

## 5. Smallstep CA (Helm)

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

## 6. Manifests in this folder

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
| `03-gateway.yaml` | `Gateway` `public-gateway` | Shared ingress gateway. HTTP + HTTPS listener pairs for `www.my-cloud-lab.com` and `apache.my-cloud-lab.com`; cert-manager annotation triggers auto-TLS for each HTTPS listener; **Azure LB probe fix** included |
| `04-nginx-web.yaml` | `Deployment` + `Service` + `HTTPRoute` `nginx-web` | Sample nginx app on `www.my-cloud-lab.com` |
| `05-apache-web.yaml` | `Deployment` + `Service` + `HTTPRoute` `apache-web` | Sample httpd app on `apache.my-cloud-lab.com` |
| `step-ca-values.yaml` | _Helm values_ | Values file for the step-ca chart (see §5). Not a Kubernetes manifest. |

The `Certificate` and TLS `Secret`s (`nginx-web-tls`, `apache-web-tls`) are
created automatically by cert-manager when it detects the
`cert-manager.io/cluster-issuer` annotation on the Gateway — one Certificate per
HTTPS listener. No manual certificate manifest is needed.

---

## 7. Alternative: enterprise issuing CA directly in cert-manager (no step-ca)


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

## 8. Azure Load Balancer health probe fix

By default, AKS cloud-provider-azure derives probe protocol from `appProtocol` on
the Service ports. Istio's Gateway controller sets `appProtocol: http` / `https`,
causing the LB to probe with HTTP/HTTPS GET `/` on the data ports.

**Problem:** Istio binds listeners to a specific hostname; a probe with no `Host`
header returns `404`, and an HTTPS probe with no SNI fails TLS entirely. Azure marks
all nodes unhealthy and stops forwarding traffic.

**Fix:** The `spec.infrastructure.annotations` block in `03-gateway.yaml` redirects
LB probes for ports 80 and 443 to Istio's built-in status endpoint
(`15021` / `/healthz/ready`), which always returns `200`.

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

These annotations are propagated by Istio's controller onto the managed
`LoadBalancer` Service, and cloud-provider-azure reconfigures the Azure LB probes
accordingly.
