# Backend - WimBelemDon

# **Visão Geral: WBD+ — Monitoramento e Avaliação de Impacto Social**

**Cliente:** WimBelemDon
**Objetivo:** Desenvolver um sistema integrado para o registro contínuo de dados dos educandos.

---

## **Principais Funcionalidades**

### **Cadastro Completo**
- Gestão de dados pessoais dos educandos  

### **Monitoramento**
- Registro de frequência  
- Atendimentos individuais e coletivos  
- Observações por área:
  - Social  
  - Pedagógica  

### **Segurança**
- Controle de acesso por perfis de usuário:
  - Educadores  
  - Coordenação  
  - Administradores


# **2. Stack Tecnológica, Infraestrutura e Configuração**
- **Linguagem:** TypeScript / Node.js
- **Banco de Dados:** PostgreSQL
- **Infra:** Docker & Docker Compose
- **Gerenciador de Pacotes:** Yarn

A infraestrutura do projeto foi desenhada para ser escalável, segura e automatizada, utilizando serviços de nuvem da AWS e orquestração via Docker.

---

## **2.1. Infraestrutura de Nuvem e Deploy (AWS & CI/CD)**

O projeto foi hospedado na **AWS (Amazon Web Services)**, adotando uma abordagem parcial de *Infrastructure as Code* por meio de scripts de deploy e pipelines de CI/CD.

### **Servidor de Aplicação (Compute)**
- Instância **AWS EC2** rodando Linux (**Amazon Linux 2** ou **Ubuntu**).

### **Container Registry**
- As imagens Docker da aplicação foram construídas e versionadas no **AWS ECR (Elastic Container Registry)**  
  Repositório: `wbd-mais-ages`.

### **Pipeline de CI/CD (GitHub Actions)**
Workflow: **Deploy to AWS EC2**

Etapas automatizadas:

1. Checkout do código  
2. Configuração das credenciais AWS  
3. Construção da imagem Docker e *push* para o ECR  
4. Conexão SSH com a instância EC2  
5. Atualização das variáveis de ambiente (`.env.production`) a partir dos **GitHub Secrets**  
6. *Pull* da nova imagem  
7. Reinício dos serviços via **Docker Compose**

---

## **2.2. Containerização e Orquestração**

O ambiente de produção é totalmente conteinerizado, garantindo paridade com o ambiente de desenvolvimento e facilitando a escalabilidade.

---

## **Docker Compose**

O ambiente orquestra **quatro serviços principais** dentro da mesma rede `app-network`:

---

### **1. api-wbd**

- Backend desenvolvido no framework **NestJS (Node.js)**.  
- O comando de inicialização executa uma esteira de preparação antes de subir o servidor:

  - **`yarn prisma:migrate:prod`**  
    Executa `prisma migrate deploy`, aplicando migrações pendentes no esquema de produção de forma segura.

  - **`yarn prisma:seed:prod`**  
    Executa o script compilado `node dist/prisma/seed-prod.js` para popular o banco com dados essenciais de produção.

  - Inicialização da aplicação principal:  
    **`node dist/main`**

---

### **2. db-wbd**

- Banco de dados **PostgreSQL 16 (Alpine)**.  
- Persistência dos dados garantida pelo volume Docker: **`wbd_database`**

---

### **3. webserver**

- Servidor **Nginx** atuando como *reverse proxy*.  
- Funções principais:
  - Gerencia o tráfego HTTP/HTTPS  
  - Encaminha requisições para a API  
  - Serve arquivos estáticos usados na verificação de domínio para o certificado SSL

---

### **4. certbot**

- Serviço automatizado da **Let’s Encrypt**  
- Responsável por:
  - Geração inicial dos certificados SSL  
  - Renovação periódica automática  
- Garante comunicação segura (**HTTPS**) entre os usuários e o servidor

---

## **2.3. Armazenamento e Autenticação (Tecnologias Específicas)**

As tecnologias empregadas para Storage e Auth:

---

### **Armazenamento (Storage)**

A aplicação utiliza **Firebase Storage** para armazenar arquivos estáticos como:
- Documentos enviados
- Fotos de perfil
- Outros anexos relacionados ao escopo do projeto

**Funcionamento:**
- O backend gera URLs assinadas ou utiliza diretamente o SDK do Firebase  
- Evita uso do sistema de arquivos local na instância EC2  
- Maior robustez e escalabilidade

---

### **Autenticação e Gestão de Identidade**

A autenticação é feita via **Firebase Authentication**, integrado ao backend através do **Firebase Admin SDK**.

#### **Fluxo de Segurança**
1. O Frontend autentica o usuário no Firebase  
2. Um token JWT é gerado  
3. O token é enviado ao backend no cabeçalho das requisições  
4. A API valida a integridade e origem do token usando as credenciais acima  
5. O backend não precisa gerenciar senhas no PostgreSQL

## **2.4. Inicialização de Acesso Administrativo (Admin Seed)**

