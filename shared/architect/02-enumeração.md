# Fase 2 - Enumeração

## O que é
A enumeração é a fase de **coleta detalhada de informações** sobre os ativos descobertos no reconhecimento. Enquanto o reconhecimento mapeia a superfície de ataque, a enumeração **aprofunda** cada elemento encontrado.

---

## Objetivos Principais
- Mapear **todas as portas e serviços** abertos
- Identificar **versões exatas** de software
- Descobrir **usuários e shares** expostos
- Enumerar **diretórios e arquivos** web
- Identificar **configurações incorretas**
- Encontrar **pontos de entrada** potenciais

---

## Diferença entre Reconhecimento e Enumeração

| Aspecto | Reconhecimento | Enumeração |
|---------|----------------|------------|
| **Profundidade** | Superficial | Detalhada |
| **Contato** | Passivo/Ativo | Ativo |
| **Foco** | O que existe | Como funciona |
| **Dados** | Domínios, IPs | Portas, serviços, usuários |
| **Risco** | Baixo | Médio |

---

## O que fazer (Checklist)

### Portas e Serviços
- Todas as portas TCP/UDP abertas
- Versões exatas de serviços
- Banner grabbing
- Scripts de enumeração

### Enumeração de Usuários
- Usuários locais do sistema
- Usuários de domínio (AD)
- Usuários de aplicações web
- Validação de usernames

### Enumeração de Shares
- Shares SMB/NFS expostos
- Permissões de acesso
- Conteúdo acessível

### Enumeração Web
- Diretórios e arquivos
- Parâmetros de URLs
- Formulários e inputs
- APIs expostas

### Enumeração de Rede
- Topologia de rede
- Equipamentos (routers, switches)
- Serviços internos

---

## Ferramentas Populares Detalhadas

| Ferramenta | Tipo | Descrição | Uso Principal |
|------------|------|-----------|---------------|
| **Nmap** | CLI | Scanner de portas e serviços | Port scanning |
| **Nikto** | CLI | Scanner de vulnerabilidades web | Web scanning |
| **Dirb** | CLI | Brute force de diretórios | Directory busting |
| **Gobuster** | CLI | Enumeração de diretórios/subdomínios | Directory/subdomain busting |
| **Feroxbuster** | CLI | Fuzzer de diretórios recursivo | Directory fuzzing |
| **Wfuzz** | CLI | Fuzzer web | Web fuzzing |
| **ffuf** | CLI | Fuzzer web rápido | Web fuzzing |
| **enum4linux** | CLI | Enumeração SMB/Samba | SMB enumeration |
| **smbclient** | CLI | Cliente SMB | SMB shares |
| **ldapsearch** | CLI | Busca LDAP | LDAP enumeration |
| **dnsenum** | CLI | Enumeração DNS | DNS brute force |
| **dnsrecon** | CLI | Enumeração DNS avançada | DNS enumeration |
| **Sublist3r** | CLI | Enumeração de subdomínios | Subdomain enumeration |
| **Amass** | CLI | Enumeração de subdomínios (OWASP) | Subdomain enumeration |
| **Photon** | CLI | Crawling para OSINT | Web crawling |
| **XSStrike** | CLI | Scanner de XSS | XSS detection |
| **SQLMap** | CLI | Scanner de SQL Injection | SQLi detection |

---

## Ferramentas do Kali Linux

### **nmap** - Port Scanning
```bash
# Scan básico
nmap -sV -sC target.com

# Scan completo (todas as portas)
nmap -sV -sC -p- target.com

# Scan UDP
nmap -sU --top-ports 100 target.com

# Scan com scripts de enumeração
nmap --script=smb-enum-shares,smb-enum-users target.com
nmap --script=ldap-search target.com
nmap --script=http-enum target.com

# Scan de vulnerabilidades
nmap --script=vuln target.com

# Output formatado
nmap -sV -oA nmap_results target.com
```

### **nmap Scripts (NSE)**
```bash
# SMB
nmap --script=smb-enum-shares.nse,smb-enum-users.nse target.com

# HTTP
nmap --script=http-enum,http-headers,http-methods target.com

# DNS
nmap --script=dns-brute target.com

# FTP
nmap --script=ftp-anon,ftp-syst target.com

# SSH
nmap --script=ssh-auth-methods target.com

# MySQL
nmap --script=mysql-enum target.com
```

### **nikto** - Web Scanner
```bash
# Scan básico
nikto -h target.com

# Scan com portas específicas
nikto -h target.com -p 80,443,8080

# Scan com autenticação
nikto -h target.com -id user:password

# Output em arquivo
nikto -h target.com -o nikto_results.txt
```

### **gobuster** - Directory/DNS Bustling
```bash
# Directory mode
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt

# DNS mode
gobuster dns -d target.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Vhost mode
gobuster vhost -u http://target.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Com opções
gobuster dir -u http://target.com -w wordlist.txt -x php,html,js -t 50 -o results.txt
```

