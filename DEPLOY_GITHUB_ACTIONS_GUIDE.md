# 🚀 Guia de Deploy Automatizado: GitHub Actions + Amazon ECR + AWS SSM

Este documento contém o passo a passo completo e detalhado para configurar a esteira de Integração e Entrega Contínua (CI/CD) com **GitHub Actions**, publicando as imagens Docker do **Frontend** e do **Backend** no **Amazon ECR** e atualizando a aplicação automaticamente na **instância EC2** via **AWS Systems Manager (SSM)**.

---

## 📌 Visão Geral da Arquitetura

* **Nuvem:** AWS (`us-east-1`, Conta: `265005539303`)
* **Hospedagem das Imagens:** Amazon ECR
  * Repositório Backend: `265005539303.dkr.ecr.us-east-1.amazonaws.com/finance-app-backend`
  * Repositório Frontend: `265005539303.dkr.ecr.us-east-1.amazonaws.com/finance-app-frontend`
* **Servidor de Produção:** EC2 `t3.small` (`i-038c7c602ec20f75f` / Elastic IP: `34.237.7.83`)
* **Comunicação Segura (Zero-Trust):** 
  * A porta 22 (SSH) permanece fechada para a internet.
  * O GitHub Actions utiliza o **AWS SSM Run Command** para disparar comandos na EC2.
  * A porta 8000 do Django é interna ao Docker. O **Nginx (Frontend)** escuta na porta 80 e faz o **Reverse Proxy** de chamadas `/api/` e `/admin/` para o container `backend:8000`.

```text
[ Git Push na branch main ]
            │
      ┌─────┴─────────────────┐
      ▼                       ▼
[ Backend Pipeline ]    [ Frontend Pipeline ]
  1. Testes unitários     1. Build React/Vite
  2. Build imagem         2. Build Nginx Image
  3. Push para o ECR      3. Push para o ECR
      │                       │
      └───────────┬───────────┘
                  ▼
       [ AWS SSM Run Command ]
                  │ (Canal criptografado)
                  ▼
   ┌───────────────────────────────┐
   │     Instância EC2 na AWS      │
   │ 1. docker compose pull        │
   │ 2. docker compose up -d       │
   │ 3. python manage.py migrate   │
   └───────────────────────────────┘
```

---

## 🔑 Credenciais e Variáveis de Ambiente Identificadas

Para a execução dos containers na EC2, os seguintes valores foram identificados e consolidados para o ambiente de produção:

| Variável | Valor | Finalidade |
| :--- | :--- | :--- |
| `POSTGRES_USER` | `postgres` | Usuário proprietário do PostgreSQL |
| `POSTGRES_PASSWORD` | `698d0cc4270b4092bffbb85dfe0875e4` | Senha forte do banco de dados |
| `POSTGRES_DB` | `finance_db` | Nome do banco de dados relacional |
| `JWT_SECRET` | `Z9c98oht9EWHFRVp7xET_aCSU7-8M7UXKDvs7_H1IjYkB8veK44gxUG7Tcyg0ljaaCcc2_1tCOt_twCoszOTlQ` | Chave criptográfica forte (Django `SECRET_KEY` e SimpleJWT) |

---

## 📦 PARTE 1: Configuração do Backend (`finance-app-backend`)

### 1.1. Dockerfile
O repositório do backend já possui um `Dockerfile` pronto na raiz:
* Imagem base: `python:3.12-slim`
* Instala dependências de compilação (`gcc`, `libpq-dev`)
* Executa `entrypoint.sh` (espera o banco PostgreSQL e executa `python manage.py migrate`)
* Expõe a porta interna `8000`

### 1.2. Criar Workflow `.github/workflows/deploy.yml`
No repositório `finance-app-backend`, substitua o conteúdo do arquivo `.github/workflows/deploy.yml`:

