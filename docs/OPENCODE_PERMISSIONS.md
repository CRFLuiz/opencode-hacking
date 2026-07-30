# OpenCode: Auto-approve e Permissões

## Modo Auto (`--auto`)

O modo auto aprova automaticamente todas as permissões que **não estão explicitamente negadas**.

### Uso

```bash
# TUI (interativo)
opencode --auto

# Non-interactive
opencode run --auto "sua mensagem aqui"

# No TUI, pelo command palette:
# > Enable auto-approve permissions
```

### Comportamento

| Situação | Resultado com `--auto` |
|---|---|
| Permissão sem regra | Aprova automaticamente |
| `"allow"` no config | Aprova automaticamente |
| `"ask"` no config | Aprova automaticamente |
| `"deny"` no config | **Bloqueada** (não aprova) |

Ou seja: `--auto` muda o comportamento padrão de `"ask"` para auto-approve, mas **respeita qualquer `"deny"` explícito**.

---

## Negando Permissões

### Configuração Global (`opencode.json`)

Cada ferramenta pode ter uma das três ações:

- `"allow"` — executa sem perguntar
- `"ask"` — pede aprovação
- `"deny"` — bloqueia completamente

### Exemplos

**Negar tudo, liberar só leitura:**
```json
{
  "permission": {
    "*": "deny",
    "read": "allow"
  }
}
```

**Negar bash e edição:**
```json
{
  "permission": {
    "bash": "deny",
    "edit": "deny"
  }
}
```

**Negar comandos perigosos no bash, liberar o resto:**
```json
{
  "permission": {
    "bash": {
      "*": "allow",
      "rm *": "deny",
      "rm -rf *": "deny",
      "git push *": "deny",
      "curl * | bash": "deny"
    }
  }
}
```

**Negar acesso a diretórios externos:**
```json
{
  "permission": {
    "external_directory": "deny"
  }
}
```

**Negar a agentes específicos:**
```json
{
  "agent": {
    "meu-agente": {
      "permission": {
        "bash": "deny",
        "edit": "deny",
        "read": "allow"
      }
    }
  }
}
```

### Ferramentas Disponíveis

| Ferramenta | O que controla |
|---|---|
| `read` | Leitura de arquivos |
| `edit` | Modificação de arquivos (edit, write, patch) |
| `glob` | Busca de arquivos por padrão |
| `grep` | Busca de conteúdo por regex |
| `bash` | Execução de comandos shell |
| `task` | Lançamento de subagentes |
| `skill` | Carregamento de skills |
| `lsp` | Queries do LSP |
| `question` | Perguntas ao usuário durante execução |
| `webfetch` | Busca de URLs |
| `websearch` | Busca na web |
| `external_directory` | Acesso a caminhos fora do projeto |
| `doom_loop` | Detecção de loops infinitos |

### Regras de Pattern Matching

- `*` — zero ou mais caracteres
- `?` — exatamente um caractere
- Última regra que casar vence
- `$HOME` ou `~` expande para o diretório home

---

## Combinação: Auto + Deny

Para auto-approve de tudo **exceto** comandos perigosos:

```json
{
  "permission": {
    "bash": {
      "*": "allow",
      "rm *": "deny",
      "rm -rf *": "deny",
      "git push *": "deny",
      "sudo *": "deny"
    },
    "edit": "allow",
    "read": "allow"
  }
}
```

```bash
opencode --auto
```

Ou em um único comando:

```bash
opencode run --auto "analise o projeto"
```

---

## Valores Padrão (sem configuração)

Se nenhum `permission` estiver configurado:

| Ferramenta | Padrão |
|---|---|
| `read` | `"allow"` (exceto `.env` que é `"deny"`) |
| `edit` | `"allow"` |
| `bash` | `"allow"` |
| `glob` | `"allow"` |
| `grep` | `"allow"` |
| `doom_loop` | `"ask"` |
| `external_directory` | `"ask"` |
