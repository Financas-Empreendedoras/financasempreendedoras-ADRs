# ADR-0007: Proxy Reverso com Nginx e TLS via Let's Encrypt

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0006-tipo-de-infraestrutura-ec2-docker]], [[0001-frontend-react-typescript-capacitor]], [[0002-backend-python-fastapi]]

## Contexto e Problema

Na mesma EC2 ([[0006-tipo-de-infraestrutura-ec2-docker]]) coexistem o frontend
(porta 8080) e o backend (porta 8000). Precisamos de uma **única porta de
entrada** que receba o tráfego externo, faça **terminação TLS** e roteie as
requisições para o serviço correto, sem expor as portas internas e sem acoplar o
HTTPS a cada aplicação.

## Drivers da Decisão

- Ponto único de entrada, ocultando a topologia interna.
- Terminação e renovação de certificados SSL/TLS centralizadas.
- Roteamento por caminho (`/` → frontend, `/api` → backend).
- Tecnologia leve, performática e familiar.
- Custo zero de certificado (projeto social).

## Opções Consideradas

- **Nginx + Let's Encrypt/Certbot**
- **Traefik** (proxy com gestão automática de certificados)
- **Caddy** (HTTPS automático embutido)
- **AWS Application Load Balancer (ALB) + ACM**

## Decisão

Usar **Nginx** em container Docker dedicado como **proxy reverso**, expondo 80 e
443, com redirecionamento automático de HTTP→HTTPS. Os certificados são emitidos
pelo **Let's Encrypt** via **Certbot** (modo `--standalone`) para o domínio
`tlcgestaofinanceira.com.br` (registros DNS A apontando para o IP público da EC2).
Roteamento: `location / → frontend (8080)` e `location /api → backend (8000)`.
O build de produção do frontend também é servido por Nginx dentro da sua imagem.

## Prós e Contras das Opções

### Nginx + Let's Encrypt/Certbot (escolhida)

- 👍 Padrão de mercado, altíssimo desempenho e pegada de recursos baixa.
- 👍 Centraliza TLS e roteamento; oculta portas internas.
- 👍 Certificados gratuitos e automatizáveis com Certbot.
- 👍 Conhecimento amplamente disponível — fácil para a equipe.
- 👎 Configuração de TLS e renovação é manual/explícita (menos "mágica" que Caddy/Traefik).
- 👎 A emissão `--standalone` exige parar o container na porta 80 momentaneamente.

### Traefik

- 👍 Descoberta dinâmica de serviços e gestão automática de certificados.
- 👎 Mais complexo de configurar para um cenário estático e simples.
- 👎 Abstrações extras desnecessárias para apenas dois serviços.

### Caddy

- 👍 HTTPS automático nativo, configuração mínima.
- 👎 Menos familiar à equipe; ecossistema/exemplos menores que os do Nginx.

### AWS ALB + ACM

- 👍 Gerenciado, certificados automáticos via ACM, integra com auto-scaling.
- 👎 Custo recorrente do balanceador.
- 👎 Atrelaria o roteamento à AWS, reduzindo a paridade com o ambiente local.

## Consequências

- **Positivas:** entrada única e segura, TLS centralizado e gratuito, topologia
  interna protegida e roteamento simples por caminho.
- **Negativas / Trade-offs:** a renovação dos certificados Let's Encrypt precisa
  ser operada/automatizada pela equipe, e a emissão `--standalone` requer uma
  breve parada do container Nginx. A configuração vive versionada junto à infra
  (`nginx.conf`, `docker-compose.proxy.yml`).