### **feroxbuster** - Recursive Directory Fuzzing
```bash
# Scan básico
feroxbuster -u http://target.com

# Com wordlist
feroxbuster -u http://target.com -w /usr/share/wordlists/dirb/common.txt

# Recursivo
feroxbuster -u http://target.com -w wordlist.txt -r

# Com filtros
feroxbuster -u http://target.com -w wordlist.txt --filter-status 404
```

### **ffuf** - Web Fuzzer
```bash
# Directory fuzzing
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt

# Subdomain fuzzing
ffuf -u http://FUZZ.target.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -H "Host: FUZZ.target.com"

# Parameter fuzzing
ffuf -u "http://target.com/page?id=FUZZ" -w /usr/share/seclists/Fuzzing/special-chars.txt

# Com filtros
ffuf -u http://target.com/FUZZ -w wordlist.txt -fc 404
```

### **wfuzz** - Web Fuzzer
```bash
# Directory fuzzing
wfuzz -c -z file,/usr/share/wordlists/dirb/common.txt http://target.com/FUZZ

# Subdomain fuzzing
wfuzz -c -z file,wordlist.txt -H "Host: FUZZ.target.com" http://target.com/

# POST data fuzzing
wfuzz -c -z file,users.txt -z file,passwords.txt -d "user=FUZZ&pass=FUZ2Z" http://target.com/login
```

### **enum4linux** - SMB Enumeration
```bash
# Scan completo
enum4linux -a target.com

# Listar shares
enum4linux -S target.com

# Listar usuários
enum4linux -U target.com

# Enumeração de grupo
enum4linux -G target.com
```

### **smbclient** - SMB Client
```bash
# Listar shares
smbclient -L //target.com -N

# Conectar a share
smbclient //target.com/share -N

# Download de arquivos
smbclient //target.com/share -N -c "get file.txt"

# Upload de arquivos
smbclient //target.com/share -N -c "put file.txt"
```

### **ldapsearch** - LDAP Enumeration
```bash
# Busca básica
ldapsearch -h target.com -x -b "dc=example,dc=com"

# Busca de usuários
ldapsearch -h target.com -x -b "dc=example,dc=com" "(objectClass=user)"

# Busca de grupos
ldapsearch -h target.com -x -b "dc=example,dc=com" "(objectClass=group)"

# Anónimo
ldapsearch -h target.com -x -b "dc=example,dc=com" -D "" -w ""
```

### **dnsenum** - DNS Enumeration
```bash
# Enumeração básica
dnsenum target.com

# Com brute force
dnsenum --enum target.com

# Com wordlist
dnsenum --brute -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt target.com
```

### **dnsrecon** - DNS Reconnaissance
```bash
# Enumeração padrão
dnsrecon -d target.com

# Brute force
dnsrecon -d target.com -t brt -f /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Zona transfer
dnsrecon -d target.com -t zt

# Lookup reverso
dnsrecon -r 192.168.1.0/24
```

### **Sublist3r** - Subdomain Enumeration
```bash
# Enumeração de subdomínios
sublist3r -d target.com

# Com brute force
sublist3r -d target.com -b

# Output em arquivo
sublist3r -d target.com -o subdomains.txt
```

### **amass** - OWASP Subdomain Enumeration
```bash
# Passivo
amass enum -passive -d target.com

# Ativo com brute force
amass enum -active -d target.com -brute

# Com wordlist
amass enum -active -d target.com -brute -w wordlist.txt

# Output em arquivo
amass enum -d target.com -o amass_results.txt
```

### **whatweb** - Technology Detection
```bash
# Scan básico
whatweb target.com

# Scan verbose
whatweb -v target.com

# Output em arquivo
whatweb target.com -o whatweb_results.txt
```

### **wafw00f** - WAF Detection
```bash
# Detecção de WAF
wafw00f target.com

# Listar todos os WAFs suportados
wafw00f -l
```

---

## Técnicas Avançadas de Enumeração

### Banner Grabbing
```bash
# Netcat
nc -v target.com 80
echo "GET / HTTP/1.0\r\n\r\n" | nc target.com 80

# Nmap
nmap -sV -sC target.com

# Telnet
telnet target.com 80
```

### Directory Bruteforce
```bash
# Com gobuster
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt -x php,html,js,txt

# Com feroxbuster
feroxbuster -u http://target.com -w /usr/share/wordlists/dirb/common.txt -x php,html,js

# Com ffuf
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.html,.js
```

### Parameter Discovery
```bash
# Com ffuf
ffuf -u "http://target.com/page?FUZZ=test" -w /usr/share/seclists/Fuzzing/special-chars.txt

# Com arjun
arjun -u http://target.com/page

# Com parameth
parameth -u http://target.com/page
```

### API Enumeration
```bash
# Comffuf
ffuf -u http://target.com/api/FUZZ -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt

# Com curl
curl -s http://target.com/api/ | jq
```

### User Enumeration
```bash
# SSH
nmap --script=ssh-auth-methods target.com

# FTP
nmap --script=ftp-anon target.com

# HTTP
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com http-get /
```

---

## Wordlists para Enumeração

