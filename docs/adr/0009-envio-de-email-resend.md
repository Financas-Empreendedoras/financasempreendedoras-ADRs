# ADR-0009: Envio de E-mails Transacionais com Resend

- **Status:** Aceito
- **Data:** 2026-06-24
- **Decisores:** Equipe Finanças Empreendedoras (AGES)
- **Relacionadas:** [[0004-autenticacao-supabase-auth]], [[0002-backend-python-fastapi]]

## Contexto e Problema

O sistema dispara e-mails transacionais: recuperação de senha, convites de
sociedade (US-12/US-13) e demais notificações de conta. É necessário um serviço
de envio confiável, de integração simples com o backend Python e com boa
entregabilidade, sem operar um servidor SMTP próprio.

## Drivers da Decisão

- Integração rápida via API/SDK no backend FastAPI.
- Boa entregabilidade (reputação de IP, SPF/DKIM gerenciados).
- Custo inicial baixo / plano gratuito para o volume do MVP.
- DX simples para uma equipe estudantil.

## Opções Consideradas

- **Resend**
- **AWS SES**
- **SendGrid**
- **SMTP próprio**

## Decisão

Adotar o **Resend** (SDK oficial `resend`) para envio de e-mails transacionais.
Configuração por ambiente: `RESEND_API_KEY` e `EMAIL_FROM`
(`noreply@financasempreendedoras.com.br`).

## Prós e Contras das Opções

### Resend (escolhida)

- 👍 API moderna e SDK Python oficial — integração quase imediata.
- 👍 DX excelente; pouca configuração para começar a enviar.
- 👍 Entregabilidade e autenticação de domínio (SPF/DKIM) gerenciadas.
- 👍 Plano inicial adequado ao volume do MVP.
- 👎 Mais um fornecedor externo na arquitetura.
- 👎 Custos crescem com o volume além do plano gratuito.

### AWS SES

- 👍 Barato em escala e já dentro do ecossistema AWS ([[0005-provedor-de-infraestrutura-aws]]).
- 👎 Configuração inicial mais trabalhosa (saída do *sandbox*, verificação de domínio).
- 👎 DX menos amigável que a do Resend.

### SendGrid

- 👍 Maduro, com recursos avançados de marketing/transacional.
- 👎 Painel e API mais pesados que o necessário para o MVP.
- 👎 Mudanças recentes de planos/preços reduziram a generosidade do tier gratuito.

### SMTP próprio

- 👍 Sem dependência de terceiros e sem custo de serviço.
- 👎 Entregabilidade ruim sem reputação de IP; alto risco de cair em spam.
- 👎 Operação de servidor de e-mail é complexa e arriscada para o time.

## Consequências

- **Positivas:** e-mails transacionais confiáveis com integração mínima, sem
  operar infraestrutura de e-mail.
- **Negativas / Trade-offs:** dependência de mais um SaaS e de seus limites de
  plano. Como o envio é encapsulado em um serviço do backend, trocar o provedor
  (ex.: para SES) no futuro tem impacto localizado.
