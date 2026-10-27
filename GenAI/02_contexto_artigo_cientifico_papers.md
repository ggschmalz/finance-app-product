# Contexto Científico e Revisão do Estado da Arte (Papers e Literatura Acadêmica)

Este documento consolida a revisão sistemática da literatura acadêmica a partir dos 30 artigos e monografias catalogados na pasta `./papers`, estruturada em torno de cinco eixos temáticos prioritários:
1. **Automação Resiliente (*Self-Healing* e Robustez de Testes)**
2. **Workflows Agênticos em Engenharia de Software**
3. **IA Generativa na Garantia de Qualidade (*GenAI for QA*)**
4. **Orquestração Multiagente (*Multi-Agent Systems*)**
5. **Integração e Entrega Contínua para QA (*CI/CD for QA*)**

O objetivo é fundamentar teoricamente e metodologicamente o artigo científico do Trabalho de Conclusão de Curso (TCC), delimitando a lacuna de pesquisa (*research gap*), a proposta arquitetural e as métricas de validação empírica.

---

## 1. Mapeamento e Triagem Sistemática da Literatura

A triagem quantitativa e qualitativa dos 30 artigos resultou na identificação de obras seminais e pesquisas de ponta (2024–2026), destacando-se as seguintes publicações centrais:

| Artigo / Documento | Autores / Instituição | Eixos Principais | Principais Contribuições |
| :--- | :--- | :--- | :--- |
| **Agentes de IA na Automação de Testes: Uma Abordagem Utilizando o Model Context Protocol e Playwright** | Anderson da Rosa Witt, Marcel Campos Inocencio (2026) | Workflow Agêntico, Automação Resiliente, GenAI | Arquitetura integrando Claude Sonnet ao servidor **Playwright MCP**; síntese, execução e reparo autônomo de testes E2E com persistência de conhecimento em grafo, reduzindo tempo em 25,3% e tokens em 33,8%. |
| **ARTeMIS: Agent-based Rewriting and Test Case Management with Intelligent Supervision** | Gabriel Carvalho et al. (UFAM / INDT, 2025) | Orquestração Multiagente, GenAI, Workflow Agêntico | Framework multiagente modular para padronização e reescrita semântica de casos de teste utilizando LLMs, supervisão inteligente e regras iterativas de validação. |
| **Self-healing automation testing with Selenium and ChatGPT API integration to improve the efficiency of the maintenance** | Yunjin Kim, Rand Kouatly (IEEE, 2024/2025) | Automação Resiliente, GenAI, CI/CD | Mecanismo de *self-healing* em tempo de execução integrando Selenium e API do ChatGPT para substituição autônoma de seletores web quebrados. |
| **AI-Driven Self-Healing in Test Automation: A Review of Autonomous Quality Assurance** | Sumit Abhichandani et al. (Visa / Wonderschool / Arista, 2025) | Automação Resiliente, CI/CD, GenAI | Revisão abrangente de frameworks autônomos de QA baseados em ML, NLP e RL para adaptação de scripts em pipelines de CI/CD diante de mudanças dinâmicas na UI. |
| **Economic Sustainability of Self-Healing Test Automation Frameworks in Enterprise Application Development** | Skye Ibarra, Aydin McDaniel (2025) | Automação Resiliente, CI/CD, Orquestração | Modelo empírico de Retorno sobre Investimento (ROI) demonstrando que sistemas autônomos recuperam até 93.500 minutos/mês de capacidade de engenharia em equipes de 50 desenvolvedores. |
| **Automated Test Case Generation in a Real-World System Using a Customized AI Agent: An Experience Report** | Gabrielle et al. (2025) | GenAI, Workflow Agêntico | Relato de experiência empírica na adoção de agentes customizados de IA para geração de casos de teste em sistemas de produção. |
| **Do LLMs Generate Useful Test Oracles? An Empirical Study with an Unbiased Dataset** | Davide Molinelli et al. (Constructor Univ., 2025) | GenAI, Oráculos de Teste | Estudo empírico investigando a capacidade real dos LLMs de sintetizarem oráculos semânticos válidos versus asserções triviais ou alucinadas. |
| **Understanding LLM-Driven Test Oracle Generation** | Adam Bodicoat, Gunel Jahangirova, Valerio Terragni (2025) | GenAI, Oráculos de Teste | Investigação aprofundada dos limites dos LLMs na formulação de asserções funcionais precisas e análise de cobertura de defeitos. |
| **Automação em CI/CD: Impacto na Eficiência e Qualidade do Software** | Revisão Sistemática (2025/2026) | CI/CD para QA, Automação | Síntese de 50 estudos (2024–2026) demonstrando que a transição de pipelines baseados em regras estáticas para pipelines autônomos e preditivos com IA reduz tempo de entrega e incidentes. |
| **The Impact of an Automation System Built with Jenkins on the Efficiency...** | G. Hyun, J. Oak, D. Kim, K. Kim (Sensors, 2024) | CI/CD para QA | Análise empírica do impacto de pipelines de automação contínua de testes na confiabilidade de software e estabilidade de releases. |

