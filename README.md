# 📐 Decisões Arquiteturais do Projeto

Este documento apresenta um resumo das principais **decisões arquiteturais e tecnológicas** definidas para o desenvolvimento do projeto.  
O objetivo é registrar as escolhas realizadas pela equipe, bem como os motivos que justificam cada decisão, facilitando o alinhamento técnico, a organização do desenvolvimento e a evolução futura do sistema.

---

## 🎨 Escolha de Linguagem e Frameworks — Frontend

**Tecnologia escolhida:**  
- **TypeScript**
- **React**
- **Capacitor**

**Motivação:**

- Permite desenvolvimento moderno e componentizado  
- Tipagem estática melhora a manutenção e reduz erros  
- React possui grande comunidade e vasto ecossistema  
- Capacitor possibilita transformar a aplicação web em aplicativo mobile (Android/iOS), reduzindo a necessidade de desenvolvimento nativo

**Alternativas pensadas:**
- React native
- React.js + PWA

---

## ⚙️ Escolha de Linguagem e Frameworks — Backend

**Tecnologia escolhida:**  
- **Python**
- **FastAPI**

**Motivação:**

- Curva de aprendizado simples para a equipe  
- Alta produtividade no desenvolvimento do MVP  
- Excelente suporte para manipulação de documentos e dados (XML, Excel, scraping, etc.)  
- Comunidade muito grande e ampla disponibilidade de bibliotecas  
- Forte potencial de evolução futura em áreas de dados, automação e inteligência artificial
- Facilidade de integração com ferramentas de automação como n8n

**Alternativas pensadas:**
- Java (Spring Boot)
- Typescript (Nest.js)
---

## 🗄️ Escolha do Banco de Dados

**Tecnologia escolhida:**  
- **PostgreSQL (gerenciado via Supabase)**

**Motivação:**

- Banco relacional robusto e amplamente utilizado no mercado 
- Supabase simplifica a gestão da infraestrutura do banco
- Plano gratuito muito generoso

---

## 🔐 Escolha do Serviço de Autenticação

**Tecnologia escolhida:**  
- **Supabase Auth**

**Motivação:**

- Integração simples com frontend e backend  
- Não exige gerenciamento de infraestrutura própria  
- Onboarding rápido para a equipe  
- Permite maior foco no desenvolvimento das regras de negócio  
- Reduz complexidade inicial do sistema  

**Alternativas pensadas:**
- Keycloack
- Cognito
---

## ☁️ Escolha do Provedor de Infraestrutura

**Tecnologia escolhida:**  
- **AWS (Amazon Web Services)**

**Motivação:**

- Grande variedade de serviços integrados  
- Alta escalabilidade e confiabilidade  
- Forte nível de segurança  
- Permite crescimento do sistema sem necessidade de grandes mudanças arquiteturais  
- Ampla adoção no mercado e grande disponibilidade de materiais de estudo  

**Alternativas pensadas:**
- Vercel 

---

## 🧱 Escolha do Tipo de Infraestrutura

**Decisão em análise:**  
- Avaliação entre uso de **máquinas virtuais (VM)** ou **arquitetura serverless**, bem como utilização de banco gerenciado (RDS/Supabase) ou self-managed.

Essa decisão será definida conforme a evolução do projeto, considerando fatores como custo, complexidade operacional e necessidade de escalabilidade.

---

## 🧑‍💻 Escolha da Plataforma de Versionamento

**Ferramentas utilizadas:**  
- **GitHub**
- **GitLab (espelhado)**

**Motivação:**

- Repositório espelhado devido a instabilidades observadas no GitLab  
- Maior praticidade e familiaridade da equipe com o GitHub  
- Garantia de redundância e segurança do código-fonte  

---

## 📦 Estratégia de Organização dos Repositórios

**Decisão:**  
- Utilização de **repositórios separados para frontend e backend**

**Motivação:**

- Melhor organização estrutural do projeto  
- Maior foco das equipes em suas respectivas responsabilidades  
- Melhor controle de tarefas  
- Gerenciamento mais claro de branches e commits  
- Facilita entendimento da arquitetura do sistema

**Alternativas pensadas:**
- Monorepo

---

📌 Este conjunto de decisões busca garantir **organização, produtividade e escalabilidade**, alinhando o projeto a práticas modernas de engenharia de software e preparando a base para futuras evoluções tecnológicas.
