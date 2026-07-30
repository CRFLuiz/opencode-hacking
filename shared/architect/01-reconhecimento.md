# Fase 1 - Reconhecimento (Recon)

## O que é
O reconhecimento é a fase de **coleta e análise de informações** sobre o alvo antes de qualquer interação direta. É o alicerce de todo o pentest — informações incompletas levam a ataques ineficazes.

---

## Objetivos Principais
- Identificar a **superfície de ataque** completa
- Mapear **ativos expostos** (domínios, IPs, serviços)
- Descobrir **tecnologias e versões** utilizadas
- Encontrar **dados sensíveis** expostos publicamente
- Identificar **funcionários** e estrutura organizacional
- Coletar **credenciais ou informações** que possam ser usadas em ataques

---

## Tipos de Reconhecimento

### Passivo (sem contato direto com o alvo)
- Não gera logs no servidor alvo
- Mais difícil de detectar
- Usa fontes públicas (OSINT)

### Ativo (contato direto com o alvo)
- Gera logs e pode ser detectado
- Mais informações detalhadas
- Mais arriscado

---

## O que fazer (Checklist)

### DNS Enumeration
- Registros A, AAAA, MX, NS, TXT, CNAME
- Subdomínios (brute force e wordlists)
- Zonas DNS expostas

### WHOIS e Registro
- Proprietário do domínio
- Data de criação e expiração
- Nameservers
- Dados de contato (se expostos)

### Web Recon
- Tecnologias utilizadas (frameworks, CMS, bibliotecas)
- Diretórios e arquivos expostos
- Robots.txt, sitemap.xml
- Headers HTTP
- Certificados SSL/TLS

### Email Harvesting
- Coleta de endereços de email
- Validação de emails
- Perfis em redes sociais

### Social Engineering
- Perfis de funcionários (LinkedIn, GitHub)
- Informações organizacionais
- Estrutura de departamentos

### Infraestrutura
- Blocos de IP
- Provedor de hospedagem
- CDN e serviços cloud
- Portas e serviços abertos

---

## Ferramentas Populares Detalhadas

| Ferramenta | Tipo | Descrição | Uso Principal |
|------------|------|-----------|---------------|
| **Maltego** | GUI | Análise visual de relacionamentos | Mapeamento completo |
| **Shodan** | Web/API | Busca de dispositivos IoT/serviços | Encontrar serviços expostos |
| **Censys** | Web/API | Análise de infraestrutura global | Certificados e hosts |
| **theHarvester** | CLI | Coleta de emails e subdomínios | Email harvesting |
| **Recon-ng** | CLI | Framework modular de recon | Automação de coleta |
| **Amass** | CLI | Enumeração de subdomínios (OWASP) | Subdomain bruteforce |
| **Subfinder** | CLI | Descoberta passiva de subdomínios | Subdomain discovery |
| **SpiderFoot** | Web/CLI | Automação de OSINT | Coleta automatizada |
| **Photon** | CLI | Crawling para OSINT | Extração de dados web |
| **FOCA** | GUI | Análise de metadados | Documentos expostos |
| **Sherlock** | CLI | Busca de usernames em redes sociais | Perfis sociais |
| **Whois** | CLI | Consulta de registro de domínio | Informações WHOIS |
| **DNSRecon** | CLI | Enumeração DNS avançada | DNS brute force |
| **Fierce** | CLI | Enumeração DNS e range de IPs | Mapeamento de rede |

---

## Ferramentas do Kali Linux

### **nmap**
```bash
nmap -sV -sC -O -p- <target>
```
- `-sV`: Detecta versões dos serviços
- `-sC`: Executa scripts padrão
- `-O`: Detecta sistema operacional
- `-p-`: Escaneia todas as portas

### **whois**
```bash
whois example.com
```
- Informações de registro do domínio
- Proprietário, nameservers, datas

### **dig**
```bash
dig example.com ANY
dig example.com MX
dig example.com NS
dig -x <IP>
```
- Consultas DNS detalhadas
- Registros específicos

### **host**
```bash
host example.com
host -t MX example.com
host -t NS example.com
```
- Consultas DNS simples

### **nslookup**
```bash
nslookup example.com
nslookup -type=MX example.com
```
- Consultas DNS interativas

### **theHarvester**
```bash
theHarvester -d example.com -b google,linkedin,github -l 200
```
- Coleta de emails e subdomínios de múltiplas fontes

