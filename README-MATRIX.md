# Ecossistema de Automação E2E com Self-Healing Multiagentes

Projeto de Trabalho de Conclusão de Curso (TCC) focado em **Resiliência e Automação de Testes com Self-Healing através de Sistemas Multiagentes (SMA)**, integrado a uma esteira de entrega contínua (CI/CD) na AWS.

---

## 🏛️ Arquitetura do Sistema

O projeto é estruturado em 4 pilares tecnológicos:

```text
├── automation/               # Suíte E2E com Playwright (AAA + Page Object Model)
├── self_healing/             # Motor Multiagentes de Autocura (Python)
├── terraform/                # Infraestrutura como Código (AWS S3 + IAM)
└── .github/workflows/        # Pipeline CI/CD (GitHub Actions)
```

### 1. Suíte de Testes Playwright (`automation/`)
- **Padrão AAA (Arrange, Act, Assert):** Testes estruturados para clareza e previsibilidade de asserções.
- **Page Object Model (POM):** Encapsulamento de elementos e ações das páginas (`LoginPage`, `DashboardPage`, `TransactionsPage`).
- **Telemetria de Erro:** Captura traces, screenshots e relatórios JSON (`test-results.json`) consumidos diretamente pelos agentes de autocura.

### 2. Sistema Multiagentes de Self-Healing (`self_healing/`)
- 🔍 **Analyst Agent (`analyst_agent.py`):** Inspeciona logs, mensagens de falha do Playwright e identifica qual Page-Object e seletor quebraram.
- 🛠️ **Healer Agent (`healer_agent.py`):** Refatora o código aplicando estratégias resilientes (`getByRole`, expressões regulares, atributos semânticos).
- 🛡️ **Verifier Agent (`verifier_agent.py`):** Analisa o código contra *anti-patterns* e reexecuta o teste empiricamente.
- 🚀 **Orchestrator (`orchestrator.py`):** Coordena o ciclo de tentativas e aciona o `GitManager` para criar branch e submeter o Pull Request com a correção validada.

### 3. Infraestrutura AWS (`terraform/`)
- **Bucket S3 Criptografado (AES256):** Armazena relatórios HTML, traces e screenshots das execuções de teste.
- **Políticas de Lifecycle:** Expiram relatórios após 30 dias para otimização de custos de nuvem.
- **IAM Roles:** Permitem autenticação segura via GitHub Actions para publicação de artefatos.

### 4. Esteira de CI/CD (`.github/workflows/e2e-self-healing.yml`)
- Disparo em `push`, `pull_request` ou manual via `workflow_dispatch`.
- Execução sequencial de testes e disparo imediato do SMA em caso de falha.
- Persistência das evidências na AWS e versionamento da cura no GitHub.

---

## 🚀 Como Executar Localmente

### Pré-requisitos
- Node.js (v18+)
- Python (v3.10+)

### 1. Instalar dependências dos testes Playwright
```bash
cd automation
npm install
npx playwright install --with-deps chromium
```

### 2. Instalar dependências do sistema de Self-Healing
```bash
pip install -r self_healing/requirements.txt
```

### 3. Executar o Orquestrador com Self-Healing
```bash
# Executa todos os testes e auto-recupera se houver falhas:
python -m self_healing.cli

# Ou filtrando por uma suíte específica:
python -m self_healing.cli --test auth.spec.ts
```

---

## 🔑 Variáveis de Ambiente Recomendadas

| Variável | Descrição |
| :--- | :--- |
| `GEMINI_API_KEY` | Chave de API do Google Gemini (ou `OPENAI_API_KEY`) |
| `LLM_PROVIDER` | Provedor de LLM (`gemini` ou `openai`) |
| `AUTO_CREATE_PR` | `true` para abrir PR automaticamente ao curar o teste |
| `AWS_ACCESS_KEY_ID` | Credencial AWS para upload no S3 |
| `AWS_SECRET_ACCESS_KEY` | Credencial AWS para upload no S3 |
| `AWS_S3_BUCKET` | Nome do bucket gerado pelo Terraform |
