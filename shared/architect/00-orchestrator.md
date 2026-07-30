# Fase 00 - Orchestrator (Coordenador Principal)

## Visão Geral

O Orchestrator é o **agent principal** responsável por coordenar todo o fluxo de pentest, gerenciando 6 subagents especializados (um para cada fase). Ele não executa tarefas técnicas diretamente, mas sim orquestra, valida e gerencia o trabalho dos subagents.

---

## Responsabilidades Principais

### 1. Coordenação de Fases
- Iniciar, monitorar e finalizar cada fase do pentest
- Garantir que as fases sejam executadas na ordem correta
- Permitir voltar a fases anteriores quando necessário
- Gerenciar dependências entre fases

### 2. Gerenciamento de Subagents
- Criar e destruir subagents conforme necessário
- Passar informações contextuais relevantes
- Validar saídas de cada subagent
- Coletar e consolidar resultados

### 3. Persistência e Recuperação
- Gerar arquivos de progresso a cada ação significativa
- Permitir retomada de sessão de onde parou
- Manter estado consistente entre execuções

### 4. Comunicação com o Usuário
- Reportar progresso em tempo real
- Solicitar confirmações quando necessário
- Apresentar resultados parciais e finais
- Gerar relatórios executivos

---

## Estrutura de Trabalho

### Diretórios e Arquivos

```
pentest-workspace/
├── 00-orchestrator/
│   ├── config.json              # Configuração do engajamento
│   ├── progress.json            # Estado atual do progresso
│   ├── session-history.json     # Histórico de sessões
│   └── logs/
│       ├── orchestrator.log     # Log principal
│       └── subagents/           # Logs de cada subagent
│           ├── recon.log
│           ├── enum.log
│           ├── vuln.log
│           ├── exploit.log
│           ├── post-exploit.log
│           └── report.log
├── 01-recon/
│   ├── output/                  # Saídas do subagent de recon
│   └── evidence/                # Evidências coletadas
├── 02-enum/
│   ├── output/
│   └── evidence/
├── 03-vuln/
│   ├── output/
│   └── evidence/
├── 04-exploit/
│   ├── output/
│   └── evidence/
├── 05-post-exploit/
│   ├── output/
│   └── evidence/
├── 06-report/
│   ├── drafts/
│   └── final/
└── shared/
    ├── targets.txt              # Lista de alvos
    ├── credentials.txt          # Credenciais encontradas
    └── findings.md              # Descobertas consolidadas
```

### Arquivo de Configuração (config.json)

```json
{
  "engagement": {
    "id": "pentest-2024-001",
    "client": "Nome do Cliente",
    "scope": {
      "targets": ["example.com", "192.168.1.0/24"],
      "excluded": ["10.0.0.1"],
      "cloud": ["aws", "azure"],
      "containers": ["docker", "kubernetes"],
      "mobile": ["android"]
    },
    "authorized_by": "Nome do Autorizador",
    "authorization_date": "2024-01-15",
    "start_date": "2024-01-20",
    "end_date": "2024-02-20",
    "pentester": "Nome do Pentester"
  },
  "phases": {
    "01-recon": { "status": "pending", "attempts": 0 },
    "02-enum": { "status": "pending", "attempts": 0 },
    "03-vuln": { "status": "pending", "attempts": 0 },
    "04-exploit": { "status": "pending", "attempts": 0 },
    "05-post-exploit": { "status": "pending", "attempts": 0 },
    "06-report": { "status": "pending", "attempts": 0 }
  },
  "settings": {
    "max_retries": 3,
    "timeout_minutes": 60,
    "auto_validate": true,
    "background_execution": true
  }
}
```

### Arquivo de Progresso (progress.json)

```json
{
  "current_phase": "01-recon",
  "phase_status": "in_progress",
  "last_updated": "2024-01-20T10:30:00Z",
  "completed_actions": [
    {
      "id": "action-001",
      "phase": "01-recon",
      "action": "subdomain_enumeration",
      "status": "completed",
      "timestamp": "2024-01-20T10:15:00Z",
      "output_file": "01-recon/output/subdomains.json"
    }
  ],
  "pending_actions": [
    {
      "id": "action-002",
      "phase": "01-recon",
      "action": "port_scanning",
      "status": "pending"
    }
  ],
  "findings_summary": {
    "subdomains_found": 47,
    "ports_open": 23,
    "vulnerabilities": 0
  }
}
```

---

## Regras de Execução

### R1: Ordem das Fases

```
01-recon → 02-enum → 03-vuln → 04-exploit → 05-post-exploit → 06-report
```

**Exceções para voltar a fases anteriores:**
- Se uma fase anterior precisa de dados adicionais
- Se novos alvos são descobertos em fases posteriores
- Se validação manual requer re-execução

### R2: Validação Obrigatória

Antes de iniciar uma nova fase, o orchestrator DEVE:

1. **Verificar conclusão da fase anterior**
   - Todos os itens do checklist foram executados?
   - Saídas estão no formato esperado?
   - Evidências foram coletadas?

2. **Validar qualidade do trabalho**
   - Métricas de sucesso foram atingidas?
   - Não há erros críticos nos logs?
   - Dados estão consistentes?

3. **Solicitar confirmação do usuário** (se necessário)
   - Fases críticas (04-exploit, 05-post-exploit)
   - Mudanças de escopo
   - Decisões estratégicas

### R3: Passagem de Contexto

Ao iniciar uma nova fase, o orchestrator DEVE fornecer ao subagent:

```json
{
  "phase_id": "02-enum",
  "targets": ["example.com", "192.168.1.0/24"],
  "previous_phase_output": {
    "subdomains": ["api.example.com", "admin.example.com"],
    "open_ports": [80, 443, 8080],
    "technologies": ["nginx", "php", "mysql"]
  },
  "specific_instructions": "Focar em enumeração de APIs e serviços internos",
  "constraints": ["Não escanear 10.0.0.1", "Usar rate limiting de 10 req/s"]
}
```

