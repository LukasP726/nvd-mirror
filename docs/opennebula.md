# Nasazení NVD Mirror do OpenNebuly

Tento dokument popisuje postup nasazení projektu NVD Mirror do školního prostředí OpenNebula. Cílem je vytvořit virtuální stroj, připravit jeho operační systém, nainstalovat Kubernetes distribuci k3s a následně na ní nasadit samotnou aplikaci NVD Mirror.

Nasazení je rozděleno mezi několik nástrojů, z nichž každý zajišťuje jinou část infrastruktury:

| Nástroj | Odpovědnost |
|---|---|
| OpenNebula | Poskytování virtualizační infrastruktury |
| Terraform | Vytvoření a správa virtuálního stroje |
| SSH | Vzdálený přístup k virtuálnímu stroji |
| Ansible | Automatizovaná konfigurace operačního systému |
| k3s | Kubernetes cluster na virtuálním stroji |
| Kubernetes | Nasazení a správa kontejnerové aplikace |

Výsledná architektura nasazení:

```text
                    OpenNebula
                         |
                         v
                  Terraform Provider
                         |
                         v
                 Virtual Machine
                  Ubuntu Server
                         |
                         v
                      Ansible
                         |
             +-----------+-----------+
             |                       |
             v                       v
        Common Role               k3s Role
        Dependencies          Kubernetes Setup
             |                       |
             +-----------+-----------+
                         |
                         v
                  k3s Kubernetes
                         |
                         v
                 Kubernetes Manifests
                         |
                         v
                    NVD Mirror
                         |
                         v
                Dependency-Check
```

---

## 1. Předpoklady

Před zahájením nasazení je potřeba mít připravené následující prostředí:

- Přístupové údaje do školního prostředí OpenNebula.
- Git a lokální kopii repozitáře NVD Mirror.
- Docker Desktop.
- Visual Studio Code s rozšířením Dev Containers.
- Funkční SSH klíč pro přístup k virtuálnímu stroji.

Projekt používá společný vývojový kontejner umístěný v:

```text
deploy/terraform/.devcontainer/
```

Kontejner obsahuje potřebné nástroje pro práci s infrastrukturou, zejména Terraform, Ansible, kubectl a další pomocné nástroje.

Vývojový kontejner běží na lokálním počítači prostřednictvím Docker Desktop. Nepředstavuje tedy virtuální stroj vytvořený v OpenNebule. K vzdálenému stroji se připojuje přes SSH.

### 1.1 Otevření vývojového kontejneru

Otevři projekt ve Visual Studio Code a spusť jej pomocí příkazu:

```text
Dev Containers: Reopen in Container
```

Po spuštění lze ověřit dostupnost potřebných nástrojů:

```bash
terraform version
ansible --version
kubectl version --client
```

Terraform a Ansible se následně používají přímo uvnitř tohoto kontejneru.

### 1.2 SSH klíč

Projekt používá SSH klíč uložený v persistentním Docker volume:

```text
/var/iac-dev-container-data/
├── id_rsa
└── id_rsa.pub
```

Privátní klíč slouží k autentizaci při připojení k virtuálnímu stroji, veřejný klíč je předán virtuálnímu stroji při jeho vytváření.

Privátní klíč nikdy nevkládej do Git repozitáře ani do konfiguračních souborů, které jsou verzované.

---

## 2. Přístup do OpenNebuly

OpenNebula je platforma pro správu virtualizované infrastruktury. Umožňuje vytvářet a spravovat virtuální stroje, virtuální sítě, disková úložiště a další prostředky.

V tomto projektu se OpenNebula používá jako infrastruktura, ve které bude vytvořen virtuální stroj pro běh NVD Mirror.

Terraform komunikuje s OpenNebulou prostřednictvím jejího API pomocí Terraform provideru:

```hcl
terraform {
  required_providers {
    opennebula = {
      source  = "OpenNebula/opennebula"
      version = "1.4"
    }
  }
}
```

Provider zprostředkovává komunikaci mezi Terraformem a OpenNebulou. Díky tomu není nutné vytvářet virtuální stroj ručně prostřednictvím webového rozhraní.