---

## 2. Aprofundamento por Eixo Temático

### 2.1. Eixo 1: Automação Resiliente (*Self-Healing*)
- **O Problema da Fragilidade (*Test Fragility* e *Flakiness*):** Historicamente, a automação de testes de interface gráfica (GUI/E2E) sofre com o custo de manutenção derivado de mudanças estéticas e estruturais no Document Object Model (DOM). Classes CSS utilitárias (ex.: Tailwind CSS), componentes reativos e identificadores dinâmicos frequentemente quebram localizadores XPath e CSS estáticos, mesmo quando a regra funcional permanece intacta.
- **Mecanismos de Auto-Recuperação:**
  - *Heurísticas Tradicionais:* Abordagens baseadas em similaridade de strings (Levenshtein) e casamento de árvores DOM (*Tree Edit Distance*).
  - *Abordagens Modernas Orientadas a LLMs:* Como demonstrado por Kim & Kouatly (2025) e Abhichandani et al. (2025), quando um seletor falha em tempo de execução, o framework captura o estado atual do DOM (ou o fragmento relevante da árvore de acessibilidade), submete ao modelo generativo com o contexto semântico da ação pretendida e obtém um novo seletor funcional sem interromper a execução do pipeline.
  - *Sustentabilidade Econômica:* Conforme demonstrado por Ibarra & McDaniel (2025), a manutenção autônoma reduz em até 30% a carga de trabalho de diagnóstico dos engenheiros de QA, viabilizando a sustentabilidade financeira da automação em sprints ágeis curtas.

### 2.2. Eixo 2: Workflows Agênticos
- **Da Geração Estática para o Loop de Agente:** A utilização convencional de LLMs em testes limitava-se a prompts estáticos em que o usuário colava o código da aplicação e pedia um teste unitário. O paradigma agêntico introduz:
  - **Percepção e Ação:** O agente interage com o ambiente real via ferramentas (exceções de console, chamadas HTTP, clique e digitação via browser).
  - **Loop Reflexivo (ReAct / Plan-Execute-Verify):** O agente sintetiza o teste $\rightarrow$ executa no navegador $\rightarrow$ intercepta o log de falha $\rightarrow$ raciocina sobre a discrepância $\rightarrow$ ajusta o código e reexecuta até a validação completa.
  - **Model Context Protocol (MCP):** O trabalho de Witt & Inocencio (2026) consolida o MCP como um divisor de águas: ao invés de codificar scripts rígidos de automação, o agente consome primitivas padronizadas do servidor `Playwright MCP` (ex.: `click`, `fill`, `navigate`, `snapshot`), gerando uma ponte semântica robusta entre o raciocínio do modelo e a interface gráfica do sistema sob teste.

### 2.3. Eixo 3: IA Generativa na Garantia de Qualidade e o Problema do Oráculo
- **Geração de Casos e Massa de Teste:** LLMs demonstraram alta eficácia na expansão de casos de teste a partir de especificações textuais (requisitos, histórias de usuário), identificando cenários de borda que escapam à análise humana superficial.
- **O Problema do Oráculo de Teste (*Test Oracle Problem*):**
  - Os trabalhos de Molinelli et al. (2025) e Bodicoat et al. (2025) alertam para a principal limitação dos geradores automáticos: a geração de testes sem asserções profundas (ou contendo asserções tautológicas/alucinadas).
  - Um teste que apenas clica em botões e verifica se o sistema não gerou erro HTTP 500 é insuficiente para validar integridade contábil em um sistema financeiro. O LLM precisa atuar como um oráculo semântico, correlacionando o saldo exibido no Dashboard com a soma matemática das transações cadastradas.

### 2.4. Eixo 4: Orquestração Multiagente
- **Especialização de Papéis:** O framework ARTeMIS (Carvalho et al., 2025) evidencia que arquiteturas multiagente superam agentes monolíticos em tarefas complexas de QA. A decomposição ideal engloba:
  - *Agente Arquiteto/Planejador:* Analisa o sistema sob teste (rotas, componentes, permissões) e define a matriz de cobertura e cenários de teste.
  - *Agente Gerador/Sintetizador:* Converte o plano em scripts executáveis de Playwright/TypeScript ou Pytest, aplicando padrões de projeto limpos.
  - *Agente Executor & Monitor de Ambiente:* Executa os scripts no navegador headless ou contêiner de teste, capturando logs, screenshots e traces.
  - *Agente de Auto-Reparo e Validação (Supervisor):* Analisa falhas, diferencia bugs reais da aplicação de fragilidade de seletores (*flaky/broken locators*) e regenera os seletores/passos.