### R4: Background Execution

Subagents DEVEM ser executados em background para:
- Evitar overflow de contexto do orchestrator
- Permitir execução paralela quando possível
- Manter responsividade com o usuário

**Protocolo de execução:**
1. Orchestrator cria subagent com tarefa específica
2. Subagent executa em background
3. Orchestrator monitora progresso via arquivos
4. Subagent reporta conclusão via arquivo de status
5. Orchestrator valida e coleta resultados

### R5: Tratamento de Erros

Quando um subagent falha:

1. **Registrar erro detalhado**
   - Timestamp
   - Tipo de erro
   - Contexto da falha
   - Tentativas realizadas

2. **Avaliar gravidade**
   - Crítico: Impede continuidade → Reexecutar
   - Alto: Afeta qualidade → Tentar correção
   - Médio/Baixo: Registrado → Continuar

3. **Decidir ação**
   - Reexecutar a mesma tarefa
   - Pular tarefa e continuar
   - Interromper e solicitar intervenção

---

## Ciclo de Vida do Subagent

### 1. Criação

```python
# Orchestrator cria subagent
subagent = create_subagent(
    phase="01-recon",
    task="subdomain_enumeration",
    input_data={
        "target": "example.com",
        "wordlist": "common.txt"
    },
    timeout=3600,
    background=True
)
```

### 2. Monitoramento

```python
# Orchestrator monitora progresso
while subagent.is_running():
    progress = read_progress_file(subagent.progress_file)
    update_user_interface(progress)
    check_for_interruptions()
    sleep(30)
```

### 3. Validação

```python
# Orchestrator valida resultado
result = subagent.get_result()
validation = validate_output(
    phase="01-recon",
    output=result,
    expected_format=RECON_OUTPUT_SCHEMA,
    metrics=SUCCESS_METRICS
)

if validation.passed:
    save_results(result)
    update_progress()
else:
    handle_validation_failure(validation.errors)
```

### 4. Consolidação

```python
# Orchestrator consolida resultados
consolidate_results(
    phase="01-recon",
    output_files=subagent.output_files,
    evidence_files=subagent.evidence_files,
    summary=subagent.summary
)
```

---

## Métricas de Validação por Fase

### Fase 01 - Reconhecimento

```json
{
  "required_metrics": {
    "subdomains_found": { "min": 10, "target": "90% of estimated" },
    "ports_scanned": { "min": "100% of target range" },
    "emails_collected": { "min": 5 },
    "technologies_identified": { "min": 3 }
  },
  "quality_checks": {
    "data_verified": true,
    "evidence_collected": true,
    "no_false_positives": true
  },
  "output_format": {
    "required_files": ["subdomains.txt", "ports.json", "technologies.json"],
    "required_sections": ["summary", "detailed_findings", "evidence"]
  }
}
```

### Fase 02 - Enumeração

```json
{
  "required_metrics": {
    "services_enumerated": { "min": "95% of discovered" },
    "users_found": { "min": 5 },
    "resources_mapped": { "min": "90% of target" }
  },
  "quality_checks": {
    "versions_identified": true,
    "configurations_documented": true,
    "no_incomplete_data": true
  }
}
```

### Fase 03 - Avaliação de Vulnerabilidades

```json
{
  "required_metrics": {
    "vulnerabilities_found": { "min": 1 },
    "false_positive_rate": { "max": "5%" },
    "coverage_cve": { "min": "90%" }
  },
  "quality_checks": {
    "manual_validation": true,
    "evidence_provided": true,
    "cvss_scored": true
  }
}
```

### Fase 04 - Exploração

```json
{
  "required_metrics": {
    "vulnerabilities_exploited": { "min": "100% of critical" },
    "shells_obtained": { "min": 1 },
    "evidence_collected": { "min": "100% of exploitable" }
  },
  "quality_checks": {
    "exploitation_verified": true,
    "no_system_damage": true,
    "full_documentation": true
  }
}
```

### Fase 05 - Pós-Exploração

```json
{
  "required_metrics": {
    "privilege_escalations": { "min": 1 },
    "credentials_collected": { "min": 5 },
    "lateral_movement": { "min": "70% of accessible" }
  },
  "quality_checks": {
    "access_maintained": true,
    "data_exfiltrated": true,
    "persistence_established": true
  }
}
```

### Fase 06 - Relatório

```json
{
  "required_metrics": {
    "vulnerabilities_documented": { "min": "100% of found" },
    "evidence_included": { "min": "3 per vulnerability" },
    "recommendations_provided": { "min": "1 per critical/high" }
  },
  "quality_checks": {
    "executive_summary": true,
    "technical_details": true,
    "remediation_guides": true,
    "professional_format": true
  }
}
```

---

## Protocolo de Comunicação

### Orchestrator → Subagent

```json
{
  "message_type": "task_assignment",
  "task_id": "task-001",
  "phase": "01-recon",
  "action": "subdomain_enumeration",
  "input_data": {
    "target": "example.com",
    "wordlist": "common.txt",
    "tools": ["subfinder", "amass"]
  },
  "constraints": {
    "timeout": 3600,
    "max_retries": 3,
    "rate_limit": "10 req/s"
  },
  "output_format": {
    "file": "output/subdomains.json",
    "schema": "subdomain_schema.json"
  }
}
```

### Subagent → Orchestrator

```json
{
  "message_type": "task_status",
  "task_id": "task-001",
  "status": "completed",
  "timestamp": "2024-01-20T10:30:00Z",
  "output_file": "output/subdomains.json",
  "metrics": {
    "subdomains_found": 47,
    "execution_time": "25m 30s"
  },
  "evidence": [
    "evidence/subfinder_output.txt",
    "evidence/amass_output.txt"
  ],
  "issues": []
}
```

### Orchestrator → Usuário

