# Fase 6 - Relatório

## O que é
O relatório é a fase final do pentest, onde se **documentam todos os achados**, vulnerabilidades, evidências e recomendações de forma clara e objetiva. É o entregável principal para o cliente.

---

## Objetivos Principais
- **Documentar** todas as atividades realizadas
- **Comunicar** vulnerabilidades encontradas
- **Demonstrar** impacto das falhas
- **Fornecer** recomendações de remediação
- **Justificar** o investimento em segurança
- **Servir** como base para melhorias futuras

---

## Diferença entre Relatório Técnico e Executivo

| Aspecto | Relatório Executivo | Relatório Técnico |
|---------|--------------------|--------------------|
| **Público** | Diretoria, Gestores | Equipe Técnica |
| **Linguagem** | Simples, estratégica | Técnica, detalhada |
| **Foco** | Impacto de negócio | Detalhes técnicos |
| **Tamanho** | Resumido (5-10 páginas) | Completo (50-200+ páginas) |
| **Conteúdo** | Resumo, riscos, recomendações | Metodologia, evidências, PoC |

---

## O que fazer (Checklist)

### Preparação
- Revisar todas as fases anteriores
- Compilar todas as evidências
- Classificar vulnerabilidades por severidade
- Definir prioridades de remediação

### Relatório Executivo
- Resumo executivo
- Visão geral da segurança
- Principais riscos
- Recomendações estratégicas

### Relatório Técnico
- Metodologia utilizada
- Ferramentas utilizadas
- Detalhamento de cada vulnerabilidade
- Evidências (prints, logs, PoC)
- Passo a passo de exploração

### Anexos
- Resultados brutos de ferramentas
- Logs de atividades
- Código de exploits
- Referências

---

## Estrutura do Relatório

### 1. Sumário Executivo
```markdown
# Sumário Executivo

## Data
[DATA]

## Alvo
[NOME DO ALVO]

## Escopo
[ESCOPO DO TESTE]

## Período
[DATA INÍCIO] - [DATA FIM]

## Resultado Geral
[RESUMO DO RESULTADO]

## Classificação de Severidade
| Severidade | Quantidade | Status |
|------------|------------|--------|
| Crítica | [NÚMERO] | [STATUS] |
| Alta | [NÚMERO] | [STATUS] |
| Média | [NÚMERO] | [STATUS] |
| Baixa | [NÚMERO] | [STATUS] |

## Riscos Identificados
[RISCOS PRINCIPAIS]

## Recomendações Principais
[RECOMENDAÇÕES ESTRATÉGICAS]
```

### 2. Visão Geral da Segurança
```markdown
# Visão Geral da Segurança

## Score de Segurança
[SCORE]/100

## Classificação
[CLASSIFICAÇÃO]

## Gráfico de Severidade
[GRÁFICO]

## Comparação com Benchmarks
[BENCHMARKS]

## Tendências
[TENDÊNCIAS]
```

### 3. Metodologia
```markdown
# Metodologia

## Abordagem
[ABORDAGEM UTILIZADA]

## Fases Executadas
1. Reconhecimento
2. Enumeração
3. Avaliação de Vulnerabilidades
4. Exploração
5. Pós-Exploração

## Ferramentas Utilizadas
| Ferramenta | Versão | Uso |
|------------|--------|-----|
| Nmap | 7.92 | Port scanning |
| Nikto | 2.5.0 | Web scanning |
| SQLMap | 1.6 | SQL injection |
| Metasploit | 6.2 | Exploitation |
| Mimikatz | 2.2 | Credential dumping |

## Limitações
[LIMITAÇÕES DO TESTE]
```

### 4. Vulnerabilidades Encontradas
```markdown
# Vulnerabilidades Encontradas

## Resumo
| ID | Vulnerabilidade | Severidade | CVSS | CWE | Status |
|----|-----------------|------------|------|-----|--------|
| V001 | SQL Injection | Crítica | 10.0 | CWE-89 | Confirmada |
| V002 | XSS Refletido | Alta | 8.0 | CWE-79 | Confirmada |
| V003 | Configuração Incorreta | Média | 5.0 | CWE-693 | Confirmada |

## Detalhamento
### V001 - SQL Injection
- **CVE**: CVE-XXXX-XXXXX
- **CVSS**: 10.0 (Crítica)
- **CWE**: CWE-89
- **OWASP**: A03:2021 - Injection

#### Descrição
[DESCRIÇÃO DA VULNERABILIDADE]

#### Localização
[ONDE FOI ENCONTRADA]

#### Evidência
[EVIDÊNCIAS]

#### Passo a Passo de Exploração
1. [PASSO 1]
2. [PASSO 2]
3. [PASSO 3]

#### Impacto
[IMPACTO]

#### Recomendação
[RECOMENDAÇÃO]

#### Referências
[REFERÊNCIAS]
```

### 5. Evidências
```markdown
# Evidências

## Screenshots
### E001 - SQL Injection
![SQL Injection](screenshots/sql_injection.png)

### E002 - XSS
![XSS](screenshots/xss.png)

## Logs
### E003 - Nmap Scan
```
[CONTEÚDO DO LOG]
```

### E004 - SQLMap Output
```
[CONTEÚDO DO LOG]
```

## Código de Exploits
### E005 - Exploit SQL Injection
```python
[ CÓDIGO DO EXPLOIT]
```
```

### 6. Análise de Risco
```markdown
# Análise de Risco

## Matriz de Risco
| Probabilidade | Impacto | Risco |
|---------------|---------|-------|
| Alta | Alto | Crítico |
| Alta | Médio | Alto |
| Média | Alto | Alto |
| Média | Médio | Médio |
| Baixo | Médio | Baixo |

## Riscos Identificados
### R001 - Acesso Não Autorizado
- **Probabilidade**: Alta
- **Impacto**: Alto
- **Risco**: Crítico
- **Descrição**: [DESCRIÇÃO]

### R002 - Vazamento de Dados
- **Probabilidade**: Média
- **Impacto**: Alto
- **Risco**: Alto
- **Descrição**: [DESCRIÇÃO]
```

