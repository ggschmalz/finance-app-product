# Documento Mestre de Requisitos (Setup do Projeto)

## 1. Identificação do Projeto
- **Nome do Sistema:** [Nome do Sistema em Teste]
- **Data de Início:** [YYYY-MM-DD]
- **Responsável (Analista/QA):** [Nome do Responsável]

## 2. Contexto e Descrição Geral
> Descreva brevemente o propósito do sistema, o problema que ele resolve e o público-alvo principal.
> 
> *Exemplo: Este sistema é um Portal de Vendas online projetado para permitir que clientes naveguem por produtos, adicionem itens ao carrinho e finalizem compras.*

## 3. Módulos Principais
Liste os grandes módulos do sistema que serão alvos dos testes de jornada (Agente Controlador Tático).
1. [Módulo 1 - ex: Gestão de Utilizadores]
2. [Módulo 2 - ex: Catálogo de Produtos]
3. [Módulo 3 - ex: Checkout e Pagamento]

## 4. Glossário do Domínio
Defina termos técnicos ou jargões de negócio para orientar o Agente LLM durante a fase de manutenção semântica.
- **[Termo 1]:** [Definição]
- **[Termo 2]:** [Definição]

## 5. Diretrizes do Orquestrador (Tolerância a Falhas)
Defina o comportamento esperado do Controlador Executivo diante de falhas nestes módulos.
- **Nível de Logging Padrão:** [DEBUG | INFO | WARNING]
- **Tratamento de Exceções Comuns:** [Ex: Se encontrar ACT_ERROR de autenticação, acionar o plano de contingência "login_usuario"]