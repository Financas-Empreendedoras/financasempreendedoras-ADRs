# 📐 ADRs — Finanças Empreendedoras

Este repositório registra as **Architecture Decision Records (ADRs)** do projeto
**Finanças Empreendedoras** — uma plataforma de gestão financeira para inclusão de
pessoas físicas (PF) e microempreendedores (PJ/MEI) de comunidades de Porto
Alegre, conduzida pela equipe AGES/PUCRS em parceria com a TLC Gestão Educação
Financeira.

Cada ADR documenta **uma decisão arquitetural ou tecnológica**: o contexto, as
forças que a motivaram, as opções avaliadas (com prós e contras) e as
consequências assumidas. As ADRs ficam em [`docs/adr/`](docs/adr/) e seguem o
formato [MADR](https://adr.github.io/madr/).

## 📑 Índice das Decisões

| # | Decisão | Status |
|---|---------|--------|
| [0001](docs/adr/0001-frontend-react-typescript-capacitor.md) | Frontend em TypeScript + React + Capacitor | Aceito |
| [0002](docs/adr/0002-backend-python-fastapi.md) | Backend em Python + FastAPI | Aceito |
| [0003](docs/adr/0003-banco-de-dados-postgresql-supabase.md) | Banco de Dados PostgreSQL (via Supabase) | Aceito |
| [0004](docs/adr/0004-autenticacao-supabase-auth.md) | Autenticação com Supabase Auth | Aceito |
| [0005](docs/adr/0005-provedor-de-infraestrutura-aws.md) | Provedor de Infraestrutura — AWS | Aceito |
| [0006](docs/adr/0006-tipo-de-infraestrutura-ec2-docker.md) | Tipo de Infraestrutura — VM (EC2) com Docker | Aceito |
| [0007](docs/adr/0007-reverse-proxy-nginx-tls.md) | Proxy Reverso com Nginx e TLS (Let's Encrypt) | Aceito |
| [0008](docs/adr/0008-observabilidade-opentelemetry.md) | Observabilidade com OpenTelemetry + Grafana | Aceito |
| [0009](docs/adr/0009-envio-de-email-resend.md) | Envio de E-mails Transacionais com Resend | Aceito |
| [0010](docs/adr/0010-schema-sem-migrations-versionadas.md) | Criação de Schema via Bootstrap (sem migrations) | Aceito |
| [0011](docs/adr/0011-organizacao-repositorios-polyrepo.md) | Organização em Repositórios Separados (polyrepo) | Aceito |
| [0012](docs/adr/0012-versionamento-github-mirror-gitlab.md) | Versionamento no GitHub com mirror para GitLab | Aceito |
| [0013](docs/adr/0013-ci-cd-github-actions.md) | CI/CD com GitHub Actions | Aceito |
| [0014](docs/adr/0014-fluxo-git-gitflow-conventional-commits.md) | Fluxo Git: GitFlow + Conventional Commits | Aceito |

## 🧭 Visão Geral da Arquitetura

```
                         Usuário (Web / Mobile)
                                  │  HTTPS (443)
                                  ▼
            ┌──────────────── AWS EC2 ─────────────────┐
            │  Nginx (proxy reverso + TLS Let's Encrypt) │
            │        ├── /     → Frontend (React/Capacitor, estáticos)
            │        └── /api  → Backend (FastAPI)        │
            │                         │                    │
            │   Observabilidade: OpenTelemetry            │
            │   (Grafana · Prometheus · Loki · Tempo)     │
            └─────────────────────────┼──────────────────┘
                                      ▼
                Supabase (PostgreSQL + Auth + Storage)
                Resend (e-mails transacionais)
```

## 🗂️ Stack Resumido

- **Frontend:** TypeScript · React · Vite · Capacitor · Ionic · shadcn/ui · Tailwind · TanStack Query · Zod
- **Backend:** Python 3.13 · FastAPI · SQLAlchemy (async) · asyncpg · Pydantic · `uv`
- **Dados & Auth:** PostgreSQL 16 (Supabase) · Supabase Auth (JWT)
- **Infra:** AWS EC2 · Docker · Nginx · Let's Encrypt · AWS ECR
- **Observabilidade:** OpenTelemetry · Grafana · Prometheus · Loki · Tempo
- **E-mail:** Resend
- **DevEx / CI-CD:** GitHub (mirror GitLab) · GitHub Actions · GitFlow · Conventional Commits · Vitest/Stryker · pytest

## ✍️ Como adicionar uma nova ADR

1. Copie o formato de uma ADR existente em [`docs/adr/`](docs/adr/).
2. Use o próximo número sequencial: `NNNN-titulo-em-kebab-case.md`.
3. Preencha **Contexto e Problema**, **Drivers da Decisão**, **Opções
   Consideradas**, **Decisão**, **Prós e Contras das Opções** e **Consequências**.
4. Defina o **Status** (`Proposto`, `Aceito`, `Substituído por ADR-XXXX`,
   `Descontinuado`). ADRs não são editadas após aceitas — para mudar uma decisão,
   crie uma nova ADR que **supersede** a anterior.
5. Adicione a linha correspondente ao índice acima.
