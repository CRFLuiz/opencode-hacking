# Kali Linux Metapackages — Comparação por Conteúdo

## Hierarquia dos Metapackages

```
kali-system-core
└── kali-system-cli
    └── kali-system-gui
        └── kali-linux-core
            └── kali-linux-headless
                ├── kali-linux-default (adiciona tools GUI)
                │   └── kali-linux-large (adiciona mais tools)
                │       └── kali-linux-everything (tudo)
                └── kali-tools-top10 (top 10 ferramentas)
```

---

## Metapackages de Sistema

### `kali-system-core`
Pacotes base do sistema Kali, presentes em qualquer instalação.
- `ftp`, `nfs-common`, `openssh-server`, `parted`, `sudo`, `tmux`, `vim-tiny`, `zsh`

### `kali-system-cli`
Ferramentas de linha de comando para o sistema.
- Inclui: `kali-system-core`
- Adiciona: `curl`, `wget`, `vim`

### `kali-system-gui`
Ferramentas gráficas do sistema.
- Inclui: `kali-system-cli`
- Adiciona: `cherrytree`, `gparted`, `rdesktop`, `tightvncserver`

---

## Metapackages de Ferramentas (Tier)

### `kali-linux-core`
Core de segurança ofensiva — presente em qualquer Kali ofensivo.
- Inclui: `kali-system-core`
- Adiciona: `netcat-traditional`, `tcpdump`

### `kali-linux-headless`
Ferramentas para instalações sem GUI (servidores, Docker, WSL).
- Inclui: `kali-linux-core`
- **~200+ ferramentas CLI**, entre elas:
  - **Recon:** `amass`, `arp-scan`, `dmitry`, `dnsenum`, `dnsrecon`, `enum4linux`, `nbtscan`, `nikto`, `nmap`, `onesixtyone`, `smbmap`, `snmpcheck`, `sslscan`, `theharvester`
  - **Exploitation:** `exploitdb`, `metasploit-framework`, `searchsploit`, `set`
  - **Web:** `cadaver`, `curl`, `dirb`, `httrack`, `wapiti`, `whatweb`
  - **Passwords:** `cewl`, `chntpw`, `john`, `hashcat`, `hydra`, `medusa`, `ncrack`, `ophcrack`
  - **Wireless:** `aircrack-ng`, `bully`, `reaver`, `wifite`
  - **Post-exploitation:** `evil-winrm`, `powershell`, `mimikatz` (via impacket)
  - **Forensics:** `binwalk`, `bulk-extractor`, `foremost`, `sleuthkit`
  - **Sniffing:** `mitmproxy`, `responder`, `tcpdump`
  - **Util:** `7zip`, `php`, `screen`, `socat`, `stunnel4`, `tmux`, `vim`

### `kali-linux-default`
Toolset padrão das imagens oficiais (com GUI).
- Inclui: `kali-linux-headless` + `kali-tools-top10` + `kali-system-gui`
- **Adiciona tools GUI:**
  - `autopsy` — análise forense gráfica
  - `dirbuster` — brute force de diretórios (GUI)
  - `faraday` — console de pentest integrado
  - `fern-wifi-cracker` — cracking WiFi (GUI)
  - `gophish` — framework de phishing
  - `legion` — scanner de vulnerabilidades (GUI)
  - `ophcrack` — cracking de hashes (GUI)
  - `starkiller` — GUI do Empire/Framework
  - `zenmap` — GUI do nmap

### `kali-linux-large`
Toolset estendido — anterior era o default.
- Inclui: `kali-linux-default`
- **Adiciona ~100+ ferramentas extras:**
  - **Exploitation:** `armitage`, `beef-xss`, `caldera`, `exploitdb`
  - **Web:** `apache-users`, `wapiti`, `wpscan`
  - **Passwords:** `asleap`, `cewl`, `ophcrack`
  - **Wireless:** `bluelog`, `bluesnarfer`, `btscanner`, `chirp`
  - **Sniffing:** `arpwatch`, `tcpick`, `tcpreplay`
  - **Post-exploitation:** `empire`, `powersploit`
  - **Forensics:** `afflib-tools`, `cabextract`
  - **Crypto:** `sslscan`, `sslyze`

### `kali-linux-everything`
Catálogo completo — todos os metapackages e tools.
- Inclui: `kali-linux-large` + todos os `kali-tools-*` + `kali-linux-arm` + `kali-linux-wsl`
- **Todas as ~600+ ferramentas do Kali**

---

## Metapackages Temáticos (`kali-tools-*`)