```yaml
name: Deploy Backend to Amazon ECR & EC2

on:
  push:
    branches: [ main ]
  workflow_dispatch:

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: finance-app-backend

jobs:
  test:
    name: Run Unit Tests
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup Python 3.12
        uses: actions/setup-python@v5
        with:
          python-version: '3.12'
          cache: 'pip'

      - name: Install Dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt

      - name: Run Tests
        env:
          SECRET_KEY: test-secret-key-for-unit-tests
          DEBUG: "True"
        run: |
          python manage.py test

  build-and-deploy:
    name: Build, Push Image & Trigger EC2
    needs: test
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Tag and Push Backend Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG -t $ECR_REGISTRY/$ECR_REPOSITORY:latest .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Trigger EC2 Deploy via AWS SSM
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          EC2_INSTANCE_ID: ${{ secrets.EC2_INSTANCE_ID }}
        run: |
          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "$EC2_INSTANCE_ID" \
            --document-name "AWS-RunShellScript" \
            --parameters commands='[
              "cd /home/ubuntu/app",
              "aws ecr get-login-password --region '${AWS_REGION}' | docker login --username AWS --password-stdin '${ECR_REGISTRY}'",
              "docker compose pull backend",
              "docker compose up -d backend",
              "docker compose exec -T backend python manage.py migrate --noinput"
            ]' \
            --region "$AWS_REGION" \
            --query "Command.CommandId" \
            --output text)

          echo "Comando SSM disparado: $COMMAND_ID. Aguardando execução..."
          aws ssm wait command-executed \
            --command-id "$COMMAND_ID" \
            --instance-id "$EC2_INSTANCE_ID" \
            --region "$AWS_REGION"

          echo "Deploy do Backend concluído com sucesso!"
```

### 1.3. Segredos no GitHub (`finance-app-backend`)
Acesse no GitHub: **Settings > Secrets and variables > Actions > New repository secret**:

| Nome do Segredo | Descrição / Valor |
| :--- | :--- |
| `AWS_ACCESS_KEY_ID` | Chave de acesso do usuário `finance-app-admin` |
| `AWS_SECRET_ACCESS_KEY` | Chave secreta do usuário `finance-app-admin` |
| `EC2_INSTANCE_ID` | `i-038c7c602ec20f75f` |

---

## 🎨 PARTE 2: Configuração do Frontend (`finance-app-frontend`)

### 2.1. Criar `nginx.conf`
Crie o arquivo `nginx.conf` na raiz do projeto `finance-app-frontend`:

```nginx
server {
    listen 80;
    server_name _;

    root /usr/share/nginx/html;
    index index.html;

    # Otimização de entrega
    gzip on;
    gzip_types text/plain text/css application/json application/javascript text/xml application/xml;

    # Proxy reverso para as rotas da API Django
    location /api/ {
        proxy_pass http://backend:8000/api/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Proxy reverso para o painel administrativo do Django
    location /admin/ {
        proxy_pass http://backend:8000/admin/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }

    # Redireciona todas as rotas do React Router para index.html (SPA)
    location / {
        try_files $uri $uri/ /index.html;
    }
}
```

### 2.2. Criar `Dockerfile`
Crie o arquivo `Dockerfile` na raiz do projeto `finance-app-frontend`:

```dockerfile
# ==========================================
# Estágio 1: Build da aplicação React/Vite
# ==========================================
FROM node:22-alpine AS builder

WORKDIR /app

COPY package*.json ./
RUN npm ci

COPY . .

# Argumentos passados durante o build do GitHub Actions
ARG VITE_API_URL=/api
ARG VITE_GOOGLE_CLIENT_ID
ENV VITE_API_URL=$VITE_API_URL
ENV VITE_GOOGLE_CLIENT_ID=$VITE_GOOGLE_CLIENT_ID

RUN npm run build

# ==========================================
# Estágio 2: Nginx de alta performance
# ==========================================
FROM nginx:alpine

COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /app/dist /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
```

### 2.3. Criar Workflow `.github/workflows/deploy.yml`
No repositório `finance-app-frontend`, substitua o conteúdo do arquivo `.github/workflows/deploy.yml`:

