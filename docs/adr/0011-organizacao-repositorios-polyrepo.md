# ADR-0011: Organização em Repositórios Separados (polyrepo)

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0012-versionamento-github-mirror-gitlab]], [[0013-ci-cd-github-actions]]

## Contexto e Problema

O sistema tem frentes distintas — frontend (web/mobile) e backend (API) — com
stacks, pipelines e ritmos de release diferentes. Era preciso decidir entre
manter tudo em um **monorepo** ou em **repositórios separados** por componente.

## Drivers da Decisão

- Separação clara de responsabilidades entre as frentes.
- CI/CD e controle de branches independentes por componente.
- Clareza de organização para uma equipe estudantil grande e rotativa.

## Opções Consideradas

- **Repositórios separados (polyrepo):** um para frontend, um para backend.
- **Monorepo:** frontend e backend no mesmo repositório.

## Decisão

Usar **repositórios separados** no GitHub:
`financasempreendedoras-frontend` e `financas-empreendedoras-backend` (além deste
repositório de **ADRs**). Cada repositório tem seu próprio CI, fluxo de branches e
ciclo de deploy. O contrato entre eles é a **API REST** (OpenAPI), com o frontend
consumindo um **SDK gerado** a partir do schema do backend.

## Prós e Contras das Opções

### Repositórios separados (escolhida)

- 👍 Cada equipe foca no seu repositório, com responsabilidades nítidas.
- 👍 CI/CD, permissões e branches independentes por componente.
- 👍 Histórico de commits limpo e específico de cada frente.
- 👍 Pipelines mais rápidos (cada push roda apenas o necessário).
- 👎 Mudanças que cruzam front e back exigem coordenação entre dois PRs.
- 👎 Sem versionamento atômico de uma feature que toca os dois lados.

### Monorepo

- 👍 Commit/PR atômico abrangendo front e back; refatorações cruzadas mais simples.
- 👍 Tooling e padrões compartilhados em um só lugar.
- 👎 CI mais complexo (precisa detectar o que mudou para não rodar tudo).
- 👎 Histórico e permissões misturados; maior atrito para uma equipe iniciante.

## Consequências

- **Positivas:** organização e foco, pipelines enxutos e fronteiras de
  responsabilidade claras.
- **Negativas / Trade-offs:** features ponta-a-ponta demandam coordenação entre
  repositórios. O **SDK OpenAPI gerado** mitiga o risco de divergência de
  contrato entre frontend e backend.
- O espelhamento de cada repositório para o GitLab é tratado em
  [[0012-versionamento-github-mirror-gitlab]].