### Diretórios Web
```bash
/usr/share/wordlists/dirb/common.txt
/usr/share/wordlists/dirb/big.txt
/usr/share/seclists/Discovery/Web-Content/common.txt
/usr/share/seclists/Discovery/Web-Content/raft-medium-directories.txt
/usr/share/seclists/Discovery/Web-Content/raft-large-directories.txt
```

### Subdomínios
```bash
/usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
/usr/share/seclists/Discovery/DNS/subdomains-top1million-20000.txt
/usr/share/seclists/Discovery/DNS/subdomains-top1million-50000.txt
```

### APIs
```bash
/usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt
/usr/share/seclists/Discovery/Web-Content/swagger.txt
```

### Fuzzing
```bash
/usr/share/seclists/Fuzzing/special-chars.txt
/usr/share/seclists/Fuzzing/alphanumeric.txt
```

---

## Scripts de Automação

### Script de Enumeração Completa
```bash
#!/bin/bash
# enum.sh - Enumeração automatizada

TARGET=$1
OUTPUT="enum_$(date +%Y%m%d_%H%M%S)"

mkdir -p $OUTPUT

echo "[*] Iniciando enumeração para: $TARGET"

# 1. Port Scanning
echo "[+] Escaneando portas..."
nmap -sV -sC -p- $TARGET -oA $OUTPUT/nmap_full 2>&1

# 2. Web Enumeration
echo "[+] Enumerando diretórios web..."
gobuster dir -u http://$TARGET -w /usr/share/wordlists/dirb/common.txt -o $OUTPUT/gobuster_dir.txt 2>&1

# 3. Subdomain Enumeration
echo "[+] Enumerando subdomínios..."
gobuster dns -d $TARGET -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt -o $OUTPUT/gobuster_dns.txt 2>&1

# 4. SMB Enumeration
echo "[+] Enumerando SMB..."
enum4linux -a $TARGET > $OUTPUT/enum4linux.txt 2>&1

# 5. Web Technology Detection
echo "[+] Detectando tecnologias web..."
whatweb $TARGET > $OUTPUT/whatweb.txt 2>&1

# 6. WAF Detection
echo "[+] Detectando WAF..."
wafw00f $TARGET > $OUTPUT/wafw00f.txt 2>&1

# 7. Vulnerability Scanning
echo "[+] Verificando vulnerabilidades..."
nikto -h $TARGET -o $OUTPUT/nikto.txt 2>&1

echo "[*] Enumeração completa! Resultados em: $OUTPUT/"
```

### Script de User Enumeration
```bash
#!/bin/bash
# user_enum.sh - Enumeração de usuários

TARGET=$1

echo "[*] Enumerando usuários em: $TARGET"

# SSH
echo "[+] SSH Users:"
nmap --script=ssh-auth-methods $TARGET 2>&1 | grep -i user

# FTP
echo "[+] FTP Users:"
nmap --script=ftp-anon $TARGET 2>&1

# SMB
echo "[+] SMB Users:"
enum4linux -U $TARGET 2>&1 | grep -i user

# HTTP
echo "[+] HTTP Users:"
hydra -L /usr/share/seclists/Usernames/top-usernames-shortlist.txt -P /dev/null $TARGET http-get / -f 2>&1
```

---

## Template de Relatório - Enumeração

### Estrutura do Relatório
```markdown
# Relatório de Enumeração

## 1. Resumo Executivo
- Data: [DATA]
- Alvo: [ALVO]
- Portas encontradas: [NÚMERO]

## 2. Portas e Serviços
| Porta | Serviço | Versão | Estado |
|-------|---------|--------|--------|
| 22 | SSH | OpenSSH 8.2 | Aberta |
| 80 | HTTP | Apache 2.4.41 | Aberta |
| 443 | HTTPS | nginx 1.18 | Aberta |

## 3. Enumeração Web
### 3.1 Diretórios Encontrados
| Diretório | Status | Tamanho |
|-----------|--------|---------|
| /admin | 200 | 1234 |
| /login | 200 | 5678 |
| /api | 200 | 9012 |

### 3.2 Tecnologias
| Tecnologia | Versão |
|------------|--------|
| WordPress | 5.8 |
| PHP | 7.4 |
| MySQL | 8.0 |

## 4. Enumeração de Usuários
| Usuário | Fonte | Status |
|---------|-------|--------|
| admin | SSH | Válido |
| root | FTP | Válido |

## 5. Enumeração de Shares
| Share | Permissão | Conteúdo |
|-------|-----------|----------|
| public | READ | Sim |
| admin | WRITE | Sim |

## 6. Vulnerabilidades Encontradas
| Vulnerabilidade | Severidade | Descrição |
|-----------------|------------|-----------|
| CVE-2021-44228 | Crítica | Log4Shell |

## 7. Recomendações
- [RECOMENDAÇÕES]

## 8. Anexos
- Resultados brutos
- Logs de ferramentas
```

---

## Proxy/VPN/Tor - Anonimato

