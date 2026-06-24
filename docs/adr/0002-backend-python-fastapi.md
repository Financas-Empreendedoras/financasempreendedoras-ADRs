# ADR-0002: Backend em Python + FastAPI

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0001-frontend-react-typescript-capacitor]], [[0003-banco-de-dados-postgresql-supabase]], [[0010-schema-sem-migrations-versionadas]]

## Contexto e Problema

O backend centraliza a lógica de negócio, autenticação, persistência e
processamento de documentos (notas fiscais, cupons NFG, exportação de relatórios
em `.zip` com CSV + imagens). Precisamos de um framework produtivo para entregar
o MVP em poucos semestres, com uma equipe estudantil rotativa, expondo uma **API
REST** documentada e preparada para evoluir para automação e IA no futuro.

## Drivers da Decisão

- Produtividade e velocidade de entrega do MVP.
- Curva de aprendizado simples e familiaridade da equipe.
- Ecossistema rico para manipulação de dados/documentos (XML, Excel, scraping,
  PDF) e forte potencial em automação e IA (planos futuros: DASMEI, analytics).
- Documentação de API automática (OpenAPI/Swagger) para gerar o SDK do frontend.
- Validação robusta de dados de entrada e saída.

## Opções Consideradas

- **Python + FastAPI**
- **Java + Spring Boot**
- **TypeScript + NestJS**

## Decisão

Adotar **Python 3.13 + FastAPI**, com **SQLAlchemy (async) + asyncpg** para
acesso ao PostgreSQL, **Pydantic** para validação/serialização, **Uvicorn** como
servidor ASGI e **`uv`** como gerenciador de pacotes e ambientes. A arquitetura
segue camadas **Route → Service → Repository → Model/Schema**. A documentação
OpenAPI gerada automaticamente alimenta o SDK tipado consumido pelo frontend.

## Prós e Contras das Opções

### Python + FastAPI (escolhida)

- 👍 Altíssima produtividade; pouca cerimônia para criar endpoints.
- 👍 OpenAPI/Swagger gerado automaticamente — habilita o SDK do frontend.
- 👍 Validação de dados nativa via Pydantic.
- 👍 Ecossistema imbatível para dados, documentos e IA — alinhado aos planos futuros.
- 👍 Suporte assíncrono de primeira classe (async/await) para I/O com banco e APIs.
- 👎 Tipagem dinâmica exige disciplina (mitigado com **MyPy** no CI).
- 👎 Menos "guardrails" arquiteturais que um framework opinativo como Spring.

### Java + Spring Boot

- 👍 Maturidade corporativa, tipagem estática forte, ecossistema robusto.
- 👍 Padrões arquiteturais consolidados e ferramental de larga escala.
- 👎 Verbosidade e curva de aprendizado maiores para uma equipe estudantil.
- 👎 Ciclo de desenvolvimento mais lento; mais cerimônia para o tamanho do MVP.
- 👎 Ecossistema de dados/IA menos conveniente que o do Python.

### TypeScript + NestJS

- 👍 Mesma linguagem do frontend (TypeScript) — um só ecossistema mental.
- 👍 Arquitetura opinativa (módulos, DI) e boa tipagem.
- 👎 Mais *boilerplate* e configuração que o FastAPI.
- 👎 Ecossistema de manipulação de documentos/dados e IA inferior ao do Python.
- 👎 Não traz a vantagem futura de automação/dados que motiva o projeto.

## Consequências

- **Positivas:** entregas rápidas, contrato de API tipado de ponta a ponta
  (OpenAPI → SDK), e base sólida para evoluções em automação e IA.
- **Negativas / Trade-offs:** a tipagem dinâmica do Python é compensada por
  **Ruff** (lint) e **MyPy** (type-check) obrigatórios no CI; a ausência de um
  framework opinativo coloca a responsabilidade da disciplina arquitetural na
  convenção de camadas adotada pelo time.
- Observabilidade instrumentada via OpenTelemetry no próprio backend — ver
  [[0008-observabilidade-opentelemetry]].
