# 🔄 Funcionamento do Orquestrador de Autocura (Self-Healing Orchestrator)

> **Documento de especificação funcional e arquitetural do `orchestrator.py`**  
> Base de Conhecimento do Trabalho de Conclusão de Curso (TCC).

---

## 📌 Visão Geral

O arquivo **[`orchestrator.py`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/orchestrator.py)** implementa a classe **`SelfHealingOrchestrator`**, que atua como o **maestro** do framework. 

Sua responsabilidade é governar o ciclo de vida da execução de testes E2E Playwright, intermediar o diálogo e a passagem de bastão sequencial entre os agentes inteligentes do Sistema Multiagentes (SMA) e gerenciar a persistência controlada das correções validadas via Git e GitHub Pull Requests.

---

## 🔁 Diagrama de Sequência do Ciclo de Vida

```mermaid
sequenceDiagram
    autonumber
    actor CLI as cli.py / CI-CD
    participant O as Orchestrator
    participant TR as PlaywrightTestRunner
    participant A as AnalystAgent
    participant H as HealerAgent
    participant V as VerifierAgent
    participant G as GitManager

    CLI->>O: run_pipeline(test_filter)
    O->>TR: run_tests(test_filter)
    alt Todos os testes passaram
        TR-->>O: passed = True (0 falhas)
        O-->>CLI: Retorna True (Sem necessidade de autocura)
    else Houve falha(s)
        TR-->>O: passed = False (lista de TestFailure)
        loop Para cada TestFailure (Tentativas 1 até MAX_HEALING_ATTEMPTS)
            O->>A: run(failure) -> Triagem e causa raiz
            A-->>O: Diagnóstico estruturado + arquivo alvo
            O->>H: run(diagnóstico + código original) -> Refatoração
            H-->>O: Código curado com locators resilientes
            O->>V: run(código curado) -> Validação empírica
            V->>TR: Reexecuta Playwright com o patch em disco
            alt Teste Aprovado na Reexecução
                TR-->>V: passed = True
                V-->>O: verified = True
                opt AUTO_CREATE_PR habilitado
                    O->>G: create_healing_branch()
                    O->>G: commit_changes("fix(e2e): ...")
                    O->>G: push_and_create_pr(body com relatório)
                end
            else Teste ainda Falhou
                TR-->>V: passed = False
                V-->>O: verified = False + Rollback do arquivo
            end
        end
        O-->>CLI: Retorna all_healed (True / False)
    end
```

---

## 🧩 As 4 Etapas do Funcionamento

### 1. Inicialização e Injeção de Dependências (`__init__`)
Ao ser instanciado, o orquestrador prepara o ambiente e orquestra a injeção do modelo de linguagem:
- **Resolução do Provedor de IA:** Invoca [`get_llm_provider(provider_name, model)`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/providers/factory.py), permitindo usar de forma agnóstica Google Gemini, OpenAI, Anthropic Claude ou GitHub Copilot / Models.
- **Instanciação de Ferramentas:** Cria as instâncias de [`PlaywrightTestRunner`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/test_runner.py) e [`GitManager`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/git_manager.py).
- **Instanciação dos Agentes do SMA:** Cria os três agentes especialistas ([`AnalystAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/analyst_agent.py), [`HealerAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/healer_agent.py) e [`VerifierAgent`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/agents/verifier_agent.py)), injetando o provedor configurado.

### 2. Disparo da Pipeline (`run_pipeline`)
- Executa a suíte de testes Playwright via subprocesso (`npx playwright test`).
- Se todos os testes passarem de imediato, emite log de sucesso e encerra a execução retornando `True`.
- Caso testes quebrem, captura as falhas estruturadas (`TestFailure`) contendo:
  - Título do teste
  - Mensagem de erro e stack trace
  - Linha/arquivo de origem e traces/screenshots associados
- Itera sobre cada falha individual através do método de cura `_heal_failure(failure)`.

### 3. Ciclo Autônomo de Autocura (`_heal_failure`)
Para cada falha identificada, o orquestrador executa um laço de repetição com limite configurável (`MAX_HEALING_ATTEMPTS`, padrão: 2 tentativas):

1. **Triagem e Diagnóstico (`AnalystAgent`):**
   - O analista inspeciona o stack trace e o código-fonte atual do Page Object/Spec.
   - Identifica seletor quebrado, asserção que falhou ou timeout de renderização.
   - Emite um relatório com a recomendação técnica de correção.

2. **Geração de Patch Resiliente (`HealerAgent`):**
   - Recebe o relatório do analista e o código TypeScript original.
   - Aplica os padrões modernos do Playwright: substituição de seletores XPath/CSS frágeis por localizadores semânticos orientados ao usuário (`getByRole`, `getByLabel`), respeitando o padrão Page Object Model e proibindo pausas fixas (`waitForTimeout`).

3. **Validação Empírica Test-Driven (`VerifierAgent`):**
   - Executa lint/análise estática das diretrizes de qualidade no código curado.
   - Grava temporariamente o código corrigido no arquivo em disco.
   - Reexecuta o teste correspondente via Playwright:
     - **Se o teste passar:** A autocura é considerada comprovada e o loop é encerrado com sucesso.
     - **Se o teste continuar falhando:** O agente reverte o arquivo em disco para a versão original (*rollback*) e o orquestrador inicia a próxima tentativa (se houver).

### 4. Persistência e Abertura de Pull Request (`_persist_fix`)
Assim que uma autocura é confirmada pelo VerifierAgent (e com `AUTO_CREATE_PR = true`):
- O [`GitManager`](file:///C:/Users/guilh/OneDrive/Documentos/TCC/finance-self-healing-framework/tools/git_manager.py) cria uma branch dedicada:
  `self-healing/<nome-sanitizado-do-teste>-<timestamp>`
- Realiza o commit atômico das alterações seguindo o padrão Conventional Commits:
  `fix(e2e): self-healing aplicado para '<nome-do-teste>'`
- Efetua o push para o repositório remoto e dispara a abertura de um **Pull Request** no GitHub via GitHub CLI (`gh`), anexando o diagnóstico emitido pelo Agente Analista no corpo do PR para auditoria humana.

---

## ⚙️ Parâmetros de Configuração Relevantes

| Parâmetro / Variável | Padrão | Descrição |
| :--- | :--- | :--- |
| `LLM_PROVIDER` | `gemini` | Fornecedor de IA generativa (`gemini`, `openai`, `claude`, `copilot`, `custom`). |
| `SELF_HEALING_MODEL` | Dinâmico por provedor | Modelo a ser invocado (ex.: `gpt-4o`, `gemini-1.5-pro`, `claude-3-5-sonnet-20241022`). |
| `MAX_HEALING_ATTEMPTS` | `2` | Número máximo de iterações do ciclo Analista -> Healer -> Verifier por falha. |
| `AUTO_CREATE_PR` | `true` | Se `true`, cria branch e abre PR no GitHub automaticamente após a cura empírica. |
| `AUTOMATION_DIR` | Auto-detectado | Diretório onde estão os testes Playwright e os Page Objects. |
