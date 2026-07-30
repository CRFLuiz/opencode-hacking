# Kali Linux Docker Images

## Imagens Oficiais Disponíveis no Docker Hub

Todas as imagens são atualizadas semanalmente e vêm **sem metapacotes instalados** (apenas o sistema base Debian).

| Imagem | Descrição | Estabilidade | Uso recomendado |
|---|---|---|---|
| `kalilinux/kali-rolling` | Snapshot semanal do repositório `kali-rolling` | Alta | Uso geral, pentest, CTF, laboratórios |
| `kalilinux/kali-last-release` | Último release estável (atualizado trimestralmente) | Máxima | CI/CD, ambientes controlados |
| `kalilinux/kali-bleeding-edge` | `kali-rolling` + repositório bleeding-edge | Média | Quer versões mais recentes que o rolling |
| `kalilinux/kali-dev` | Repositório de desenvolvimento `kali-dev` | Baixa | Desenvolvedores do Kali, testes |
| `kalilinux/kali-experimental` | `kali-dev` + repositório experimental | Mínima | Testes internos do projeto |

---

## Metapacotes do Kali

As imagens Docker são minimalistas. Para ter ferramentas instaladas, use os metapacotes:

| Metapackage | O que inclui | Tamanho (headless) |
|---|---|---|
| `kali-linux-core` | Infraestrutura básica, sem tools ofensivas | ~1.5 GB |
| `kali-tools-top10` | Top 10 ferramentas de segurança | ~5 GB |
| `kali-linux-default` | Tools broadly úteis (padrão do instalador) | ~13 GB |
| `kali-linux-large` | Mais tools em mais categorias | ~19 GB |
| `kali-linux-everything` | Catálogo completo | ~34 GB |

### Instalação dentro do container

```bash
apt update && apt install -y <metapackage>
```

Exemplo:
```bash
apt update && apt install -y kali-linux-headless
```

---

## Tamanhos das Imagens

| Cenário | Tamanho estimado (pull) | Tamanho no disco (container) |
|---|---|---|
| Imagem base (`kali-rolling`) | ~100-200 MB | ~200 MB |
| Base + `kali-linux-core` | ~1 GB | ~1.5 GB |
| Base + `kali-tools-top10` | ~3 GB | ~5 GB |
| Base + `kali-linux-default` | ~8-10 GB | ~13 GB |
| Base + `kali-linux-large` | ~12-15 GB | ~19 GB |
| Base + `kali-linux-everything` | ~20-25 GB | ~34 GB |

**Nota:** O pull da imagem é menor que o tamanho no disco devido à compressão das layers Docker. O tamanho no disco reflete o consumo real após descompactação.

---

## Nossos Dockerfiles

Este projeto builda duas imagens:

- `Dockerfile.rolling` —基于 `kalilinux/kali-rolling` + opencode
- `Dockerfile.bleeding-edge` — 基于 `kalilinux/kali-bleeding-edge` + opencode

### Comando para buildar

```bash
docker compose up --build
```

### Containers resultantes

| Container | Imagem base |
|---|---|
| `kali-rolling-opencode` | `kalilinux/kali-rolling` |
| `kali-bleeding-edge-opencode` | `kalilinux/kali-bleeding-edge` |

### Volume compartilhado

A pasta `./shared` é montada em `/workspace/shared` em ambos os containers.