### 2.1 Autentizace

Terraform potřebuje znát adresu OpenNebula API a přihlašovací údaje.

V použité konfiguraci je API dostupné na endpointu:

```text
https://nuada.zcu.cz/RPC2
```

Přihlašovací údaje se předávají prostřednictvím proměnných prostředí, případně jiným způsobem podporovaným konfigurací Terraformu.

Pokud konfigurace používá proměnné `one_username` a `one_password`, lze je předat například takto:

```bash
export TF_VAR_one_username="USERNAME"
export TF_VAR_one_password="PASSWORD"
```

Konkrétní názvy proměnných musí odpovídat deklaracím v `variables.tf`.

**Přihlašovací údaje neukládej do verzovaného souboru `terraform.tfvars`.** Citlivé hodnoty nepatří do veřejného repozitáře. Označení proměnné jako `sensitive` pouze omezuje její zobrazování ve výstupech Terraformu, samo o sobě nezajišťuje šifrování uložených dat.

---

## 3. Vytvoření virtuálního stroje pomocí Terraformu

Terraform je nástroj pro deklarativní správu infrastruktury. Uživatel popíše požadovaný stav prostředí v konfiguračních souborech a Terraform následně vypočítá potřebné změny.

V tomto projektu Terraform vytváří virtuální stroj v OpenNebule a nastavuje jeho základní parametry.

### 3.1 Struktura Terraform konfigurace

OpenNebula konfigurace se nachází v:

```text
deploy/terraform/opennebula/
```

Důležité soubory:

| Soubor | Účel |
|---|---|
| `terraform.tf` | Definice Terraform provideru a infrastruktury |
| `variables.tf` | Deklarace vstupních proměnných |
| `terraform.tfvars` | Konkrétní hodnoty proměnných pro nasazení |
| `.terraform.lock.hcl` | Uzamčení verzí providerů |

Adresář `.terraform/` obsahuje lokální pracovní data Terraformu a automaticky se vytváří při inicializaci projektu. Není potřeba jej verzovat.

Soubor `terraform.tfstate` obsahuje stav spravované infrastruktury. Terraform jej používá k porovnání skutečného a požadovaného stavu prostředí. Je důležitý pro další správu vytvořených prostředků a musí být chráněn před ztrátou i neoprávněným přístupem.

### 3.2 Definice virtuálního stroje

Terraform konfigurace používá OpenNebula provider a definuje prostředek virtuálního stroje.

Při vytváření VM se nastavují zejména:

- Název virtuálního stroje.
- Použitá image operačního systému.
- Počet virtuálních CPU.
- Přidělená operační paměť.
- Velikost systémového disku.
- Připojení k virtuální síti.
- SSH veřejný klíč.

V realizované konfiguraci byly použity následující parametry:

| Parametr | Hodnota |
|---|---|
| Operační systém | Ubuntu Server 24.04.4 LTS |
| Architektura | x86_64 |
| Počet vCPU | 2 |
| Operační paměť | 4096 MB |
| Velikost disku | 25 000 MB |
| Počet VM | 1 |
| Síť | `vlan121` |

Konkrétní hodnoty jsou definovány v Terraform konfiguraci a mohou se lišit podle dostupných prostředků a oprávnění v OpenNebule.

### 3.3 Inicializace Terraformu

Nejprve přejdi do adresáře s OpenNebula konfigurací:

```bash
cd deploy/terraform/opennebula
```

Inicializuj Terraform:

```bash
terraform init
```

Tento příkaz připraví pracovní prostředí, stáhne požadovaný provider a načte jeho konfiguraci.

Následně zkontroluj formát konfiguračních souborů:

```bash
terraform fmt
```

Ověř syntaktickou a základní konfigurační správnost:

```bash
terraform validate
```

### 3.4 Plánování změn

Před vytvořením virtuálního stroje je vhodné zobrazit plán změn:

```bash
terraform plan
```

Terraform porovná požadovaný stav definovaný v konfiguračních souborech s aktuálním stavem infrastruktury uloženým v Terraform state a pokusí se zjistit, jaké operace jsou potřeba.

