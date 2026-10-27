# 🔐 Guia de Configuração: GitHub Secrets para CI/CD

Este guia detalha exatamente quais segredos (*Repository Secrets*) devem ser cadastrados em cada um dos seus repositórios no GitHub para que os fluxos de deploy automatizado via **GitHub Actions** funcionem perfeitamente.

---

## 📌 Onde Configurar os Segredos no GitHub

Para cada repositório:
1. Acesse o repositório no GitHub (ex: `https://github.com/ggschmalz/finance-app-backend`).
2. Clique na aba superior **Settings** (Configurações).
3. No menu lateral esquerdo, clique em **Secrets and variables** e selecione **Actions**.
4. Clique no botão verde **New repository secret**.
5. Preencha o **Name** e o **Secret** conforme as tabelas abaixo e clique em **Add secret**.

---

## 1. Repositório: `finance-app-backend`

URL: `https://github.com/ggschmalz/finance-app-backend/settings/secrets/actions`

| Nome do Segredo (Secret) | Valor a Preencher | Onde Obter |
| :--- | :--- | :--- |
| `AWS_ACCESS_KEY_ID` | Ex: `AKIAIOSFODNN7EXAMPLE` | Console da AWS > IAM > Chaves de Acesso |
| `AWS_SECRET_ACCESS_KEY` | Ex: `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` | Console da AWS > IAM > Chaves de Acesso |
| `AWS_REGION` | `us-east-1` | Região onde a infraestrutura foi criada |
| `EB_APP_NAME` | `finance-app-backend` | Nome da aplicação no Beanstalk |
| `EB_ENV_NAME` | `finance-app-dev-env` | Nome do ambiente no Beanstalk |

> **O que o workflow faz:** A cada `git push` na branch `main`:
> 1. Executa os testes unitários do Django (`python manage.py test`).
> 2. Se os testes passarem, empacota o código em um arquivo ZIP.
> 3. Envia para o AWS Elastic Beanstalk e atualiza o servidor Gunicorn com as migrações aplicadas.

---

## 2. Repositório: `finance-app-frontend`

URL: `https://github.com/ggschmalz/finance-app-frontend/settings/secrets/actions`

| Nome do Segredo (Secret) | Valor a Preencher | Onde Obter |
| :--- | :--- | :--- |
| `AWS_ACCESS_KEY_ID` | Ex: `AKIAIOSFODNN7EXAMPLE` | Console da AWS > IAM > Chaves de Acesso |
| `AWS_SECRET_ACCESS_KEY` | Ex: `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY` | Console da AWS > IAM > Chaves de Acesso |
| `AWS_REGION` | `us-east-1` | Região onde a infraestrutura foi criada |
| `S3_BUCKET_NAME` | Ex: `finance-app-dev-frontend-abc123` | Output do Terraform: `frontend_s3_bucket` |
| `CLOUDFRONT_DISTRIBUTION_ID` | Ex: `E1A2B3C4D5E6F7` | Output do Terraform: `cloudfront_distribution_id` |
| `VITE_API_URL` | Ex: `http://finance-app-dev.eba-xxx.us-east-1.elasticbeanstalk.com/api` | Output do Terraform: `backend_url` + `/api` |
| `VITE_GOOGLE_CLIENT_ID` | `662162479617-pnmkdj5j19vkju5nucuvbmtbll6lv6ip.apps.googleusercontent.com` | Google Cloud Console Credentials |

> **O que o workflow faz:** A cada `git push` na branch `main`:
> 1. Instala as dependências (`npm ci`).
> 2. Compila a aplicação Vite (`npm run build`) com as variáveis injetadas.
> 3. Sincroniza a pasta `dist/` com o Bucket S3 (`aws s3 sync`).
> 4. Cria a invalidação de cache no CloudFront (`aws cloudfront create-invalidation`).

---

## 3. Disparo Manual (Opcional)

Além do disparo automático a cada `git push`, ambos os workflows possuem a opção `workflow_dispatch`. Isso significa que você pode disparar o deploy manualmente a qualquer momento pela interface do GitHub:
1. Vá até a aba **Actions** do repositório no GitHub.
2. Selecione o workflow no menu esquerdo (ex: *Deploy Backend to AWS Elastic Beanstalk*).
3. Clique em **Run workflow** e confirme na branch `main`.