### 7. Recomendações
```markdown
# Recomendações

## Imediatas (0-7 dias)
### R001 - Corrigir SQL Injection
- **Vulnerabilidade**: V001
- **Ação**: [AÇÃO]
- **Responsável**: [RESPONSÁVEL]
- **Prazo**: [PRAZO]

### R002 - Corrigir XSS
- **Vulnerabilidade**: V002
- **Ação**: [AÇÃO]
- **Responsável**: [RESPONSÁVEL]
- **Prazo**: [PRAZO]

## Curto Prazo (7-30 dias)
### R003 - Atualizar Software
- **Vulnerabilidade**: V003
- **Ação**: [AÇÃO]
- **Responsável**: [RESPONSÁVEL]
- **Prazo**: [PRAZO]

## Médio Prazo (30-90 dias)
### R004 - Implementar WAF
- **Ação**: [AÇÃO]
- **Responsável**: [RESPONSÁVEL]
- **Prazo**: [PRAZO]

## Longo Prazo (90+ dias)
### R005 - Programa de Segurança
- **Ação**: [AÇÃO]
- **Responsável**: [RESPONSÁVEL]
- **Prazo**: [PRAZO]
```

### 8. Conclusão
```markdown
# Conclusão

## Resumo
[RESUMO]

## Principais Achados
[ACHADOS PRINCIPAIS]

## Impacto
[IMPACTO]

## Próximos Passos
[PRÓXIMOS PASSOS]
```

### 9. Anexos
```markdown
# Anexos

## Anexo A - Resultados Brutos
- [ARQUIVO 1]
- [ARQUIVO 2]

## Anexo B - Logs
- [ARQUIVO 1]
- [ARQUIVO 2]

## Anexo C - Referências
- [REFERÊNCIA 1]
- [REFERÊNCIA 2]

## Anexo D - Glossário
- [TERM0 1]
- [TERM0 2]
```

---

## Template de Relatório Completo

### Relatório Executivo
```markdown
# Relatório Executivo - Teste de Segurança

## Sumário Executivo
**Data**: [DATA]
**Alvo**: [NOME DO ALVO]
**Período**: [DATA INÍCIO] - [DATA FIM]
**Classificação**: [CONFIDENCIAL]

## Visão Geral
Este relatório apresenta os resultados do teste de segurança realizado em [DATA] no ambiente [NOME DO AMBIENTE]. O teste foi conduzido seguindo metodologias padrão da indústria e identificou [NÚMERO] vulnerabilidades, sendo [NÚMERO] de severidade crítica.

## Classificação de Severidade
| Severidade | Quantidade | Percentual |
|------------|------------|------------|
| Crítica | [NÚMERO] | [PERCENTUAL]% |
| Alta | [NÚMERO] | [PERCENTUAL]% |
| Média | [NÚMERO] | [PERCENTUAL]% |
| Baixa | [NÚMERO] | [PERCENTUAL]% |

## Principais Riscos
1. **[RISCO 1]**: [DESCRIÇÃO]
2. **[RISCO 2]**: [DESCRIÇÃO]
3. **[RISCO 3]**: [DESCRIÇÃO]

## Recomendações Estratégicas
1. **Imediato**: [RECOMENDAÇÃO]
2. **Curto prazo**: [RECOMENDAÇÃO]
3. **Médio prazo**: [RECOMENDAÇÃO]

## Conclusão
O teste de segurança revelou vulnerabilidades significativas que requerem ação imediata. A implementação das recomendações reduzirá drasticamente o risco de exploração.
```

### Relatório Técnico
```markdown
# Relatório Técnico - Teste de Segurança

## 1. Introdução
### 1.1 Objetivo
[OBJETIVO DO TESTE]

### 1.2 Escopo
[ESCOPO DO TESTE]

### 1.3 Metodologia
[METODOLOGIA UTILIZADA]

### 1.4 Limitações
[LIMITAÇÕES DO TESTE]

## 2. Execução
### 2.1 Fases
1. Reconhecimento
2. Enumeração
3. Avaliação de Vulnerabilidades
4. Exploração
5. Pós-Exploração

### 2.2 Ferramentas
| Ferramenta | Versão | Uso |
|------------|--------|-----|
| Nmap | 7.92 | Port scanning |
| Nikto | 2.5.0 | Web scanning |
| SQLMap | 1.6 | SQL injection |
| Metasploit | 6.2 | Exploitation |
| Mimikatz | 2.2 | Credential dumping |

## 3. Vulnerabilidades
### 3.1 V001 - SQL Injection
- **CVE**: CVE-XXXX-XXXXX
- **CVSS**: 10.0 (Crítica)
- **CWE**: CWE-89
- **OWASP**: A03:2021

#### Descrição
[DESCRIÇÃO DETALHADA]

#### Localização
[LOCALIZAÇÃO EXATA]

#### Evidência
[EVIDÊNCIAS COMPLETAS]

#### Passo a Passo
1. [PASSO 1]
2. [PASSO 2]
3. [PASSO 3]

#### Impacto
[IMPACTO DETALHADO]

#### Recomendação
[RECOMENDAÇÃO DETALHADA]

#### Referências
[REFERÊNCIAS]

### 3.2 V002 - XSS Refletido
[MESMA ESTRUTURA]

## 4. Análise de Risco
### 4.1 Matriz de Risco
[MATRIZ]

### 4.2 Riscos Identificados
[RISCOS]

## 5. Recomendações
### 5.1 Imediatas
[RECOMENDAÇÕES]

### 5.2 Curto Prazo
[RECOMENDAÇÕES]

### 5.3 Médio Prazo
[RECOMENDAÇÕES]

### 5.4 Longo Prazo
[RECOMENDAÇÕES]

## 6. Conclusão
[CONCLUSÃO]

## 7. Anexos
### 7.1 Resultados Brutos
[RESULTADOS]

### 7.2 Logs
[LOGS]

### 7.3 Referências
[REFERÊNCIAS]

### 7.4 Glossário
[GLOSSÁRIO]
```

