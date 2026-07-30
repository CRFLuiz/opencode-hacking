# Pentest Framework - Arquitetura de Agents

## Visão Geral

Este diretório contém a **arquitetura completa** para automação de pentest utilizando agents de IA. O sistema é composto por **7 documentos** que definem as regras, comportamentos e fluxos de trabalho para orchestrar um pentest completo.

---

## Objetivo

Criar um sistema de agents capaz de:
- Executar as 6 fases de um pentest de forma autônoma
- Coordenar múltiplos subagents especializados
- Gerenciar estado e progresso entre sessões
- Validar qualidade em cada etapa
- Gerar relatórios profissionais

---

## Estrutura do Sistema

```
┌─────────────────────────────────────────────────────────────┐
│                    ORCHESTRATOR (Fase 00)                   │
│  • Coordena todas as fases                                   │
│  • Gerencia subagents                                        │
│  • Valida resultados                                         │
│  • Reporta ao usuário                                        │
└─────────┬─────────┬─────────┬─────────┬─────────┬───────────┘
          │         │         │         │         │
          ▼         ▼         ▼         ▼         ▼
    ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐   ┌─────┐
    │ 01  │   │ 02  │   │ 03  │   │ 04  │   │ 05  │   │ 06  │
    │Recon│──▶│Enum │──▶│Vuln │──▶│Explo│──▶│Post │──▶│Rpt  │
    └─────┘   └─────┘   └─────┘   └─────┘   └─────┘   └─────┘
```

---

## Arquivos do Diretório

### `00-orchestrator.md` - Coordenador Principal

**Função:** Definir regras e comportamentos do agent orchestrator.

**Conteúdo:**
- Responsabilidades do orchestrator
- Estrutura de trabalho (diretórios, config.json, progress.json)
- Regras de execução (ordem, validação, contexto, background, erros)
- Ciclo de vida do subagent
- Métricas de validação por fase
- Protocolo de comunicação
- Tratamento de interrupções
- Geração de relatórios de progresso
- Regras de segurança
- Integração com ferramentas
- Checklists de inicialização e finalização
- Casos especiais
- Comandos do usuário
- Execução paralela
- Gerenciamento de contexto/token
- Tratamento de saídas grandes
- Procedimentos de rollback
- Resolução de conflitos
- Quality gates
- Timeout de subagents
- Versionamento de saídas
- Integração externa
- Gestão de múltiplos pentesters

**Uso:** Base para criar o prompt do agent orchestrator.

---

### `01-reconhecimento.md` - Fase 1: Reconhecimento

**Função:** Definir técnicas e ferramentas para coleta de informações sobre o alvo.

**Conteúdo:**
- O que é reconhecimento
- Tipos (passivo vs ativo)
- Checklist completo de tarefas
- Ferramentas populares detalhadas
- Ferramentas do Kali Linux com exemplos
- Exemplos avançados (Shodan, Censys)
- Reconhecimento de pessoas (Sherlock, LinkedIn, GitHub)
- Reconhecimento de rede interna
- Wordlists recomendadas
- Automação com scripts
- **Cloud Recon** (AWS, Azure, GCP)
- **Container Recon** (Docker, Kubernetes)
- **Mobile Recon** (Android, iOS)
- Métricas de sucesso
- Cenários reais
- Fases intermediárias (Wireless, Social Engineering, Fuzzing)
- Template de relatório

**Ferramentas Cobertas:**
- Nmap, Subfinder, Amass, theHarvester
- Maltego, Shodan, Censys
- Pacu, Prowler, Steampipe (Cloud)
- Docker Bench, Trivy, Falcos (Container)
- APKTool, Frida, MobSF (Mobile)

---

### `02-enumeração.md` - Fase 2: Enumeração

**Função:** Definir técnicas para mapeamento detalhado de serviços e recursos.

**Conteúdo:**
- O que é enumeração
- Diferenças do reconhecimento
- Enumeração web (diretórios, APIs, parâmetros)
- Enumeração de serviços (SMB, LDAP, SNMP, NFS)
- Enumeração de banco de dados
- Enumeração de email
- Enumeração de rede interna
- Enumeração de Active Directory
- **Cloud Enumeration** (AWS, Azure, GCP)
- **Container Enumeration** (Docker, Kubernetes)
- **Mobile Enumeration** (Android, iOS)
- Métricas de sucesso
- Cenários reais
- Fases intermediárias