Podem ser instalados individualmente para montar um setup customizado.

| Metapackage | Categoria | Ferramentas principais |
|---|---|---|
| `kali-tools-information-gathering` | Coleta de informações | `nmap`, `masscan`, `recon-ng`, `spiderfoot`, `theharvester`, `shodan` |
| `kali-tools-vulnerability` | Análise de vulnerabilidades | `nikto`, `wapiti`, `nuclei`, `trivy`, `lynis` |
| `kali-tools-web` | Segurança de aplicações web | `burpsuite`, `sqlmap`, `gobuster`, `ffuf`, `wfuzz`, `zaproxy`, `dirb`, `whatweb` |
| `kali-tools-database` | Segurança de bancos | `mdb-sql`, `nosqlmap`, `odbfuzz`, `sqldict` |
| `kali-tools-passwords` | Ataques a senhas | `john`, `hashcat`, `hydra`, `medusa`, `ncrack`, `crunch`, `wordlists` |
| `kali-tools-wireless` | Ataques wireless | `aircrack-ng`, `wifite`, `reaver`, `bully`, `kismet` |
| `kali-tools-802-11` | Wi-Fi específico | `hostapd-wpe`, `fern-wifi-cracker`, `mdk4` |
| `kali-tools-bluetooth` | Bluetooth | `bluelog`, `bluesnarfer`, `btscanner`, `spooftooph` |
| `kali-tools-exploitation` | Exploração de falhas | `metasploit-framework`, `exploitdb`, `set`, `armitage`, `sqlmap`, `beef-xss` |
| `kali-tools-social-engineering` | Engenharia social | `set`, `gophish`, `lynis` |
| `kali-tools-post-exploitation` | Pós-exploração | `powersploit`, `empire`, `mimikatz`, `bloodhound`, `crackmapexec` |
| `kali-tools-sniffing-spoofing` | Sniffing e spoofing | `mitmproxy`, `responder`, `bettercap`, `tcpdump`, `wireshark` |
| `kali-tools-reverse-engineering` | Engenharia reversa | `ghidra`, `radare2`, `binary-ninja`, `apktool`, `dex2jar` |
| `kali-tools-forensics` | Forense digital | `autopsy`, `sleuthkit`, `binwalk`, `foremost`, `volatility`, `guymager` |
| `kali-tools-reporting` | Relatórios | `faraday`, `dradis`, `pipal`, `recordmydesktop` |
| `kali-tools-fuzzing` | Fuzzing | `american-fuzzy-lop`, `honggfuzz`, `radamsa`, `boofuzz` |
| `kali-tools-crypto-stego` | Criptografia e esteganografia | `ssdeep`, `steghide`, `stegolsb`, `zsteg` |
| `kali-tools-gpu` | GPU (cracking) | `hashcat` (com GPU), `cudaHashcat` |
| `kali-tools-hardware` | Hardware hacking | `flashrom`, `openocd`, `arduinoserial` |
| `kali-tools-detect` | Detecção | `clamav`, `chkrootkit`, `rkhunter` |
| `kali-tools-protect` | Proteção | `fail2ban`, `aide`, `arpwatch` |

---

## Resumo Visual

```
kali-linux-core          → 3 tools (netcat, tcpdump, base)
kali-linux-headless      → ~200 tools CLI (pentest completo sem GUI)
kali-linux-default       → ~210 tools (headless + GUI tools)
kali-linux-large         → ~310 tools (default + extras)
kali-linux-everything    → ~600+ tools (tudo)
```

---

## Quando usar cada um

| Cenário | Metapackage recomendado |
|---|---|
| Docker / container minimalista | `kali-linux-headless` |
| pentest rápido, só o básico | `kali-tools-top10` |
| Setup padrão com GUI | `kali-linux-default` |
| Lab de pentest completo | `kali-linux-large` |
| Offline / não quer faltar nada | `kali-linux-everything` |
| Só web testing | `kali-tools-web` |
| Só password cracking | `kali-tools-passwords` |
| Só wireless | `kali-tools-wireless` |
| Só forense | `kali-tools-forensics` |

---

## Comandos Úteis

```bash
# Verificar o que está instalado
apt list --installed | grep kali

# Ver dependências de um metapackage
apt-cache depends kali-linux-headless

# Listar todas as tools de um metapackage
apt-cache depends kali-tools-web

# Remover metapackage (não remove as tools)
sudo apt remove kali-linux-large

# Limpar dependências órfãs
sudo apt autoremove
```