---

## Classificação de Severidade

### CVSS (Common Vulnerability Scoring System)
| Severidade | Score | Descrição | Exemplo |
|------------|-------|-----------|---------|
| **Crítica** | 9.0-10.0 | Exploração remota, sem autenticação | RCE, SQL Injection |
| **Alta** | 7.0-8.9 | Requer poucas condições | XSS, CSRF |
| **Média** | 4.0-6.9 | Requer condições específicas | Info Disclosure |
| **Baixa** | 0.1-3.9 | Difícil de explorar | Clickjacking |
| **Informativa** | 0.0 | Sem impacto | Best Practice |

### CWE (Common Weakness Enumeration)
| CWE | Descrição | Severidade |
|-----|-----------|------------|
| CWE-79 | Cross-site Scripting (XSS) | Alta |
| CWE-89 | SQL Injection | Crítica |
| CWE-22 | Path Traversal | Crítica |
| CWE-287 | Improper Authentication | Alta |
| CWE-798 | Use of Hard-coded Credentials | Crítica |

### OWASP Top 10 (2021)
| OWASP | Descrição |
|-------|-----------|
| A01:2021 | Broken Access Control |
| A02:2021 | Cryptographic Failures |
| A03:2021 | Injection |
| A04:2021 | Insecure Design |
| A05:2021 | Security Misconfiguration |
| A06:2021 | Vulnerable and Outdated Components |
| A07:2021 | Identification and Authentication Failures |
| A08:2021 | Software and Data Integrity Failures |
| A09:2021 | Security Logging and Monitoring Failures |
| A10:2021 | Server-Side Request Forgery (SSRF) |

---

## Melhores Práticas para Relatórios

### Formatação
1. **Padronizar** fontes e tamanhos
2. **Usar** headers e footers
3. **Incluir** numeração de páginas
4. **Adicionar** sumário
5. **Usar** tabelas e gráficos
6. **Incluir** screenshots claros

### Conteúdo
1. **Ser** claro e objetivo
2. **Evitar** jargão desnecessário
3. **Incluir** evidências suficientes
4. **Fornecer** recomendações práticas
5. **Classificar** vulnerabilidades corretamente
6. **Priorizar** remediação

### Segurança do Relatório
1. **Classificar** como confidencial
2. **Criptografar** o documento
3. **Limitar** acesso
4. **Controlar** distribuição
5. **Manter** registro de acesso

---

## Ferramentas de Geração de Relatórios

### Dradis
```bash
# Instalar
git clone https://github.com/Dradis/dradis-ce.git
cd dradis-ce
bundle install
bundle exec rails server

# Acessar
# http://localhost:3000

# Usar
# 1. Criar novo projeto
# 2. Importar resultados de ferramentas
# 3. Adicionar evidências
# 4. Gerar relatório
```

### Faraday
```bash
# Instalar
git clone https://github.com/infobyte/faraday.git
cd faraday
docker-compose up -d

# Acessar
# http://localhost:8080

# Usar
# 1. Criar novo workspace
# 2. Importar resultados
# 3. Adicionar host/service/vulnerability
# 4. Gerar relatório
```

### PlexTrac
```bash
# Acessar
# https://app.plextrac.com

# Usar
# 1. Criar novo assessment
# 2. Importar findings
# 3. Adicionar evidências
# 4. Gerar relatório
```

### Ghostwriter
```bash
# Instalar
git clone https://github.com/GhostManager/Ghostwriter.git
cd Ghostwriter
docker-compose up -d

# Acessar
# http://localhost:8000

# Usar
# 1. Criar novo projeto
# 2. Adicionar findings
# 3. Adicionar evidências
# 4. Gerar relatório Word
```

### Ferramentas CLI
```bash
# Pandoc (conversão de formatos)
pandoc relatório.md -o relatório.pdf

# WeasyPrint (HTML para PDF)
weasyprint relatório.html relatório.pdf

# wkhtmltopdf (HTML para PDF)
wkhtmltopdf relatório.html relatório.pdf
```

---

## Templates por Tipo de Teste

### Pentest Web
```markdown
# Relatório de Pentest Web

## 1. Resumo Executivo
- Data: [DATA]
- Alvo: [URL]
- Tecnologias: [TECNOLOGIAS]
- Vulnerabilidades: [NÚMERO]

## 2. Tecnologias Identificadas
| Tecnologia | Versão | Status |
|------------|--------|--------|
| [TECH] | [VER] | [STATUS] |

## 3. Vulnerabilidades Web
### 3.1 Injection
| Vulnerabilidade | Endpoint | Método | Severidade |
|-----------------|----------|--------|------------|
| SQL Injection | /page?id= | GET | Crítica |

## 4. Configurações Incorretas
| Configuração | Local | Impacto |
|--------------|-------|---------|
| [CONFIG] | [LOCAL] | [IMPACTO] |

## 5. Recomendações Web
### 5.1 Imediatas
- [RECOMENDAÇÃO]

### 5.2 Curto Prazo
- [RECOMENDAÇÃO]
```

