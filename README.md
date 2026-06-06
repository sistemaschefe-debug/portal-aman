# SIIA 2.0

Sistema Integrado de Informações do Aman.

## Arquitetura

```
┌─────────────┐    ┌──────────────────────────────────────┐
│   Traefik   │    │            VM50 (Apps)                │
│   (VM40)    │───▶│                                      │
│  proxy +    │    │  siia-frontend (nginx)   :80         │
│   SSL       │    │    └─ /api/* ──▶ siia-backend :8000  │
│             │    │    └─ /admin/*──▶ siia-backend :8000  │
│             │    │    └─ /static/*─▶ siia-backend :8000  │
│             │    │    └─ /media/*──▶ siia-backend :8000  │
│             │    │                                      │
│             │    │  siia-cadfuncional-frontend :81      │
│             │    └──────────────────────────────────────┘
│             │                   │
│             │    ┌──────────────▼───────────────────────┐
│             │    │         VM45 (Database)              │
│             │    │  PostgreSQL: siia                    │
│             │    └──────────────────────────────────────┘
└─────────────┘
```

## Deploy via Portainer Stack

### Pré-requisitos

- Portainer (VM40) com acesso ao Docker da VM50
- Rede `traefik` criada no Docker (gerenciada pelo Traefik)
- PostgreSQL acessível a partir da VM50 (VM45)

### 1. Configurar variáveis de ambiente

Use o arquivo `stack.env.example` como referência para preencher as variáveis no Portainer:

| Variável | Descrição | Exemplo |
|----------|-----------|---------|
| `POSTGRES_HOST` | IP do PostgreSQL | `10.0.0.45` |
| `POSTGRES_DB` | Nome do banco | `siia` |
| `POSTGRES_USER` | Usuário do banco | `siia` |
| `POSTGRES_PASSWORD` | Senha do banco | — |
| `SECRET_KEY` | Chave secreta Django | gere com `python -c "from django.core.management.utils import get_random_secret_key; print(get_random_secret_key())"` |
| `SIIA_FRONTEND_PORT` | Porta do frontend (IP direto) | `80` |
| `SIIA_HOST` | Domínio (futuro, para Traefik) | `siia.exemplo.br` |

### 2. Criar a stack

1. Acesse o Portainer → **Stacks** → **Add Stack**
2. Nome: `siia2.0`
3. Escolha **Git** (URL do repositório) ou cole o `docker-compose.yml` no **Web Editor**
4. Em **Environment variables**, adicione os valores do passo anterior
5. Clique em **Deploy the stack**

### 3. Acessar

| Serviço | URL |
|---------|-----|
| Frontend (SPA) | `http://<IP-VM50>/` |
| Admin Django | `http://<IP-VM50>/admin/` |
| API | `http://<IP-VM50>/api/` |
| CadFuncional | `http://<IP-VM50>:81/` |

> Com domínios configurados no Traefik: `https://siia.exemplo.br/`

### Credenciais iniciais

- **Usuário**: `admin`
- **Senha**: `admin123`

**Altere a senha no primeiro acesso.**

## Serviços

### siia-backend
Django 6.0 + DRF + PostgreSQL. Gerencia a API REST, autenticação e admin.

### siia-frontend
React 18 + Vite + nginx. SPA que consome a API do backend via proxy reverso no nginx.

### siia-cadfuncional-frontend (opcional)
Módulo funcional independente. Ative com `--profile cadfuncional` no compose.

## Documentação detalhada

Consulte [`siia-backend/docs/`](siia-backend/docs/):

- `QUICKSTART.md` — primeiros passos
- `DEPLOYMENT_PORTAINER.md` — passo a passo completo
- `TECHNICAL_CHECKLIST.md` — validação pré-produção
- `CADDYFILE_INTEGRATION.md` — integração com Caddy (legado)
- `GUIA_ARQUIVOS.md` — estrutura do projeto
# portal-aman