### **recon-ng**
```bash
recon-ng
workspaces create <name>
modules load <module>
options set SOURCE example.com
run
```
- Framework modular com múltiplos módulos

### **dnsenum**
```bash
dnsenum example.com
```
- Enumeração DNS com brute force

### **subfinder**
```bash
subfinder -d example.com -o subdomains.txt
```
- Descoberta passiva de subdomínios

### **amass**
```bash
amass enum -passive -d example.com
amass enum -active -d example.com -brute
```
- Enumeração OWASP de subdomínios

### **spiderfoot**
```bash
spiderfoot -s example.com
```
- Automação de OSINT

### **maltego**
```bash
maltego
```
- Interface gráfica para análise visual

### **fierce**
```bash
fierce --domain example.com
```
- Enumeração DNS e range de IPs

### **dnsrecon**
```bash
dnsrecon -d example.com
dnsrecon -d example.com -t brt
```
- Enumeração DNS avançada

### **whatweb**
```bash
whatweb example.com
```
- Identificação de tecnologias web

### **wafw00f**
```bash
wafw00f example.com
```
- Detecção de WAF (Web Application Firewall)

### **nikto**
```bash
nikto -h example.com
```
- Scanner de vulnerabilidades web (básico)

---

## Técnicas Avançadas de OSINT

### Google Dorking
```
site:example.com filetype:pdf
site:example.com intitle:"index of"
site:example.com inurl:admin
site:example.com "password" OR "credentials"
```

### Certificate Transparency
```
crt.sh/?q=%.example.com
censys.io/certificates
```

### GitHub Dorking
```
site:github.com "example.com" password
site:github.com "example.com" api_key
site:github.com "example.com" secret
```

### Shodan Dorking
```
org:"Example Corp" port:22
org:"Example Corp" product:apache
ssl.cert.subject.cn:"example.com"
```

---

## Proxy/VPN/Tor - Anonimato

### VPN (Recomendado)
```bash
# Configurar VPN antes de iniciar reconhecimento
# Opções: NordVPN, ExpressVPN, Mullvad, ProtonVPN

# Verificar IP externo
curl ifconfig.me
curl icanhazip.com
```

### Tor
```bash
# Instalar Tor
sudo apt install tor

# Iniciar Tor
sudo service tor start

# Usar com Proxychains
proxychains nmap -sV target.com
proxychains theHarvester -d target.com -b google
```

### Proxychains
```bash
# Configurar /etc/proxychains4.conf
# Adicionar: socks5 127.0.0.1 9050

# Usar com qualquer ferramenta
proxychains curl https://target.com
proxychains nmap -sV target.com
```

---

## Rate Limiting e Evasão

### Controle de Taxa
```bash
# nmap com delay entre pacotes
nmap -sV --max-rate 10 -iL targets.txt

# theHarvester com limite
theHarvester -d target.com -b google -l 100

# amass com throttle
amass enum -passive -d target.com -timeout 30
```

### Evasão de WAF/IDS
```bash
# nmap com evasion
nmap -f -D RND:10 target.com
nmap --source-port 53 target.com
nmap -T0 target.com  # Timing paranoid

# Fragmentação de pacotes
nmap -f target.com
```

### Timing Seguro
```bash
# nmap timings (0-5, onde 5 é mais rápido)
nmap -T0 target.com  # Paranoid - muito lento
nmap -T1 target.com  # Sneaky
nmap -T2 target.com  # Polite
nmap -T3 target.com  # Normal (padrão)
nmap -T4 target.com  # Aggressive
nmap -T5 target.com  # Insane - muito rápido
```

---

## Wordlists

### Locais no Kali
```bash
# Wordlists padrão
/usr/share/wordlists/
/usr/share/seclists/
/usr/share/dirbuster/

# Subdomínios
/usr/share/seclists/Discovery/DNS/
/usr/share/seclists/Discovery/Web-Content/

# Senhas
/usr/share/wordlists/rockyou.txt
/usr/share/seclists/Passwords/
```

### Wordlists Populares
| Wordlist | Uso |
|----------|-----|
| ` SecLists/Discovery/DNS/subdomains-top1million-5000.txt` | Subdomínios |
| `SecLists/Discovery/Web-Content/common.txt` | Diretórios web |
| `SecLists/Discovery/Web-Content/raft-medium-directories.txt` | Diretórios médios |
| `SecLists/Passwords/Common-Credentials/10-million-password-list-top-1000000.txt` | Senhas comuns |