**Ferramentas Cobertas:**
- Gobuster, Feroxbuster, ffuf, wfuzz
- Enum4linux, SMBClient, LDAPSearch
- Hydra, Medusa, Ncrack
- CrackMapExec, BloodHound

---

### `03-avaliação-de-vulnerabilidades.md` - Fase 3: Avaliação

**Função:** Definir técnicas para identificação e classificação de vulnerabilidades.

**Conteúdo:**
- O que é avaliação de vulnerabilidades
- Classificação por severidade (CVSS)
- Vulnerabilidades de aplicação web (OWASP Top 10)
- Vulnerabilidades de infraestrutura
- Vulnerabilidades de configuração
- Vulnerabilidades de SSL/TLS
- Vulnerabilidades de Active Directory
- **Cloud Vulnerability Testing** (AWS, Azure, GCP)
- **Container Vulnerability Testing** (Docker, Kubernetes)
- **Mobile Vulnerability Testing** (Android, iOS)
- Métricas de sucesso
- Cenários reais
- Fases intermediárias

**Ferramentas Cobertas:**
- Nessus, OpenVAS, Qualys
- Nikto, Nuclei, Arjun
- SQLMap, XSStrike
- SSLScan, TestSSL
- Trivy, Grype (Container)
- MobSF, Drozer (Mobile)

---

### `04-exploração.md` - Fase 4: Exploração

**Função:** Definir técnicas para exploração de vulnerabilidades identificadas.

**Conteúdo:**
- O que é exploração
- Ética e legalidade
- Exploração web (SQLi, XSS, RCE)
- Exploração de rede
- Exploração de credenciais
- Engenharia social
- Exploração wireless
- Client-side exploitation
- Frameworks de exploração (Metasploit, Cobalt Strike)
- Evasão de antivírus
- **Cloud Exploitation** (AWS, Azure, GCP)
- **Container Exploitation** (Docker, Kubernetes)
- **Mobile Exploitation** (Android, iOS)
- Métricas de sucesso
- Cenários reais
- Fases intermediárias

**Ferramentas Cobertas:**
- Metasploit, Cobalt Strike, Sliver, Mythic
- SQLMap, Commix, XSStrike
- Hydra, Medusa, Ncrack
- Aircrack-ng, Reaver
- Gophish, SET, Evilginx2
- Frida, Objection, r2frida

---

### `05-pós-exploração.md` - Fase 5: Pós-Exploração

**Função:** Definir técnicas para persistência, escalação e movimentação lateral.

**Conteúdo:**
- O que é pós-exploração
- Escalação de privilégios (Linux, Windows)
- Coleta de credenciais (Mimikatz, hashdump)
- Movimentação lateral
- Persistência
- Ocultação de atividades
- Anti-forensics
- Exfiltração de dados
- C2 Frameworks (Cobalt Strike, Sliver, Mythic)
- **Cloud Post-Exploitation** (AWS, Azure, GCP)
- **Container Post-Exploitation** (Docker, Kubernetes)
- **Mobile Post-Exploitation** (Android, iOS)
- Métricas de sucesso
- Cenários reais
- Fases intermediárias

**Ferramentas Cobertas:**
- Mimikatz, Impacket, BloodHound, CrackMapExec
- PEASS-ng (LinPEAS/WinPEAS)
- Cobalt Strike, Sliver, Mythic
- Pacu (AWS), ROADtools (Azure)
- Frida, Objection (Mobile)

---

### `06-relatório.md` - Fase 6: Relatório

**Função:** Definir estrutura e templates para relatórios de pentest.

**Conteúdo:**
- O que é relatório de pentest
- Diferença entre relatório executivo e técnico
- Ferramentas de geração de relatório
- **Relatório Executivo** (template completo)
- **Relatório Técnico** (template completo)
- **Relatório Cloud** (AWS, Azure, GCP)
- **Relatório Container** (Docker, Kubernetes)
- **Relatório Mobile** (Android, iOS)
- Apresentação de resultados
- Rastreamento de remediação
- Controle de versão
- Métricas de sucesso
- Melhores práticas