```yaml
name: Deploy Frontend to Amazon ECR & EC2

on:
  push:
    branches: [ main ]
  workflow_dispatch:

env:
  AWS_REGION: us-east-1
  ECR_REPOSITORY: finance-app-frontend

jobs:
  build-and-deploy:
    name: Build, Push Image & Trigger EC2
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Configure AWS Credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ env.AWS_REGION }}

      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2

      - name: Build, Tag and Push Frontend Image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          IMAGE_TAG: ${{ github.sha }}
          VITE_API_URL: "/api"
          VITE_GOOGLE_CLIENT_ID: ${{ secrets.VITE_GOOGLE_CLIENT_ID }}
        run: |
          docker build \
            --build-arg VITE_API_URL="$VITE_API_URL" \
            --build-arg VITE_GOOGLE_CLIENT_ID="$VITE_GOOGLE_CLIENT_ID" \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG \
            -t $ECR_REGISTRY/$ECR_REPOSITORY:latest .
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:latest

      - name: Trigger EC2 Deploy via AWS SSM
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          EC2_INSTANCE_ID: ${{ secrets.EC2_INSTANCE_ID }}
        run: |
          COMMAND_ID=$(aws ssm send-command \
            --instance-ids "$EC2_INSTANCE_ID" \
            --document-name "AWS-RunShellScript" \
            --parameters commands='[
              "cd /home/ubuntu/app",
              "aws ecr get-login-password --region '${AWS_REGION}' | docker login --username AWS --password-stdin '${ECR_REGISTRY}'",
              "docker compose pull frontend",
              "docker compose up -d frontend"
            ]' \
            --region "$AWS_REGION" \
            --query "Command.CommandId" \
            --output text)

          echo "Comando SSM disparado: $COMMAND_ID. Aguardando execução..."
          aws ssm wait command-executed \
            --command-id "$COMMAND_ID" \
            --instance-id "$EC2_INSTANCE_ID" \
            --region "$AWS_REGION"

          echo "Deploy do Frontend concluído com sucesso!"
```

### 2.4. Segredos no GitHub (`finance-app-frontend`)
Acesse no GitHub: **Settings > Secrets and variables > Actions > New repository secret**:

| Nome do Segredo | Descrição / Valor |
| :--- | :--- |
| `AWS_ACCESS_KEY_ID` | Chave de acesso do usuário `finance-app-admin` |
| `AWS_SECRET_ACCESS_KEY` | Chave secreta do usuário `finance-app-admin` |
| `EC2_INSTANCE_ID` | `i-038c7c602ec20f75f` |
| `VITE_GOOGLE_CLIENT_ID` | `662162479617-pnmkdj5j19vkju5nucuvbmtbll6lv6ip.apps.googleusercontent.com` |

---

## ⚙️ PARTE 3: Orquestração na Instância EC2 (`docker-compose.yml`)

Para que os comandos disparados pelo SSM funcionem na EC2, o arquivo `/home/ubuntu/app/docker-compose.yml` e o arquivo `/home/ubuntu/app/.env` devem estar presentes na instância.

### 3.1. Conteúdo de `/home/ubuntu/app/.env` na EC2

```env
POSTGRES_USER=postgres
POSTGRES_PASSWORD=698d0cc4270b4092bffbb85dfe0875e4
POSTGRES_DB=finance_db
JWT_SECRET=Z9c98oht9EWHFRVp7xET_aCSU7-8M7UXKDvs7_H1IjYkB8veK44gxUG7Tcyg0ljaaCcc2_1tCOt_twCoszOTlQ
```

### 3.2. Conteúdo de `/home/ubuntu/app/docker-compose.yml` na EC2

```yaml
version: '3.8'

services:
  db:
    image: postgres:16-alpine
    container_name: finance_postgres_db
    restart: unless-stopped
    environment:
      POSTGRES_DB: ${POSTGRES_DB}
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - /home/ubuntu/app/data/postgres:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB"]
      interval: 5s
      timeout: 5s
      retries: 5

  redis:
    image: redis:7-alpine
    container_name: finance_redis
    restart: unless-stopped
    volumes:
      - /home/ubuntu/app/data/redis:/data

  backend:
    image: 265005539303.dkr.ecr.us-east-1.amazonaws.com/finance-app-backend:latest
    container_name: finance_backend
    restart: unless-stopped
    env_file:
      - .env
    environment:
      DB_HOST: db
      DB_PORT: 5432
      DB_NAME: ${POSTGRES_DB}
      DB_USER: ${POSTGRES_USER}
      DB_PASSWORD: ${POSTGRES_PASSWORD}
      SECRET_KEY: ${JWT_SECRET}
      DEBUG: "False"
      ALLOWED_HOSTS: "34.237.7.83,localhost,127.0.0.1,backend,monetizai.app.br,www.monetizai.app.br"
    volumes:
      - /home/ubuntu/app/uploads:/app/uploads
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    expose:
      - "8000"

  frontend:
    image: 265005539303.dkr.ecr.us-east-1.amazonaws.com/finance-app-frontend:latest
    container_name: finance_frontend
    restart: unless-stopped
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - /etc/letsencrypt:/etc/letsencrypt:ro
      - /var/www/certbot:/var/www/certbot:ro
    depends_on:
      - backend
```

