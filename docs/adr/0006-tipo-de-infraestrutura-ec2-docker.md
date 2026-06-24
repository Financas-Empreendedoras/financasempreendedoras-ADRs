# ADR-0006: Tipo de Infraestrutura — VM (EC2) com Docker e banco gerenciado

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0005-provedor-de-infraestrutura-aws]], [[0007-reverse-proxy-nginx-tls]], [[0003-banco-de-dados-postgresql-supabase]]

## Contexto e Problema

Definida a AWS como provedor ([[0005-provedor-de-infraestrutura-aws]]), restava
decidir o **modelo de execução**: máquinas virtuais (VM) versus arquitetura
serverless, e banco **gerenciado** versus **self-managed**. A decisão precisava
equilibrar custo (projeto social), simplicidade operacional para uma equipe
estudantil e previsibilidade de comportamento entre os ambientes.

> Esta decisão estava registrada como "em análise" no resumo inicial de
> arquitetura; foi consolidada com a implementação documentada na wiki do projeto.

## Drivers da Decisão

- Custo previsível e baixo.
- Simplicidade operacional e paridade dev/prod.
- Controle do ambiente (instalar Nginx, Certbot, agentes de observabilidade).
- Mínima sobrecarga de administração de banco de dados.

## Opções Consideradas

- **VM única (EC2) executando containers Docker** + banco gerenciado (Supabase).
- **Serverless** (ex.: AWS Lambda + API Gateway + serviços gerenciados).
- **Orquestração de containers** (Kubernetes/ECS) + banco gerenciado.

## Decisão

Adotar uma **instância EC2** executando **containers Docker** independentes para
frontend, backend e proxy reverso (Nginx). O **banco é gerenciado** (Supabase),
evitando operar PostgreSQL self-managed. A mesma composição de containers roda em
desenvolvimento e produção, garantindo paridade de ambiente.

```
EC2
├── Container Nginx (proxy reverso + TLS)
├── Container Frontend (estáticos servidos por Nginx)
└── Container Backend (FastAPI)
        │
        ▼
   Supabase (Postgres + Auth + Storage)
```

## Prós e Contras das Opções

### VM (EC2) + Docker + banco gerenciado (escolhida)

- 👍 Custo baixo e previsível (uma instância) — adequado a um projeto social.
- 👍 Paridade dev/prod: o mesmo `docker compose` funciona em qualquer ambiente.
- 👍 Controle total da VM (Nginx, Certbot, OpenTelemetry Collector).
- 👍 Banco gerenciado elimina backup/tuning/disponibilidade manuais.
- 👍 Conceitualmente simples — fácil de ensinar a novos integrantes.
- 👎 Escalonamento horizontal manual; ponto único de falha na instância.
- 👎 Patching do SO e do host é responsabilidade da equipe.

### Serverless

- 👍 Escala automática e cobrança por uso; sem servidor para manter.
- 👎 Modelo mental e ferramental mais complexos para o time.
- 👎 *Cold starts* e limites de execução complicam cargas como processamento de
  documentos e exportações longas.
- 👎 Paridade local mais difícil de reproduzir fielmente.

### Kubernetes / ECS

- 👍 Orquestração robusta, auto-scaling e self-healing.
- 👎 Sobrecarga operacional e curva de aprendizado desproporcionais ao MVP.
- 👎 Custo e complexidade injustificados para a escala atual.

## Consequências

- **Positivas:** infraestrutura barata, previsível e didática; deploy simples via
  imagens Docker; ambiente reproduzível.
- **Negativas / Trade-offs:** ausência de auto-scaling e ponto único de falha. A
  arquitetura em containers desacoplados (frontend/backend/proxy) deixa o caminho
  aberto para migrar para orquestração caso a escala passe a exigir.
- HTTPS e roteamento são resolvidos pelo Nginx na própria VM — ver
  [[0007-reverse-proxy-nginx-tls]].