### VPN (Recomendado)
```bash
# Configurar VPN antes de iniciar enumeração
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
proxychains gobuster dir -u http://target.com -w wordlist.txt
```

### Proxychains
```bash
# Configurar /etc/proxychains4.conf
# Adicionar: socks5 127.0.0.1 9050

# Usar com qualquer ferramenta
proxychains curl https://target.com
proxychains nmap -sV target.com
proxychains gobuster dir -u http://target.com -w wordlist.txt
```

---

## Rate Limiting e Evasão

### Controle de Taxa
```bash
# nmap com delay entre pacotes
nmap -sV --max-rate 10 -iL targets.txt

# gobuster com delay
gobuster dir -u http://target.com -w wordlist.txt --delay 500ms

# feroxbuster com throttle
feroxbuster -u http://target.com -w wordlist.txt --throttle 500

# ffuf com delay
ffuf -u http://target.com/FUZZ -w wordlist.txt -p 0.5
```

### Evasão de WAF/IDS
```bash
# nmap com evasion
nmap -f -D RND:10 target.com
nmap --source-port 53 target.com
nmap -T0 target.com  # Timing paranoid

# Fragmentação de pacotes
nmap -f target.com

# User-Agent rotation
gobuster dir -u http://target.com -w wordlist.txt -a "Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36"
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

## Enumeração de Serviços Específicos

### MySQL
```bash
# nmap scripts
nmap --script=mysql-enum,mysql-empty-password,mysql-info target.com

# Hydra brute force
hydra -l root -P /usr/share/wordlists/rockyou.txt target.com mysql

# mysql client
mysql -h target.com -u root -p
```

### MSSQL
```bash
# nmap scripts
nmap --script=ms-sql-info,ms-sql-ntlm-info target.com

# Hydra brute force
hydra -l sa -P /usr/share/wordlists/rockyou.txt target.com mssql

# impacket
mssqlclient.py sa:password@target.com
```

### Oracle
```bash
# nmap scripts
nmap --script=oracle-tns-version,oracle-sid-brute target.com

# Hydra brute force
hydra -l system -P /usr/share/wordlists/rockyou.txt target.com oracle-sid
```

### SMTP
```bash
# nmap scripts
nmap --script=smtp-enum-users,smtp-open-relay target.com

# smtp-user-enum
smtp-user-enum -M VRFY -U /usr/share/seclists/Usernames/top-usernames-shortlist.txt -t target.com

# Hydra brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com smtp
```

### SNMP
```bash
# nmap scripts
nmap --script=snmp-brute,snmp-info target.com

# snmpwalk
snmpwalk -v2c -c public target.com

# onesixtyone
onesixtyone -c /usr/share/seclists/Discovery/SNMP/snmp.txt target.com

# snmp-check
snmp-check -c public target.com
```

### RPC
```bash
# nmap scripts
nmap --script=rpcinfo,rpc-grind target.com

# rpcclient
rpcclient -U "" target.com

# rpcinfo
rpcinfo -p target.com
```

### NFS
```bash
# nmap scripts
nmap --script=nfs-ls,nfs-showmount target.com

# showmount
showmount -e target.com

# mount
mount -t nfs target.com:/share /mnt/nfs

# nmap
nmap --script=nfs-ls,nfs-statfs,nfs-showmount target.com
```

---

## Active Directory Enumeration

### ferramentas Kali
```bash
# enum4linux
enum4linux -a target.com

# ldapsearch
ldapsearch -h target.com -x -b "dc=example,dc=com"

# rpcclient
rpcclient -U "" target.com

# nmap AD scripts
nmap --script=ldap-search,ldap-rootdse target.com
```

### Ferramentas Específicas AD
```bash
# impacket
GetADUsers.py example.com/user:password -all
GetNPUsers.py example.com/ -usersfile users.txt -format hashcat -outputfile hashes.txt

# bloodhound
bloodhound-python -u user -p password -d example.com -c All

# adenum
adenum -d example.com -u user -p password

# ldeep
ldeep ldap -u user -p password -d example.com all output
```

### Enumeração de Users AD
```bash
# kerbrute
kerbrute userenum --dc dc.example.com -d example.com users.txt

# nmap
nmap --script=ldap-brute target.com

# rpcclient
rpcclient -U "" target.com -c "enumdomusers"
```

---

## SMB Avançado

### smbmap
```bash
# Listar shares
smbmap -H target.com

# Listar conteúdo
smbmap -H target.com -R

# Download
smbmap -H target.com -R -A file.txt -D /path/to/save

# Com autenticação
smbmap -H target.com -u user -p password
```

### crackmapexec (cme)
```bash
# SMB
crackmapexec smb target.com -u user -p password --shares

# LDAP
crackmapexec ldap target.com -u user -p password --users

# SSH
crackmapexec ssh target.com -u user -p password

# WinRM
crackmapexec winrm target.com -u user -p password
```

### smbclient Avançado
```bash
# Listar shares com autenticação
smbclient -L //target.com -U user%password

# Conectar e explorar
smbclient //target.com/share -U user%password

# Listar arquivos
smbclient //target.com/share -U user%password -c "ls"

