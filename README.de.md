# AKS auf Azure Local + MetalLB + Istio + Smallstep CA + cert-manager — Setup-Anleitung

Dieses Dokument beschreibt, wie alle in dieser Demo verwendeten Komponenten auf
einem **AKS-Cluster auf Azure Local** (AKS enabled by Azure Arc) installiert und
konfiguriert werden, und erläutert die Manifeste in diesem Ordner. Die Control
Plane läuft auf Ihrem Azure-Local-Cluster; der Cluster ist Arc-verbunden,
sodass Azure-Cluster-Extensions (einschließlich cert-manager) auf dieselbe Weise
installiert werden können wie auf Cloud-AKS.

## Voraussetzungen

- AKS-Cluster auf **Azure Local** bereitgestellt (Ressourcengruppe `aks`,
  Clustername `aks`), Arc-verbunden (`Microsoft.Kubernetes/connectedClusters`)
- **MetalLB** im Cluster installiert, um `LoadBalancer`-Services bereitzustellen
  (Azure Local besitzt keinen nativen Cloud-Load-Balancer; siehe §2)
- `kubectl` mit dem Cluster verbunden
- `helm` ≥ 3.x
- `az` CLI an der korrekten Subscription angemeldet, mit installierten Extensions
  `k8s-extension` und `connectedk8s` (`az extension add --name k8s-extension`,
  `az extension add --name connectedk8s`)

---

## 1. Architekturüberblick