Para garantir que o sistema possua um superusuário acessível logo após o primeiro deploy, utilizamos um **script de Seed de Produção**.  
Esse processo automatiza a criação do primeiro administrador no banco PostgreSQL, sincronizando-o com uma conta previamente criada no **Firebase Authentication**.

---

### **Como funciona o processo (Fluxo de Bootstrap)**

- **Script de seed:** `src/prisma/seed-prod.ts`  
  - É executado automaticamente em cada deploy via o comando `yarn prisma:seed:prod` (definido no `package.json` e referenciado no `docker-compose`).
- **Idempotência:** O script foi desenhado para ser idempotente — pode ser executado várias vezes sem duplicar registros ou provocar erros.
- **Principais etapas executadas pelo script:**
  1. **Verificação de variáveis:** Confere se as variáveis de ambiente `PROD_ADMIN_*` estão presentes.
  2. **Busca de existência:** Consulta o banco para verificar se já existe um usuário com o e-mail informado.
  3. **Criação condicional:**
     - **Se o usuário NÃO existir:** cria um novo registro na tabela `User`, atribui `Role.admin` e vincula o registro ao `uidFirebase` informado.
     - **Se o usuário JÁ existir:** registra no log `Admin user already exists` e encerra sem alterar os dados existentes.

---

### **Configuração obrigatória (pré-requisitos)**

Antes do seed criar o administrador, é necessário executar um passo manual no console do Firebase e garantir que as variáveis de ambiente estejam configuradas como **Secrets** no pipeline de CI/CD.

**Passo a passo (manual):**
1. Acesse o **Console do Firebase** do projeto.  
2. Na aba **Authentication**, crie manualmente um usuário com **e-mail e senha** (será o super-administrador).  
3. Copie o **UID** do usuário gerado pelo Firebase (usado para vincular o Auth ao banco).

---

### **Variáveis de ambiente necessárias (GitHub Secrets / .env.production)**

| Variável                 | Descrição                                                  | Exemplo                         |
|--------------------------|-------------------------------------------------------------|---------------------------------|
| `PROD_ADMIN_EMAIL`       | E-mail utilizado no cadastro criado no Firebase.            | `admin@wimbelemdon.com.br`      |
| `PROD_ADMIN_FULLNAME`    | Nome completo que será exibido no sistema para o admin.     | `Administrador Master`          |
| `PROD_ADMIN_FIREBASE_ID` | UID do usuário criado no Firebase (copiado do console).     | `7A2jks...9Lka`                  |

---

### **Observações e boas práticas**

- **Segurança:** Armazene `PROD_ADMIN_*` como **Secrets** no GitHub e nunca no repositório em texto simples.  
- **Consistência:** Como o script é idempotente, ele pode ser mantido na pipeline e executado em cada deploy sem risco de duplicação.

### Criação dos demais usuários
Uma vez criado um usuário administrador, os demais usuários poderão ser criados.


---
# **3. Configuração de Variáveis de Ambiente**

Para que o deploy funcione corretamente, todas as variáveis abaixo devem ser configuradas como **Secrets** no repositório do GitHub  
(**Settings > Secrets and variables > Actions**).  
O pipeline se encarrega de injetá-las no arquivo **.env.production** dentro do servidor.

---

## **3.1. Variáveis de Banco de Dados**

| Variável            | Descrição                                            | Exemplo                                            |
|---------------------|--------------------------------------------------------|----------------------------------------------------|
| **DATABASE_URL**     | String de conexão completa para o Prisma/TypeORM.     | `postgresql://user:pass@db-wbd:5432/db`            |
| **POSTGRES_USER**    | Usuário administrador do PostgreSQL.                  | `admin`                                            |
| **POSTGRES_PASSWORD**| Senha do administrador do banco.                      | `senha_segura_123`                                 |
| **POSTGRES_DB**      | Nome do banco de dados a ser criado.                  | `wbd_database`                                     |

---

## **3.2. Variáveis do Firebase (Integração)**

Estas credenciais são obtidas no Firebase Console:  
**Configurações do Projeto > Contas de Serviço**.

| Variável                 | Descrição                                             | Exemplo                                        |
|--------------------------|---------------------------------------------------------|------------------------------------------------|
| **FIREBASE_PROJECT_ID**  | ID único do projeto no Firebase.                       | `wbd-mais-ages`                                |
| **FIREBASE_CLIENT_EMAIL**| E-mail da Service Account.                             | `firebase-adminsdk-xxx@...`                    |
| **FIREBASE_PRIVATE_KEY** | Chave privada para assinatura de tokens. (Com `\n`).    | `-----BEGIN PRIVATE KEY-----\nMII...`          |
| **FIREBASE_STORAGE_BUCKET** | Bucket para upload de arquivos.                   | `wbd-mais-ages.appspot.com`                    |

---

## **3.3. Variáveis de Infraestrutura e Domínio**

