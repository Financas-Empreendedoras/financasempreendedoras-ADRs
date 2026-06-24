# ADR-0014: Fluxo de Trabalho com GitFlow e Conventional Commits

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0011-organizacao-repositorios-polyrepo]], [[0013-ci-cd-github-actions]]

## Contexto e Problema

A equipe é grande, estudantil e **rotativa a cada semestre**. Sem convenções
explícitas de branches e mensagens de commit, o histórico fica ilegível e o
onboarding de novos integrantes é lento. É preciso um fluxo simples de ensinar,
que separe código em produção do código em desenvolvimento e padronize as
mensagens de commit.

## Drivers da Decisão

- Padronização fácil de ensinar a cada novo time.
- Histórico legível e rastreável (commit ↔ user story).
- Separação clara entre produção (`main`) e integração (`dev`).
- Compatibilidade com gates de CI e automações.

## Opções Consideradas

- **GitFlow + Conventional Commits**
- **Trunk-Based Development**
- **GitHub Flow** (apenas `main` + feature branches)

## Decisão

Adotar um **GitFlow simplificado** com as branches:

| Branch | Finalidade |
|---|---|
| `main` | Código em produção. Nunca commitar diretamente. |
| `dev` | Integração; base das novas features. |
| `feat/usNN-nome` | Desenvolvimento de funcionalidade, criada a partir de `dev`. |
| `release/versao` | Preparação de versão, criada a partir de `dev`. |
| `hotfix/nome` | Correção urgente em produção, criada a partir de `main`. |

As mensagens seguem **Conventional Commits** (`feat`, `fix`, `refactor`, `chore`,
`test`, `docs`, `perf`, `revert`). No frontend, **Husky** roda hooks de qualidade
localmente antes do commit.

## Prós e Contras das Opções

### GitFlow + Conventional Commits (escolhida)

- 👍 Separação explícita produção/integração reduz risco de quebra em produção.
- 👍 Nomenclatura `feat/usNN-...` liga a branch diretamente à user story.
- 👍 Commits padronizados habilitam changelogs e versionamento semântico futuros.
- 👍 Modelo amplamente documentado — fácil de ensinar a cada semestre.
- 👎 Mais branches e cerimônia (PRs duplos em hotfix) que fluxos enxutos.
- 👎 Branches `dev`/`release` de vida longa podem acumular divergência se mal geridas.

### Trunk-Based Development

- 👍 Integração contínua de verdade, menos divergência de branches.
- 👎 Exige forte cobertura de testes e *feature flags* — maduro demais para o contexto.
- 👎 Mais arriscado com uma equipe iniciante e rotativa.

### GitHub Flow

- 👍 Simples: só `main` + branches de feature.
- 👎 Sem branch de integração, dá menos controle sobre o que entra em produção.
- 👎 Menos adequado a ciclos de release acadêmicos com demonstrações por sprint.

## Consequências

- **Positivas:** histórico legível e rastreável, produção protegida e onboarding
  mais rápido a cada troca de equipe.
- **Negativas / Trade-offs:** a cerimônia extra do GitFlow exige disciplina para
  manter `dev` e `main` sincronizadas e evitar branches de longa duração. Os gates
  de CI ([[0013-ci-cd-github-actions]]) reforçam o cumprimento das convenções.