### Download de Wordlists
```bash
# Clonar SecLists
git clone https://github.com/danielmiessler/SecLists.git /usr/share/seclists

# Atualizar
cd /usr/share/seclists && git pull
```

---

## Scripts de Automação

### Script de Recon Completo
```bash
#!/bin/bash
# recon.sh - Reconhecimento automatizado

TARGET=$1
DOMAIN=$(echo $TARGET | sed 's/https\?:\/\///' | sed 's/\/.*//')
OUTPUT="recon_$(date +%Y%m%d_%H%M%S)"

mkdir -p $OUTPUT

echo "[*] Iniciando reconhecimento para: $DOMAIN"

# 1. WHOIS
echo "[+] Executando WHOIS..."
whois $DOMAIN > $OUTPUT/whois.txt 2>&1

# 2. DNS
echo "[+] Executando DNS enumeration..."
dig $DOMAIN ANY > $OUTPUT/dig_any.txt 2>&1
dig $DOMAIN MX > $OUTPUT/dig_mx.txt 2>&1
dig $DOMAIN NS > $OUTPUT/dig_ns.txt 2>&1
host $DOMAIN > $OUTPUT/host.txt 2>&1

# 3. Subdomínios
echo "[+] Coletando subdomínios..."
subfinder -d $DOMAIN -o $OUTPUT/subfinder.txt 2>&1
amass enum -passive -d $DOMAIN > $OUTPUT/amass.txt 2>&1
cat $OUTPUT/subfinder.txt $OUTPUT/amass.txt 2>/dev/null | sort -u > $OUTPUT/subdomains.txt

# 4. Portas
echo "[+] Escaneando portas..."
if [ -f $OUTPUT/subdomains.txt ]; then
    nmap -sV -sC -iL $OUTPUT/subdomains.txt -oA $OUTPUT/nmap_full 2>&1
else
    nmap -sV -sC $DOMAIN -oA $OUTPUT/nmap_full 2>&1
fi

# 5. Web Recon
echo "[+] Verificando tecnologias web..."
whatweb $DOMAIN > $OUTPUT/whatweb.txt 2>&1
wafw00f $DOMAIN > $OUTPUT/wafw00f.txt 2>&1

# 6. Email Harvesting
echo "[+] Coletando emails..."
theHarvester -d $DOMAIN -b google,linkedin,github -l 500 > $OUTPUT/harvester.txt 2>&1

echo "[*] Reconhecimento completo! Resultados em: $OUTPUT/"
```

### Script de Subdomain Enumeration
```bash
#!/bin/bash
# subdomains.sh - Enumeração de subdomínios

DOMAIN=$1
OUTPUT="subdomains_$(date +%Y%m%d).txt"

echo "[*] Coletando subdomínios para: $DOMAIN"

# Múltiplas ferramentas
subfinder -d $DOMAIN -silent >> $OUTPUT
amass enum -passive -d $DOMAIN -silent >> $OUTPUT
assetfinder --subs-only $DOMAIN >> $OUTPUT
findomain -t $DOMAIN -q >> $OUTPUT

# Deduplicar
sort -u $OUTPUT -o $OUTPUT

echo "[*] Total de subdomínios encontrados: $(wc -l < $OUTPUT)"
cat $OUTPUT
```

---

## Maltego - Transforms Essenciais

### Transforms para Domínios
| Transform | Descrição |
|-----------|-----------|
| **To Domain** | Informações do domínio |
| **To DNS Name - Server** | Nameservers |
| **To MX Record** | Registros MX |
| **To IP Address** | IPs do domínio |
| **To Whois Record** | Informações WHOIS |

### Transforms para Web
| Transform | Descrição |
|-----------|-----------|
| **To Website** | Análise do site |
| **To Email Address** | Emails encontrados |
| **To Phone Number** | Telefones encontrados |
| **To Person** | Pessoas associadas |

### Fluxo no Maltego
1. Criar entidade "Domain"
2. Executar transforms de DNS
3. Executar transforms de Web
4. Executar transforms de Email
5. Analisar relacionamentos
6. Exportar resultados

---

## Shodan - Exemplos Avançados

### Queries Úteis
```
# Dispositivos por organização
org:"Target Corporation"

# Serviços específicos
product:"Apache" port:443
product:"nginx" country:"US"

# Vulnerabilidades
vuln:cve-2021-44228
vuln:ms17-010

# Câmeras IP
has_screenshot:true product:"webcam"
port:554 has_screenshot:true

# Bases de dados
port:3306 mysql
port:5432 postgres
port:27017 mongodb

# SCADA/ICS
port:502 modbus
port:102 s7comm
```