### Pentest de Rede
```markdown
# Relatório de Pentest de Rede

## 1. Resumo Executivo
- Data: [DATA]
- Alvo: [REDE]
- Hosts: [NÚMERO]
- Vulnerabilidades: [NÚMERO]

## 2. Topologia de Rede
[DESCRIÇÃO DA TOPOLOGIA]

## 3. Hosts Encontrados
| Host | IP | SO | Serviços |
|------|-----|-----|----------|
| [HOST] | [IP] | [SO] | [SERVIÇOS] |

## 4. Vulnerabilidades de Rede
### 4.1 Serviços Críticos
| Serviço | Host | Porta | Vulnerabilidade |
|---------|------|-------|-----------------|
| [SERVIÇO] | [HOST] | [PORTA] | [VULN] |

## 5. Recomendações de Rede
### 5.1 Imediatas
- [RECOMENDAÇÃO]
```

### Pentest de Aplicação Móvel
```markdown
# Relatório de Pentest de Aplicação Móvel

## 1. Resumo Executivo
- Data: [DATA]
- Aplicativo: [NOME]
- Plataforma: [iOS/Android]
- Vulnerabilidades: [NÚMERO]

## 2. Análise Estática
| Encontrado | Localização | Severidade |
|------------|-------------|------------|
| [ENCONTRADO] | [LOCAL] | [SEVERIDADE] |

## 3. Análise Dinâmica
| Encontrado | Endpoint | Método | Severidade |
|------------|----------|--------|------------|
| [ENCONTRADO] | [ENDPOINT] | [MÉTODO] | [SEVERIDADE] |

## 4. Recomendações Móveis
### 4.1 Imediatas
- [RECOMENDAÇÃO]
```

### Pentest de Infraestrutura
```markdown
# Relatório de Pentest de Infraestrutura

## 1. Resumo Executivo
- Data: [DATA]
- Alvo: [INFRAESTRUTURA]
- Componentes: [NÚMERO]
- Vulnerabilidades: [NÚMERO]

## 2. Componentes
| Componente | Tipo | Versão | Status |
|------------|------|--------|--------|
| [COMP] | [TIPO] | [VER] | [STATUS] |

## 3. Vulnerabilidades de Infraestrutura
### 3.1 Cloud
| Serviço | Configuração | Impacto |
|---------|--------------|---------|
| [SERVIÇO] | [CONFIG] | [IMPACTO] |

## 4. Recomendações de Infraestrutura
### 4.1 Imediatas
- [RECOMENDAÇÃO]
```

---

## Dicas de Apresentação

### Para Diretoria
1. **Focar** em impacto de negócio
2. **Usar** linguagem simples
3. **Mostrar** riscos financeiros
4. **Fornecer** recomendações estratégicas
5. **Destacar** prioridades

### Para Equipe Técnica
1. **Ser** detalhado e preciso
2. **Incluir** evidências técnicas
3. **Fornecer** passo a passo
4. **Mostrar** código de exploits
5. **Detalhar** remediação

### Apresentação Visual
1. **Usar** gráficos de barras para severidade
2. **Usar** gráficos de pizza para distribuição
3. **Usar** tabelas para detalhes
4. **Incluir** screenshots claros
5. **Usar** cores consistentes

---

## Acompanhamento de Remediação

### Tracking de Remediação
```markdown
# Tracking de Remediação

## Status
| ID | Vulnerabilidade | Responsável | Prazo | Status |
|----|-----------------|-------------|-------|--------|
| V001 | SQL Injection | [NOME] | [DATA] | [STATUS] |

## Status Possíveis
- **Pendente**: Não iniciado
- **Em Progresso**: Em andamento
- **Concluído**: Remediado
- **Verificado**: Re-testado
- **Reaberto**: Reaberto após verificação
```

### Re-teste
```markdown
# Re-teste

## Procedimento
1. Revisar remediação
2. Re-testar vulnerabilidade
3. Documentar resultado
4. Atualizar status

## Template
### V001 - SQL Injection
- **Data do Re-teste**: [DATA]
- **Teste Realizado**: [DESCRIÇÃO]
- **Resultado**: [RESOLUÇÃO/REABERTO]
- **Observações**: [OBSERVAÇÕES]
```

---

## Versionamento de Relatórios

### Controle de Versão
```markdown
# Controle de Versão

## Versão 1.0
- **Data**: [DATA]
- **Autor**: [NOME]
- **Alterações**: Versão inicial

## Versão 1.1
- **Data**: [DATA]
- **Autor**: [NOME]
- **Alterações**: Correções de formatação

## Versão 2.0
- **Data**: [DATA]
- **Autor**: [NOME]
- **Alterações**: Adição de novas vulnerabilidades
```

### Nomenclatura
```
relatorio_pentest_[CLIENTE]_v[VERSÃO]_[DATA].pdf
exemplo: relatorio_pentest_empresaABC_v1.0_2024-01-15.pdf
```

---

## Mais Exemplos de Vulnerabilidades

### SQL Injection
```markdown
### V001 - SQL Injection
- **CVE**: CVE-2024-XXXXX
- **CVSS**: 10.0 (Crítica)
- **CWE**: CWE-89
- **OWASP**: A03:2021

#### Descrição
A aplicação web é vulnerável a SQL Injection no parâmetro "id" da página /users.php. Isso permite que um atacante execute comandos SQL arbitrários no banco de dados.

#### Localização
- **Endpoint**: GET /users.php?id=1
- **Parâmetro**: id
- **Método**: GET

#### Evidência
```
$ sqlmap -u "http://target.com/users.php?id=1" --dbs
[INFO] testing connection to the target URL
[INFO] testing 'AND boolean-based blind - WHERE or HAVING clause'
[INFO] testing 'MySQL >= 5.0.12 AND time-based blind'
[INFO] the back-end DBMS is MySQL
back-end DBMS: MySQL >= 5.0.12
[INFO] fetching database names
available databases [5]:
[*] information_schema
[*] mysql
[*] target_db
[*] test
[*] users
```

#### Passo a Passo de Exploração
1. Acessar http://target.com/users.php?id=1
2. Inserir payload: ' OR 1=1--
3. Observar que todos os usuários são exibidos
4. Usar sqlmap para automatizar: sqlmap -u "http://target.com/users.php?id=1" --dbs

#### Impacto
- Acesso não autorizado a dados sensíveis
- Possibilidade de modificação de dados
- Possibilidade de execução de comandos no servidor

#### Recomendação
- Usar prepared statements
- Validar e sanitizar entradas
- Implementar WAF
- Princípio do menor privilégio no banco de dados
```

