# ADR-0008: Observabilidade com OpenTelemetry + Stack Grafana

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0002-backend-python-fastapi]], [[0006-tipo-de-infraestrutura-ec2-docker]]

## Contexto e Problema

Para diagnosticar problemas em produção e entender o comportamento da API
(latência, erros, consultas ao banco, chamadas externas), é preciso coletar
**métricas, logs e traces**. A solução deve ser open source (sem custo de
licença), padronizada e roda na própria EC2 ao lado da aplicação.

## Drivers da Decisão

- Cobrir os três pilares: métricas, logs e traces distribuídos.
- Instrumentação padronizada e independente de fornecedor.
- Custo zero de licença, auto-hospedável na infraestrutura existente.
- Integração nativa com FastAPI, SQLAlchemy, asyncpg e httpx.

## Opções Consideradas

- **OpenTelemetry + Grafana + Prometheus + Loki + Tempo**
- **Stack ELK/Elastic** (Elasticsearch + Logstash/Beats + Kibana + APM)
- **SaaS de observabilidade** (Datadog, New Relic)
- **AWS CloudWatch + X-Ray**

## Decisão

Instrumentar o backend com **OpenTelemetry** (instrumentações de FastAPI,
SQLAlchemy, asyncpg, httpx, logging e system metrics) exportando via OTLP para um
**OpenTelemetry Collector**. A stack de backends de telemetria roda em containers
(`docker-compose.observability.yml`):

- **Prometheus** — coleta e armazena métricas.
- **Loki** — agrega e consulta logs.
- **Tempo** — armazena traces distribuídos.
- **Grafana** — visualiza métricas, logs e traces em dashboards.

A instrumentação é controlada por ambiente (`OTEL_ENABLED`, `OTEL_SERVICE_NAME`,
`OTEL_EXPORTER_OTLP_ENDPOINT`), podendo ser desligada quando não necessária.

## Prós e Contras das Opções

### OpenTelemetry + Grafana stack (escolhida)

- 👍 Padrão aberto e neutro: a instrumentação não fica presa a um fornecedor.
- 👍 Três pilares (métricas/logs/traces) cobertos por ferramentas integradas.
- 👍 Open source e auto-hospedável — custo apenas de infraestrutura.
- 👍 Instrumentação automática para o stack do backend (FastAPI/SQLAlchemy/asyncpg/httpx).
- 👍 Liga/desliga por variável de ambiente — sobrecarga nula quando desativada.
- 👎 Operar e manter vários serviços (Collector, Prometheus, Loki, Tempo, Grafana)
  consome recursos da VM.
- 👎 Maior complexidade inicial de configuração que um SaaS.

### Stack ELK/Elastic

- 👍 Busca de logs poderosa e madura.
- 👎 Elasticsearch é pesado em memória — caro para uma VM única.
- 👎 Traces/métricas menos integrados que na stack Grafana.

### SaaS (Datadog/New Relic)

- 👍 Zero operação, dashboards prontos, alertas sofisticados.
- 👎 Custo recorrente proibitivo para um projeto social.
- 👎 Dados de telemetria saem para terceiros.

### AWS CloudWatch + X-Ray

- 👍 Gerenciado e integrado à AWS.
- 👎 Lock-in no provedor e custo por volume.
- 👎 DX de logs/traces inferior à da stack Grafana para o time.

## Consequências

- **Positivas:** visibilidade completa da aplicação sem custo de licença e sem
  lock-in de instrumentação; dashboards e correlação log↔trace↔métrica no Grafana.
- **Negativas / Trade-offs:** a stack consome CPU/memória na EC2 e exige operação.
  O acionamento por variável de ambiente permite mantê-la desligada quando o custo
  de recursos não se justificar (ex.: ambientes pequenos).