### Shodan CLI
```bash
# Instalar
pip install shodan

# Inicializar
shodan init API_KEY

# Buscar
shodan search org:"Target" port:22

# Host específico
shodan host 1.2.3.4

# Informações da conta
shodan info
```

---

## Censys - Exemplos Avançados

### Queries Úteis
```
# Certificados SSL
parsed.subject.common_name:"example.com"
parsed.issuer.organization:"Let's Encrypt"

# Serviços
services.service_name:"HTTP"
services.port:443

# Hosts
location.country:"US"
location.city:"New York"

# Vulnerabilities
vulnerabilities.cve:"CVE-2021-44228"
```

### Censys CLI
```bash
# Instalar
pip install censys

# Inicializar
censys config

# Buscar hosts
censys search "services.port: 443" --index-type hosts

# Buscar certificados
censys search "parsed.subject.common_name: example.com" --index-type certificates
```

---

## Recon de Pessoas

### Sherlock
```bash
# Buscar username em múltiplas plataformas
sherlock username
sherlock username --timeout 30
sherlock username -o results.txt
```

### LinkedIn
```bash
# theHarvester para LinkedIn
theHarvester -d target.com -b linkedin -l 200

# Busca manual
# site:linkedin.com "Target Corp" "engineer"
```

### GitHub
```bash
# theHarvester para GitHub
theHarvester -d target.com -b github -l 200

# GitHub Dorking
# site:github.com "target.com" password
# site:github.com "target.com" api_key
# site:github.com "target.com" secret
```

### Redes Sociais
```bash
# Facebook
# site:facebook.com "Target Corp"

# Twitter
# site:twitter.com "Target Corp"

# Instagram
# site:instagram.com "Target Corp"
```

---

## Recon de Rede Interna

### Quando já se tem acesso à rede
```bash
# Descoberta de hosts
nmap -sn 192.168.1.0/24

# Escaneamento de portas
nmap -sV -sC 192.168.1.0/24

# Enumeração de SMB
enum4linux -a 192.168.1.100
smbclient -L //192.168.1.100

# Enumeração de LDAP
ldapsearch -h 192.168.1.100 -x -b "dc=example,dc=com"

# ARP
arp -a
arp-scan -l
```

### Ferramentas de Rede
```bash
# Netdiscover
netdiscover -r 192.168.1.0/24

# Nbtscan
nbtscan -r 192.168.1.0/24

# Responder
responder -I eth0 -wrf
```

---

## Template de Relatório - Reconhecimento

### Estrutura do Relatório
```markdown
# Relatório de Reconhecimento

## 1. Resumo Executivo
- Data: [DATA]
- Alvo: [ALVO]
- Escopo: [ESCOPO]

## 2. Ativos Encontrados
### 2.1 Domínios e Subdomínios
| Domínio | IP | Status |
|---------|-----|--------|
| example.com | 1.2.3.4 | Ativo |
| api.example.com | 1.2.3.5 | Ativo |

### 2.2 Portas e Serviços
| Host | Porta | Serviço | Versão |
|------|-------|---------|--------|
| 1.2.3.4 | 80 | HTTP | Apache 2.4 |
| 1.2.3.4 | 443 | HTTPS | nginx 1.18 |

### 2.3 Tecnologias
| Serviço | Tecnologia | Versão |
|---------|------------|--------|
| Web | WordPress | 5.8 |
| Database | MySQL | 8.0 |

## 3. Emails Encontrados
- admin@example.com
- dev@example.com

## 4. Informações Sensíveis Expostas
- [DESCRIÇÃO]

## 5. Recomendações
- [RECOMENDAÇÕES]

## 6. Anexos
- Resultados brutos
- Logs de ferramentas
```

---

## Considerações Legais
- **Autorização**: Sempre ter autorização formal do alvo
- **Escopo**: Respeitar os limites definidos no contrato
- **Logging**: Documentar todas as ações realizadas
- **Responsabilidade**: Não causar danos ao alvo

---

## Melhores Práticas
1. **Documentar tudo** desde o início
2. **Usar wordlists** atualizadas para brute force
3. **Não se apressar** — reconhecimento completo leva tempo
4. **Validar informações** obtidas de múltiplas fontes
5. **Manter sigilo** sobre as informações coletadas
6. **Atualizar ferramentas** antes de usar

---