### XSS Refletido
```markdown
### V002 - XSS Refletido
- **CVE**: CVE-2024-XXXXX
- **CVSS**: 8.0 (Alta)
- **CWE**: CWE-79
- **OWASP**: A03:2021

#### Descrição
A aplicação web é vulnerável a XSS Refletido no parâmetro "q" da página de busca. Isso permite que um atacante execute scripts JavaScript no navegador da vítima.

#### Localização
- **Endpoint**: GET /search?q=test
- **Parâmetro**: q
- **Método**: GET

#### Evidência
```
$ curl "http://target.com/search?q=<script>alert(1)</script>"
<html>
<body>
<h1>Resultados para: <script>alert(1)</script></h1>
</body>
</html>
```

#### Passo a Passo de Exploração
1. Acessar http://target.com/search?q=test
2. Inserir payload: <script>alert(1)</script>
3. Observar que o script é executado
4. Criar URL maliciosa para enviar à vítima

#### Impacto
- Roubo de cookies de sessão
- Phishing
- Deface do site
- Roubo de credenciais

#### Recomendação
- Implementar Content Security Policy (CSP)
- Usar encoding de saída
- Validar entradas
- Usar HttpOnly cookies
```

---

## Entrega do Relatório

### Métodos de Entrega
1. **Criptografia**: Usar GPG/PGP para criptografar
2. **Transferência Segura**: Usar SCP/SFTP
3. **Plataforma Segura**: Usar portal seguro
4. **Assinatura Digital**: Assinar o documento

### Procedimento
1. Criptografar relatório
2. Enviar para contato designado
3. Confirmar recebimento
4. Solicitar confidencialidade
5. Documentar entrega

---

## Atividades Pós-Relatório

### Follow-up
1. **Reunião de apresentação**: Apresentar achados
2. **Q&A**: Responder perguntas
3. **Revisão técnica**: Detalhar com equipe
4. **Planejamento de remediação**: Definir ações

### Re-teste
1. **Agendar re-teste**: Definir data
2. **Executar re-teste**: Verificar remediação
3. **Atualizar relatório**: Documentar resultados
4. **Fechar assessment**: Finalizar ciclo

### Melhoria Contínua
1. **Lições aprendidas**: Documentar melhorias
2. **Atualizar metodologia**: Incorporar aprendizados
3. **Treinar equipe**: Compartilhar conhecimento
4. **Atualizar ferramentas**: Manter atualizado

---

## Considerações Legais
- **Confidencialidade**: Manter sigilo sobre o relatório
- **Propriedade**: Definir propriedade intelectual
- **Uso**: Restringir uso apenas para fins autorizados
- **Distribuição**: Controlar distribuição
- **Retenção**: Definir política de retenção

---

## Melhores Práticas
1. **Documentar tudo** desde o início
2. **Ser preciso** nas informações
3. **Incluir evidências** suficientes
4. **Classificar** corretamente vulnerabilidades
5. **Priorizar** remediação
6. **Fornecer** recomendações práticas
7. **Manter** sigilo
8. **Revisar** antes de enviar
9. **Formatar** adequadamente
10. **Entregar** no prazo

---

## Exemplo de Fluxo Completo

```bash
# 1. Compilar resultados
# Revisar todas as fases anteriores
# Compilar evidências

# 2. Classificar vulnerabilidades
# Definir severidade
# Classificar por CWE/OWASP

# 3. Criar relatório executivo
# Resumo executivo
# Visão geral
# Recomendações estratégicas

# 4. Criar relatório técnico
# Metodologia
# Detalhamento de vulnerabilidades
# Evidências

# 5. Criar anexos
# Resultados brutos
# Logs
# Referências

# 6. Revisar
# Revisão técnica
# Revisão de formatação
# Revisão de segurança

# 7. Entregar
# Criptografar
# Enviar
# Documentar entrega
```

---

## 12. Cloud Reporting (AWS, Azure, GCP)

### 12.1 AWS Reporting

#### 12.1.1 Ferramentas AWS

- **AWS Security Hub** - Hub de segurança
- **AWS Config** - Gerenciamento de conformidade
- **AWS CloudTrail** - Logs de auditoria
- **Amazon Inspector** - Avaliação de segurança

#### 12.1.2 Técnicas AWS

```bash
# Gerar relatório Security Hub
aws securityhub get-findings --filters '{"ResourceType": [{"Value": "AwsEc2Instance", "Comparison": "EQUALS"}]}'

# Exportar Config
aws configservice get-compliance-details-by-config-rule --config-rule-name rule-name

# Exportar CloudTrail
aws cloudtrail lookup-events --lookup-attributes AttributeKey=EventName,AttributeValue=ConsoleLogin

# Gerar relatório Inspector
inspector2 list-findings --report-attributes-file report-attributes.json
```

### 12.2 Azure Reporting

#### 12.2.1 Ferramentas Azure

- **Azure Security Center** - Centro de segurança
- **Azure Sentinel** - SIEM em nuvem
- **Azure Monitor** - Monitoramento
- **Azure Policy** - Gerenciamento de conformidade

#### 12.2.2 Técnicas Azure

```bash
# Exportar Security Center
az security sub-assessment list --assessed-resource-id resource-id --assessment-name assessment-name

# Exportar Sentinel
az monitor log-analytics query --workspace workspace-id --analytics-query "SecurityEvent | take 100"

# Exportar Policy
az policy assignment list

# Gerar relatório
az security alert show --alert-name alert-name --resource-group resource-group
```