Před pokračováním je nutné zkontrolovat, že plán odpovídá očekávanému výsledku.

### 3.5 Vytvoření virtuálního stroje

Pokud plán odpovídá požadovanému stavu, spusť:

```bash
terraform apply
```

Terraform znovu připraví plán změn a požádá o potvrzení. Po potvrzení vytvoří virtuální stroj v OpenNebule.

Po dokončení se zobrazí výstupy definované v Terraform konfiguraci.

Ve vytvořeném prostředí lze veřejnou IP adresu získat například příkazem:

```bash
terraform output vm_ips
```

Výstup obsahuje IP adresu vytvořeného virtuálního stroje.

---

## 4. Připojení k virtuálnímu stroji

Po vytvoření virtuálního stroje je možné se k němu připojit pomocí SSH.

V tomto projektu se používá autentizace pomocí privátního SSH klíče.

Připojení:

```bash
ssh -i /var/iac-dev-container-data/id_rsa root@<VM_PUBLIC_IP>
```

Místo `<VM_PUBLIC_IP>` dosaď IP adresu získanou z Terraform outputu.

Po úspěšném přihlášení se uživatel dostane do shellu vzdáleného Ubuntu Serveru.

### 4.1 Ověření systému

Po připojení je vhodné ověřit základní informace o virtuálním stroji:

```bash
hostnamectl
```

Informace o operačním systému:

```bash
cat /etc/os-release
```

Informace o procesoru:

```bash
nproc
```

Informace o paměti:

```bash
free -h
```

Informace o diskových oddílech:

```bash
df -h
```

Tím lze ověřit, že virtuální stroj odpovídá očekávané konfiguraci.

---

## 5. Konfigurace operačního systému pomocí Ansible

Po vytvoření virtuálního stroje je potřeba připravit operační systém pro běh Kubernetes.

K tomu se používá Ansible.

Ansible je nástroj pro automatizovanou konfiguraci vzdálených systémů. Na rozdíl od Terraformu, který vytváří infrastrukturu, Ansible pracuje s již existujícími stroji a provádí na nich konfigurační úlohy.

Ansible se spouští z vývojového kontejneru a k virtuálnímu stroji se připojuje přes SSH.

### 5.1 Struktura Ansible konfigurace

Konfigurace se nachází v:

```text
deploy/ansible/
├── ansible.cfg
├── inventory/
│   └── hosts.ini
├── playbooks/
│   ├── connectivity.yaml
│   └── site.yaml
└── roles/
    ├── common/
    │   └── tasks/
    │       └── main.yaml
    └── k3s/
        ├── defaults/
        │   └── main.yaml
        └── tasks/
            └── main.yaml
```

Jednotlivé části mají následující odpovědnost:

**ansible.cfg**

Základní konfigurace Ansible. Nastavuje například výchozí inventory, cestu k rolím a chování při ověřování SSH host key.

**inventory/hosts.ini**

Seznam spravovaných hostitelů. Obsahuje IP adresu virtuálního stroje, SSH uživatele a případně další parametry připojení.