---

## 🛠️ Comando Único para Inicializar a EC2 via AWS CLI

Você pode rodar este comando a partir da sua máquina para criar a configuração inicial na EC2 via AWS SSM:

```powershell
aws ssm send-command `
  --instance-ids "i-038c7c602ec20f75f" `
  --document-name "AWS-RunShellScript" `
  --parameters '{"commands":[
    "mkdir -p /home/ubuntu/app/uploads /home/ubuntu/app/data/postgres /home/ubuntu/app/data/redis",
    "cat << \"EOF\" > /home/ubuntu/app/.env\nPOSTGRES_USER=postgres\nPOSTGRES_PASSWORD=698d0cc4270b4092bffbb85dfe0875e4\nPOSTGRES_DB=finance_db\nJWT_SECRET=Z9c98oht9EWHFRVp7xET_aCSU7-8M7UXKDvs7_H1IjYkB8veK44gxUG7Tcyg0ljaaCcc2_1tCOt_twCoszOTlQ\nEOF",
    "chmod 600 /home/ubuntu/app/.env",
    "cat << \"EOF\" > /home/ubuntu/app/docker-compose.yml\nversion: \"3.8\"\nservices:\n  db:\n    image: postgres:16-alpine\n    container_name: finance_postgres_db\n    restart: unless-stopped\n    environment:\n      POSTGRES_DB: $${POSTGRES_DB}\n      POSTGRES_USER: $${POSTGRES_USER}\n      POSTGRES_PASSWORD: $${POSTGRES_PASSWORD}\n    volumes:\n      - /home/ubuntu/app/data/postgres:/var/lib/postgresql/data\n    healthcheck:\n      test: [\"CMD-SHELL\", \"pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB\"]\n      interval: 5s\n      timeout: 5s\n      retries: 5\n  redis:\n    image: redis:7-alpine\n    container_name: finance_redis\n    restart: unless-stopped\n    volumes:\n      - /home/ubuntu/app/data/redis:/data\n  backend:\n    image: 265005539303.dkr.ecr.us-east-1.amazonaws.com/finance-app-backend:latest\n    container_name: finance_backend\n    restart: unless-stopped\n    env_file:\n      - .env\n    environment:\n      DB_HOST: db\n      DB_PORT: 5432\n      DB_NAME: $${POSTGRES_DB}\n      DB_USER: $${POSTGRES_USER}\n      DB_PASSWORD: $${POSTGRES_PASSWORD}\n      SECRET_KEY: $${JWT_SECRET}\n      DEBUG: \"False\"\n      ALLOWED_HOSTS: \"34.237.7.83,localhost,127.0.0.1,backend,monetizai.app.br,www.monetizai.app.br\"\n    volumes:\n      - /home/ubuntu/app/uploads:/app/uploads\n    depends_on:\n      db:\n        condition: service_healthy\n      redis:\n        condition: service_started\n    expose:\n      - \"8000\"\n  frontend:\n    image: 265005539303.dkr.ecr.us-east-1.amazonaws.com/finance-app-frontend:latest\n    container_name: finance_frontend\n    restart: unless-stopped\n    ports:\n      - \"80:80\"\n      - \"443:443\"\n    volumes:\n      - /etc/letsencrypt:/etc/letsencrypt:ro\n      - /var/www/certbot:/var/www/certbot:ro\n    depends_on:\n      - backend\nEOF",
    "chown -R ubuntu:ubuntu /home/ubuntu/app"
  ]}' `
  --region "us-east-1"
```

---

## 🎯 Teste e Verificação Final

1. Faça o commit e push do **Backend**:
   * O GitHub Actions executará os testes unitários, construirá a imagem, fará o push no ECR e atualizará o container na EC2.
2. Faça o commit e push do **Frontend**:
   * O GitHub Actions construirá o build do Vite, empacotará no Nginx, fará o push no ECR e atualizará o container na EC2.
3. Abra o navegador e acesse:
   * **URL da Aplicação:** `http://34.237.7.83`
   * **API / Documentação:** `http://34.237.7.83/api/`
   * **Admin do Django:** `http://34.237.7.83/admin/`