### 12.3 GCP Reporting

#### 12.3.1 Ferramentas GCP

- **Security Command Center** - Centro de segurança
- **Cloud Logging** - Logs gerenciados
- **Cloud Monitoring** - Monitoramento
- **Forseti Security** - Auditoria de conformidade

#### 12.3.2 Técnicas GCP

```bash
# Exportar Security Command Center
gcloud scc findings list organizations/ORG_ID

# Exportar Cloud Logging
gcloud logging read "resource.type=gce_instance" --limit 100

# Exportar Forseti
forseti inventory get --inventory-index-id id

# Gerar relatório
gcloud compute instances list --format=json
```

## 13. Container Reporting (Docker, Kubernetes)

### 13.1 Docker Reporting

#### 13.1.1 Ferramentas Docker

- **Docker Bench** - Relatório de segurança
- **Trivy** - Relatório de vulnerabilidades
- **Grype** - Relatório de vulnerabilidades
- **Syft** - SBOM (Software Bill of Materials)

#### 13.1.2 Técnicas Docker

```bash
# Docker Bench Report
docker-bench-security -l /tmp/docker-bench.log

# Trivy Report
trivy image --format json --output report.json image-name

# Grype Report
grype image-name -o json > report.json

# Syft SBOM
syft image-name -o json > sbom.json

# Compilar relatório
cat report.json | jq '.Results[].Vulnerabilities[] | select(.Severity=="HIGH")'
```

### 13.2 Kubernetes Reporting

#### 13.2.1 Ferramentas Kubernetes

- **kube-bench** - Relatório de CIS Benchmark
- **Polaris** - Relatório de conformidade
- **Starboard** - Relatório de segurança
- **Kube-hunter** - Relatório de vulnerabilidades

#### 13.2.2 Técnicas Kubernetes

```bash
# kube-bench Report
kube-bench run --json > report.json

# Polaris Report
polaris audit --format json > report.json

# Starboard Report
starboard kube-bench run -o json > report.json

# Kube-hunter Report
kube-hunter --report json > report.json

# Compilar relatório
cat report.json | jq '.report.results[] | select(.severity=="high")'
```

## 14. Mobile Reporting (iOS/Android)

### 14.1 Android Reporting

#### 14.1.1 Ferramentas Android

- **MobSF** - Relatório de segurança
- **Drozer** - Relatório de testes
- **Frida** - Logs de instrumentação
- **APKTool** - Análise estática

#### 14.1.2 Técnicas Android

```bash
# MobSF Report
python manage.py createsuperuser
# Upload do APK e gerar relatório via interface web

# Drozer Report
drozer console connect -c "run app.package.info -a com.package.name" > report.txt

# Frida Report
frida -U -l hook.js com.package.name -o report.log

# APKTool Analysis
apktool d app.apk
cat AndroidManifest.xml | grep -i permission

# Compilar relatório
echo "=== Vulnerabilidades Encontradas ===" > report.md
echo "1. Backup habilitado" >> report.md
echo "2. Permissões perigosas" >> report.md
echo "3. Root detection bypass possível" >> report.md
```

### 14.2 iOS Reporting

#### 14.2.1 Ferramentas iOS

- **MobSF** - Relatório de segurança
- **Frida** - Logs de instrumentação
- **keychain-dumper** - Relatório de keychain
- **Objection** - Logs de exploração

#### 14.2.2 Técnicas iOS

```bash
# MobSF Report
# Upload do IPA e gerar relatório via interface web

# Frida Report
frida -U -l hook.js com.package.name -o report.log

# keychain-dumper Report
keychain-dumper -a > keychain_report.txt

# Objection Report
objection -g com.package.name explore -c "ios hooking list classes" > classes.txt

# Compilar relatório
echo "=== Vulnerabilidades Encontradas ===" > report.md
echo "1. Dados sensíveis no keychain" >> report.md
echo "2. SSL pinning bypass possível" >> report.md
echo "3. Jailbreak detection bypass" >> report.md
```

## 15. Template de Relatório Cloud/Container/Mobile

```markdown
# Relatório de Pentest - Cloud/Container/Mobile

## 1. Resumo Executivo
- **Data**: [DATA]
- **Escopo**: [ESCOPO]
- **Plataformas**: [AWS/Azure/GCP/Docker/Kubernetes/Android/iOS]
- **Vulnerabilidades**: [NÚMERO]

## 2. Metodologia
- [DESCRIÇÃO DA METODOLOGIA]

## 3. Vulnerabilidades Encontradas

### 3.1 Cloud (AWS/Azure/GCP)
| Severidade | Vulnerabilidade | Serviço | Status |
|------------|-----------------|---------|--------|
| Alta | [VULN] | [SERVIÇO] | [STATUS] |
| Média | [VULN] | [SERVIÇO] | [STATUS] |

### 3.2 Containers (Docker/Kubernetes)
| Severidade | Vulnerabilidade | Componente | Status |
|------------|-----------------|------------|--------|
| Alta | [VULN] | [COMPONENTE] | [STATUS] |
| Média | [VULN] | [COMPONENTE] | [STATUS] |

### 3.3 Mobile (Android/iOS)
| Severidade | Vulnerabilidade | App | Status |
|------------|-----------------|-----|--------|
| Alta | [VULN] | [APP] | [STATUS] |
| Média | [VULN] | [APP] | [STATUS] |

## 4. Recomendações
- [RECOMENDAÇÕES]

## 5. Anexos
- [EVIDÊNCIAS]
```

---

## 16. Métricas de Sucesso do Relatório

### 16.1 Métricas Quantitativas

| Métrica | Meta | Descrição |
|---------|------|-----------|
| Cobertura de vulnerabilidades | 100% | Todas as encontradas documentadas |
| Evidências por vulnerabilidade | >3 por vuln | Provas concretas |
| Tempo de entrega | <5 dias úteis | Prazo contratual |
| Aprovação na revisão | 100% | Sem erros técnicos |
| Satisfação do cliente | >90% | Feedback positivo |