Das Ziel dieses Setups ist es, auf AKS auf Azure Local laufende Anwendungen über
HTTPS bereitzustellen, **ohne dass jemals jemand eine Zertifikatsdatei anfassen
muss**. Jedes Zertifikat wird automatisch ausgestellt, erneuert und rotiert;
Operatoren deklarieren lediglich die *Absicht* in YAML („dieser Hostname wird
über TLS von diesem Service bereitgestellt") und die Plattform kümmert sich um
den Rest.

```
              Clients (LAN / Internet via NAT)
                 |
                 v
        +-------------------+
        | MetalLB Speaker   |   kündigt Service-ExternalIP im physischen /
        | (L2-Modus, ARP)   |   VLAN-Netz von Azure Local an
        +---------+---------+
                  |
                  v (HTTP 80 / HTTPS 443)
        +-------------------+
        | Istio Ingress     |   automatisch erstellt vom Gateway-API-
        | Gateway-Pod       |   Controller anhand einer Gateway-Ressource
        | (Namespace        |   - terminiert TLS mit Secrets, die von
        |  istio-ingress)   |     cert-manager erzeugt werden
        +---------+---------+
                  |
                  v (HTTPRoute-Matching)
        +-------------------+
        | App-Services      |   nginx-web, apache-web ...
        | im default ns     |
        +-------------------+

   Out-of-band, auf der Control Plane:

        Gateway (annotiert)  --beobachtet von-->  cert-manager
              |                                        |
              | ein Certificate pro HTTPS-Listener     |
              v                                        v
        cert-manager  --ACME HTTP-01 via Gateway-->  step-ca
              |                                        |
              | speichert signiertes Zertifikat        | signiert mit
              v als Secret                             v Intermediate CA
        Secret nginx-web-tls / apache-web-tls    Root- + Intermediate-CA
```

### Aufgaben der Komponenten

| Komponente | Rolle |
|---|---|
| **AKS auf Azure Local** | Auf Azure Local verwaltete Kubernetes-Distribution (Arc-enabled). Stellt die Kubernetes-API, Node-Identität, CSI-Treiber und die Anbindung an Azure für Cluster-Extensions bereit. |
| **MetalLB** | Ersetzt den Cloud-Load-Balancer, mit dem AKS in Azure ausgeliefert wird. Auf AKS auf Azure Local als Azure-Arc-Cluster-Extension installiert. Vergibt externe IPs aus einem konfigurierten Pool und kündigt sie im lokalen Netz via ARP (L2-Modus) oder BGP an. Macht den `LoadBalancer`-Service von Istio von außerhalb des Clusters erreichbar. |
| **Gateway-API-CRDs** | Herstellerneutrale Nord-Süd-Traffic-API (`Gateway`, `HTTPRoute`). Ersetzt die alte `Ingress`-Ressource. |
| **Istio** | Implementiert die `istio`-GatewayClass. Beim Anlegen eines `Gateway` startet Istios Controller einen Ingress-Gateway-Pod und einen `LoadBalancer`-Service — MetalLB weist diesem Service dann eine externe IP zu. |
| **cert-manager** | Beobachtet `Gateway`/`Ingress`/`Certificate`-Ressourcen und führt das ACME- (oder CA-)Protokoll aus, um X.509-Zertifikate zu beziehen. Speichert sie in Kubernetes-Secrets und erneuert sie vor Ablauf. |
| **step-ca (Smallstep)** | In-Cluster-Private-CA. Stellt ein ACME-Directory bereit, sodass cert-manager Zertifikate auf gleichem Weg wie bei Let's Encrypt anfordern kann. |
| **trust-manager** *(im cert-manager-Extension enthalten)* | Verteilt das Root-CA-Zertifikat als `Bundle` (ConfigMap) in jeden Namespace, der ihm vertrauen soll. |

### Warum diese Kombination

- **Gateway API statt Ingress** — der zukunftssichere Standard; unterstützt mehrere
  Listener pro Gateway, typisierte Routen und namespace-übergreifende Referenzen
  via `ReferenceGrant`.
- **Istio als Gateway-Implementierung** — derselbe Proxy lässt sich später für
  Ost-West-mTLS, Traffic-Shifting und Observability nutzen, ohne eine zweite
  Data Plane einzuführen.
- **cert-manager** — der De-facto-Standard für automatisiertes TLS auf Kubernetes.
  Die Installation als **Azure-Arc-Cluster-Extension** überlässt Azure den Lifecycle
  und erspart manuelle Helm-Upgrades; auf AKS auf Azure Local funktioniert das
  exakt wie die Cluster-Extension auf Cloud-AKS.
- **step-ca mit ACME** — cert-manager nutzt *exakt denselben Codepfad* wie bei
  Let's Encrypt. Die Issuer-URL lässt sich später austauschen, ohne dass sich
  sonst etwas ändert.
- **MetalLB statt Cloud-LB** — Azure Local besitzt keine native
  `LoadBalancer`-Implementierung, daher übernimmt MetalLB diese Rolle mit
  standardmäßiger Kubernetes-Service-Semantik. Wie cert-manager wird MetalLB
  auf AKS auf Azure Local als Azure-Arc-Cluster-Extension ausgeliefert, sodass
  Azure den Lifecycle übernimmt. Istio muss nichts davon wissen.

### Ablauf der Zertifikatsausstellung (HTTP-01)

1. Sie wenden ein `Gateway` mit der Annotation `cert-manager.io/cluster-issuer: step-ca-issuer`
   und einem oder mehreren HTTPS-Listenern an.
2. cert-manager erzeugt pro HTTPS-Listener ein `Certificate` (ein Secret pro Listener).
3. cert-manager legt am selben Gateway eine temporäre `HTTPRoute` an, die
   `/.well-known/acme-challenge/<token>` auf dem HTTP-Listener bereitstellt.
4. Der ACME-Server von step-ca ruft das Token via Gateway über reines HTTP ab,
   validiert die Domain und liefert ein signiertes Zertifikat zurück.
5. cert-manager schreibt Zertifikat + Schlüssel in das vom Listener referenzierte
   Secret. Istio lädt es im Hot-Reload nach; Clients erhalten beim nächsten
   TLS-Handshake ein gültiges Zertifikat.
6. cert-manager erneuert automatisch bei 2/3 der Zertifikatslaufzeit.

> Da die HTTP-01-Challenge erfordert, dass der **HTTP**-Listener für step-ca
> erreichbar ist, bekommt in diesem Setup jeder HTTPS-Hostname einen gepaarten
> HTTP-Listener. Produktions-Deployments, die HTTPS erzwingen wollen, sollten
> HTTP→HTTPS auf Route-Ebene umleiten (`HTTPRoute`-Filter `RequestRedirect`) —
> *außer* auf dem ACME-Challenge-Pfad — oder stattdessen die DNS-01-Challenge
> verwenden (siehe Best Practices unten).

### Best Practices für automatisiertes TLS auf Kubernetes

- **Niemals private Schlüssel in Git ablegen.** Alle Schlüssel leben im Cluster
  (step-ca-PVC oder Kubernetes-Secrets). Sichern Sie sie über Velero / Azure
  Backup, nicht über Git.
- **Einen `ClusterIssuer` verwenden, keine namespace-spezifischen `Issuer`s**,
  sofern keine starke Mandantentrennung erforderlich ist. Ein Issuer für alle
  Anwendungen hält die Topologie übersichtlich.
- **Ein Zertifikat pro Hostname**, kein SAN-Zertifikat, das alles abdeckt.
  Unabhängige Rotation, kleinerer Wirkungsbereich und passend zum Listener-Modell
  der Gateway API (ein Secret pro Listener).
- **Kurze Zertifikatslaufzeiten** (24h–90d). Erzwingt häufige Erneuerung und
  bringt Probleme früh ans Licht. Die Standardwerte von step-ca sind sinnvoll
  (24h für Leaf-Zertifikate).
- **Root-CA über trust-manager verteilen**, nicht in jedes Image einbacken.
  Eine `Bundle`-Ressource projiziert den Trust-Anker als ConfigMap in jeden
  Namespace, der per Label-Selector zustimmt.
- **Root-CA-Schlüssel offline halten**, sofern das Bedrohungsmodell es zulässt.
  Signieren Sie eine Intermediate, die in step-ca lebt; im Kompromittierungsfall
  wird nur die Intermediate widerrufen und neu ausgestellt.
- **cert-manager-Metriken überwachen** (`certmanager_certificate_expiration_timestamp_seconds`)
  und alarmieren, wenn ein Zertifikat in weniger als 7 Tagen abläuft ohne
  erfolgreiche Erneuerung.
- **Einen dedizierten IP-Bereich für MetalLB reservieren** in Ihrer
  Azure-Local-Netzplanung, außerhalb jedes DHCP-Scopes, und sicherstellen,
  dass diese IPs von Clients erreichbar / routbar sind. Siehe §3 für die
  `IPAddressPool`-Konfiguration.
- **In Produktion DNS-01-Challenges bevorzugen**, wenn der HTTP-Listener nicht
  zuverlässig aus step-ca erreichbar ist (private Cluster, isolierte VLANs) —
  siehe Alternative 2 unten.

### Alternative Architekturen

Die obige Kombination ist eine von mehreren gültigen Optionen. Die Trade-offs:

#### Alternative 1 — Let's Encrypt statt step-ca

Ersetzen Sie `step-ca-issuer` durch einen `ClusterIssuer` vom Typ `ACME`, der auf
`https://acme-v02.api.letsencrypt.org/directory` zeigt. **Vorteile:** öffentlich
vertrauenswürdige Zertifikate, keine eigene CA-Infrastruktur zu betreiben.
**Nachteile:** jeder Hostname muss öffentlich auflösbar sein und die
HTTP-01-Server von Let's Encrypt müssen Ihren Ingress erreichen, oder Sie nutzen
DNS-01 mit einem Azure-DNS-Service-Principal / Workload Identity. Es gelten
Rate-Limits (50 Zertifikate / registrierte Domain / Woche).

#### Alternative 2 — Öffentliche CA mit DNS-01 (Azure DNS)

Wie Alternative 1, aber mit dem `azuredns`-Solver. cert-manager schreibt
`_acme-challenge.<host>`-TXT-Records über die Azure-DNS-API. **Vorteile:**
funktioniert für private Cluster, interne Load Balancer und Wildcard-Zertifikate
(`*.example.com`). **Nachteile:** erfordert eine Azure-RBAC-Rollenzuweisung
(`DNS Zone Contributor`) und Workload-Identity- / Federated-Credential-Setup;
etwas langsamere Ausstellung (DNS-Propagation).

#### Alternative 3 — cert-manager-`CA`-Issuer mit Enterprise-Issuing-CA

step-ca komplett überspringen; cert-manager das Enterprise-Issuing-CA-Zertifikat
und den Schlüssel direkt in einem Secret übergeben. **Vorteile:** eine Komponente
weniger, kein ACME-Server. **Nachteile:** der Issuing-CA-Schlüssel liegt in einem
Kubernetes-Secret (etcd) und ist für jeden mit `get secret` in `cert-manager`
erreichbar; ohne ACME können Nicht-Kubernetes-Clients selbst keine Zertifikate
anfordern. Vollständig in §7 dokumentiert.

#### Alternative 4 — Azure Key Vault als Zertifikatsspeicher

Den [Azure Key Vault Provider für den Secrets Store CSI Driver](https://learn.microsoft.com/azure/aks/csi-secrets-store-driver)
zusammen mit [`akv2k8s`](https://akv2k8s.io/) oder
[`cert-manager-csi-driver`](https://github.com/cert-manager/csi-driver)
verwenden, um Key-Vault-Zertifikate direkt in die Gateway-Pods zu mounten. Die
Erneuerung erfolgt in Key Vault (mit integrierter öffentlicher CA oder DigiCert /
GlobalSign). **Vorteile:** Unternehmens-Compliance, HSM-gestützte Schlüssel,
zentraler Audit Trail. **Nachteile:** Key Vault ist die Quelle der Wahrheit —
Sie verzichten auf das deklarative „Certificate-CR"-Modell und koppeln die
Erneuerung an ein Nicht-Kubernetes-System.

#### Alternative 5 — Application Gateway Ingress Controller (AGIC) mit Key Vault

Istio + LB durch Azure Application Gateway als Ingress ersetzen. Zertifikate
werden direkt von AppGW aus Azure Key Vault geladen. **Vorteile:** managed L7,
WAF von Haus aus. **Nachteile:** keine Service-Mesh-Integration, Vendor-Lock-in,
bei geringem Traffic-Volumen teurer.

#### Alternative 6 — Istio + SDS mit SPIFFE für Workload-Identity

Für *Ost-West*-mTLS (Pod-zu-Pod) stellt Istio bereits kurzlebige SPIFFE-Identitäten
über seine eigene Citadel-CA aus — dafür brauchen Sie **kein** cert-manager.
cert-manager und step-ca in dieser Anleitung sind ausschließlich für
*Nord-Süd*-TLS (Browser-zu-Pod) zuständig. In Produktion werden beide Ebenen
häufig kombiniert.

#### Kurze Entscheidungsmatrix

| Anforderung | Empfohlene Wahl |
|---|---|
| Öffentlich erreichbare App auf öffentlicher Domain | Let's Encrypt (HTTP-01 oder DNS-01) |
| Privater Cluster, interne Hostnamen | step-ca + ACME (diese Anleitung) **oder** cert-manager-`CA`-Issuer |
| Vorhandene Enterprise-PKI, kein ACME | cert-manager-`CA`-Issuer (§7) |
| Wildcard-Zertifikate | Öffentliche CA + DNS-01 |
| Unternehmens-HSM- / Compliance-Anforderung | Key Vault + CSI Driver |
| Workload-Identität (Pod-zu-Pod) | Istio SDS / SPIFFE — hier nicht im Scope |

---

## 2. cert-manager (Arc-Cluster-Extension)

cert-manager wird als **Azure-Arc-Cluster-Extension** (First-Party) installiert —
auf dieselbe Weise wie auf Cloud-AKS; lediglich der Cluster-Typ ändert sich von
`managedClusters` zu `connectedClusters`, da AKS auf Azure Local gegenüber Azure
als Arc-verbundener Kubernetes-Cluster auftritt.

```bash
az k8s-extension create \
  --resource-group aks \
  --cluster-name aks \
  --cluster-type connectedClusters \
  --name azure-cert-management \
  --extension-type microsoft.azure.certmanager \
  --release-namespace cert-manager
```

> Der Extension-Typname für Arc-verbundene Cluster ist
> `microsoft.azure.certmanager`. Der klassische Cloud-AKS-Extension-Typ
> (`Microsoft.CertificateManager`, aufgerufen über `az aks extension create`)
> zielt auf `managedClusters` und ist hier nicht anwendbar. Falls die
> Installation fehlschlägt, mit
> `az k8s-extension extension-types list --location <region>` den aktuellen
> Namen prüfen — Microsoft benennt Arc-Extensions gelegentlich um.

Überprüfung:

```bash
kubectl get pods -n cert-manager
az k8s-extension show \
  --resource-group aks --cluster-name aks --cluster-type connectedClusters \
  --name azure-cert-management
```

> Die Extension installiert cert-manager + cainjector + webhook sowie
> trust-manager in den Namespace `cert-manager`.

---

## 3. MetalLB (Arc-Cluster-Extension)

MetalLB stellt die `LoadBalancer`-Service-Implementierung bereit, die Cloud-AKS
vom Azure-Standard-Load-Balancer bekommt. Ohne MetalLB bleibt der Ingress-Service
von Istio im Status `Pending` und erhält nie eine externe IP.

Auf AKS auf Azure Local wird MetalLB als **Azure-Arc-Cluster-Extension**
(First-Party) installiert — gleiches Verfahren wie bei cert-manager in §2, nur
mit einem anderen `--extension-type`.

### 3.1 Installation

```bash
az k8s-extension create \
  --resource-group aks \
  --cluster-name aks \
  --cluster-type connectedClusters \
  --name metallb \
  --extension-type microsoft.metallb \
  --release-namespace metallb-system
```

Überprüfung:

```bash
kubectl get pods -n metallb-system
az k8s-extension show \
  --resource-group aks --cluster-name aks --cluster-type connectedClusters \
  --name metallb
```

Sie sollten ein `controller`-Deployment und einen `speaker`-DaemonSet-Pod pro
Knoten sehen.

> Falls die Installation mit „extension type not found“ fehlschlägt, den
> aktuellen Namen mit
> `az k8s-extension extension-types list --location <region>` prüfen —
> Microsoft benennt Arc-Extensions gelegentlich um. Die CRDs und
> Ressourcenformen unten bleiben unabhängig vom Extension-Namen gleich.

### 3.2 IP-Pool konfigurieren (L2-Modus)

Wählen Sie einen Bereich freier IPs im selben Subnetz wie die
AKS-auf-Azure-Local-Knoten — diese IPs dürfen **nicht** per DHCP vergeben werden
und müssen für Ihre Clients erreichbar sein. Anwenden:

```yaml
apiVersion: metallb.io/v1beta1
kind: IPAddressPool
metadata:
  name: default-pool
  namespace: metallb-system
spec:
  addresses:
    - 192.0.2.240-192.0.2.250   # <-- durch Ihren reservierten Bereich ersetzen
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

Für Multi-Rack- oder geroutete Setups statt `L2Advertisement` den BGP-Modus
verwenden (`BGPPeer` + `BGPAdvertisement`) — siehe die
[MetalLB-BGP-Doku](https://metallb.io/configuration/#bgp-configuration).

### 3.3 Was MetalLB dem Istio-Gateway übergibt

Beim Anwenden von `03-gateway.yaml` legt Istio im Namespace `istio-ingress` einen
`LoadBalancer`-Service an. MetalLB wählt die nächste freie IP aus `default-pool`,
weist sie als `EXTERNAL-IP` des Services zu, und der Speaker auf dem gewählten
Knoten beantwortet ARP-Anfragen für diese IP. Verweisen Sie Ihre DNS-Records auf
diese IP.

```bash
kubectl get svc -n istio-ingress
# NAME              TYPE           CLUSTER-IP    EXTERNAL-IP     PORT(S)
# public-gateway    LoadBalancer   10.0.123.45   192.0.2.240     80:30080/TCP,443:30443/TCP
```

---

## 4. Gateway-API-CRDs

Die Kubernetes-Gateway-API-CRDs sind **nicht in Istios Helm-Charts enthalten** und
müssen vor Istio separat installiert werden. Istios Controller startet ohne die
CRDs nicht.

```bash
kubectl apply -f https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.2.1/standard-install.yaml
```

Dies installiert die CRDs des Standard-Channels (v1.2.1), darunter:
- `GatewayClass`
- `Gateway`
- `HTTPRoute`
- `GRPCRoute`
- `ReferenceGrant`

Überprüfung:

```bash
kubectl get crd | grep gateway.networking.k8s.io
```

> Der Standard-Channel reicht für dieses Setup aus. Der Experimental-Channel fügt
> zusätzliche Route-Typen (`TCPRoute`, `TLSRoute`, …) hinzu, die hier nicht
> benötigt werden.

---

## 5. Istio (Helm)

Istio wird mit den offiziellen Helm-Charts aus dem `istio`-Repo installiert und
zeigt auf die AKS-gespiegelte Image-Registry (`mcr.microsoft.com/oss/istio`).

```bash
helm repo add istio https://istio-release.storage.googleapis.com/charts
helm repo update

# CRDs und clusterweite Ressourcen
helm install istio-base istio/base \
  --namespace istio-system \
  --create-namespace \
  --version 1.25.0

# Control Plane
helm install istiod istio/istiod \
  --namespace istio-system \
  --version 1.25.0 \
  --set global.hub=mcr.microsoft.com/oss/istio \
  --set global.tag=1.25.0 \
  --wait
```

Überprüfung:

```bash
kubectl get pods -n istio-system
kubectl get gatewayclass
```

Die `istio`-GatewayClass sollte als `Accepted: True` erscheinen.

> Es wird kein dediziertes Ingress-Gateway-Deployment manuell erstellt — Istios
> Gateway-Controller legt es automatisch an, sobald eine `Gateway`-Ressource
> angewendet wird (siehe `03-gateway.yaml`). MetalLB weist diesem Service
> anschließend eine externe IP zu.

---

## 6. Smallstep CA (Helm)

Smallstep step-ca wird als In-Cluster-Private-CA installiert. Es stellt einen
ACME-Provisioner bereit, den cert-manager zur automatischen Ausstellung und
Erneuerung von Zertifikaten nutzt.

```bash
helm repo add smallstep https://smallstep.github.io/helm-charts
helm repo update

kubectl create namespace step-ca

helm install step-certificates smallstep/step-certificates \
  --namespace step-ca \
  --version 1.30.1 \
  --set-string 'ca.bootstrap.postInitHook=jq ".authority.provisioners += [{\"type\":\"ACME\",\"name\":\"acme\",\"forceCN\":false}]" /home/step/config/ca.json > /tmp/ca.json && mv /tmp/ca.json /home/step/config/ca.json'
```

Oder äquivalent mit einer Values-Datei (`step-ca-values.yaml`):

```yaml
ca:
  bootstrap:
    # Patcht ca.json nach `step ca init`, um den ACME-Provisioner hinzuzufügen.
    # Im Bootstrap-Init-Container ist jq verfügbar.
    # Ohne diesen Hook wird nur der Standard-JWK-Provisioner (admin) erzeugt,
    # und cert-manager kann keine Zertifikate via ACME ausstellen.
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

Beim ersten Install führt der Helm-Bootstrap-Job folgende Schritte aus:

1. `step ca init` — erzeugt Root-CA, Intermediate-CA und den Standard-JWK-Provisioner (`admin`).
2. `postInitHook` — patcht `ca.json` und fügt den **ACME-Provisioner** namens `acme` an.
3. Legt die resultierende Konfiguration in ConfigMaps und Passwörter in Secrets ab.

> **Warum `postInitHook` nötig ist:** Das Standard-`step ca init` des Charts
> erzeugt nur den JWK-Provisioner. Der ACME-Provisioner muss vor dem Start des
> CA-Pods in `ca.json` ergänzt werden. `step ca provisioner add` ist hier nicht
> nutzbar, da es eine laufende CA voraussetzt. Das Patchen der JSON-Datei mit
> `jq` im Init-Hook ist der unterstützte Weg.

Nach der Installation das **Provisioner-Passwort** abrufen (benötigt, um weitere
Provisioner mit `step ca provisioner` hinzuzufügen):

```bash
kubectl get secret step-certificates-provisioner-password \
  -n step-ca \
  -o jsonpath='{.data.password}' | base64 -d
```

Überprüfung:

```bash
kubectl get pods -n step-ca
kubectl logs -n step-ca step-certificates-0
```

Die CA ist erreichbar unter:
`https://step-certificates.step-ca.svc.cluster.local/acme/acme/directory`

---

## 7. Manifeste in diesem Ordner

In dieser Reihenfolge anwenden:

```bash
kubectl apply -f test/00-namespace.yaml
kubectl apply -f test/02-clusterissuer.yaml
kubectl apply -f test/03-gateway.yaml
kubectl apply -f test/04-nginx-web.yaml
kubectl apply -f test/05-apache-web.yaml
```

> **Nicht** `kubectl apply -f test/` auf den gesamten Ordner anwenden:
> `step-ca-values.yaml` ist eine Helm-Values-Datei, kein Kubernetes-Manifest, und
> würde an der Validierung scheitern.

| Datei | Ressource | Hinweise |
|---|---|---|
| `00-namespace.yaml` | `Namespace` `istio-ingress` | Erforderlich, bevor das Gateway angelegt werden kann. Kein Injection-Label nötig — der Istio-Gateway-API-Controller verwaltet den Gateway-Pod für uns. |
| `02-clusterissuer.yaml` | `ClusterIssuer` `step-ca-issuer` | ACME-Issuer, der auf die interne step-ca zeigt; HTTP-01-Challenge wird über `public-gateway` ausgeliefert |
| `03-gateway.yaml` | `Gateway` `public-gateway` | Gemeinsames Ingress-Gateway. HTTP+HTTPS-Listener-Paare für `www.my-cloud-lab.com` und `apache.my-cloud-lab.com`; die cert-manager-Annotation stößt Auto-TLS für jeden HTTPS-Listener an. Enthält Azure-LB-Probe-Annotationen, die **auf MetalLB wirkungslos** sind (siehe §9) — können drinbleiben oder entfernt werden. |
| `04-nginx-web.yaml` | `Deployment` + `Service` + `HTTPRoute` `nginx-web` | Beispiel-nginx-App auf `www.my-cloud-lab.com` |
| `05-apache-web.yaml` | `Deployment` + `Service` + `HTTPRoute` `apache-web` | Beispiel-httpd-App auf `apache.my-cloud-lab.com` |
| `step-ca-values.yaml` | _Helm-Values_ | Values-Datei für das step-ca-Chart (siehe §5). Kein Kubernetes-Manifest. |

Die `Certificate`- und TLS-`Secret`-Objekte (`nginx-web-tls`, `apache-web-tls`)
werden automatisch von cert-manager erzeugt, sobald die Annotation
`cert-manager.io/cluster-issuer` am Gateway erkannt wird — ein Certificate pro
HTTPS-Listener. Ein manuelles Zertifikatsmanifest ist nicht nötig.

---

## 8. Alternative: Enterprise-Issuing-CA direkt in cert-manager (ohne step-ca)


Wenn Sie bereits ein Enterprise-Issuing-CA-Zertifikat und den zugehörigen
privaten Schlüssel haben, können Sie step-ca komplett überspringen und
cert-manager so konfigurieren, dass es Zertifikate direkt signiert.

cert-manager hat einen eingebauten `CA`-Issuer-Typ, der das Signaturzertifikat
und den Schlüssel aus einem Kubernetes-Secret liest. Der Gesamtablauf wird zu:

```
cert-manager  →  signiert mit Enterprise-Issuing-CA-Schlüssel  →  speichert Cert als Secret nginx-web-tls
```

### 7.1 Secret anlegen

Der Schlüssel muss als unverschlüsseltes PEM vorliegen. Im
`--cluster-resource-namespace` von cert-manager ablegen (Standard:
`cert-manager`, dort läuft in diesem Setup auch die cert-manager-Extension).

```bash
kubectl create secret tls enterprise-ca \
  --namespace cert-manager \
  --cert=issuing-ca.crt \
  --key=issuing-ca.key
```

Oder als Manifest (Werte müssen base64-kodiertes PEM sein):

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: enterprise-ca
  namespace: cert-manager
type: kubernetes.io/tls
data:
  tls.crt: <base64-von-issuing-ca.crt>
  tls.key: <base64-von-issuing-ca.key>
```

### 7.2 ClusterIssuer anlegen

`02-clusterissuer.yaml` durch folgendes ersetzen:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: enterprise-ca-issuer
spec:
  ca:
    secretName: enterprise-ca
```

### 7.3 Gateway-Annotation aktualisieren

In `03-gateway.yaml` die Issuer-Annotation ändern:

```yaml
annotations:
  cert-manager.io/cluster-issuer: enterprise-ca-issuer
```

### 7.4 Trust-Anker für Clients

Clients und der cert-manager-`ClusterIssuer` benötigen den Root-CA-Schlüssel
nicht — nur das Root-CA-Zertifikat, damit Clients die Kette validieren können.
Verteilen Sie Ihr Enterprise-Root-CA-Zertifikat an Clients über den üblichen
Trust-Store-Mechanismus Ihrer Organisation (z. B. Windows-/Linux-System-Trust-Stores
oder über eine via trust-manager in Pods gemountete ConfigMap).

### Vergleich: step-ca vs. cert-manager-CA-Issuer

| | step-ca + ACME | cert-manager-CA-Issuer |
|---|---|---|
| Erfordert step-ca-StatefulSet | ja | **nein** |
| Issuing-CA-Schlüssel gespeichert in | step-ca-Pod-Volume | Kubernetes-Secret |
| ACME-Kompatibilität (andere Clients) | ja | nein |
| Setup-Komplexität | moderat | **minimal** |
| Schlüsselrotation | manuell | manuell |

Den cert-manager-`CA`-Issuer wählen, wenn Sie bereits eine Enterprise-Issuing-CA
besitzen und nur Kubernetes-Workload-Zertifikate brauchen. step-ca wählen, wenn
Sie einen vollwertigen In-Cluster-ACME-Server für umfassendere Anwendungsfälle
benötigen.

---

## 9. MetalLB vs. Azure-LB-Healthprobes

Auf Cloud-AKS programmiert `cloud-provider-azure` den Azure-Standard-Load-Balancer
so, dass er Backend-Pods aktiv per HTTP/HTTPS-GET probt. Da Istio Listener an
bestimmte Hostnamen bindet, liefert eine Probe ohne `Host`-Header `404`, eine
HTTPS-Probe ohne SNI scheitert am TLS-Handshake — Azure markiert alle Knoten als
unhealthy. Der klassische Workaround leitet die Probes über
`service.beta.kubernetes.io/port_<n>_health-probe_*`-Annotationen auf dem
`LoadBalancer`-Service auf Istios Status-Port (`15021` / `/healthz/ready`) um.

**Auf AKS auf Azure Local mit MetalLB existiert dieses Problem nicht.** MetalLB
führt keine L7-Health-Probes durch; es stützt sich auf die Endpoint-Readiness
von Kubernetes und (im L2-Modus) auf einen pro Service gewählten Speaker, der
für die VIP per ARP antwortet. Solange die Istio-Gateway-Pods `Ready` sind,
fließt Traffic.

Der in `03-gateway.yaml` belassene Block `spec.infrastructure.annotations`:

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

ist auf MetalLB ein **No-op** — MetalLB ignoriert
`service.beta.kubernetes.io/*`-Cloud-Annotationen. Sie können ihn drinlassen
(nützlich, falls dasselbe Manifest später auf Cloud-AKS wiederverwendet wird)
oder entfernen. Er ist nicht schädlich.

Was Sie stattdessen auf MetalLB ggf. tunen wollen:

- **`externalTrafficPolicy: Local`** am Istio-Gateway-Service bewahrt die
  Client-Source-IP und hält MetalLBs ARP-Responder an einen Knoten gebunden,
  auf dem ein Ready-Gateway-Pod läuft. Hinzufügbar über
  `service.beta.kubernetes.io/external-traffic-policy: Local` im
  `infrastructure.annotations`-Block oder durch Patchen des erzeugten Service.
- **Speaker-Knotenauswahl** — standardmäßig läuft der Speaker auf jedem Knoten;
  zum Einschränken auf eine Teilmenge (z. B. nur Knoten am Load-Balancer-VLAN)
  `speaker.nodeSelector` über `--configuration-settings` der Extension setzen
  (`az k8s-extension update ... --configuration-settings speaker.nodeSelector.kubernetes\\.io/role=lb`).
  Das Speaker-DaemonSet **nicht** direkt editieren — der Extension-Reconciler
  überschreibt Änderungen beim nächsten Sync.
