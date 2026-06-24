# ADR-0013: CI/CD com GitHub Actions (lint, testes, build, deploy)

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0011-organizacao-repositorios-polyrepo]], [[0012-versionamento-github-mirror-gitlab]], [[0005-provedor-de-infraestrutura-aws]], [[0006-tipo-de-infraestrutura-ec2-docker]]

## Contexto e Problema

Com o GitHub como plataforma principal ([[0012-versionamento-github-mirror-gitlab]])
e repositórios separados ([[0011-organizacao-repositorios-polyrepo]]), é preciso
garantir qualidade automática (lint, tipos, testes com cobertura mínima) e
**deploy sem intervenção manual** após aprovação, eliminando erros humanos e
mantendo a versão publicada igual ao estado aprovado do repositório.

## Drivers da Decisão

- Verificações automáticas a cada push/PR; build bloqueado em caso de falha.
- Cobertura de testes mínima de **90%** (US-22/US-23).
- Deploy automático após merge na branch principal (US-24/US-25).
- Integração nativa com o GitHub (onde o time já trabalha).

## Opções Consideradas

- **GitHub Actions**
- **GitLab CI**
- **Jenkins** (ou outro servidor de CI self-hosted)

## Decisão

Adotar **GitHub Actions** como plataforma de CI/CD em ambos os repositórios.

**Backend** (`ci.yml`): jobs de `lint` (Ruff), `type-check` (MyPy), `tests`
(pytest com PostgreSQL de serviço), `build`, `mirror` (GitLab — ver
[[0012-versionamento-github-mirror-gitlab]]), `push-image-to-ecr` e `deploy-ec2`.

**Frontend** (`ci.yml` + `mutation.yml`): lint (ESLint), testes (Vitest com
cobertura), **testes de mutação** (Stryker), `mirror`, build da imagem Docker e
`deploy-ec2`.

O deploy publica imagens no **AWS ECR** e atualiza os containers na **EC2**
([[0005-provedor-de-infraestrutura-aws]], [[0006-tipo-de-infraestrutura-ec2-docker]]).
Variáveis sensíveis e credenciais ficam como **secrets** do GitHub (nunca
versionadas). Notificações de PR/review são enviadas ao **Discord**.

## Prós e Contras das Opções

### GitHub Actions (escolhida)

- 👍 Integração nativa com o GitHub — sem servidor de CI para manter.
- 👍 Marketplace rico de actions (checkout, setup, ECR, SSH para EC2).
- 👍 Minutos gratuitos generosos para projetos públicos/educacionais.
- 👍 Secrets e ambientes geridos pela própria plataforma.
- 👎 Lock-in nos workflows YAML específicos do GitHub.
- 👎 Depuração de pipelines pode exigir muitos ciclos de push.

### GitLab CI

- 👍 Poderoso e integrado ao GitLab da AGES.
- 👎 O fluxo principal vive no GitHub; o GitLab é apenas espelho e instável.
- 👎 Rodar o CI no espelho contrariaria a decisão de plataforma principal.

### Jenkins / self-hosted

- 👍 Flexibilidade total e independência de fornecedor.
- 👎 Exige hospedar, atualizar e proteger o servidor de CI — operação pesada.
- 👎 Desproporcional para o tamanho do projeto e da equipe.

## Consequências

- **Positivas:** qualidade garantida automaticamente (lint, tipos, testes, mutação),
  deploy reprodutível e sem passos manuais, e segredos centralizados.
- **Negativas / Trade-offs:** acoplamento aos workflows do GitHub e responsabilidade
  de manter os pipelines YAML. O deploy via SSH/atualização de containers na EC2 é
  um ponto a evoluir caso a infraestrutura passe a usar orquestração.