### 16.2 Métricas Qualitativas

| Métrica | Critério |
|---------|----------|
| Clareza do relatório | Linguagem acessível |
| Precisão técnica | Dados verificados |
| Açãoabilidade | Recomendações específicas |
| Formatação | Profissional e padronizada |

### 16.3 Indicadores de Problema

| Indicador | Status | Ação |
|-----------|--------|------|
| Relatório confuso | Crítico | Revisar estrutura |
| Falta de evidências | Alto | Adicionar mais provas |
| Recomendações vagas | Médio | Tornar específicas |
| Formatação inadequada | Baixo | Padronizar |

---

## 17. Distinção Executivo vs Técnico

### 17.1 Relatório Executivo

#### Público-alvo
- Diretoria (CEO, CTO, CFO)
- Gerentes de TI
- Comitê de segurança
- Investidores (se aplicável)

#### Conteúdo
- **Resumo Executivo** (1-2 páginas)
  - Visão geral do pentest
  - Número de vulnerabilidades por severidade
  - Impacto no negócio
  - Recomendações estratégicas

- **Análise de Risco** (1 página)
  - Matriz de risco organizacional
  - Ativos mais expostos
  - Potencial impacto financeiro

- **Recomendações Estratégicas** (1-2 páginas)
  - Investimentos prioritários
  - Mudanças de processos
  - Treinamentos necessários

#### Formato
- Máximo 5-10 páginas
- Linguagem não-técnica
- Gráficos e tabelas simples
- Executive summary no início

### 17.2 Relatório Técnico

#### Público-alvo
- Equipe de segurança
- Desenvolvedores
- Administradores de sistema
- Equipe de TI

#### Conteúdo
- **Detalhamento de Vulnerabilidades** (ilimitado)
  - CWE/OWASP mapping
  - CVSS score detalhado
  - Passo a passo de exploração
  - Evidências (prints, logs)

- **Metodologia** (2-3 páginas)
  - Ferramentas utilizadas
  - Técnicas aplicadas
  - Escopo detalhado

- **Remediação Técnica** (por vulnerabilidade)
  - Código de correção
  - Configurações sugeridas
  - Patches necessários

- **Anexos Técnicos**
  - Resultados brutos de ferramentas
  - Scripts utilizados
  - Logs completos

#### Formato
- Sem limite de páginas
- Linguagem técnica específica
- Screenshots detalhados
- Referências CWE/OWASP/CVE

---

## 18. Template de Relatório Executivo

```markdown
# Relatório Executivo - Pentest

## Data: [DATA]
## Cliente: [CLIENTE]
## Escopo: [ESCOPO]

## Resumo Executivo

### Visão Geral
[PARÁGRAFO RESUMINDO O PENTESE E SEUS RESULTADOS]

### Números Importantes
| Métrica | Valor |
|---------|-------|
| Total de vulnerabilidades | [NÚMERO] |
| Críticas | [NÚMERO] |
| Altas | [NÚMERO] |
| Médias | [NÚMERO] |
| Baixas | [NÚMERO] |

### Impacto no Negócio
[DESCRIÇÃO DO IMPACTO POTENCIAL]

## Análise de Risco

### Ativos Mais Expostos
1. [ATIVO 1] - [IMPACTO]
2. [ATIVO 2] - [IMPACTO]
3. [ATIVO 3] - [IMPACTO]

### Potencial Financeiro
- Prejuízo estimado: [VALOR]
- Custo de remediação: [VALOR]
- ROI da remediação: [CÁLCULO]

## Recomendações Estratégicas

### Prioridade 1 (Imediato - 30 dias)
- [RECOMENDAÇÃO 1]
- [RECOMENDAÇÃO 2]

### Prioridade 2 (Curto prazo - 90 dias)
- [RECOMENDAÇÃO 3]
- [RECOMENDAÇÃO 4]

### Prioridade 3 (Médio prazo - 6 meses)
- [RECOMENDAÇÃO 5]
- [RECOMENDAÇÃO 6]

## Conclusão
[PARÁGRAFO DE CONCLUSÃO]
```

---

## 19. Template de Relatório Técnico

```markdown
# Relatório Técnico - Pentest

## Data: [DATA]
## Cliente: [CLIENTE]
## Escopo: [ESCOPO]
## Pentester: [NOME]

## 1. Metodologia

### 1.1 Ferramentas Utilizadas
| Ferramenta | Versão | Uso |
|------------|--------|-----|
| Nmap | [VERSÃO] | Port scanning |
| Metasploit | [VERSÃO] | Exploitation |
| Burp Suite | [VERSÃO] | Web testing |

### 1.2 Técnicas Aplicadas
- [TÉCNICA 1]
- [TÉCNICA 2]
- [TÉCNICA 3]

## 2. Vulnerabilidades Encontradas

### 2.1 [VULNERABILIDADE 1]

#### Severidade: Crítica
#### CVSS: 9.8
#### CWE: CWE-89
#### OWASP: A03:2021 - Injection

#### Descrição
[DESCRIÇÃO DETALHADA DA VULNERABILIDADE]

#### Localização
- URL: http://target.com/page?id=1
- Parâmetro: id
- Método: GET

#### Evidência
```bash
# Comando utilizado
sqlmap -u "http://target.com/page?id=1" --batch