# Download recursivo
smbclient //target.com/share -U user%password -c "prompt OFF; mget *"
```

---

## Parameter Discovery

### Arjun
```bash
# Buscar parâmetros
arjun -u http://target.com/page

# Com wordlist
arjun -u http://target.com/page -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt

# Output em arquivo
arjun -u http://target.com/page -o params.json
```

### Parameth
```bash
# Buscar parâmetros
parameth -u http://target.com/page

# Com wordlist
parameth -u http://target.com/page -w wordlist.txt
```

### x8
```bash
# Hidden parameter discovery
x8 -u http://target.com/page -w /usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt
```

### ffuf para parâmetros
```bash
# Parameter fuzzing
ffuf -u "http://target.com/page?FUZZ=test" -w /usr/share/seclists/Fuzzing/special-chars.txt

# Value fuzzing
ffuf -u "http://target.com/page?id=FUZZ" -w /usr/share/seclists/Fuzzing/digits/0-99999.txt
```

---

## API Enumeration

### Enumeração de APIs
```bash
# ffuf com wordlist de APIs
ffuf -u http://target.com/api/FUZZ -w /usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt

# curl para testar endpoints
curl -s http://target.com/api/ | jq
curl -s http://target.com/api/v1/ | jq
curl -s http://target.com/api/v2/ | jq
```

### Swagger/OpenAPI
```bash
# Encontrar Swagger
ffuf -u http://target.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/swagger.txt

# Acessar Swagger UI
curl -s http://target.com/swagger-ui.html
curl -s http://target.com/api-docs
curl -s http://target.com/swagger.json
```

### GraphQL
```bash
# Introspection query
curl -s -X POST http://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { types { name } } }"}'

# Buscar endpoints
ffuf -u http://target.com/FUZZ -w /usr/share/seclists/Discovery/Web-Content/graphql.txt
```

### REST API
```bash
# Testar métodos HTTP
curl -X GET http://target.com/api/resource
curl -X POST http://target.com/api/resource
curl -X PUT http://target.com/api/resource
curl -X DELETE http://target.com/api/resource

# Com autenticação
curl -H "Authorization: Bearer token" http://target.com/api/resource
```

---

## Wordlists Adicionais para Enumeração

### Parâmetros
```bash
/usr/share/seclists/Discovery/Web-Content/burp-parameter-names.txt
/usr/share/seclists/Discovery/Web-Content/params.txt
```

### APIs
```bash
/usr/share/seclists/Discovery/Web-Content/api/api-endpoints.txt
/usr/share/seclists/Discovery/Web-Content/swagger.txt
/usr/share/seclists/Discovery/Web-Content/graphql.txt
```

### Usuários
```bash
/usr/share/seclists/Usernames/top-usernames-shortlist.txt
/usr/share/seclists/Usernames/xato-net-10-million-usernames.txt
```

### Senhas
```bash
/usr/share/wordlists/rockyou.txt
/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000000.txt
```

### SNMP
```bash
/usr/share/seclists/Discovery/SNMP/snmp.txt
```

---

## Vulnerability Scanning

### OpenVAS
```bash
# Instalar
sudo apt install openvas

# Iniciar
sudo gvm-start

# Acessar interface web
# https://127.0.0.1:9392
```

### Nessus
```bash
# Instalar
# Baixar do site oficial

# Iniciar
sudo systemctl start nessusd

# Acessar interface web
# https://127.0.0.1:8834
```

### Nikto Avançado
```bash
# Scan completo
nikto -h target.com -Tuning 1234567890abcde

# Scan com autenticação
nikto -h target.com -id user:password

# Scan com proxy
nikto -h target.com -useproxy http://proxy:8080

# Output em formato XML
nikto -h target.com -Format xml -o nikto.xml
```

### Nmap Vulnerability Scripts
```bash
# Scripts de vulnerabilidade
nmap --script=vuln target.com

# Scripts específicos
nmap --script=http-shellshock target.com
nmap --script=ssl-heartbleed target.com
nmap --script=smb-vuln-ms17-010 target.com
```

---

## Considerações Legais
- **Autorização**: Sempre ter autorização formal do alvo
- **Escopo**: Respeitar os limites definidos no contrato
- **Logging**: Documentar todas as ações realizadas
- **Responsabilidade**: Não causar danos ao alvo
- **Rate Limiting**: Controlar a taxa de requisições

---

## Melhores Práticas
1. **Documentar tudo** desde o início
2. **Usar wordlists** atualizadas para brute force
3. **Não se apressar** — enumeração completa leva tempo
4. **Validar informações** obtidas de múltiplas fontes
5. **Manter sigilo** sobre as informações coletadas
6. **Atualizar ferramentas** antes de usar
7. **Controlar taxa** de requisições para evitar detecção
8. **Usar proxies** para anonimato quando necessário

---

## Exemplo de Fluxo Completo

```bash
# 1. Port Scanning
nmap -sV -sC -p- target.com -oA nmap_full