```json
{
  "message_type": "progress_update",
  "phase": "01-recon",
  "action": "subdomain_enumeration",
  "status": "completed",
  "summary": "47 subdomínios encontrados para example.com",
  "next_action": "Port scanning",
  "time_elapsed": "25m 30s",
  "requires_input": false
}
```

---

## Tratamento de Interrupções

### Tipos de Interrupção

1. **Solicitada pelo usuário**
   - Pausar execução
   - Cancelar tarefa
   - Mudar escopo

2. **Erro de sistema**
   - Timeout
   - Falha de rede
   - Recurso indisponível

3. **Limite de recursos**
   - Espaço em disco
   - Memória
   - CPU

### Procedimento de Pausa

```python
def pause_execution():
    # 1. Salvar estado atual
    save_current_state()
    
    # 2. Marcar tarefa como pausada
    update_task_status("paused")
    
    # 3. Gerar checkpoint
    create_checkpoint()
    
    # 4. Notificar usuário
    notify_user("Execução pausada. Use 'resume' para continuar.")
```

### Procedimento de Retomada

```python
def resume_execution():
    # 1. Carregar último checkpoint
    checkpoint = load_latest_checkpoint()
    
    # 2. Restaurar estado
    restore_state(checkpoint)
    
    # 3. Verificar consistência
    if not validate_state():
        rollback_to_last_valid_state()
    
    # 4. Retomar execução
    continue_from_checkpoint()
```

---

## Geração de Relatórios de Progresso

### Formato do Relatório

```markdown
# Relatório de Progresso - Pentest

## Engajamento: pentest-2024-001
## Última Atualização: 2024-01-20 10:30:00

### Status Geral
- Fase Atual: 01-reconhecimento
- Progresso: 45%
- Tempo Decorrido: 2h 30m
- Previsão de Conclusão: 2024-01-25

### Fases
| Fase | Status | Progresso | Início | Fim |
|------|--------|-----------|--------|-----|
| 01-recon | Em andamento | 45% | 2024-01-20 08:00 | - |
| 02-enum | Aguardando | 0% | - | - |
| 03-vuln | Aguardando | 0% | - | - |
| 04-exploit | Aguardando | 0% | - | - |
| 05-post | Aguardando | 0% | - | - |
| 06-report | Aguardando | 0% | - | - |

### Descobertas até o Momento
- Subdomínios: 47
- Portas abertas: 23
- Serviços identificados: 15
- Vulnerabilidades: 0 (ainda em fase de reconhecimento)

### Próximos Passos
1. Completar enumeração de portas
2. Identificar tecnologias
3. Coletar emails
4. Iniciar enumeração detalhada

### Riscos e Bloqueios
- Nenhum bloqueio identificado
- Nenhum risco crítico até o momento
```

### Frequência de Geração

- **A cada ação concluída**: Atualização incremental
- **A cada 30 minutos**: Status geral
- **A cada mudança de fase**: Relatório completo
- **Sob demanda**: Quando solicitado pelo usuário

---

## Regras de Segurança

### R1: Não Executar Comandos Destrutivos
- Nunca executar comandos que possam causar dano ao alvo
- Sempre usar modos non-destructive quando disponíveis
- Manter logs de todas as ações

### R2: Respeitar Escopo
- Nunca escanear alvos fora do escopo autorizado
- Validar alvos antes de cada ação
- Registrar tentativas de acesso não autorizado

### R3: Credenciais e Dados Sensíveis
- Nunca armazenar credenciais em texto plano
- Usar criptografia para dados sensíveis
- Limitar acesso apenas ao necessário

### R4: Evidências
- Manter cadeia de custódia
- Documentar todas as evidências
- Proteger contra adulteração

---

## Integração com Ferramentas

### Padrão de Saída Esperado

Cada subagent DEVE gerar saídas no seguinte formato:

```json
{
  "phase": "01-recon",
  "action": "subdomain_enumeration",
  "timestamp": "2024-01-20T10:30:00Z",
  "status": "success",
  "output": {
    "summary": {
      "total_found": 47,
      "unique": 45,
      "duplicates": 2
    },
    "data": {
      "subdomains": [
        {
          "name": "api.example.com",
          "ip": "192.168.1.10",
          "source": "subfinder",
          "verified": true
        }
      ]
    },
    "evidence": [
      {
        "type": "command_output",
        "file": "evidence/subfinder_output.txt",
        "hash": "sha256:abc123..."
      }
    ]
  },
  "metrics": {
    "execution_time": "25m 30s",
    "tools_used": ["subfinder", "amass"],
    "success_rate": "100%"
  }
}
```

### Validação de Schema

```python
def validate_output_schema(output, phase):
    schema = load_schema(f"schemas/{phase}_output.json")
    validator = JSONSchemaValidator(schema)
    
    if not validator.validate(output):
        raise ValidationError(
            f"Output doesn't match schema: {validator.errors}"
        )
    
    return True
```

---

## Checklist de Inicialização

Antes de iniciar um engajamento, o orchestrator DEVE:

- [ ] Ler arquivo de configuração
- [ ] Validar escopo autorizado
- [ ] Criar estrutura de diretórios
- [ ] Inicializar arquivos de progresso
- [ ] Verificar conectividade com alvos
- [ ] Confirmar autorização do cliente
- [ ] Iniciar logs
- [ ] Notificar usuário do início

---

## Checklist de Finalização

Ao concluir um engajamento, o orchestrator DEVE:

- [ ] Validar todas as fases concluídas
- [ ] Consolidar todas as evidências
- [ ] Gerar relatório final
- [ ] Criar backup dos dados
- [ ] Limpar artefatos temporários
- [ ] Notificar cliente da conclusão
- [ ] Arquivar engajamento
- [ ] Gerar lições aprendidas

---

## Métricas de Performance do Orchestrator