# Resultado
[OUTPUT DO COMANDO]
```

#### Screenshots
[SCREENSHOTS DA EXPLORAÇÃO]

#### Impacto
[IMPACTO TÉCNICO E DE NEGÓCIO]

#### Remediação
[CÓDIGO DE CORREÇÃO OU CONFIGURAÇÃO]

#### Referências
- https://cwe.mitre.org/data/definitions/89.html
- https://owasp.org/Top10/A03_2021-Injection/

---

### 2.2 [VULNERABILIDADE 2]
[SEGUINDO MESMO PADRÃO]

## 3. Resumo de Vulnerabilidades

| ID | Vulnerabilidade | Severidade | CVSS | Status |
|----|-----------------|------------|------|--------|
| 1 | SQL Injection | Crítica | 9.8 | Aberta |
| 2 | XSS Refletido | Alta | 7.5 | Aberta |
| 3 | CSRF | Média | 5.4 | Aberta |

## 4. Anexos

### 4.1 Resultados Brutos
[RESULTADOS DE FERRAMENTAS]

### 4.2 Logs
[LOGS COMPLETOS]

### 4.3 Scripts
[SCRIPTS UTILIZADOS]
```

---

## 20. Template de Relatório Cloud

```markdown
# Relatório de Pentest - Cloud

## 1. Resumo Executivo
- **Plataforma**: [AWS/Azure/GCP]
- **Recursos Testados**: [NÚMERO]
- **Vulnerabilidades**: [NÚMERO]

## 2. Inventário de Recursos

### 2.1 AWS
| Recurso | Qtd | Vulnerabilidades |
|---------|-----|------------------|
| EC2 Instances | [NÚMERO] | [NÚMERO] |
| S3 Buckets | [NÚMERO] | [NÚMERO] |
| IAM Users | [NÚMERO] | [NÚMERO] |
| RDS Instances | [NÚMERO] | [NÚMERO] |

### 2.2 Azure
| Recurso | Qtd | Vulnerabilidades |
|---------|-----|------------------|
| Virtual Machines | [NÚMERO] | [NÚMERO] |
| Storage Accounts | [NÚMERO] | [NÚMERO] |
| Key Vaults | [NÚMERO] | [NÚMERO] |
| App Services | [NÚMERO] | [NÚMERO] |

### 2.3 GCP
| Recurso | Qtd | Vulnerabilidades |
|---------|-----|------------------|
| Compute Instances | [NÚMERO] | [NÚMERO] |
| Cloud Storage | [NÚMERO] | [NÚMERO] |
| Cloud SQL | [NÚMERO] | [NÚMERO] |
| GKE Clusters | [NÚMERO] | [NÚMERO] |

## 3. Vulnerabilidades Cloud

### 3.1 IAM
| Vulnerabilidade | Recurso | Severidade |
|-----------------|---------|------------|
| [VULN] | [RECURSO] | [SEVERIDADE] |

### 3.2 Storage
| Vulnerabilidade | Recurso | Severidade |
|-----------------|---------|------------|
| [VULN] | [RECURSO] | [SEVERIDADE] |

### 3.3 Compute
| Vulnerabilidade | Recurso | Severidade |
|-----------------|---------|------------|
| [VULN] | [RECURSO] | [SEVERIDADE] |

## 4. Recomendações Cloud
- [RECOMENDAÇÃO 1]
- [RECOMENDAÇÃO 2]
```

---

## 21. Template de Relatório Container

```markdown
# Relatório de Pentest - Containers

## 1. Resumo Executivo
- **Plataforma**: [Docker/Kubernetes]
- **Containers Testados**: [NÚMERO]
- **Vulnerabilidades**: [NÚMERO]

## 2. Inventário de Containers

### 2.1 Docker
| Componente | Qtd | Vulnerabilidades |
|------------|-----|------------------|
| Containers | [NÚMERO] | [NÚMERO] |
| Images | [NÚMERO] | [NÚMERO] |
| Volumes | [NÚMERO] | [NÚMERO] |
| Networks | [NÚMERO] | [NÚMERO] |

### 2.2 Kubernetes
| Componente | Qtd | Vulnerabilidades |
|------------|-----|------------------|
| Pods | [NÚMERO] | [NÚMERO] |
| Services | [NÚMERO] | [NÚMERO] |
| ConfigMaps | [NÚMERO] | [NÚMERO] |
| Secrets | [NÚMERO] | [NÚMERO] |

## 3. Vulnerabilidades Container

### 3.1 Imagens
| Vulnerabilidade | Image | Severidade |
|-----------------|-------|------------|
| [VULN] | [IMAGE] | [SEVERIDADE] |

### 3.2 Configuração
| Vulnerabilidade | Componente | Severidade |
|-----------------|------------|------------|
| [VULN] | [COMPONENTE] | [SEVERIDADE] |

### 3.3 Runtime
| Vulnerabilidade | Container | Severidade |
|-----------------|-----------|------------|
| [VULN] | [CONTAINER] | [SEVERIDADE] |

## 4. Recomendações Container
- [RECOMENDAÇÃO 1]
- [RECOMENDAÇÃO 2]
```

---

## 22. Template de Relatório Mobile

```markdown
# Relatório de Pentest - Mobile

## 1. Resumo Executivo
- **Plataforma**: [Android/iOS]
- **Apps Testados**: [NÚMERO]
- **Vulnerabilidades**: [NÚMERO]

## 2. Inventário de Apps

### 2.1 Android
| App | Versão | Vulnerabilidades |
|-----|--------|------------------|
| [APP] | [VERSÃO] | [NÚMERO] |

### 2.2 iOS
| App | Versão | Vulnerabilidades |
|-----|--------|------------------|
| [APP] | [VERSÃO] | [NÚMERO] |

## 3. Vulnerabilidades Mobile

### 3.1 Android
| Vulnerabilidade | App | Severidade |
|-----------------|-----|------------|
| [VULN] | [APP] | [SEVERIDADE] |

### 3.2 iOS
| Vulnerabilidade | App | Severidade |
|-----------------|-----|------------|
| [VULN] | [APP] | [SEVERIDADE] |

## 4. Recomendações Mobile
- [RECOMENDAÇÃO 1]
- [RECOMENDAÇÃO 2]
```