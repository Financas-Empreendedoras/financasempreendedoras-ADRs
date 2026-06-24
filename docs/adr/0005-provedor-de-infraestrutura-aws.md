# ADR-0005: Provedor de Infraestrutura — AWS

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0006-tipo-de-infraestrutura-ec2-docker]], [[0007-reverse-proxy-nginx-tls]], [[0013-ci-cd-github-actions]]

## Contexto e Problema

A aplicação (frontend, backend e proxy reverso, em containers Docker) precisa de
um ambiente de hospedagem confiável e escalável, capaz de crescer junto com a
adoção do produto sem grandes mudanças arquiteturais. É necessário registro de
contêineres (registry), execução de serviços e espaço para a futura evolução
(automação, dados, IA).

## Drivers da Decisão

- Ampla variedade de serviços integrados sob um único provedor.
- Escalabilidade e confiabilidade para crescer sem rearquitetura.
- Segurança e maturidade do provedor.
- Larga adoção no mercado → muito material de estudo e mão de obra disponível
  (relevante para uma equipe estudantil rotativa).

## Opções Consideradas

- **AWS (Amazon Web Services)**
- **Vercel**
- Outros provedores cloud (GCP, Azure) — considerados equivalentes à AWS em
  capacidade, mas sem a mesma familiaridade da equipe.

## Decisão

Adotar a **AWS** como provedor de infraestrutura. Os serviços usados incluem
**EC2** (host dos containers — ver [[0006-tipo-de-infraestrutura-ec2-docker]]) e
**ECR** (registry das imagens Docker, consumido pelo pipeline de deploy — ver
[[0013-ci-cd-github-actions]]). O banco e a autenticação permanecem no Supabase
([[0003-banco-de-dados-postgresql-supabase]], [[0004-autenticacao-supabase-auth]]).

## Prós e Contras das Opções

### AWS (escolhida)

- 👍 Catálogo extenso de serviços integrados (EC2, ECR, IAM, etc.).
- 👍 Escalabilidade e confiabilidade comprovadas; cresce sem rearquitetura.
- 👍 Maturidade de segurança e enorme base de documentação/comunidade.
- 👍 Controle total sobre a VM (instala Nginx, Docker, Certbot livremente).
- 👎 Curva de aprendizado e superfície de configuração maiores que PaaS.
- 👎 Exige atenção a custos e à gestão de credenciais/IAM.

### Vercel

- 👍 DX excelente para frontends; deploy de aplicações web quase sem configuração.
- 👍 CDN e HTTPS automáticos.
- 👎 Voltado a front/serverless — menos adequado para hospedar o backend
  containerizado, banco e proxy de forma unificada.
- 👎 Menos controle sobre o ambiente de execução do backend.

### GCP / Azure

- 👍 Capacidades equivalentes às da AWS.
- 👎 Menor familiaridade da equipe e menos material de referência interno.

## Consequências

- **Positivas:** uma única plataforma cobre hospedagem e registry; espaço para
  crescer e adicionar serviços (automação/IA) sem trocar de provedor.
- **Negativas / Trade-offs:** responsabilidade de operar a VM e controlar custos.
  A escolha por VM única (em vez de serviços gerenciados mais caros) mantém o
  custo previsível, ao preço de mais trabalho operacional — ver
  [[0006-tipo-de-infraestrutura-ec2-docker]].