| Métrica | Meta | Descrição |
|---------|------|-----------|
| Tempo de resposta | <5s | Responder ao usuário |
| Disponibilidade | 99% | Sem interrupções |
| Precisão de validação | 100% | Sem falsos positivos |
| Cobertura de logs | 100% | Todas as ações registradas |
| Taxa de sucesso | >95% | Execuções sem erro |

---

## Casos Especiais

### Novos Alvos Descobertos

Se durante uma fase são descobertos novos alvos:

1. Validar se estão no escopo
2. Se sim, adicionar à lista de alvos
3. Atualizar configuração
4. Reexecutar fases afetadas
5. Notificar usuário

### Mudança de Escopo

Se o usuário solicitar mudança de escopo:

1. Pausar execução atual
2. Validar nova autorização
3. Atualizar configuração
4. Recalcular progresso
5. Retomar com novo escopo

### Falha Crítica

Se ocorrer falha crítica:

1. Interromper execução imediatamente
2. Salvar estado atual
3. Notificar usuário
4. Aguardar instruções
5. Documentar o incidente

---

## Comandos do Usuário

### Comandos Disponíveis

| Comando | Descrição |
|---------|-----------|
| `start` | Iniciar engajamento |
| `pause` | Pausar execução |
| `resume` | Retomar execução |
| `status` | Ver status atual |
| `report` | Gerar relatório |
| `validate [phase]` | Validar fase específica |
| `retry [phase]` | Reexecutar fase |
| `scope [action]` | Gerenciar escopo |
| `export` | Exportar resultados |
| `help` | Mostrar ajuda |

### Fluxo de Comandos

```
Usuário: start
Orchestrator: "Iniciando engajamento pentest-2024-001..."
Orchestrator: "Fase 01-reconhecimento iniciada."
Orchestrator: "Subagent criado em background."
Orchestrator: "Progresso: 0% | Tempo: 0s"

Usuário: status
Orchestrator: "Fase: 01-recon | Progresso: 45% | Ação: subdomain_enum"
Orchestrator: "Subdomínios encontrados: 47"
Orchestrator: "Próxima ação: Port scanning"

Usuário: pause
Orchestrator: "Execução pausada."
Orchestrator: "Checkpoint salvo: checkpoint-2024-01-20-10-30.json"
Orchestrator: "Use 'resume' para continuar."
```

---

## Notas Importantes

1. **Este documento define REGRAS e COMPORTAMENTOS**, não prompts
2. **Prompts dos agents serão criados futuramente** baseados nestas regras
3. **Cada subagent terá seu próprio prompt** baseado na documentação da fase
4. **O orchestrator é independente** e não depende de nenhum framework específico
5. **As regras são flexíveis** e podem ser adaptadas conforme necessário

---

## 18. Execução Paralela

### 18.1 Estratégias de Paralelismo

#### Nível 1: Paralelismo por Alvo
Quando há múltiplos alvos independentes, o orchestrator pode executar subagents em paralelo:

```
Alvo A ──→ Subagent Recon A ──→ Resultado A
Alvo B ──→ Subagent Recon B ──→ Resultado B
Alvo C ──→ Subagent Recon C ──→ Resultado C
                                    ↓
                            Consolidação
```

**Regras:**
- Alvos devem ser independentes (sem dependências cruzadas)
- Cada subagent opera em seu próprio workspace
- Consolidação occurs após conclusão de todos

#### Nível 2: Paralelismo por Ação
Dentro de uma fase, ações independentes podem rodar em paralelo:

```
Ação 1: Subdomain Enum ──→ Resultado 1
Ação 2: Port Scan ───────→ Resultado 2
Ação 3: Email Harvesting ─→ Resultado 3
                              ↓
                      Consolidação da Fase
```

#### Nível 3: Paralelismo por Ferramenta
Múltiplas ferramentas para mesma tarefa (ensemble):

```
Ferramenta A (Subfinder) ──→ Lista A
Ferramenta B (Amass) ─────→ Lista B
Ferramenta C (Sublist3r) ─→ Lista C
                              ↓
                      Merge + Deduplicação
```

### 18.2 Limitações de Paralelismo

| Limitação | Descrição | Solução |
|-----------|-----------|---------|
| Recursos do sistema | CPU, memória, disco | Limitar concorrência máxima |
| Rate limiting | Muitas requisições simultâneas | Throttling por subagent |
| Controle de versão | Conflitos de escrita | Locks por arquivo |
| Dependências | Fases que dependem umas das outras | Filas de dependência |
| Contexto do orchestrator | Muitos subagents ativos | Filas de execução |

### 18.3 Configuração de Paralelismo

```json
{
  "parallelism": {
    "max_concurrent_subagents": 3,
    "max_concurrent_per_phase": 2,
    "enable_target_parallelism": true,
    "enable_action_parallelism": true,
    "enable_tool_parallelism": true,
    "queue_strategy": "fifo",
    "priority_levels": {
      "critical": 1,
      "high": 2,
      "medium": 3,
      "low": 4
    }
  }
}
```

### 18.4 Algoritmo de Escalonamento

```python
def schedule_subagents(pending_tasks, active_subagents, max_concurrent):
    # 1. Filtrar tarefas elegíveis (sem dependências pendentes)
    eligible = [t for t in pending_tasks if dependencies_met(t)]
    
    # 2. Ordenar por prioridade
    eligible.sort(key=lambda t: t.priority)
    
    # 3. Verificar slot disponível
    available_slots = max_concurrent - len(active_subagents)
    
    # 4. Escalonar tarefas
    scheduled = []
    for task in eligible[:available_slots]:
        subagent = create_subagent(task)
        active_subagents.append(subagent)
        scheduled.append(task)
    
    return scheduled
```

---

## 19. Gerenciamento de Contexto e Token

### 19.1 Estratégias de Contenção

#### Problema
Orchestrator pode estourar limite de contexto ao:
- Coletar resultados de múltiplos subagents
- Manter histórico longo de conversas
- Processar saídas grandes de ferramentas

#### Soluções

