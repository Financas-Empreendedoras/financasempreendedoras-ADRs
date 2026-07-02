# ADR-0001: Frontend em TypeScript + React + Capacitor

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0002-backend-python-fastapi]], [[0006-tipo-de-infraestrutura-ec2-docker]]

## Contexto e Problema

O produto precisa ser entregue como **aplicativo mobile (Android/iOS)** e, ao
mesmo tempo, como **plataforma web** de administração, atendendo um público de
baixa renda e baixo letramento digital em comunidades de Porto Alegre. A equipe
é formada por estudantes (AGES) com rotatividade semestral, o que exige uma
tecnologia de baixa curva de aprendizado, grande comunidade e capacidade de
entregar Web e Mobile a partir de **uma única base de código**, dado o tamanho
e o tempo limitado da equipe.

## Drivers da Decisão

- Entregar Web e Mobile com um só time e uma só base de código.
- Curva de aprendizado acessível para uma equipe rotativa de estudantes.
- Ecossistema grande, documentação abundante e contratação fácil de mão de obra.
- Segurança de tipos para reduzir defeitos em uma base mantida por muitas pessoas.
- Interface *mobile-first*, componentizada e de baixa complexidade de UX.

## Opções Consideradas

- **React + TypeScript + Capacitor** (web app empacotado como app nativo).
- **React Native** (mobile nativo, web via React Native Web).
- **React.js + PWA** (Progressive Web App, sem empacotamento nativo).

## Decisão

Adotar **TypeScript + React 19 + Vite** como base, empacotando a aplicação web
para Android/iOS com **Capacitor**. Tecnologias complementares: **Ionic** (UI e
roteamento mobile), **shadcn/ui + Tailwind CSS** (design system), **TanStack
Query** (estado de servidor), **React Hook Form + Zod** (formulários e validação)
e **Axios** com SDK gerado a partir do OpenAPI do backend.

A escolha do Capacitor decorre da facilidade de desenvolver para
desktop/mobile/web a partir do mesmo código React: o time escreve uma webapp e o
Capacitor a embala em uma WebView nativa, com acesso a APIs do dispositivo
(câmera para captura de cupons NFG, por exemplo) via plugins.

## Prós e Contras das Opções

### React + TypeScript + Capacitor (escolhida)

- 👍 Uma única base de código serve Web, Android e iOS.
- 👍 Reaproveita 100% do conhecimento de React/web do time — sem aprender APIs nativas.
- 👍 Acesso a recursos do dispositivo (câmera, arquivos) via plugins Capacitor.
- 👍 Build web vira artefato estático servido por Nginx (deploy simples — ver [[0007-reverse-proxy-nginx-tls]]).
- 👎 Performance e fluidez inferiores a um app totalmente nativo (roda em WebView).
- 👎 Recursos nativos muito específicos podem exigir plugins próprios.

### React Native

- 👍 UI verdadeiramente nativa, melhor performance percebida.
- 👎 Web não é cidadão de primeira classe (depende de React Native Web).
- 👎 Componentes/estilos não são os mesmos da web — menos reaproveitamento.
- 👎 Pipeline de build nativo mais complexo para uma equipe estudantil.

### React.js + PWA

- 👍 Mais simples — sem camada de empacotamento nativo.
- 👎 Limitações de PWA em iOS (notificações, instalação, acesso a hardware).
- 👎 Distribuição fora das lojas dificulta adoção pelo público-alvo.

## Consequências

- **Positivas:** velocidade de entrega multiplataforma, time coeso em um só
  stack, design system consistente entre web e mobile, e integração tipada com o
  backend via SDK OpenAPI.
- **Negativas / Trade-offs:** dependência da maturidade dos plugins Capacitor e
  teto de performance da WebView. Caso surja necessidade de experiências
  altamente nativas, parte da UI poderá ter de migrar para módulos nativos.
- A qualidade é sustentada por **Vitest** (testes unitários, meta de 90% de
  cobertura) e **Stryker** (testes de mutação) — ver [[0013-ci-cd-github-actions]].