### 2.5. Eixo 5: Integração Contínua (CI/CD) para QA Inteligente
- **Shift-Left e Validação Contínua:** Integrar a suíte de testes em pipelines de CI/CD (GitHub Actions, Jenkins, GitLab CI) garante que cada Pull Request passe por verificações determinísticas de regressão.
- **Pipelines Adaptativos com IA:** Conforme a revisão de CI/CD (2025/2026) e Hyun et al. (2024), o estado da arte caminha para pipelines autônomos que:
  - Priorizam dinamicamente a execução dos testes baseando-se no diff do código alterado.
  - Executam agentes de auto-reparo em background durante a esteira de build, abrindo automaticamente PRs de correção de seletores obsoletos.

---

## 3. Delimitação da Lacuna Científica (*Research Gap*)

Apesar dos avanços recentes da literatura, identificam-se lacunas críticas:
1. **Falta de Integração Sistêmica:** A maioria dos trabalhos acadêmicos aborda ou *apenas* a geração de testes via prompts isolados, ou *apenas* um algoritmo específico de self-healing para seletores locais. Há carência de estudos sobre **frameworks compreensivos ponta a ponta** que integrem geração orientada a contexto, execução via agentes (usando padrões como MCP), auto-reparo e validação de oráculos semânticos em aplicações web modernas (React/Django).
2. **Avaliação Empírica de Eficiência e Custo:** Muitos estudos focam exclusivamente em assertividade percentual, negligenciando métricas fundamentais para a indústria: consumo de tokens por cenário, tempo de execução, overhead computacional e estabilidade entre execuções repetidas.
3. **Persistência de Conhecimento e Aprendizado Incremental:** Como demonstrado por Witt & Inocencio (2026), agentes que não mantêm memória de execuções passadas gastam tokens desnecessários redesenhando trajetórias e seletores conhecidos.

---

## 4. Definição do Tema do Artigo Científico do TCC

### 4.1. Título Proposto (Trabalho de Conclusão de Curso)
> **"Framework Agêntico de Automação Resiliente de Testes de Software: Uma Abordagem Integrada com Model Context Protocol, IA Generativa e Self-Healing para Aplicações Web Modernas"**

*(Alternativa em Inglês: "Agentic Framework for Resilient Software Test Automation: An Integrated Approach with Model Context Protocol, Generative AI, and Self-Healing for Modern Web Applications")*

### 4.2. Questão de Pesquisa Central (RQ - Research Question)
> *"Em que medida uma arquitetura agêntica baseada em orquestração de IA Generativa e Model Context Protocol (MCP) é capaz de elevar a resiliência e reduzir o esforço humano e computacional na criação, execução e manutenção de scripts de testes de ponta a ponta em comparação com a automação convencional?"*

### 4.3. Desdobramento em Questões Específicas
- **RQ1 (Assertividade e Cobertura):** Qual a taxa de sucesso do framework na geração autônoma de casos de teste funcionais e de oráculos semânticos válidos sobre fluxos de ponta a ponta?
- **RQ2 (Resiliência e Self-Healing):** Qual a eficácia do agente de auto-reparo em identificar e corrigir autonomamente seletores alterados ou instabilidades de DOM no frontend reativo?
- **RQ3 (Eficiência e Custo de Execução):** Qual é o impacto da reutilização de contexto e memória operacional no tempo de síntese e no consumo de tokens da suíte de testes?
- **RQ4 (Integração e Pipeline):** Como o framework se comporta quando acoplado a um pipeline contínuo de entrega (CI/CD), mitigando a quebra de builds decorrente de testes falsos-positivos?

---

## 5. Metodologia Científica e Protocolo Experimental Proposto

1. **Objeto de Estudo (Sistema Sob Teste - SUT):** A aplicação financeira full-stack (`finance-app-backend` em Django REST Framework e `finance-app-frontend` em React/Vite/Tailwind).
2. **Ambiente Experimental Controlado:**
   - *Baseline (Abordagem Tradicional):* Scripts manuais de Playwright/TypeScript sem recursos de IA ou com seletores estáticos convencionais.
   - *Abordagem Proposta (Framework Agêntico):* Orquestração de agentes autônomos integrando contexto da aplicação (esquema de rotas, componentes, perfis RBAC), execução via Playwright e mecanismo reflexivo de self-healing.
3. **Métricas de Avaliação:**
   - **Pass Rate / Flakiness Rate:** Percentual de testes executados com sucesso em múltiplas rodadas consecutivas.
   - **Self-Healing Success Rate:** Percentual de falhas de seletores corrigidas autonomamente pelo agente sem intervenção manual.
   - **Tempo de Ciclo (Cycle Time):** Tempo médio despendido para planejar, codificar e validar uma nova bateria de testes.
   - **Consumo de Recursos (Token Efficiency):** Total de tokens de entrada e saída por cenário gerado e reparado.
   - **Detecção de Defeitos Reais (Fault Detection Capability):** Capacidade de distinguir entre quebra cosmética de UI (reparável) e regressão funcional real no backend/cálculo financeiro (que deve acusar falha legítima).