## Exemplo de Fluxo Completo

```bash
# 1. WHOIS
whois example.com

# 2. DNS
dig example.com ANY
host -t MX example.com
host -t NS example.com

# 3. Subdomínios
subfinder -d example.com -o subdomains.txt
amass enum -passive -d example.com >> subdomains.txt
cat subdomains.txt | sort -u > unique_subdomains.txt

# 4. Portas e Serviços
nmap -sV -sC -p- -iL unique_subdomains.txt -oA nmap_full

# 5. Web Recon
whatweb -i unique_subdomains.txt
wafw00f -i unique_subdomains.txt

# 6. Email Harvesting
theHarvester -d example.com -b all -l 500

# 7. Shodan
shodan search org:"Example" port:22
```

---

## 12. Cloud Recon (AWS, Azure, GCP)

### 12.1 AWS Recon

#### 12.1.1 Enumeração AWS

- **CLI AWS** - Enumeração de serviços
- **Pacu** - Framework de exploração AWS
- **ScoutSuite** - Auditoria multi-nuvem
- **Prowler** - Auditoria AWS
- **Prowler 4.x** - Versão avançada com relatórios
- **Steampipe** - Query de infraestrutura como código
- **CloudQuery** - Inventário de recursos cloud
- **CloudMapper** - Visualização de infraestrutura

#### 12.1.2 Técnicas AWS

- **S3 Buckets** - Enumeração de buckets S3
- **IAM** - Enumeração de usuários e políticas
- **EC2** - Enumeração de instâncias
- **Lambda** - Enumeração de funções
- **RDS** - Enumeração de bancos de dados
- **CloudFormation** - Enumeração de stacks
- **API Gateway** - Enumeração de APIs
- **Route53** - Enumeração de DNS

#### 12.1.3 Ferramentas AWS

- aws cli
- pacu
- scoutsuite
- prowler
- cloudmapper
- s3scanner
- bucket-finder

### 12.2 Azure Recon

#### 12.2.1 Enumeração Azure

- **Azure CLI** - Enumeração de serviços
- **BloodHound** - Enumeração de AD Azure
- **ROADtools** - Framework de exploração Azure
- **AADInternals** - Ferramentas internas Azure AD
- **MicroBurst** - Auditoria Azure

#### 12.2.2 Técnicas Azure

- **Azure AD** - Enumeração de diretório
- **Subscriptions** - Enumeração de assinaturas
- **Resource Groups** - Enumeração de grupos
- **Virtual Machines** - Enumeração de VMs
- **Storage Accounts** - Enumeração de armazenamento
- **Key Vault** - Enumeração de segredos
- **App Service** - Enumeração de aplicações
- **SQL Database** - Enumeração de bancos

#### 12.2.3 Ferramentas Azure

- az cli
- roadtools
- aadinternals
- microburst
- azurehound
- stormspotter

### 12.3 GCP Recon

#### 12.3.1 Enumeração GCP

- **gcloud CLI** - Enumeração de serviços
- **GCPBucketBrute** - Enumeração de buckets
- **ScoutSuite** - Auditoria multi-nuvem
- **Prowler** - Auditoria GCP
- **CloudSploit** - Scanner de segurança

#### 12.3.2 Técnicas GCP

- **IAM** - Enumeração de políticas
- **Compute Engine** - Enumeração de VMs
- **Cloud Storage** - Enumeração de buckets
- **Cloud SQL** - Enumeração de bancos
- **Kubernetes Engine** - Enumeração de clusters
- **App Engine** - Enumeração de aplicações
- **Cloud Functions** - Enumeração de funções
- **BigQuery** - Enumeração de datasets

#### 12.3.3 Ferramentas GCP

- gcloud cli
- gcpbucketbrute
- scoutsuite
- prowler
- cloudsploit
- gcp-iam-collector

## 13. Container Recon (Docker, Kubernetes)

### 13.1 Docker Recon

#### 13.1.1 Enumeração Docker

- **Docker CLI** - Enumeração de containers
- **Docker Bench** - Auditoria de segurança
- **Trivy** - Scanner de vulnerabilidades
- **Grype** - Scanner de vulnerabilidades
- **Syft** - SBOM de imagens
- **Falcos** - Detecção de ameaças em runtime
- **Sysdig** - Monitoramento e segurança
- **Tracee** - Runtime security e forense

#### 13.1.2 Técnicas Docker

