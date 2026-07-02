# ADR-0004: Autenticação com Supabase Auth

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0003-banco-de-dados-postgresql-supabase]], [[0002-backend-python-fastapi]], [[0009-envio-de-email-resend]]

## Contexto e Problema

O sistema precisa de cadastro, login por e-mail/senha, recuperação de senha e
gerenciamento de sessões, além de controle de acesso por conta (PF/PJ) e por
papel (usuário, sócio com leitura ou leitura/escrita, administrador). Construir e
manter autenticação própria com segurança adequada (hashing, tokens, fluxos de
recuperação) é arriscado e custoso para uma equipe estudantil rotativa.

## Drivers da Decisão

- Não gerenciar infraestrutura própria de identidade.
- Onboarding rápido e foco nas regras de negócio.
- Integração simples com frontend e backend.
- Coerência com a escolha de banco/storage (mesmo provedor).

## Opções Consideradas

- **Supabase Auth**
- **Keycloak** (self-hosted, open source)
- **AWS Cognito**
- **Autenticação própria** (JWT implementado pela equipe)

## Decisão

Adotar **Supabase Auth**. O backend valida os **JWT** emitidos pelo Supabase
(`pyjwt[crypto]`), configurado por `SUPABASE_JWT_SECRET`, `SUPABASE_JWT_AUDIENCE`
(`authenticated`) e `SUPABASE_JWT_ALGORITHM` (`HS256`). O modo de autenticação é
parametrizável (`AUTH_MODE=supabase`), permitindo alternar a estratégia em
ambientes de teste sem alterar a lógica de negócio.

## Prós e Contras das Opções

### Supabase Auth (escolhida)

- 👍 Cadastro, login, sessões e recuperação de senha prontos, sem infra própria.
- 👍 Integração natural com o PostgreSQL/Supabase já adotado ([[0003-banco-de-dados-postgresql-supabase]]).
- 👍 Onboarding rápido — reduz a complexidade inicial do sistema.
- 👍 JWT padrão validável no backend de forma desacoplada.
- 👎 Lock-in no provedor para o fluxo de identidade.
- 👎 Customizações muito específicas de fluxo podem esbarrar nos limites da plataforma.

### Keycloak

- 👍 Open source, sem custo de licença, recursos avançados (SSO, federation).
- 👎 Exige hospedar e operar mais um serviço (alta complexidade operacional).
- 👎 Curva de aprendizado e manutenção pesadas para o time.

### AWS Cognito

- 👍 Gerenciado e integrado ao ecossistema AWS já usado na infra ([[0005-provedor-de-infraestrutura-aws]]).
- 👎 Configuração e DX mais ásperas; menos integrado ao banco do que o Supabase.
- 👎 Não compartilha o mesmo banco da aplicação, exigindo sincronização de perfis.

### Autenticação própria (JWT)

- 👍 Controle e flexibilidade totais.
- 👎 Responsabilidade de segurança (hashing, rotação, recuperação) recai no time — risco alto.
- 👎 Esforço de construção e manutenção desvia o foco do produto.

## Consequências

- **Positivas:** segurança terceirizada a um provedor especializado, time focado
  em negócio, e integração direta com o banco já adotado.
- **Negativas / Trade-offs:** dependência do Supabase para identidade. O
  `AUTH_MODE` configurável e a validação de JWT padrão no backend reduzem o
  acoplamento, deixando aberta a porta para outra estratégia se necessário.
- E-mails transacionais de fluxo de conta usam o **Resend** — ver [[0009-envio-de-email-resend]].