**playbooks/**

Playbooky definují posloupnost úloh, které se mají provést na vybraných hostitelích.

**roles/**

Role rozdělují konfiguraci do logických a opakovaně použitelných celků.

### 5.2 Inventory

Soubor `inventory/hosts.ini` obsahuje informace o vytvořeném virtuálním stroji.

Příklad konfigurace:

```ini
[k3s_nodes]
nvd-mirror ansible_host=147.228.121.68 ansible_user=root ansible_ssh_private_key_file=/var/iac-dev-container-data/id_ecdsa
```

Hodnota `ansible_host` představuje IP adresu virtuálního stroje, zatímco `ansible_user` určuje uživatele použitý pro SSH připojení.

Pokud je SSH klíč uložen na standardním místě nebo je dostupný prostřednictvím SSH agenta, Ansible jej může automaticky použít. V opačném případě lze jeho cestu nastavit pomocí `ansible_ssh_private_key_file`.

### 5.3 Ověření konektivity

Přejdi do adresáře Ansible:

```bash
cd workspace/ansible
```

Nejprve ověř, zda Ansible dokáže komunikovat se vzdáleným strojem:

```bash
ansible -m ansible.builtin.ping k3s_nodes
```

Úspěšný výsledek obsahuje:

```text
"ping": "pong"
```

Modul `ansible.builtin.ping` neprovádí klasický ICMP ping. Ověřuje, zda se Ansible dokáže připojit přes SSH a spustit na vzdáleném systému potřebnou operaci.

Pro podrobnější ověření lze použít připravený playbook:

```bash
ansible-playbook playbooks/connectivity.yaml
```

Tento playbook ověřuje dostupnost hostitele a zobrazuje základní informace o operačním systému a dostupné paměti.

### 5.4 Společná konfigurace systému

Role `common` připravuje základní prostředí pro další instalaci.

Provádí zejména:

- Aktualizaci APT package cache.
- Instalaci systémových balíčků potřebných pro běh k3s.
- Instalaci síťových a kontejnerových pomocných nástrojů.

Mezi instalované balíčky patří například:

```text
ca-certificates
curl
iptables
iproute2
socat
conntrack
ebtables
ethtool
```

Tyto balíčky poskytují potřebnou podporu pro síťovou komunikaci, správu síťových pravidel a provoz Kubernetes komponent.

### 5.5 Instalace k3s

Role `k3s` zajišťuje instalaci Kubernetes distribuce k3s.

Konfigurace umožňuje nastavit instalační kanál a režim instalace:

```yaml
k3s_channel: stable
k3s_exec: server
```

V tomto projektu se instaluje k3s v režimu `server`, tedy jako Kubernetes control-plane node.

Instalační skript se nejprve stáhne z oficiální adresy:

```text
https://get.k3s.io
```

Následně jej Ansible spustí s odpovídajícími proměnnými prostředí.

Role dále zajišťuje:

- Povolení a spuštění systémové služby `k3s`.
- Vyčkání na dostupnost Kubernetes API na portu 6443.
- Ověření stavu Kubernetes node.
- Výpis výsledku kontroly.

### 5.6 Spuštění hlavního playbooku

Hlavní playbook `site.yaml` používá obě role:

```yaml
roles:
  - common
  - k3s
```

Role se provádějí postupně. Nejprve se připraví operační systém a následně se nainstaluje k3s.

Celou konfiguraci spustíš příkazem:

```bash
ansible-playbook playbooks/site.yaml
```

Playbook používá `become: true`, protože instalace systémových balíčků a konfigurace služeb vyžadují administrátorská oprávnění.

Ansible je navržen tak, aby opakované spuštění konfigurace neprovádělo zbytečné změny, pokud je systém již v požadovaném stavu. Tato vlastnost se označuje jako idempotence.

---

## 6. Ověření Kubernetes clusteru

Po dokončení Ansible playbooku by měl být na virtuálním stroji dostupný k3s cluster.

k3s je odlehčená distribuce Kubernetes určená mimo jiné pro prostředí s omezenými hardwarovými prostředky.

V rámci tohoto projektu běží celý cluster na jediném virtuálním stroji. Virtuální stroj zastává roli control-plane a současně může provozovat aplikační pody.

### 6.1 Ověření node

Na vzdáleném virtuálním stroji spusť:

```bash
k3s kubectl get nodes
```

Podrobnější informace:

```bash
k3s kubectl get nodes -o wide
```

Očekávaný stav node je:

```text
STATUS: Ready
```

Stav `Ready` znamená, že Kubernetes node je dostupný a může přijímat aplikační workloady.

### 6.2 Ověření systémových podů

Všechny pody ve clusteru lze zobrazit příkazem:

```bash
k3s kubectl get pods -A
```

k3s standardně obsahuje několik systémových komponent, například:

- CoreDNS – poskytuje DNS služby uvnitř clusteru.
- Local Path Provisioner – zajišťuje dynamické vytváření lokálních persistentních volumes.
- Metrics Server – poskytuje metriky využití prostředků.
- Traefik – výchozí ingress controller instalovaný v použité konfiguraci k3s.

Některé instalační úlohy mohou být ve stavu `Completed`. To je u jednorázových Kubernetes Jobs očekávané chování.

### 6.3 StorageClass

Dostupné StorageClass lze zobrazit:

```bash
k3s kubectl get storageclass
```

V použité konfiguraci k3s je výchozí StorageClass:

```text
local-path
```

Local Path Provisioner ukládá data na lokální disk virtuálního stroje.

To je důležité při konfiguraci persistentního úložiště NVD Mirror.

**Upozornění:** Kubernetes manifest `pvc.yaml` musí pro OpenNebulu používat StorageClass `local-path`. Manifest původně určený pro Minikube může používat StorageClass `standard`, který v tomto clusteru nemusí existovat.

Před nasazením aplikace proto zkontroluj hodnotu `storageClassName` v souboru:

```text
deploy/kubernetes/pvc.yaml
```

Pro k3s má odpovídat:

```yaml
storageClassName: local-path
```

---
## 7. Nasazení NVD Mirror do Kubernetes

Po úspěšné instalaci k3s pomocí Ansible lze nasadit samotnou aplikaci. Kubernetes cluster běží na vzdálené OpenNebula VM, zatímco administrace clusteru a aplikace manifestů probíhá z Dev Containeru.

Kubernetes manifesty jsou umístěny v:

```text
deploy/kubernetes/
├── namespace.yaml
├── pvc.yaml
├── configmap.yaml
├── deployment.yaml
└── service.yaml
```

Každý manifest definuje jiný Kubernetes prostředek.

| Manifest | Prostředek | Účel |
|---|---|---|
| `namespace.yaml` | Namespace | Oddělení prostředků aplikace |
| `pvc.yaml` | PersistentVolumeClaim | Požadavek na persistentní úložiště |
| `configmap.yaml` | ConfigMap | Konfigurace Nginxu |
| `deployment.yaml` | Deployment | Správa aplikačního podu |
| `service.yaml` | Service | Zpřístupnění aplikace v clusteru |

### 7.1 Namespace

Namespace `nvd-mirror` odděluje prostředky aplikace od systémových prostředků clusteru.

### 7.2 PersistentVolumeClaim

PersistentVolumeClaim (PVC) představuje požadavek aplikace na persistentní úložiště.

NVD Mirror potřebuje ukládat stažené NVD feedy tak, aby nebyly ztraceny při restartu aplikačního podu.

V k3s je pro tento účel použit `local-path` StorageClass, který je standardně dostupný po instalaci k3s.

Je nutné počítat s tím, že se jedná o lokální úložiště jednoho virtuálního stroje. Nejde o replikované ani vysoce dostupné úložiště. Odstranění virtuálního stroje může znamenat také ztrátu dat uložených na jeho lokálním disku.

### 7.3 ConfigMap

ConfigMap obsahuje konfiguraci Nginxu, který zpřístupňuje stažené NVD feedy prostřednictvím HTTP.

Nginx poskytuje data na portu 8080.

### 7.4 Deployment

Deployment definuje aplikační pod obsahující dva kontejnery:

- Updater – pravidelně stahuje NVD feedy a ukládá je do persistentního úložiště.
- Nginx – zpřístupňuje uložené feedy prostřednictvím HTTP.

Součástí Deploymentu je také initContainer, který připravuje oprávnění persistentního úložiště pro uživatele s UID/GID 10001.

Updater běží pod neprivilegovaným uživatelem a Nginx má k datům přístup pouze pro čtení.

### 7.5 Service

Service typu `ClusterIP` zpřístupňuje Nginx uvnitř Kubernetes clusteru na portu 8080.

Tím se odděluje identita aplikačního podu od způsobu, jakým k němu přistupují ostatní prostředky clusteru.

### 7.6 Konfigurace přístupu ke Kubernetes API

Kubernetes cluster běží na vzdálené OpenNebula VM, ale příkazy `kubectl` spouštíme z Dev Containeru. Pro komunikaci s API serverem je proto potřeba získat kubeconfig vytvořený při instalaci k3s.

Na virtuálním stroji se tento soubor nachází v:

```text
/etc/rancher/k3s/k3s.yaml
```

Výchozí konfigurace používá adresu `127.0.0.1:6443`, která je dostupná pouze z lokálního prostředí virtuálního stroje. Pro přístup z Dev Containeru je nutné použít veřejnou IP adresu VM.

Nejdříve ověříme dostupnost Kubernetes API serveru z Dev Containeru:

```bash
nc -vz <VM_PUBLIC_IP> 6443
```

Například:

```bash
nc -vz 147.228.121.68 6443
```

Při úspěšném spojení by měl být port 6443 dostupný.

Následně přeneseme kubeconfig z virtuálního stroje do persistentního Docker volume, které je připojeno do Dev Containeru:

```bash
scp -i /var/iac-dev-container-data/id_ecdsa \
    root@<VM_PUBLIC_IP>:/etc/rancher/k3s/k3s.yaml \
    /var/iac-dev-container-data/kubeconfig
```

Soubor obsahuje klientský certifikát a privátní klíč používaný pro autentizaci vůči Kubernetes API. Proto je nutné omezit jeho přístupová oprávnění:

```bash
chmod 600 /var/iac-dev-container-data/kubeconfig
```

Otevřeme soubor:

```bash
vim /var/iac-dev-container-data/kubeconfig
```

V konfiguraci najdeme položku:

```yaml
server: https://127.0.0.1:6443
```

A změníme ji tak, aby používala veřejnou IP adresu virtuálního stroje:

```yaml
server: https://<VM_PUBLIC_IP>:6443
```

Po úpravě lze ověřit správnost konfigurace:

```bash
grep 'server:' /var/iac-dev-container-data/kubeconfig
```

Nakonec ověříme komunikaci s Kubernetes API a funkčnost autentizace:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig get nodes
```

Výstup by měl obsahovat Kubernetes node ve stavu `Ready`.

Kubeconfig je uložen v persistentním Docker volume, takže zůstane dostupný i po odstranění a opětovném vytvoření Dev Containeru. Soubor však nesmí být součástí Git repozitáře ani Docker image, protože obsahuje autentizační údaje s administrátorským přístupem ke clusteru.

### 7.7 Aplikace manifestů

Manifesty zůstávají v lokálním repozitáři a aplikují se přímo z Dev Containeru. Není tedy nutné je kopírovat na virtuální stroj.

Nejprve vytvoříme namespace:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    apply -f deploy/kubernetes/namespace.yaml
```

V samostatném kroku následně aplikujeme zbývající manifesty:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    apply -f deploy/kubernetes/
```

Oddělení vytvoření namespace od ostatních manifestů zabraňuje tomu, aby Kubernetes API při jejich současném zpracování ještě neznalo nově vytvářený namespace.

Po aplikaci manifestů Kubernetes vytvoří požadované prostředky a začne zajišťovat jejich požadovaný stav.

### 7.8 Ověření nasazení

Stav prostředků v namespace lze ověřit:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    get all -n nvd-mirror
```

Stav podů, persistentního úložiště a služby lze zobrazit společně:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    get pods,pvc,svc -n nvd-mirror
```

PersistentVolumeClaim by měl být ve stavu `Bound` a aplikační pod by měl postupně přejít do stavu `Running` se všemi kontejnery ve stavu `Ready`.

Podrobnější informace o podu:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    describe pods -n nvd-mirror
```

Logy updateru:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    logs -n nvd-mirror deployment/nvd-mirror -c updater
```

Logy Nginxu:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    logs -n nvd-mirror deployment/nvd-mirror -c nginx
```

Názvy kontejnerů musí odpovídat názvům definovaným v aktuálním Deployment manifestu.
---

## 8. Ověření dostupnosti NVD Mirror

NVD Mirror zpřístupňuje stažené feedy prostřednictvím HTTP.

Nginx běží uvnitř Kubernetes clusteru a Service typu `ClusterIP` není automaticky dostupná z externí sítě.

Pro lokální testování využijeme Kubernetes port forwarding. Protože Kubernetes API spravujeme z Dev Containeru, spustíme port forwarding právě v něm.

V Dev Containeru spusť:

```bash
kubectl --kubeconfig=/var/iac-dev-container-data/kubeconfig \
    port-forward -n nvd-mirror service/nvd-mirror 8081:8080
```

Tím se lokální port 8081 v Dev Containeru přesměruje na port 8080 služby v Kubernetes clusteru.

Příkaz zůstává aktivní a během testování musí běžet. V dalším terminálu Dev Containeru lze ověřit dostupnost feedu například:

```bash
curl -I http://localhost:8081/nvdcve-2.0-2025.json.gz
```

Název feedu uprav podle požadovaného roku a aktuálního obsahu mirroru.

Odpověď HTTP `200 OK` potvrzuje, že Nginx požadovaný soubor zpřístupnil.

Port forwarding je určen pro lokální testování a neznamená veřejné zpřístupnění služby.

---

## 9. Ověření pomocí Maven Dependency-Check

Projekt obsahuje demonstrační Maven aplikaci v adresáři:

```text
demo/
```

Ta ověřuje, že NVD Mirror dokáže fungovat jako zdroj dat pro OWASP Dependency-Check.

Dependency-Check je nástroj pro identifikaci známých zranitelností v použitých softwarových závislostech.

V demonstračním projektu je použita závislost, která umožňuje ověřit detekci známé zranitelnosti.

Před spuštěním Maven příkazů musí být aktivní port forwarding popsaný v předchozí kapitole.

Pokud Maven spouštíme ve stejném Dev Containeru, ve kterém běží port forwarding, je mirror dostupný na:

```text
http://localhost:8081
```

Konkrétní URL mirroru musí odpovídat způsobu, jakým je aplikace zpřístupněna, a konfiguraci v `demo/pom.xml`.

Z adresáře `demo` nejprve spusť validaci projektu:

```bash
./mvnw validate
```

Aktualizaci lokální databáze Dependency-Check:

```bash
./mvnw org.owasp:dependency-check-maven:13.0.0:update-only
```

A samotnou kontrolu závislostí:

```bash
./mvnw org.owasp:dependency-check-maven:13.0.0:check
```

Výsledkem kontroly je report obsahující identifikované závislosti a případné známé zranitelnosti.
---

## 10. Správa a odstranění infrastruktury

Terraform umožňuje nejen vytváření infrastruktury, ale také její následnou správu a odstranění.

Při práci s prostředím je důležité rozlišovat mezi odstraněním Kubernetes prostředků a odstraněním samotného virtuálního stroje.

Odstranění Kubernetes prostředků neznamená automaticky odstranění VM. Naopak odstranění VM odstraní také celý Kubernetes cluster, který na ní běží.

### 10.1 Kontrola plánovaného odstranění

Před odstraněním infrastruktury zobraz plán:

```bash
terraform plan -destroy
```

Tento příkaz vypíše prostředky, které Terraform plánuje odstranit.

Před pokračováním je nutné zkontrolovat, že se jedná o správné prostředí a že plán neodstraňuje prostředky, které mají zůstat zachovány.

### 10.2 Odstranění virtuálního stroje

Pokud je odstranění skutečně požadováno, spusť:

```bash
terraform destroy
```

Terraform zobrazí plán odstranění a vyžádá si potvrzení.

Po potvrzení odstraní prostředky spravované danou Terraform konfigurací.

**Důležité:** Odstranění virtuálního stroje může vést ke ztrátě všech dat uložených na jeho lokálním disku, včetně stažených NVD feedů a persistentních Kubernetes volumes.

### 10.3 Terraform State

Terraform state obsahuje informace o prostředcích, které Terraform spravuje.

Soubor state se nesmí svévolně mazat, protože Terraform by následně mohl ztratit přehled o existující infrastruktuře.

Prostředky vytvořené touto konfigurací je potřeba spravovat prostřednictvím odpovídajícího Terraform state.

OpenNebula a AWS používají v tomto projektu oddělené Terraform konfigurace a oddělené state soubory. Příkazy Terraformu proto vždy spouštěj v adresáři odpovídajícím platformě, se kterou chceš pracovat.

---