- **Images** - Enumeração de imagens
- **Containers** - Enumeração de containers
- **Volumes** - Enumeração de volumes
- **Networks** - Enumeração de redes
- **Dockerfile** - Análise de configuração
- **Docker Compose** - Análise de stack
- **Registry** - Enumeração de registry

#### 13.1.3 Ferramentas Docker

- docker cli
- docker-bench-security
- trivy
- grype
- syft
- dive
- hadolint

### 13.2 Kubernetes Recon

#### 13.2.1 Enumeração Kubernetes

- **kubectl** - CLI do Kubernetes
- **Kube-hunter** - Caçador de vulnerabilidades
- **kubeaudit** - Auditoria de segurança
- **Polaris** - Validação de configuração
- **Starboard** - Scanner de segurança

#### 13.2.2 Técnicas Kubernetes

- **API Server** - Enumeração da API
- **etcd** - Enumeração de dados
- **Pods** - Enumeração de pods
- **Services** - Enumeração de serviços
- **ConfigMaps** - Enumeração de configurações
- **Secrets** - Enumeração de segredos
- **RBAC** - Enumeração de permissões
- **Network Policies** - Enumeração de políticas

#### 13.2.3 Ferramentas Kubernetes

- kubectl
- kube-hunter
- kubeaudit
- polaris
- starboard
- kubesec
- kube-bench

## 14. Mobile Recon (iOS/Android)

### 14.1 Android Recon

#### 14.1.1 Enumeração Android

- **ADB** - Android Debug Bridge
- **APKTool** - Engenharia reversa
- **JADX** - Descompilador
- **Frida** - Instrumentação dinâmica
- **Objection** - Framework de exploração

#### 14.1.2 Técnicas Android

- **APK Analysis** - Análise de APK
- **Manifest** - Análise de AndroidManifest.xml
- **Permissions** - Permissões solicitadas
- **Components** - Activity, Service, Receiver
- **Intent Filter** - Filtros de intent
- **Content Provider** - Provedores de conteúdo
- **Network Config** - Configuração de rede
- **Backup** - Configuração de backup

#### 14.1.3 Ferramentas Android

- adb
- apktool
- jadx
- frida
- r2frida - Bridge entre Radare2 e Frida
- objection - Framework de exploração com comandos prontos
- drozer
- mobsf

### 14.2 iOS Recon

#### 14.2.1 Enumeração iOS

- **iproxy** - Proxy USB
- **libimobiledevice** - Comunicação com iOS
- **Frida** - Instrumentação dinâmica
- **Objection** - Framework de exploração
- **Clutch** - Extração de binários

#### 14.2.2 Técnicas iOS

- **IPA Analysis** - Análise de IPA
- **Info.plist** - Configurações do app
- **Entitlements** - Permissões do app
- **Keychain** - Armazenamento seguro
- **URL Schemes** - Esquemas de URL
- **Universal Links** - Links universais
- **App Transport Security** - Segurança de transporte

#### 14.2.3 Ferramentas iOS

- iproxy
- libimobiledevice
- frida
- r2frida - Bridge entre Radare2 e Frida
- objection - Framework de exploração com comandos prontos
- clutch
- keychain-dumper
- class-dump

---

## 15. Métricas de Sucesso do Reconhecimento

### 15.1 Métricas Quantitativas

| Métrica | Meta | Descrição |
|---------|------|-----------|
| Subdomínios descobertos | >90% dos existentes | Comparar com ferramentas externas |
| Portas abertas mapeadas | 100% das expostas | Validação com Nmap |
| Serviços identificados | >95% dos expostos | Versões e configurações |
| Emails coletados | >80% dos funcionais | Validação com MX |
| Tecnologias mapeadas | 100% das detectáveis | Frameworks, CMS, libs |
| Metadados extraídos | 100% dos acessíveis | Documentos expostos |
| Redes sociais mapeadas | >70% dos funcionários | LinkedIn, GitHub |
| Credenciais vazadas | 100% das verificáveis | Have I Been Pwned |

### 15.2 Métricas Qualitativas

| Métrica | Critério |
|---------|----------|
| Qualidade das informações | Dados verificados e atualizados |
| Cobertura do escopo | Todos os ativos do contrato mapeados |
| Profundidade da análise | Detalhes suficientes para exploração |
| Organização dos dados | Estrutura clara e navegável |
| Documentação | Evidências e logs completos |

### 15.3 Indicadores de Risco