| Variável                | Descrição                                               | Exemplo                             |
|-------------------------|-----------------------------------------------------------|-------------------------------------|
| **DOMAIN**              | Domínio público onde a API será acessada.                | `api.wimbelemdon.com.br`            |
| **EMAIL**               | E-mail para registro do certificado SSL (Let’s Encrypt). | `devops@ages.pucrs.br`              |
| **NGINX_CONF_CONTENT**  | Conteúdo do arquivo `nginx.conf` (texto ou Base64).       | `server { listen 80; ... }`         |
| **DOCKER_COMPOSE_PROD...** | Conteúdo do arquivo `docker-compose.prod.yml`.       | *(Conteúdo YAML)*                   |

---

## **3.4. Variáveis de Administração Inicial (Seed)**

Usadas para criar automaticamente o **primeiro usuário administrador** do sistema.

| Variável                   | Descrição                                   | Exemplo                         |
|----------------------------|-----------------------------------------------|---------------------------------|
| **PROD_ADMIN_EMAIL**       | E-mail do super-administrador.               | `admin@wimbelemdon.com.br`      |
| **PROD_ADMIN_FULLNAME**    | Nome completo do administrador.              | `Administrador do Sistema`      |
| **PROD_ADMIN_FIREBASE_ID** | UID do usuário admin no Firebase Auth.       | `Asd7890asd7890...`             |

---

## **3.5. Credenciais da AWS e Infraestrutura (GitHub Secrets)**

Estas variáveis são fundamentais para que o **GitHub Actions** consiga:

- Autenticar-se na AWS  
- Construir a imagem Docker  
- Enviá-la para o registro **ECR**  
- Conectar-se ao servidor **EC2** via SSH  
- Executar o processo completo de deploy

---

### **Variáveis e Descrição Técnica**

| Variável                  | Descrição Técnica e Uso no Script                                                                 |
|---------------------------|----------------------------------------------------------------------------------------------------|
| **AWS_ACCESS_KEY_ID**     | ID da Access Key do usuário IAM.<br>Usado na etapa **Configure AWS credentials** para autenticar o ambiente do GitHub Actions na AWS. |
| **AWS_SECRET_ACCESS_KEY** | Chave Secreta correspondente ao ID acima.<br>Permite ao GitHub Actions fazer *push* da imagem para o ECR. |
| **AWS_ACCOUNT_ID**        | ID numérico da conta AWS.<br>Utilizado para montar dinamicamente a URL do registro Docker (**ECR_REGISTRY**).<br>Exemplo: `123456789012.dkr.ecr.us-east-2.amazonaws.com`. |
| **EC2_HOST_IP**           | Endereço IP público (ou DNS) da instância EC2.<br>Usado pela action `appleboy/ssh-action` para estabelecer a conexão SSH onde o script de deploy é executado. |
| **EC2_SSH_PRIVATE_KEY**   | Chave privada `.pem` da instância EC2.<br>Permite autenticação SSH como usuário `ec2-user`.<br>**Importante:** deve conter os cabeçalhos corretos:<br>`-----BEGIN RSA PRIVATE KEY-----` / `-----END RSA PRIVATE KEY-----` |

---
## 4. Database Schema
<img width="1000" height="1000" alt="wimbelemdon-diagrama" src="https://github.com/user-attachments/assets/56351a2f-6f33-403b-bf2d-c1ed967554e1" />

## 5. API & Rotas
- **Documentação:** Acessar `/docs` (Swagger).

## 6. Limitações e Dívidas Técnicas (O que NÃO foi implementado)

Esta seção documenta decisões arquiteturais tomadas devido a restrições de tempo ou recursos, e que **devem ser priorizadas** por futuras equipes para garantir a segurança e a auditabilidade do sistema em produção.

### 6.1. Infraestrutura de Banco de Dados em Produção
Atualmente, o banco de dados PostgreSQL roda dentro de um container Docker na mesma instância EC2 que a aplicação (`db-wbd` no `docker-compose.prod.yml`). Embora funcional para *startups* rápidas, esta abordagem é **inadequada para produção a longo prazo** pelos seguintes motivos:

* **Ausência de Rotina de Backup:** Não foi implementado nenhum mecanismo automatizado de *dump* ou backup dos dados. Se o volume do Docker corromper ou a instância EC2 for terminada/excluída acidentalmente, **todos os dados serão perdidos irreversivelmente**.
* **Ponto Único de Falha:** A aplicação e o banco competem pelos mesmos recursos (CPU/RAM) da mesma máquina virtual.
* **Recomendação:** Migrar o banco de dados para um serviço gerenciado (como **AWS RDS**) ou, no mínimo, implementar um *CronJob* no servidor que realize o `pg_dump` diário e envie o arquivo para um bucket S3.

### 6.2. Auditoria e Logs de Consulta
Não foi criada uma estrutura para **Logs de Consulta (Audit Logs)**.
* **O que falta:** O sistema não possui uma tabela ou mecanismo para registrar *quem* acessou ou modificou determinados registros sensíveis (ex: histórico de qual usuário visualizou a ficha de anamnese de um educando).
* **Impacto:** Em caso de uso indevido da plataforma ou vazamento de informações, não há rastro digital no banco de dados para auditoria.