# 2. Web Enumeration
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt -x php,html,js
feroxbuster -u http://target.com -w /usr/share/wordlists/dirb/common.txt -x php,html,js

# 3. Subdomain Enumeration
gobuster dns -d target.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt
amass enum -active -d target.com -brute

# 4. SMB Enumeration
enum4linux -a target.com
smbclient -L //target.com -N

# 5. Web Technology Detection
whatweb target.com
wafw00f target.com

# 6. Vulnerability Scanning
nikto -h target.com
nmap --script=vuln target.com

# 7. User Enumeration
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com http-get /
```

---

## 12. Cloud Enumeration (AWS, Azure, GCP)

### 12.1 AWS Enumeration

#### 12.1.1 Ferramentas AWS

- **Pacu** - Framework de exploração AWS
- **ScoutSuite** - Auditoria multi-nuvem
- **Prowler** - Auditoria AWS
- **Prowler 4.x** - Versão avançada com relatórios
- **Steampipe** - Query de infraestrutura como código
- **CloudQuery** - Inventário de recursos cloud
- **CloudMapper** - Visualização de infraestrutura
- **S3Scanner** - Enumeração de buckets S3

#### 12.1.2 Técnicas AWS

```bash
# Enumeração de buckets S3
aws s3 ls
aws s3 ls s3://bucket-name --recursive

# Enumeração IAM
aws iam list-users
aws iam list-roles
aws iam list-policies

# Enumeração EC2
aws ec2 describe-instances
aws ec2 describe-security-groups

# Enumeração Lambda
aws lambda list-functions

# Enumeração RDS
aws rds describe-db-instances
```

### 12.2 Azure Enumeration

#### 12.2.1 Ferramentas Azure

- **ROADtools** - Framework de exploração Azure
- **AADInternals** - Ferramentas internas Azure AD
- **MicroBurst** - Auditoria Azure
- **AzureHound** - Coletor BloodHound para Azure

#### 12.2.2 Técnicas Azure

```bash
# Enumeração Azure AD
az ad user list
az ad group list
az ad app list

# Enumeração de assinaturas
az account list

# Enumeração de recursos
az resource list
az vm list
az storage account list

# Enumeração de Key Vault
az keyvault list
az keyvault secret list --vault-name vault-name
```

### 12.3 GCP Enumeration

#### 12.3.1 Ferramentas GCP

- **GCPBucketBrute** - Enumeração de buckets
- **ScoutSuite** - Auditoria multi-nuvem
- **Prowler** - Auditoria GCP
- **gcp-iam-collector** - Coletor de políticas IAM

#### 12.3.2 Técnicas GCP

```bash
# Enumeração de projetos
gcloud projects list

# Enumeração de instâncias
gcloud compute instances list

# Enumeração de buckets
gsutil ls
gsutil ls -b gs://bucket-name

# Enumeração IAM
gcloud projects get-iam-policy project-id

# Enumeração de containers
gcloud container clusters list
```

## 13. Container Enumeration (Docker, Kubernetes)

### 13.1 Docker Enumeration

#### 13.1.1 Ferramentas Docker

- **Docker Bench** - Auditoria de segurança
- **Trivy** - Scanner de vulnerabilidades
- **Grype** - Scanner de vulnerabilidades
- **Syft** - SBOM de imagens
- **Dive** - Análise de camadas de imagem
- **Falcos** - Detecção de ameaças em runtime
- **Sysdig** - Monitoramento e segurança
- **Tracee** - Runtime security e forense

#### 13.1.2 Técnicas Docker

```bash
# Enumeração de containers
docker ps -a
docker images
docker volume ls
docker network ls

# Informações do container
docker inspect <container_id>
docker logs <container_id>

# Enumeração de processes
docker top <container_id>

# Enumeração de portas
docker port <container_id>

# Análise de imagem
docker history <image_name>
dive <image_name>
```

### 13.2 Kubernetes Enumeration

#### 13.2.1 Ferramentas Kubernetes

- **kubectl** - CLI do Kubernetes
- **Kube-hunter** - Caçador de vulnerabilidades
- **kubeaudit** - Auditoria de segurança
- **Polaris** - Validação de configuração

#### 13.2.2 Técnicas Kubernetes

```bash
# Enumeração de pods
kubectl get pods --all-namespaces

# Enumeração de serviços
kubectl get services --all-namespaces

# Enumeração de secrets
kubectl get secrets --all-namespaces

# Enumeração de configmaps
kubectl get configmaps --all-namespaces

# Enumeração de nodes
kubectl get nodes

# Enumeração de namespaces
kubectl get namespaces

# Informações detalhadas
kubectl describe pod <pod_name>
kubectl describe node <node_name>
```

## 14. Mobile Enumeration (iOS/Android)

### 14.1 Android Enumeration

#### 14.1.1 Ferramentas Android

- **ADB** - Android Debug Bridge
- **APKTool** - Engenharia reversa
- **JADX** - Descompilador
- **Drozer** - Framework de testes
- **MobSF** - Scanner de segurança
- **r2frida** - Bridge entre Radare2 e Frida
- **Objection** - Framework de exploração com comandos prontos

#### 14.1.2 Técnicas Android

```bash
# Listar dispositivos
adb devices

