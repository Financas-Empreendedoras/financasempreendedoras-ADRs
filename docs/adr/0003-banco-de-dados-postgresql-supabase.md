# ADR-0003: Banco de Dados PostgreSQL (gerenciado via Supabase)

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0002-backend-python-fastapi]], [[0004-autenticacao-supabase-auth]], [[0006-tipo-de-infraestrutura-ec2-docker]]

## Contexto e Problema

O domínio é fortemente relacional: usuários, contas PF e PJ, metas, transações
(receitas/despesas), categorias e convites de sociedade, com forte exigência de
**integridade referencial** e isolamento de dados por conta. O time precisa de um
banco confiável, padronizado no mercado e que não exija operação manual pesada de
infraestrutura, dado o orçamento (projeto social) e a equipe estudantil.

## Drivers da Decisão

- Modelo de dados relacional com integridade referencial e normalização.
- Baixo custo operacional (idealmente plano gratuito generoso).
- Mínimo esforço de administração de banco (backup, disponibilidade).
- Integração natural com o stack de autenticação e storage.

## Opções Consideradas

- **PostgreSQL gerenciado via Supabase**
- **PostgreSQL self-managed** (em container/VM próprios)
- **MySQL/MariaDB gerenciado**
- **Banco NoSQL** (ex.: MongoDB)

## Decisão

Adotar **PostgreSQL 16+** como SGBD, **gerenciado via Supabase**. O acesso pelo
backend é feito com **SQLAlchemy (async) + asyncpg**. Convenções de modelagem:
chaves primárias `UUID` (`uuid4`), colunas de auditoria (`created_at`,
`last_updated_at`, `deleted_at`), **soft delete** (filtro `deleted_at IS NULL`) e
`Enum` para campos de status/tipo/role.

## Prós e Contras das Opções

### PostgreSQL via Supabase (escolhida)

- 👍 Banco relacional robusto e onipresente no mercado.
- 👍 Supabase abstrai infraestrutura: provisão, backups e disponibilidade gerenciados.
- 👍 Plano gratuito generoso — adequado a um projeto de impacto social.
- 👍 Mesmo provedor entrega banco + autenticação + storage, reduzindo integração.
- 👎 Acoplamento ao provedor (lock-in parcial), mitigado por ser Postgres puro.
- 👎 Limites do plano gratuito podem exigir upgrade conforme o crescimento.

### PostgreSQL self-managed

- 👍 Controle total e ausência de lock-in.
- 👎 Equipe assume backup, tuning, atualizações e disponibilidade — custo operacional alto.
- 👎 Desvia o foco do time das regras de negócio.

### MySQL/MariaDB gerenciado

- 👍 Também relacional e amplamente suportado.
- 👎 Recursos avançados (JSONB, tipos ricos, extensões) inferiores ao Postgres.
- 👎 Não vem acoplado a auth + storage como no Supabase.

### NoSQL (MongoDB)

- 👍 Flexibilidade de esquema e escrita rápida.
- 👎 Domínio é relacional — integridade referencial seria reimplementada na aplicação.
- 👎 Relatórios e consultas financeiras ficam mais complexos sem SQL.

## Consequências

- **Positivas:** time foca em negócio em vez de operação de banco; integridade e
  consultas relacionais bem suportadas; sinergia com auth e storage do mesmo provedor.
- **Negativas / Trade-offs:** dependência do Supabase e de seus limites de plano.
  Como é PostgreSQL padrão, uma eventual migração para Postgres self-managed/RDS é
  viável sem reescrever o modelo.
- O schema é criado via `bootstrap.py` no startup, sem migrations versionadas —
  ver [[0010-schema-sem-migrations-versionadas]].