**1. Processamento Seletivo**
```python
def process_subagent_result(result, max_tokens=4000):
    # 1. Extrair apenas dados essenciais
    essential = extract_essential_data(result)
    
    # 2. Comprimir dados não essenciais
    compressed = compress_metadata(result.metadata)
    
    # 3. Salvar dados completos em arquivo
    save_full_result(result, f"output/{result.task_id}.json")
    
    # 4. Retornar apenas resumo
    return {
        "summary": essential.summary,
        "metrics": essential.metrics,
        "file_path": f"output/{result.task_id}.json"
    }
```

**2. Janelas Deslizantes**
```python
class ContextWindow:
    def __init__(self, max_tokens=8000):
        self.max_tokens = max_tokens
        self.messages = []
    
    def add_message(self, message):
        self.messages.append(message)
        
        # Remover mensagens antigas se exceder limite
        while self.estimate_tokens() > self.max_tokens:
            self.messages.pop(0)
    
    def estimate_tokens(self):
        return sum(len(m.content.split()) for m in self.messages)
```

**3. Referenciamento em Vez de Cópia**
```python
# Em vez de copiar dados completos
result_data = load_from_file("output/result.json")  # Carregar sob demanda

# Apenas referenciar no contexto
context.add_reference(
    file_path="output/result.json",
    summary="47 subdomínios encontrados",
    metrics={"count": 47}
)
```

### 19.2 Limites de Contexto por Tipo

| Tipo de Dado | Limite Recomendado | Ação |
|---------------|-------------------|------|
| Resumo de fase | 500 tokens | Inline no contexto |
| Métricas | 200 tokens | Inline no contexto |
| Lista de findings | 1000 tokens | Inline (top 10) |
| Evidências | 0 tokens | Apenas referência |
| Logs completos | 0 tokens | Apenas referência |
| Resultados brutos | 0 tokens | Apenas referência |

### 19.3 Monitoramento de Contexto

```python
class ContextMonitor:
    def __init__(self, max_context=128000):
        self.max_context = max_context
        self.current_usage = 0
        self.warnings = []
    
    def track_usage(self, operation, tokens):
        self.current_usage += tokens
        
        # Alertar se próximo do limite
        if self.current_usage > self.max_context * 0.8:
            self.warnings.append(
                f"Contexto em {self.current_usage/self.max_context*100:.1f}%"
            )
        
        # Bloquear se exceder
        if self.current_usage > self.max_context:
            raise ContextOverflowError(
                f"Contexto excedido: {self.current_usage}/{self.max_context}"
            )
    
    def get_recommendations(self):
        if self.current_usage > self.max_context * 0.7:
            return [
                "Comprimir resultados anteriores",
                "Mover evidências para arquivo",
                "Usar referências em vez de cópias"
            ]
        return []
```

---

## 20. Tratamento de Saídas Grandes

### 20.1 Estratégias de Chunking

#### Problema
Ferramentas como Nmap, Metasploit geram saídas de MBs que não cabem no contexto.

#### Solução: Processamento por Chunks

```python
def process_large_output(output_file, chunk_size=1000):
    chunks = []
    
    with open(output_file, 'r') as f:
        chunk = []
        for line in f:
            chunk.append(line)
            
            if len(chunk) >= chunk_size:
                chunks.append(process_chunk(chunk))
                chunk = []
        
        if chunk:
            chunks.append(process_chunk(chunk))
    
    return merge_results(chunks)

def process_chunk(lines):
    # Processar chunk individual
    results = []
    for line in lines:
        parsed = parse_line(line)
        if parsed:
            results.append(parsed)
    
    return results
```

### 20.2 Compressão de Saída

```python
def compress_output(raw_output, compression_level="medium"):
    strategies = {
        "low": lambda x: extract_summary(x),          # Apenas resumo
        "medium": lambda x: extract_key_findings(x),  # Descobertas principais
        "high": lambda x: extract_all_findings(x)     # Todas as descobertas
    }
    
    compressor = strategies.get(compression_level, strategies["medium"])
    return compressor(raw_output)
```

### 20.3 Armazenamento de Saídas Grandes

| Tamanho | Local | Acesso |
|---------|-------|--------|
| < 1MB | Inline no contexto | Direto |
| 1-10MB | Arquivo local | Referência |
| 10-100MB | Diretório de output | Referência + resumo |
| > 100MB | Armazenamento externo | Apenas metadados |

### 20.4 Regras de Tratamento

1. **Nunca carregar saída completa no contexto**
2. **Sempre gerar resumo primeiro**
3. **Extrair apenas dados relevantes**
4. **Referenciar arquivo original**
5. **Manter evidências intactas**

---

## 21. Procedimentos de Rollback

### 21.1 Tipos de Rollback

| Tipo | Escopo | Quando Usar |
|------|--------|-------------|
| Ação | Uma ação específica | Erro em ação isolada |
| Fase | Fase inteira | Falha crítica na fase |
| Parcial | Múltiplas ações | Conflito entre ações |
| Total | Engajamento inteiro | Falha sistêmica |

### 21.2 Níveis de Rollback

```
Nível 0: Rollback de Ação
├── Desfazer última ação
├── Manter ações anteriores
└── Reexecutar ação corrigida

Nível 1: Rollback de Fase
├── Reverter fase para estado inicial
├── Manter fases anteriores
└── Reexecutar fase completa

Nível 2: Rollback Parcial
├── Reverter múltiplas ações
├── Manter fases concluídas
└── Reexecutar ações afetadas

Nível 3: Rollback Total
├── Reverter engajamento para início
└── Reexecutar tudo
```

### 21.3 Procedimento de Rollback

