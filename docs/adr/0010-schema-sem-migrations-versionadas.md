# ADR-0010: Criação de Schema via Bootstrap (sem migrations versionadas)

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0003-banco-de-dados-postgresql-supabase]], [[0002-backend-python-fastapi]]

## Contexto e Problema

O backend usa SQLAlchemy sobre PostgreSQL ([[0003-banco-de-dados-postgresql-supabase]]).
Era preciso decidir como o **schema do banco** é criado e evoluído: por uma
ferramenta de **migrations versionadas** (ex.: Alembic) ou por **geração direta a
partir dos models** no startup. O projeto está em fase de MVP, com schema ainda
volátil e equipe estudantil.

## Drivers da Decisão

- Simplicidade para um MVP com modelo de dados em evolução rápida.
- Baixa cerimônia para uma equipe rotativa.
- Setup de ambiente reproduzível com um comando.

## Opções Consideradas

- **Geração via `bootstrap.py` / `metadata.create_all`** (sem migrations).
- **Migrations versionadas com Alembic.**

## Decisão

Criar o schema a partir dos **models SQLAlchemy** via `app.db.bootstrap`
(`metadata.create_all`) no startup/setup da aplicação, **sem ferramenta de
migration versionada**. Em `ENVIRONMENT=DEVELOPMENT`, o bootstrap também executa
a **população inicial idempotente** (seed). Comandos: `make db-setup` / `dev.bat
db-setup` (Docker) ou `uv run python -m app.db.bootstrap` (local).

> Esta é uma decisão consciente e **temporária**, adequada ao estágio de MVP.
> Recomenda-se reavaliá-la antes do amadurecimento em produção (ver Consequências).

## Prós e Contras das Opções

### Bootstrap / `create_all` (escolhida)

- 👍 Mínima cerimônia: o schema acompanha os models automaticamente.
- 👍 Setup de ambiente reproduzível com um único comando.
- 👍 Ideal enquanto o modelo muda com frequência no MVP.
- 👎 **Não aplica alterações incrementais** a um banco já populado — `create_all`
  cria o que falta, mas não altera colunas/constraints existentes.
- 👎 Sem histórico versionado de mudanças de schema nem rollback estruturado.
- 👎 Risco de divergência entre ambientes conforme o modelo evolui.

### Alembic (migrations versionadas)

- 👍 Evolução incremental, versionada e reversível do schema.
- 👍 Seguro para bancos de produção com dados.
- 👍 Histórico auditável das mudanças.
- 👎 Mais cerimônia e curva de aprendizado.
- 👎 Excesso de overhead enquanto o modelo ainda muda muito no MVP.

## Consequências

- **Positivas:** velocidade e simplicidade no estágio atual; onboarding rápido de
  ambiente.
- **Negativas / Trade-offs:** alterações de schema em bancos já existentes não são
  automatizadas e não há trilha de migração versionada. **Recomendação:** adotar
  **Alembic** (ou equivalente) antes de operar dados reais de usuários em produção
  de forma estável, registrando a mudança em uma nova ADR que supersede esta.