# Listar pacotes instalados
adb shell pm list packages

# Listar activities
adb shell dumpsys activity activities

# Listar services
adb shell dumpsys activity services

# Listar broadcast receivers
adb shell dumpsys activity broadcasts

# Extrair APK
adb shell pm path com.package.name
adb pull /path/to/app.apk

# Análise de manifesto
aapt dump badging app.apk
```

### 14.2 iOS Enumeration

#### 14.2.1 Ferramentas iOS

- **iproxy** - Proxy USB
- **libimobiledevice** - Comunicação com iOS
- **Clutch** - Extração de binários
- **keychain-dumper** - Extração de keychain
- **Flexdecrypt** - Descriptografia de binários
- **r2frida** - Bridge entre Radare2 e Frida
- **Objection** - Framework de exploração com comandos prontos

#### 14.2.2 Técnicas iOS

```bash
# Listar dispositivos
idevice_id -l

# Informações do dispositivo
ideviceinfo

# Listar apps instalados
ideviceinstaller -l

# Extrair IPA
ideviceinstaller -i com.package.name -o copy=app.ipa

# ADB (Android Debug Bridge)
iproxy 2222 22
ssh -p 2222 root@localhost
```

---

## 15. Métricas de Sucesso da Enumeração

### 15.1 Métricas Quantitativas

| Métrica | Meta | Descrição |
|---------|------|-----------|
| Portas abertas validadas | 100% | Confirmação das portas descobertas |
| Serviços identificados | >95% | Versões e configurações detalhadas |
| Usuários descobertos | >80% | Enumeração de contas |
| Recursos cloud mapeados | >90% | AWS/Azure/GCP |
| Containers enumerados | 100% | Docker/Kubernetes |
| Apps mobile listados | 100% | Android/iOS |

### 15.2 Métricas Qualitativas

| Métrica | Critério |
|---------|----------|
| Precisão das informações | Dados verificados e consistentes |
| Cobertura do escopo | Todos os ativos enumerateados |
| Profundidade da enumeração | Detalhes suficientes para exploração |
| Organização dos dados | Estrutura clara e navegável |

### 15.3 Indicadores de Problema

| Indicador | Status | Ação |
|-----------|--------|------|
| Serviços não identificados | Crítico | Usar mais ferramentas |
| Enumeração incompleta | Alto | Revisar escopo |
| Dados inconsistentes | Médio | Validar informações |
| Falta de profundidade | Baixo | Adicionar técnicas |

---

## 16. Cenários Reais de Enumeração

### 16.1 Exemplo de Engajamento Completo

#### Contexto
- **Cliente**: Empresa de tecnologia (200 funcionários)
- **Escopo**: Infraestrutura cloud (AWS), aplicações web, rede corporativa
- **Objetivo**: Enumeração completa para identificação de superfície de ataque

#### Fase 2 - Enumeração (4 dias)

**Dia 1: Port Scanning e Service Discovery**
```bash
# Nmap completo
nmap -sV -sC -p- -T4 target.com -oA nmap_full

# Web scanning
nmap -sV -p 80,443,8080,8443 target.com --script=http-enum

# SSL/TLS scanning
nmap --script=ssl-enum-ciphers -p 443 target.com
```

**Dia 2: Web Enumeration**
```bash
# Directory discovery
gobuster dir -u http://target.com -w /usr/share/wordlists/dirb/common.txt -x php,html,js

# Subdomain brute force
gobuster dns -d target.com -w /usr/share/seclists/Discovery/DNS/subdomains-top1million-5000.txt

# Parameter discovery
ffuf -u "http://target.com/page?id=FUZZ" -w params.txt
```

**Dia 3: Service-Specific Enumeration**
```bash
# SMB Enumeration
enum4linux -a target.com
smbclient -L //target.com -N

# LDAP Enumeration
ldapsearch -h target.com -x -b "dc=target,dc=com"

# SMTP Enumeration
smtp-user-enum -M VRFY -U users.txt -t target.com
```

**Dia 4: Cloud Enumeration**
```bash
# AWS
aws s3 ls
aws iam list-users
aws ec2 describe-instances

# Azure
az ad user list
az resource list

