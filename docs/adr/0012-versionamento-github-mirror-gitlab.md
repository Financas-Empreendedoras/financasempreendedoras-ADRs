# ADR-0012: Versionamento no GitHub com Espelhamento para o GitLab

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0011-organizacao-repositorios-polyrepo]], [[0013-ci-cd-github-actions]]

## Contexto e Problema

O programa AGES (PUCRS) mantém um **GitLab institucional**
(`tools.ages.pucrs.br`) como repositório oficial para acompanhamento e auditoria.
Na prática, a equipe observou **instabilidades** nesse GitLab e tem maior
familiaridade com o GitHub. Era preciso conciliar a exigência institucional com a
produtividade do time, sem perder redundância do código.

## Drivers da Decisão

- Conformidade com o requisito institucional de presença no GitLab da AGES (US-27).
- Produtividade e familiaridade da equipe com o GitHub.
- Redundância e segurança do código-fonte.
- Resiliência a instabilidades do GitLab.

## Opções Consideradas

- **GitHub como principal + mirror automático para o GitLab.**
- **GitLab da AGES como repositório principal.**
- **Apenas GitHub** (sem espelhamento).

## Decisão

Usar o **GitHub como repositório principal** de trabalho (PRs, code review, CI/CD)
e **espelhar automaticamente a branch `main` para o GitLab** da AGES via job de CI
após cada merge. As credenciais do GitLab (`GITLAB_USERNAME`, `GITLAB_TOKEN`)
ficam como **secrets** no CI; o push é feito com `git push --force gitlab
main:main` no job `mirror`, que depende da aprovação de lint, type-check, testes e
build.

## Prós e Contras das Opções

### GitHub principal + mirror para GitLab (escolhida)

- 👍 Time trabalha na plataforma que conhece e prefere.
- 👍 Atende ao requisito institucional sem depender da estabilidade do GitLab no dia a dia.
- 👍 Redundância automática do código (dois provedores).
- 👍 Espelhamento condicionado ao sucesso do CI — só código aprovado é propagado.
- 👎 `--force` no destino: o GitLab é tratado como espelho descartável, não como fonte.
- 👎 Mais um passo no pipeline e segredos a gerenciar.

### GitLab da AGES como principal

- 👍 Alinhamento direto com a ferramenta oficial do programa.
- 👎 Instabilidades observadas comprometeriam o fluxo diário da equipe.
- 👎 Menor familiaridade do time; CI/CD e integrações menos convenientes.

### Apenas GitHub

- 👍 Simplicidade máxima.
- 👎 Não cumpre o requisito de espelhamento/auditoria no GitLab da AGES.

## Consequências

- **Positivas:** melhor experiência de desenvolvimento, conformidade institucional
  e redundância do código.
- **Negativas / Trade-offs:** o GitLab fica como espelho unidirecional (sobrescrito
  via `--force`); commits feitos diretamente nele seriam perdidos — por contrato,
  **a fonte da verdade é sempre o GitHub**.
- A automação do mirror é parte do pipeline descrito em [[0013-ci-cd-github-actions]].