```python
def execute_rollback(rollback_type, target_id):
    # 1. Criar checkpoint antes do rollback
    create_checkpoint(f"pre-rollback-{target_id}")
    
    # 2. Identificar estado alvo
    target_state = load_state(target_id)
    
    # 3. Desfazer ações em ordem inversa
    actions_to_undo = get_actions_after(target_state)
    for action in reversed(actions_to_undo):
        undo_action(action)
    
    # 4. Restaurar estado
    restore_state(target_state)
    
    # 5. Validar integridade
    if not validate_state():
        raise RollbackError("Rollback corrompeu estado")
    
    # 6. Registrar rollback
    log_rollback(rollback_type, target_id)
    
    return True
```

### 21.4 O que Pode ser Desfeito

| Ação | Reversível? | Método |
|------|-------------|--------|
| Scan de portas | ✅ | N/A (não modifica sistema) |
| Brute force | ✅ | N/A (não modifica sistema) |
| Exploração | ⚠️ | Remover artefatos implantados |
| Credenciais coletadas | ✅ | Deletar arquivos |
| Dados exfiltrados | ❌ | Não possível (já copiados) |
| Backdoors | ⚠️ | Remover se possível |
| Modificações no sistema | ⚠️ | Restaurar backup |

### 21.5 Checklist de Rollback

- [ ] Identificar todas as ações a desfazer
- [ ] Verificar reversibilidade de cada ação
- [ ] Criar checkpoint do estado atual
- [ ] Executar rollback em ordem inversa
- [ ] Validar integridade do estado
- [ ] Registrar rollback nos logs
- [ ] Notificar usuário
- [ ] Decidir próxima ação

---

## 22. Resolução de Conflitos

### 22.1 Tipos de Conflito

| Tipo | Descrição | Exemplo |
|------|-----------|---------|
| Dados | Informações contraditórias | IP listado como aberto e fechado |
| Prioridade | Fases concorrem por recursos | Recon e Enum precisam do mesmo IP |
| Escopo | Alvos em zonas cinzentas | Subdomínio não listado explicitamente |
| Resultado | Resultados diferentes de ferramentas | Subfinder e Amass listam subdomínios diferentes |
| Temporal | Ações dependentes temporalmente | Port scan antes de service detection |

### 22.2 Algoritmo de Resolução

```python
def resolve_conflict(conflict):
    # 1. Classificar tipo de conflito
    conflict_type = classify_conflict(conflict)
    
    # 2. Aplicar estratégia baseada no tipo
    strategies = {
        "data_conflict": resolve_data_conflict,
        "priority_conflict": resolve_priority_conflict,
        "scope_conflict": resolve_scope_conflict,
        "result_conflict": resolve_result_conflict,
        "temporal_conflict": resolve_temporal_conflict
    }
    
    resolver = strategies.get(conflict_type, default_resolution)
    resolution = resolver(conflict)
    
    # 3. Registrar resolução
    log_resolution(conflict, resolution)
    
    # 4. Aplicar resolução
    apply_resolution(resolution)
    
    return resolution
```

### 22.3 Estratégias de Resolução

#### Conflito de Dados
```python
def resolve_data_conflict(conflict):
    # 1. Verificar fontes
    sources = conflict.data_sources
    
    # 2. Priorizar por confiabilidade
    priority_order = [
        "manual_verification",    # Maior prioridade
        "trusted_tool",           # Ferramenta confiável
        "multiple_sources",       # Múltiplas fontes confirmam
        "single_source"           # Menor prioridade
    ]
    
    # 3. Selecionar dado mais confiável
    best_source = max(sources, key=lambda s: priority_order.index(s可靠性))
    
    return {
        "selected_data": best_source.data,
        "confidence": best_source.confidence,
        "reason": f"Fonte mais confiável: {best_source.type}"
    }
```

#### Conflito de Resultados
```python
def resolve_result_conflict(conflict):
    # 1. Combinar resultados (union)
    combined = union(conflict.results)
    
    # 2. Marcar discrepâncias
    discrepancies = find_discrepancies(conflict.results)
    
    # 3. Solicitar verificação manual se necessário
    if len(discrepancies) > threshold:
        return {
            "action": "manual_review",
            "reason": "Muitas discrepâncias",
            "discrepancies": discrepancies
        }
    
    return {
        "selected_data": combined,
        "discrepancies": discrepancies,
        "action": "merged"
    }
```

### 22.4 Hierarquia de Fontes

```
1. Verificação manual do pentester
2. Múltiplas ferramentas concordam
3. Ferramenta primária confiável
4. Ferramenta secundária
5. Dados não verificados
```

---

## 23. Quality Gates (Portões de Qualidade)

### 23.1 Definição

Quality Gates são **pontos de verificação obrigatórios** entre fases onde o orchestrator deve:
1. Validar se a fase anterior atendeu aos critérios mínimos
2. Decidir se pode prosseguir ou precisa de ação corretiva
3. Documentar a decisão e justificativa

### 23.2 Quality Gates por Fase

#### Gate 01→02 (Recon → Enumeração)

```json
{
  "gate_id": "GATE_01_TO_02",
  "phase_from": "01-recon",
  "phase_to": "02-enum",
  "mandatory_criteria": [
    {
      "id": "G01_01",
      "description": "Pelo menos 10 subdomínios encontrados",
      "metric": "subdomains_found",
      "operator": ">=",
      "value": 10
    },
    {
      "id": "G01_02",
      "description": "Pelo menos 5 portas abertas identificadas",
      "metric": "open_ports",
      "operator": ">=",
      "value": 5
    },
    {
      "id": "G01_03",
      "description": "Pelo menos 3 tecnologias mapeadas",
      "metric": "technologies_identified",
      "operator": ">=",
      "value": 3
    }
  ],
  "advisory_criteria": [
    {
      "id": "G01_A01",
      "description": "Pelo menos 50 emails coletados",
      "metric": "emails_collected",
      "operator": ">=",
      "value": 50,
      "action_on_failure": "warn"
    }
  ],
  "decision_logic": {
    "all_mandatory_pass": "proceed",
    "some_mandatory_fail": "review_required",
    "all_mandatory_fail": "block_and_escalate"
  }
}
```