# GCP
gcloud projects list
gcloud compute instances list
```

#### Resultados da Enumeração
- 47 portas abertas identificadas
- 23 serviços com versões específicas
- 156 usuários descobertos
- 12 containers Docker encontrados
- 3 clusters Kubernetes mapeados
- 8 buckets S3 identificados

#### Lições Aprendidas
1. **Automação é essencial** - Muitos alvos requerem scanning automatizado
2. **Validação manual** - Ferramentas geram falsos positivos
3. **Profundidade vs Velocidade** - Balancear cobertura e tempo
4. **Organização** - Documentar desde o início facilita análise

### 16.2 Casos Reais de Enumeração (Anônimos)

#### Caso 1: Fintech
- **Desafio**: API banking com 100+ endpoints
- **Resultado**: 87 endpoints enumerateados, 23 vulnerabilidades encontradas
- **Impacto**: Correção de IDOR e broken auth
- **Lições**: APIs requerem enumeração detalhada de parâmetros

#### Caso 2: Healthcare
- **Desafio**: Rede com dispositivos IoT médicos
- **Resultado**: 45 dispositivos enumerateados, 12 com serviços expostos
- **Impacto**: Segmentação de rede corrigida
- **Lições**: IoT médico frequentemente esquecido em pentests

#### Caso 3: E-commerce
- **Desafio**: Migração de cloud (on-premise para AWS)
- **Resultado**: 200+ recursos AWS enumerateados
- **Impacto**: Política de segurança revisada
- **Lições**: Cloud security requer conhecimento específico

#### Caso 4: Startup
- **Desafio**: Aplicação mobile (Android/iOS) com backend em Kubernetes
- **Resultado**: 15 pods, 8 services, 3 secrets encontrados
- **Impacto**: Acesso não autorizado prevenido
- **Lições**: Container security é frequentemente subestimado

#### Caso 5: Instituição Financeira
- **Desafio**: Rede heterogênea com múltiplos sistemas legados
- **Resultado**: 500+ hosts enumerateados, 50 serviços obsoletos
- **Impacto**: Plano de modernização criado
- **Lições**: Sistemas legados requerem abordagem especial

---

## 17. Fases Intermediárias de Enumeração

### 17.1 Wireless Enumeration

#### Técnicas
- **WiFi Network Discovery** - Descoberta de redes sem fio
- **BSSID Enumeration** - Coleta de endereços MAC
- **SSID Enumeration** - Identificação de nomes de rede
- **Channel Enumeration** - Mapeamento de canais
- **Encryption Detection** - Detecção de criptografia

#### Ferramentas
- **airodump-ng** - Captura de pacotes WiFi
- **kismet** - Detector de redes sem fio
- **wireshark** - Análise de pacotes
- **wash** - Detecção de WPS
- **reaver** - Ataque WPS

#### Comandos Úteis
```bash
# Modo monitor
airmon-ng start wlan0

# Descoberta de redes
airodump-ng wlan0mon

# Enumeração específica
airodump-ng -c 6 --bssid AP:MA:CA:DD:RE:SS wlan0mon

# Análise de pacotes
wireshark -i wlan0mon -f "type mgt subtype probe-req"
```

### 17.2 Social Engineering Enumeration

#### Técnicas
- **Employee Enumeration** - Enumeração de funcionários
- **Email Enumeration** - Validação de endereços de email
- **Department Enumeration** - Mapeamento de departamentos
- **Role Enumeration** - Identificação de cargos
- **Technology Enumeration** - Tecnologias utilizadas

#### Ferramentas
- **theHarvester** - Coleta de emails e subdomínios
- **Hunter** - Busca de emails corporativos
- **LinkedIn** - Pesquisa de funcionários
- **GitHub** - Enumeração de desenvolvedores
- **Sherlock** - Busca de usernames

#### Fluxo de Trabalho
```bash
# Coleta de emails
theHarvester -d target.com -b all -l 1000

# Validação de emails
smtp-user-enum -M VRFY -U emails.txt -t target.com

# Enumeração de funcionários
sherlock funcionario1
sherlock funcionario2

# LinkedIn scraping
# site:linkedin.com "Target Corp" "engineer"
```

### 17.3 Fuzzing Enumeration

#### Técnicas
- **Directory Enumeration** - Enumeração de diretórios
- **Parameter Enumeration** - Descoberta de parâmetros
- **Virtual Host Enumeration** - Hosts virtuais
- **Extension Enumeration** - Extensões de arquivos
- **Backup Enumeration** - Arquivos de backup

#### Ferramentas
- **ffuf** - Fuzzing rápido e flexível
- **wfuzz** - Fuzzing web
- **gobuster** - Enumeração de diretórios
- **feroxbuster** - Enumeração recursiva
- **dirsearch** - Busca de diretórios

#### Comandos Úteis
```bash
# Directory enumeration
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt

# Parameter enumeration
ffuf -u "http://target.com/page?id=FUZZ" -w params.txt

# Virtual host enumeration
ffuf -u http://target.com -H "Host: FUZZ.target.com" -w subdomains.txt

# Extension enumeration
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .php,.html,.js,.txt

# Backup enumeration
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt -e .bak,.old,.orig,.save
```

### 17.4 Cloud Enumeration Detalhada

#### AWS Enumeration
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

#### Azure Enumeration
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

#### GCP Enumeration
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

### 17.5 Container Enumeration Detalhada

#### Docker Enumeration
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

#### Kubernetes Enumeration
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

### 17.6 Mobile Enumeration Detalhada

#### Android Enumeration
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

#### iOS Enumeration
```bash
# Device Enumeration
idevice_id -l
ideviceinfo

# App Enumeration
ideviceinstaller -l

# App Extraction
ideviceinstaller -i com.package.name -o copy=app.ipa
```