| Indicador | Status | Ação |
|-----------|--------|------|
| Superfície de ataque incompleta | Crítico | Reavaliar escopo |
| Serviços não identificados | Alto | Usar mais ferramentas |
| Dados desatualizados | Médio | Atualizar coleta |
| Falta de validação | Baixo | Verificar informações |

---

## 16. Cenários Reais

### 16.1 Exemplo de Engajamento Completo

#### Contexto
- **Cliente**: Empresa de e-commerce (500 funcionários)
- **Escopo**: Aplicações web, infraestrutura cloud (AWS), rede corporativa
- **Objetivo**: Identificar vulnerabilidades críticas antes de lançamento de nova plataforma

#### Fase 1 - Reconhecimento (5 dias)

**Dia 1-2: Passivo**
```bash
# Coleta inicial
whois empresa.com
dig empresa.com ANY
subfinder -d empresa.com -o subdomains.txt
amass enum -passive -d empresa.com >> subdomains.txt

# OSINT
theHarvester -d empresa.com -b all -l 1000
sherlock funcionario1
sherlock funcionario2

# Shodan
shodan search org:"Empresa" port:22,80,443
```

**Dia 3-4: Ativo**
```bash
# Port scanning
nmap -sV -sC -p- -iL unique_subdomains.txt -oA nmap_full

# Web recon
whatweb -i unique_subdomains.txt
wafw00f -i unique_subdomains.txt
gobuster dir -u http://empresa.com -w /usr/share/wordlists/dirb/common.txt

# SSL/TLS
sslscan empresa.com
testssl.sh empresa.com
```

**Dia 5: Consolidação**
```bash
# Organizar resultados
mkdir -p pentest/{dns,web,social,infra}
mv *.txt pentest/
mv *.xml pentest/

# Gerar mapa de rede
# Documentar topologia
```

#### Resultados do Reconhecimento
- 47 subdomínios descobertos
- 23 portas abertas em 12 hosts
- 156 emails coletados
- 89 funcionários identificados
- 12 tecnologias mapeadas
- 3 credenciais vazadas encontradas

#### Lições Aprendidas
1. **Ferramentas complementares** - Usar múltiplas garante cobertura
2. **Validação é crucial** - Muitos falsos positivos em subdomínios
3. **Tempo investido** - Reconhecimento bem feito economiza tempo nas fases seguintes
4. **Documentação** - Organizar desde o início facilita análise posterior

### 16.2 Casos Reais de Pentest (Anônimos)

#### Caso 1: Instituição Financeira
- **Desafio**: Migração de infraestrutura on-premise para cloud (Azure)
- **Resultado**: Identificadas 47 vulnerabilidades, 12 críticas
- **Impacto**: Prevenção de vazamento de dados de 2M de clientes
- **Lições**: Cloud security é frequentemente subestimada

#### Caso 2: Empresa de Tecnologia
- **Desafio**: Aplicação mobile (Android/iOS) com dados sensíveis
- **Resultado**: Bypass de autenticação, extração de dados
- **Impacto**: Correção antes do lançamento
- **Lições**: Mobile security requer testes específicos

#### Caso 3: Hospital
- **Desafio**: Rede com dispositivos IoT médicos
- **Resultado**: 23 dispositivos expostos, 8 com vulnerabilidades críticas
- **Impacto**: Prevenção de riscos à segurança de pacientes
- **Lições**: IoT médico é alvo frequente de ataques

#### Caso 4: E-commerce
- **Desafio**: Black Friday iminente
- **Resultado**: 156 vulnerabilidades identificadas em 2 semanas
- **Impacto**: Zero downtime durante evento
- **Lições**: Pentest preventivo é essencial para eventos críticos

#### Caso 5: Startup Fintech
- **Desafio**: API banking com milhares de transações diárias
- **Resultado**: 8 vulnerabilidades de API, incluindo IDOR e broken auth
- **Impacto**: Prevenção de fraude financeira
- **Lições**: APIs requerem testes específicos e automatizados

---

## 17. Fases Intermediárias

### 17.1 Wireless Recon

#### Técnicas
- **WiFi Discovery** - Enumeração de redes sem fio
- **BSSID Enumeration** - Coleta de endereços MAC
- **SSID Discovery** - Identificação de nomes de rede
- **Signal Analysis** - Análise de força de sinal
- **Channel Hopping** - Varredura de canais

#### Ferramentas
- **airodump-ng** - Captura de pacotes WiFi
- **airmon-ng** - Modo monitor
- **kismet** - Detector de redes sem fio
- **wireshark** - Análise de pacotes
- **wash** - Detecção de WPS