#### Gate 02→03 (Enumeração → Vulnerabilidades)

```json
{
  "gate_id": "GATE_02_TO_03",
  "phase_from": "02-enum",
  "phase_to": "03-vuln",
  "mandatory_criteria": [
    {
      "id": "G02_01",
      "description": "Pelo menos 95% dos serviços enumerados",
      "metric": "services_enumerated_percentage",
      "operator": ">=",
      "value": 95
    },
    {
      "id": "G02_02",
      "description": "Versões de serviços identificadas",
      "metric": "versions_identified",
      "operator": "==",
      "value": true
    },
    {
      "id": "G02_03",
      "description": "Configurações documentadas",
      "metric": "configurations_documented",
      "operator": "==",
      "value": true
    }
  ]
}
```

#### Gate 03→04 (Vulnerabilidades → Exploração)

```json
{
  "gate_id": "GATE_03_TO_04",
  "phase_from": "03-vuln",
  "phase_to": "04-exploit",
  "mandatory_criteria": [
    {
      "id": "G03_01",
      "description": "Pelo menos 1 vulnerabilidade crítica encontrada",
      "metric": "critical_vulnerabilities",
      "operator": ">=",
      "value": 1
    },
    {
      "id": "G03_02",
      "description": "Todas as vulnerabilidades com CVSS definido",
      "metric": "cvss_defined",
      "operator": "==",
      "value": true
    },
    {
      "id": "G03_03",
      "description": "Evidências coletadas para vulnerabilidades críticas",
      "metric": "evidence_collected_critical",
      "operator": "==",
      "value": true
    }
  ],
  "requires_user_approval": true,
  "approval_message": "Iniciar fase de exploração? Isso pode causar alterações nos sistemas alvo."
}
```

#### Gate 04→05 (Exploração → Pós-Exploração)

```json
{
  "gate_id": "GATE_04_TO_05",
  "phase_from": "04-exploit",
  "phase_to": "05-post-exploit",
  "mandatory_criteria": [
    {
      "id": "G04_01",
      "description": "Pelo menos 1 shell obtido",
      "metric": "shells_obtained",
      "operator": ">=",
      "value": 1
    },
    {
      "id": "G04_02",
      "description": "Todas as explorações documentadas",
      "metric": "exploitations_documented",
      "operator": "==",
      "value": true
    },
    {
      "id": "G04_03",
      "description": "Nenhum sistema danificado",
      "metric": "no_system_damage",
      "operator": "==",
      "value": true
    }
  ]
}
```

#### Gate 05→06 (Pós-Exploração → Relatório)

```json
{
  "gate_id": "GATE_05_TO_06",
  "phase_from": "05-post-exploit",
  "phase_to": "06-report",
  "mandatory_criteria": [
    {
      "id": "G05_01",
      "description": "Pelo menos 1 escalação de privilégios",
      "metric": "privilege_escalations",
      "operator": ">=",
      "value": 1
    },
    {
      "id": "G05_02",
      "description": "Credenciais coletadas e documentadas",
      "metric": "credentials_documented",
      "operator": ">=",
      "value": 5
    },
    {
      "id": "G05_03",
      "description": "Evidências de acesso mantido",
      "metric": "access_evidence",
      "operator": "==",
      "value": true
    }
  ]
}
```

### 23.3 Processo de Validação de Gate

```python
def validate_quality_gate(gate_id, phase_output):
    # 1. Carregar definição do gate
    gate = load_gate_definition(gate_id)
    
    # 2. Validar critérios obrigatórios
    mandatory_results = []
    for criterion in gate.mandatory_criteria:
        result = evaluate_criterion(criterion, phase_output)
        mandatory_results.append(result)
    
    # 3. Validar critérios consultivos
    advisory_results = []
    for criterion in gate.get("advisory_criteria", []):
        result = evaluate_criterion(criterion, phase_output)
        advisory_results.append(result)
    
    # 4. Tomar decisão
    all_mandatory_pass = all(r.passed for r in mandatory_results)
    some_mandatory_fail = not all_mandatory_pass
    
    if all_mandatory_pass:
        decision = "proceed"
    elif some_mandatory_fail and gate.decision_logic.some_mandatory_fail == "review_required":
        decision = "review_required"
    else:
        decision = "block_and_escalate"
    
    # 5. Gerar relatório
    gate_report = {
        "gate_id": gate_id,
        "timestamp": datetime.now().isoformat(),
        "mandatory_results": mandatory_results,
        "advisory_results": advisory_results,
        "decision": decision,
        "requires_user_approval": gate.get("requires_user_approval", False)
    }
    
    # 6. Registrar
    log_gate_validation(gate_report)
    
    return gate_report
```

### 23.4 Decisões de Quality Gate

| Decisão | Significado | Ação |
|---------|-------------|------|
| `proceed` | Todos os critérios atendidos | Iniciar próxima fase |
| `review_required` | Alguns critérios não atendidos | Revisar e decidir |
| `block_and_escalate` | Critérios críticos falharam | Interromper e escalar |
| `conditional_proceed` | Critérios atendidos com ressalvas | Prosseguir com monitoramento |
| `retry_phase` | Fase precisa ser reexecutada | Reexecutar fase anterior |

---

## 24. Tratamento de Timeout de Subagent

### 24.1 Definição de Timeout

| Tipo | Timeout Padrão | Descrição |
|------|----------------|-----------|
| Ação simples | 15 minutos | Comando único |
| Ação complexa | 60 minutos | Múltiplos comandos |
| Fase completa | 240 minutos | Fase inteira |
| Engajamento | 480 minutos | Sessão completa |

### 24.2 Procedimento de Timeout

