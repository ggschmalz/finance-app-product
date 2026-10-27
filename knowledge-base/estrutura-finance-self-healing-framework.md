# 🤖 Estrutura do Finance Self-Healing Framework (AI-Agnostic)

> **Resumo arquitetural e estrutural do repositório `finance-self-healing-framework`**  
> Documento gerado para a base de conhecimento do Trabalho de Conclusão de Curso (TCC).

---

## 📌 Visão Geral

O repositório **`finance-self-healing-framework`** é um motor autônomo baseado em **Sistemas Multiagentes (SMA)** e **Modelos de Linguagem de Grande Porte (LLMs)** com arquitetura **100% agnóstica de IA**, suportando nativamente:
- **Google Gemini** (Gemini 1.5 Pro, 2.0 Flash, 2.5 Pro)
- **OpenAI** (GPT-4o, GPT-4o-mini, o1, o3-mini)
- **Anthropic Claude** (Claude 3.5 Sonnet, Claude 3.7 Sonnet, Claude 3 Haiku)
- **GitHub Copilot / GitHub Models** (via Azure AI Inference ou proxies Copilot)
- **Modelos Customizados / Locais** (Ollama, vLLM, LM Studio)

Seu propósito primário é executar a **autocura (*self-healing*) de testes End-to-End (E2E)** do Playwright, mitigando a fragilidade (*test flakiness*) decorrente de alterações em seletores CSS, mudanças de layout ou atualizações no DOM da aplicação web sob teste.

---

## 📁 Estrutura de Diretórios e Arquivos

```text
finance-self-healing-framework/
├── agents/                   # Agentes inteligentes do Sistema Multiagentes (SMA)
│   ├── base_agent.py         # Classe abstrata base desacoplada de fornecedor de IA
│   ├── analyst_agent.py      # Agente de triagem de erro e identificação de seletores/Page Objects
│   ├── healer_agent.py       # Agente gerador de código resiliente e refatoração
│   └── verifier_agent.py     # Agente de validação estática e reexecução empírica
├── providers/                # Camada Agnóstica de Provedores de IA (Factory Pattern)
│   ├── base_provider.py      # Interface abstrata BaseLLMProvider
│   ├── factory.py            # Fábrica LLMProviderFactory com auto-detecção
│   ├── gemini_provider.py    # Provedor Google Gemini (SDK google-genai / legado)
│   ├── openai_provider.py    # Provedor OpenAI oficial
│   ├── claude_provider.py    # Provedor Anthropic Claude
│   ├── copilot_provider.py   # Provedor GitHub Copilot / GitHub Models
│   └── custom_provider.py    # Provedor OpenAI-compatible genérico (Ollama/vLLM)
├── tools/                    # Ferramentas auxiliares e de integração
│   ├── test_runner.py        # Execução do Playwright e parsing de relatórios JSON
│   └── git_manager.py        # Versionamento Git (branches, commits convencionais e PRs via gh)
├── cli.py                    # Interface de linha de comando (--provider, --model, --test)
├── config.py                 # Parâmetros de ambiente, caminhos e limites de tentativas
├── orchestrator.py           # Orquestrador central do fluxo de autocura
├── requirements.txt          # Dependências Python do projeto
└── README.md                 # Documentação detalhada do framework
```

---

## 🔄 Fluxo de Execução do Sistema Multiagentes

```mermaid
flowchart TD
    CLI["cli.py (Ponto de Entrada com --provider e --model)"] --> ORCH["orchestrator.py (Orchestrator)"]
    ORCH --> FACT["providers/factory.py (Instancia Gemini/OpenAI/Claude/Copilot)"]
    FACT --> SMA
    ORCH --> RUN["tools/test_runner.py (Executa Playwright)"]
    RUN --> COND{Testes passaram?}
    COND -- Sim --> OK["✅ Sucesso (Nenhuma autocura necessária)"]
    COND -- Não --> SMA

    subgraph SMA ["Ciclo Autônomo de Self-Healing (Agnóstico de IA)"]
        AN["agents/analyst_agent.py (AnalystAgent)"] --> HEAL["agents/healer_agent.py (HealerAgent)"]
        HEAL --> VER["agents/verifier_agent.py (VerifierAgent)"]
        VER -- Falhou & tentativas < máx --> AN
    end

    VER -- Aprovado --> GIT["tools/git_manager.py (Branch + Commit + Pull Request)"]
    GIT --> PR["🎉 PR aberto para revisão humana no GitHub"]
```

---

## 🧩 Detalhamento dos Componentes

### 1. Camada de Provedores de IA (`providers/`)
- **[`base_provider.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/base_provider.py)**: Define o contrato `generate(system_prompt, user_prompt, temperature, max_tokens)` e `is_available()`.
- **[`gemini_provider.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/gemini_provider.py)**: Conecta com a API Gemini do Google com o novo SDK `google-genai` e fallback de segurança.
- **[`openai_provider.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/openai_provider.py)**: Conecta com OpenAI (GPT-4o, o1, o3-mini) suportando proxies corporativos através de `OPENAI_BASE_URL`.
- **[`claude_provider.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/claude_provider.py)**: Integração com a Anthropic Claude API via SDK oficial `anthropic`.
- **[`copilot_provider.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/copilot_provider.py)**: Integração com o ecossistema GitHub Copilot e GitHub Models (`https://models.inference.ai.azure.com`) autenticado via `GITHUB_TOKEN` ou `COPILOT_API_KEY`.
- **[`custom_provider.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/custom_provider.py)**: Suporte para qualquer LLM local via Ollama, vLLM ou LM Studio.
- **[`factory.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/factory.py)**: Fábrica que resolve dinamicamente o provedor solicitado ou detecta automaticamente pela chave de API presente no ambiente.

### 2. Ponto de Entrada e Orquestração
- **[`cli.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/cli.py)**: Interface CLI com opções `--provider {gemini,openai,claude,copilot,custom}`, `--model <nome>` e `--test <spec>`.
- **[`orchestrator.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py)**: Coordena o ciclo de vida da execução, injetando o provedor selecionado nos agentes do SMA.
- **[`config.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/config.py)**: Mapeia caminhos de automação, chaves de API e modelos padrão para cada fornecedor.

### 3. Agentes Especializados (`agents/`)
- **[`base_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/base_agent.py)**: Desacoplado da API de LLM específica; delega para `self.provider.generate(...)`.
- **[`analyst_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py)**: Diagnóstica falhas a partir de logs e do stack trace.
- **[`healer_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/healer_agent.py)**: Refatora o código aplicando localizadores semânticos e boas práticas.
- **[`verifier_agent.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py)**: Aplica o patch e executa a validação empírica e estática.

### 4. Ferramentas e Utilitários (`tools/`)
- **[`test_runner.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/test_runner.py)**: Executa `npx playwright test` e extrai dados do `test-results.json`.
- **[`git_manager.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/git_manager.py)**: Criação de branch isolada e abertura de PR via GitHub CLI (`gh`).