#### Comandos Úteis
```bash
# Modo monitor
airmon-ng start wlan0

# Captura de redes
airodump-ng wlan0mon

# Captura específica
airodump-ng -c 6 --bssid AP:MA:CA:DD:RE:SS -w capture wlan0mon

# Análise de pacotes
wireshark capture-01.cap
```

### 17.2 Social Engineering Recon

#### Técnicas
- **Phishing** - Engenharia social via email
- **Vishing** - Engenharia social via voz
- **Smishing** - Engenharia social via SMS
- **Pretexting** - Criação de pretextos
- **Baiting** - Iscas físicas ou digitais

#### Ferramentas
- **Gophish** - Framework de phishing
- **SET** - Social Engineering Toolkit
- **Evilginx2** - Phishing avançado
- **King Phisher** - Campanhas de phishing
- **Zphisher** - Phishing automatizado

#### Fluxo de Trabalho
```bash
# 1. Coleta de informações
# Identificar funcionários, emails, struture

# 2. Criação de campanha
# Configurar domínio相似, template de email

# 3. Envio
# Enviar emails personalizados

# 4. Coleta de dados
# Monitorar cliques, credenciais capturadas

# 5. Relatório
# Taxa de sucesso, lições aprendidas
```

### 17.3 Fuzzing Recon

#### Técnicas
- **Directory Fuzzing** - Enumeração de diretórios
- **Parameter Fuzzing** - Descoberta de parâmetros
- **Virtual Host Fuzzing** - Hosts virtuais
- **Extension Fuzzing** - Extensões de arquivos
- **Backup File Fuzzing** - Arquivos de backup

#### Ferramentas
- **ffuf** - Fuzzing rápido e flexível
- **wfuzz** - Fuzzing web
- **gobuster** - Enumeração de diretórios
- **feroxbuster** - Enumeração recursiva
- **dirsearch** - Busca de diretórios

#### Comandos Úteis
```bash
# Directory fuzzing
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt

# Parameter fuzzing
ffuf -u "http://target.com/page?id=FUZZ" -w params.txt

# Virtual host fuzzing
ffuf -u http://target.com -H "Host: FUZZ.target.com" -w subdomains.txt

# Extension fuzzing
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.html,.js,.txt

# Backup files
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .bak,.old,.orig,.save
```

### 17.4 Cloud Recon Detalhado

#### AWS Recon
```bash
# S3 Bucket Enumeration
aws s3 ls
aws s3api list-buckets
aws s3api get-bucket-acl --bucket bucket-name

# IAM Enumeration
aws iam list-users
aws iam list-roles
aws iam list-policies

# EC2 Enumeration
aws ec2 describe-instances
aws ec2 describe-security-groups
```

#### Azure Recon
```bash
# Azure AD Enumeration
az ad user list
az ad group list
az ad app list

# Storage Enumeration
az storage account list
az storage container list --account-name account

# Key Vault Enumeration
az keyvault list
az keyvault secret list --vault-name vault
```

#### GCP Recon
```bash
# Project Enumeration
gcloud projects list

# Compute Enumeration
gcloud compute instances list
gcloud compute networks list

# Storage Enumeration
gsutil ls
gsutil ls -b gs://bucket-name
```

### 17.5 Container Recon Detalhado

#### Docker Recon
```bash
# Container Enumeration
docker ps -a
docker images
docker volume ls
docker network ls

# Image Analysis
docker history image-name
dive image-name

# Container Inspection
docker inspect container-id
docker logs container-id
```

#### Kubernetes Recon
```bash
# Cluster Enumeration
kubectl get nodes
kubectl get namespaces
kubectl get pods --all-namespaces

# Service Enumeration
kubectl get services --all-namespaces
kubectl get endpoints --all-namespaces

# Secret Enumeration
kubectl get secrets --all-namespaces
kubectl get configmaps --all-namespaces
```

### 17.6 Mobile Recon Detalhado

#### Android Recon
```bash
# Device Enumeration
adb devices
adb shell getprop ro.build.version.release

# Package Enumeration
adb shell pm list packages
adb shell dumpsys package com.package.name

# APK Extraction
adb shell pm path com.package.name
adb pull /path/to/app.apk
```

#### iOS Recon
```bash
# Device Enumeration
idevice_id -l
ideviceinfo

# App Enumeration
ideviceinstaller -l

# App Extraction
ideviceinstaller -i com.package.name -o copy=app.ipa
```