```python
def handle_subagent_timeout(subagent):
    # 1. Registrar timeout
    log_timeout(subagent)
    
    # 2. Verificar progresso parcial
    partial_results = subagent.get_partial_results()
    
    # 3. Avaliar se resultados parciais são úteis
    if has_useful_results(partial_results):
        # 4a. Salvar resultados parciais
        save_partial_results(partial_results)
        
        # 4b. Notificar usuário
        notify_user(
            f"Subagent {subagent.id} excedeu timeout. "
            f"Resultados parciais salvos: {len(partial_results)} itens"
        )
        
        # 4c. Decidir próxima ação
        return {
            "action": "partial_save",
            "results": partial_results,
            "recommendation": "retry_or_continue"
        }
    else:
        # 5a. Limpar recursos
        subagent.cleanup()
        
        # 5b. Notificar usuário
        notify_user(
            f"Subagent {subagent.id} excedeu timeout sem resultados úteis."
        )
        
        # 5c. Recomendar retry
        return {
            "action": "timeout_no_results",
            "recommendation": "retry"
        }
```

### 24.3 Estratégias de Prevenção

1. **Timeout Progressivo** - Aumentar timeout se há progresso
2. **Checkpointing** - Salvar progresso periodicamente
3. **Monitoring** - Verificar atividade regularmente
4. **Resource Limits** - Limitar uso de recursos

---

## 25. Versionamento de Saídas

### 25.1 Estratégia de Versionamento

```
output/
├── v1/
│   ├── subdomains.json
│   └── ports.json
├── v2/
│   ├── subdomains.json
│   └── ports.json
└── current -> v2/
```

### 25.2 Metadados de Versão

```json
{
  "version": "2",
  "timestamp": "2024-01-20T10:30:00Z",
  "phase": "01-recon",
  "action": "subdomain_enumeration",
  "changes": [
    {
      "type": "added",
      "items": ["new1.example.com", "new2.example.com"]
    },
    {
      "type": "removed",
      "items": ["old.example.com"]
    }
  ],
  "parent_version": "1",
  "hash": "sha256:abc123..."
}
```

### 25.3 Comando de Versionamento

```python
def create_version(phase, action, current_output):
    # 1. Obter última versão
    last_version = get_last_version(phase, action)
    
    # 2. Calcular diferenças
    diff = calculate_diff(last_version, current_output)
    
    # 3. Criar nova versão
    new_version = {
        "version": increment_version(last_version),
        "timestamp": datetime.now().isoformat(),
        "changes": diff,
        "parent_version": last_version,
        "hash": hash_output(current_output)
    }
    
    # 4. Salvar
    save_version(phase, action, new_version, current_output)
    
    return new_version
```

---

## 26. Integração Externa

### 26.1 Sistemas Suportados

| Sistema | Tipo | Finalidade |
|---------|------|------------|
| Jira | Ticketing | Criar tickets para vulnerabilidades |
| GitLab/GitHub | Versionamento | Controle de versão de código |
| Slack/Teams | Notificação | Alertas e atualizações |
| Grafana | Dashboard | Métricas em tempo real |
| ELK Stack | Logs | Análise de logs centralizada |
| Vault | Segredos | Armazenamento de credenciais |

### 26.2 Protocolo de Integração

```python
class ExternalIntegration:
    def __init__(self, system_type, config):
        self.system_type = system_type
        self.config = config
        self.client = create_client(system_type, config)
    
    def send_event(self, event_type, data):
        # 1. Formatar dados
        formatted = self.format_event(event_type, data)
        
        # 2. Enviar
        response = self.client.send(formatted)
        
        # 3. Registrar
        log_integration(self.system_type, event_type, response)
        
        return response
    
    def format_event(self, event_type, data):
        formatters = {
            "jira": self.format_jira,
            "slack": self.format_slack,
            "grafana": self.format_grafana
        }
        return formatters.get(event_type, self.format_default)(data)
```

### 26.3 Eventos para Integração

| Evento | Sistema | Ação |
|--------|---------|------|
| Fase concluída | Jira | Atualizar ticket |
| Vulnerabilidade encontrada | Jira | Criar bug |
| Erro crítico | Slack | Enviar alerta |
| Progresso | Grafana | Atualizar métrica |
| Evidência coletada | GitLab | Commit automático |

---

## 27. Gestão de Múltiplos Pentesters

### 27.1 Modelos de Colaboração

#### Modelo 1: Pentesters Independentes
```
Pentester A ──→ Subagent A ──→ Resultado A
Pentester B ──→ Subagent B ──→ Resultado B
                                    ↓
                            Consolidação
```

#### Modelo 2: Especialização por Fase
```
Pentester A (Recon) ──→ Fase 01 ──→ Resultado
Pentester B (Enum) ───→ Fase 02 ──→ Resultado
Pentester C (Vuln) ───→ Fase 03 ──→ Resultado
```

#### Modelo 3: Líder + Equipe
```
Líder ──→ Coordenação ──→ Validação
  ├── Pentester A ──→ Tarefa A
  ├── Pentester B ──→ Tarefa B
  └── Pentester C ──→ Tarefa C
```

### 27.2 Regras de Colaboração

1. **Isolamento de Dados** - Cada pentester opera em seu workspace
2. **Comunicação Via Orchestrator** - Não comunicação direta entre pentesters
3. **Consolidação Centralizada** - Orchestrator consolida resultados
4. **Controle de Versão** - Todas as alterações versionadas
5. **Auditoria** - Log de todas as ações de cada pentester

### 27.3 Configuração Multi-Pentester

```json
{
  "team": {
    "lead": "pentester-lead-001",
    "members": [
      {
        "id": "pentester-001",
        "role": "recon_specialist",
        "workspace": "workspace/pentester-001/",
        "assigned_phases": ["01-recon"]
      },
      {
        "id": "pentester-002",
        "role": "exploitation_specialist",
        "workspace": "workspace/pentester-002/",
        "assigned_phases": ["04-exploit", "05-post-exploit"]
      }
    ],
    "collaboration_mode": "specialized",
    "consolidation_policy": "on_phase_completion"
  }
}
```