**Templates Incluídos:**
- Relatório executivo para diretoria
- Relatório técnico para equipe de segurança
- Templates específicos para cloud, container e mobile

---

## Fluxo de Trabalho

### 1. Inicialização
```
Usuário inicia engajamento
        ↓
Orchestrator lê config.json
        ↓
Orchestrator valida escopo
        ↓
Cria estrutura de diretórios
        ↓
Inicia logs
```

### 2. Execução das Fases
```
Fase 01 (Recon)
    ↓ [Quality Gate 01→02]
Fase 02 (Enum)
    ↓ [Quality Gate 02→03]
Fase 03 (Vuln)
    ↓ [Quality Gate 03→04]
Fase 04 (Exploit)
    ↓ [Quality Gate 04→05]
Fase 05 (Post-Exploit)
    ↓ [Quality Gate 05→06]
Fase 06 (Relatório)
```

### 3. Comunicação
```
Usuário ←→ Orchestrator ←→ Subagents
                ↓
          Arquivos de Progresso
                ↓
          Logs e Evidências
```

---

## Métricas de Sucesso

| Fase | Métrica Principal | Meta |
|------|-------------------|------|
| 01-Recon | Subdomínios encontrados | >90% dos existentes |
| 02-Enum | Serviços identificados | >95% dos expostos |
| 03-Vuln | Vulnerabilidades encontradas | 100% das existentes |
| 04-Exploit | Shells obtidos | 100% dos exploráveis |
| 05-Post | Escalações de privilégio | >80% dos alvos |
| 06-Report | Cobertura de vulnerabilidades | 100% documentadas |

---

## Tecnologias Suportadas

### Cloud
- **AWS**: EC2, S3, IAM, Lambda, RDS, CloudFormation
- **Azure**: Azure AD, Virtual Machines, Storage, Key Vault
- **GCP**: Compute Engine, Cloud Storage, IAM, GKE

### Containers
- **Docker**: Containers, Images, Volumes, Networks
- **Kubernetes**: Pods, Services, Secrets, RBAC

### Mobile
- **Android**: APK Analysis, Dynamic Analysis, Root Detection
- **iOS**: IPA Analysis, Keychain, Jailbreak Detection

---

## Como Usar

### Para Criar Prompts

1. **Orchestrator**: Use `00-orchestrator.md` como base
2. **Subagents**: Use o documento da fase correspondente (01-06)
3. **Combine**: Regras do orchestrator + Técnicas da fase

### Para Entender o Sistema

1. Comece pelo `README.md` (este arquivo)
2. Leia `00-orchestrator.md` para entender a coordenação
3. Leia cada fase (01-06) para entender as técnicas

### Para Implementar

1. Implemente o orchestrator baseado em `00-orchestrator.md`
2. Implemente cada subagent baseado no documento da fase
3. Implemente os protocolos de comunicação
4. Implemente os mecanismos de persistência

---

## Dependências

### Ferramentas Nmap
- Nmap, Massmap
- Subfinder, Amass, httpx

### Ferramentas Web
- Gobuster, ffuf, wfuzz
- SQLMap, XSStrike, Nikto

### Ferramentas de Explotação
- Metasploit, Cobalt Strike
- Frida, Objection

### Ferramentas Cloud
- AWS CLI, Azure CLI, gcloud
- Pacu, Prowler, ROADtools

### Ferramentas Container
- Docker, kubectl
- Trivy, Grype, Falcos

### Ferramentas Mobile
- APKTool, jadx
- MobSF, Drozer

---

## Notas Importantes

1. **Este projeto é uma arquitetura**, não implementação
2. **Prompts dos agents serão criados futuramente** baseados nestes documentos
3. **As regras são flexíveis** e podem ser adaptadas conforme necessário
4. **Segurança é prioridade** - sempre respeitar escopo e legalidade
5. **Validação é crucial** - nunca confiar cegamente em resultados automatizados

---

## Contato

Para dúvidas ou sugestões, consulte a equipe responsável pelo projeto.

---

## Versão

- **Versão Atual**: 1.0
- **Última Atualização**: 2024-01-20
- **Status**: Arquitetura Completa
