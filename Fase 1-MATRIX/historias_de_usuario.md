# Catálogo de Histórias de Uso (User Stories) - MonetizAI

Este documento reúne o catálogo formal de Histórias de Uso da aplicação **MonetizAI (Finance App)**, derivado diretamente dos requisitos funcionais, regras de negócio e restrições mapeados no [Documento Mestre de Requisitos](./documento_mestre_de_requisitos.md). Cada história segue estritamente o template padrão da **Fase 1**, enriquecida com linguagem de negócios BDD/Gherkin, oráculos objetivos e passos de teste orientados para execução e manutenção autônoma por agentes inteligentes (Controlador Tático e Controlador Executivo).

---

## Sumário das Histórias de Uso

| ID | Nome da História | Módulo | Prioridade | Requisitos Rastreáveis |
| :--- | :--- | :--- | :--- | :--- |
| [US-AUT-01](#história-de-uso-us-aut-01---autenticação-federada-via-google-oauth2) | Autenticação Federada via Google OAuth2 | Módulo 1: AUT | Alta | RF-AUT-01, RF-AUT-02, RN-AUT-01, RN-AUT-02 |
| [US-AUT-02](#história-de-uso-us-aut-02---renovação-transparente-de-sessão-jwt) | Renovação Transparente de Sessão JWT | Módulo 1: AUT | Alta | RF-AUT-03, RF-AUT-04, RN-AUT-03, RN-AUT-04 |
| [US-AUT-03](#história-de-uso-us-aut-03---encerramento-seguro-de-sessão-logout) | Encerramento Seguro de Sessão (Logout) | Módulo 1: AUT | Média | RF-AUT-05 |
| [US-USR-01](#história-de-uso-us-usr-01---bloqueio-preventivo-e-notificação-de-usuário-pendente) | Bloqueio Preventivo e Notificação de Usuário Pendente | Módulo 2: USR | Alta | RF-USR-01, RN-USR-01 |
| [US-USR-02](#história-de-uso-us-usr-02---gestão-administrativa-de-contas-e-papéis) | Gestão Administrativa de Contas e Papéis | Módulo 2: USR | Alta | RF-USR-02, RF-USR-03, RN-USR-02 |
| [US-USR-03](#história-de-uso-us-usr-03---exclusão-administrativa-de-contas-de-usuários) | Exclusão Administrativa de Contas de Usuários | Módulo 2: USR | Média | RF-USR-04, RF-USR-05, RN-USR-03 |
| [US-TRN-01](#história-de-uso-us-trn-01---cadastro-de-nova-transação-financeira) | Cadastro de Nova Transação Financeira | Módulo 3: TRN | Alta | RF-TRN-01, RF-TRN-08, RN-TRN-01, RN-TRN-03, RN-TRN-04 |
| [US-TRN-02](#história-de-uso-us-trn-02---listagem-isolada-e-resumo-contábil-reativo) | Listagem Isolada e Resumo Contábil Reativo | Módulo 3: TRN | Alta | RF-TRN-02, RF-TRN-05, RN-TRN-01, RN-TRN-05 |
| [US-TRN-03](#história-de-uso-us-trn-03---atualização-de-lançamento-financeiro) | Atualização de Lançamento Financeiro | Módulo 3: TRN | Alta | RF-TRN-03, RF-TRN-08, RN-TRN-02 |
| [US-TRN-04](#história-de-uso-us-trn-04---exclusão-definitiva-de-transação) | Exclusão Definitiva de Transação | Módulo 3: TRN | Média | RF-TRN-04, RN-TRN-02 |
| [US-TRN-05](#história-de-uso-us-trn-05---filtragem-multicritério-e-busca-em-tempo-real) | Filtragem Multicritério e Busca em Tempo Real | Módulo 3: TRN | Média | RF-TRN-06, RF-TRN-07 |
| [US-TRN-06](#história-de-uso-us-trn-06---prevenção-contra-descarte-involuntário-de-formulário-sujo) | Prevenção contra Descarte Involuntário de Formulário | Módulo 3: TRN | Baixa | RF-TRN-09 |
| [US-DSH-01](#história-de-uso-us-dsh-01---consolidação-anual-de-indicadores-orçamentários) | Consolidação Anual de Indicadores Orçamentários | Módulo 4: DSH | Alta | RF-DSH-01, RF-DSH-02, RN-DSH-01, RN-DSH-02 |
| [US-DSH-02](#história-de-uso-us-dsh-02---acompanhamento-gráfico-de-evolução-e-categorias) | Acompanhamento Gráfico de Evolução e Categorias | Módulo 4: DSH | Média | RF-DSH-03, RF-DSH-04, RF-DSH-05 |
| [US-DSH-03](#história-de-uso-us-dsh-03---monitoramento-cambial-em-tempo-real-com-fallback) | Monitoramento Cambial em Tempo Real com Fallback | Módulo 4: DSH | Baixa | RF-DSH-06, RN-DSH-03 |
| [US-CFG-01](#história-de-uso-us-cfg-01---customização-de-aparência-modo-escuro-e-paletas) | Customização de Aparência (Modo Escuro e Paletas) | Módulo 5: CFG | Média | RF-CFG-01, RF-CFG-02, RF-CFG-05, RN-CFG-01 |
| [US-CFG-02](#história-de-uso-us-cfg-02---configuração-regional-de-moeda-e-internacionalização) | Configuração Regional de Moeda e Idioma | Módulo 5: CFG | Média | RF-CFG-03, RF-CFG-04, RF-CFG-05, RN-CFG-02 |

---

# História de Uso: US-AUT-01 - Autenticação Federada via Google OAuth2

## 1. Metadados
- **Módulo:** Módulo 1 - Autenticação Federada e Controle de Sessão (AUT)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-AUT-01`, `RF-AUT-02`, `RN-AUT-01`, `RN-AUT-02`

## 2. Descrição Funcional
> **COMO UM** Usuário novo ou recorrente do MonetizAI  
> **EU QUERO** Autenticar-me utilizando minha conta do Google através de um único clique  
> **PARA QUE** Eu acesse o sistema com agilidade e segurança sem necessidade de memorizar credenciais adicionais.

## 3. Critérios de Aceitação
1. **Cenário 1: Autenticação bem-sucedida de usuário já registrado**
   - **Dado que** o usuário está na tela de login `/login`,
   - **Quando** o usuário completa o fluxo de login com sucesso no componente do Google OAuth2,
   - **Então** o sistema deve enviar a credencial (`credential`) para o endpoint `POST /api/auth/google/`,
   - **E** receber os tokens JWT (`access` e `refresh`) e as informações de perfil (`email`, `name`, `picture`, `role`),
   - **E** armazenar os tokens e dados de sessão no `localStorage`,
   - **E** redirecionar o usuário com papel `STANDARD` ou `ADMIN` para a tela principal `/`.

2. **Cenário 2: Primeiro acesso de novo usuário (Criação Sob Demanda)**
   - **Dado que** um novo usuário autentica com credencial válida do Google com um email inexistente no banco,
   - **Quando** a API processa a credencial em `POST /api/auth/google/`,
   - **Então** um novo registro na tabela `auth_user` deve ser criado com `username=email`,
   - **E** um novo registro `Profile` deve ser gerado automaticamente pelo sinal Django com `role = 'UNASSIGNED'`,
   - **E** o usuário deve receber o payload de autenticação com `role: "UNASSIGNED"`.

3. **Cenário 3: Rejeição de credencial inválida ou expirada**
   - **Dado que** a credencial informada é inválida, forjada ou expirou,
   - **Quando** o backend tenta validar o token com o serviço do Google,
   - **Então** a API deve responder com status HTTP `401 Unauthorized` e mensagem `{"error": "Token do Google inválido ou expirado"}`,
   - **E** o frontend deve exibir alerta de falha de autenticação sem salvar nenhum token no `localStorage`.

## 4. Passos de Teste (Setup Inicial)
1. Iniciar o navegador e navegar para a rota `/login`.
2. Verificar se o container de autenticação social `[data-testid="google-login-wrapper"]` está visível e habilitado.
3. Simular o evento de sucesso de autenticação injetando um token `credential` válido de teste.
4. Validar chamada de rede `POST /api/auth/google/` com código de retorno HTTP `200 OK`.
5. Verificar se `localStorage.getItem('accessToken')` e `localStorage.getItem('refreshToken')` não são nulos.
6. Assegurar que a rota ativa no navegador mudou para `/` (ou `/waiting` se papel for `UNASSIGNED`).

---

# História de Uso: US-AUT-02 - Renovação Transparente de Sessão JWT

## 1. Metadados
- **Módulo:** Módulo 1 - Autenticação Federada e Controle de Sessão (AUT)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-AUT-03`, `RF-AUT-04`, `RN-AUT-03`, `RN-AUT-04`

## 2. Descrição Funcional
> **COMO UM** Usuário autenticado com sessão em andamento  
> **EU QUERO** Que o sistema renove silenciosamente meu token de acesso expirado  
> **PARA QUE** Minhas operações e requisições não sejam interrompidas bruscamente enquanto eu utilizo a plataforma.

## 3. Critérios de Aceitação
1. **Cenário 1: Renovação transparente e reexecução de requisições pendentes**
   - **Dado que** o `accessToken` expirou, mas existe um `refreshToken` válido no `localStorage`,
   - **Quando** qualquer requisição protegida (ex.: `GET /api/transactions/`) responder com status HTTP `401 Unauthorized`,
   - **Então** o interceptor do Axios deve pausar a requisição e enfileirá-la,
   - **E** disparar automaticamente `POST /api/auth/token/refresh/` enviando o `refreshToken`,
   - **E** ao receber o novo `access token`, atualizar o `localStorage` e os cabeçalhos padrão,
   - **E** reprocessar a requisição original com sucesso, sem que o usuário perceba qualquer falha.

2. **Cenário 2: Expurgo de sessão quando o refresh token expirar**
   - **Dado que** tanto o `accessToken` quanto o `refreshToken` expiraram ou são inválidos,
   - **Quando** o interceptor tenta chamar `POST /api/auth/token/refresh/` e recebe HTTP `401`,
   - **Então** o sistema deve limpar as chaves `accessToken`, `refreshToken` e `user` do `localStorage`,
   - **E** forçar o redirecionamento imediato da aplicação para a rota `/login`.

## 4. Passos de Teste (Setup Inicial)
1. Definir no `localStorage` um `accessToken` propositalmente inválido ou expirado e um `refreshToken` válido.
2. Disparar uma ação que requisite a API, como navegar para `/` ou acionar `transactionService.getAll()`.
3. Interceptar o tráfego de rede e validar a sequência de chamadas:
   - Primeira chamada: `/api/transactions/` retorna HTTP `401`.
   - Chamada intermediária: `/api/auth/token/refresh/` retorna HTTP `200` com `{ "access": "<novo_token>" }`.
   - Segunda chamada (retry): `/api/transactions/` reexecutada com novo token no cabeçalho `Authorization: Bearer <novo_token>` retornando HTTP `200`.
4. Verificar se a interface renderizou a lista de transações com êxito sem deslogar o usuário.

---

# História de Uso: US-AUT-03 - Encerramento Seguro de Sessão (Logout)

## 1. Metadados
- **Módulo:** Módulo 1 - Autenticação Federada e Controle de Sessão (AUT)
- **Prioridade:** Média
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-AUT-05`

## 2. Descrição Funcional
> **COMO UM** Usuário autenticado  
> **EU QUERO** Encerrar minha sessão explicitamente através de um botão de saída  
> **PARA QUE** Meus dados financeiros permaneçam protegidos contra acessos não autorizados no dispositivo.

## 3. Critérios de Aceitação
1. **Cenário 1: Logout realizado a partir do cabeçalho da aplicação**
   - **Dado que** o usuário está autenticado e visualizando qualquer tela privada,
   - **Quando** o usuário clica no botão de logout no cabeçalho (`Header.tsx`),
   - **Então** as chaves `accessToken`, `refreshToken` e `user` devem ser expurgadas do `localStorage`,
   - **E** a aplicação deve redirecionar o usuário imediatamente para a tela `/login`.

2. **Cenário 2: Logout a partir da tela de espera (Waiting)**
   - **Dado que** um usuário pendente (`UNASSIGNED`) está na rota `/waiting`,
   - **Quando** ele clica no botão de sair/logout na tela de espera,
   - **Então** o armazenamento local deve ser limpo e o usuário deve ser redirecionado para `/login`.

3. **Cenário 3: Tentativa de acesso a rotas privadas após logout**
   - **Dado que** o logout foi concluído,
   - **Quando** o usuário tenta acessar via barra de endereços as URLs `/`, `/dashboard` ou `/settings`,
   - **Então** o componente `ProtectedRoute` deve interceptar e redirecionar compulsoriamente para `/login`.

## 4. Passos de Teste (Setup Inicial)
1. Efetuar login com usuário válido e certificar que a rota atual é `/`.
2. Localizar no cabeçalho o botão de logout contendo o ícone de saída e tooltip `Sair` / `Logout` (seletor resiliente a internacionalização: `button[title="Sair"], button[title="Logout"]` ou `getByRole('button', { name: /sair|logout/i })`).
3. Clicar no botão de logout.
4. Validar se a URL atual mudou para `/login`.
5. Executar inspeção do navegador: verificar se `localStorage.getItem('accessToken') === null`.
6. Tentar forçar navegação direta para `/dashboard` e confirmar redirecionamento para `/login`.

---

# História de Uso: US-USR-01 - Bloqueio Preventivo e Notificação de Usuário Pendente

## 1. Metadados
- **Módulo:** Módulo 2 - Gestão de Acesso Baseada em Funções (RBAC) e Administração (USR)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-USR-01`, `RN-USR-01`

## 2. Descrição Funcional
> **COMO UM** Novo usuário registrado cujo papel ainda é "Aguardando Atribuição" (`UNASSIGNED`)  
> **EU QUERO** Visualizar uma tela informativa explicando o status pendente da minha conta  
> **PARA QUE** Eu compreenda que preciso aguardar a liberação de acesso por um administrador da plataforma.

## 3. Critérios de Aceitação
1. **Cenário 1: Redirecionamento automático de usuário pendente para tela de espera**
   - **Dado que** o usuário efetuou login com sucesso e possui papel `UNASSIGNED`,
   - **Quando** ele tenta acessar a página inicial `/` ou qualquer rota privada operacional,
   - **Então** o componente `ProtectedRoute` deve redirecioná-lo compulsoriamente para `/waiting`.

2. **Cenário 2: Conteúdo informativo na tela de espera**
   - **Dado que** o usuário está na tela `/waiting`,
   - **Então** deve ser exibida saudação com seu primeiro nome,
   - **E** mensagem descritiva de status "Pendente" ("Aguardando Atribuição"),
   - **E** um botão funcional de Logout.

3. **Cenário 3: Bloqueio estrito no nível da API (Backend Enforcement)**
   - **Dado que** um usuário com papel `UNASSIGNED` envia requisição REST com token Bearer válido para `GET /api/transactions/` ou `GET /api/dashboard/`,
   - **Então** a permissão customizada `IsStandardOrAdmin` do DRF deve bloquear a requisição e responder com status HTTP `403 Forbidden`.

## 4. Passos de Teste (Setup Inicial)
1. Autenticar no sistema com usuário de perfil `UNASSIGNED`.
2. Validar que a URL navegada é automaticamente direcionada para `/waiting`.
3. Inspecionar a interface e confirmar que a frase "Status: Pendente" está visível.
4. Tentar navegar manualmente para a rota `/dashboard` e confirmar que o sistema retorna para `/waiting`.
5. Disparar chamada de API `GET /api/transactions/` com o token deste usuário e checar resposta HTTP `403 Forbidden`.

---

# História de Uso: US-USR-02 - Gestão Administrativa de Contas e Papéis

## 1. Metadados
- **Módulo:** Módulo 2 - Gestão de Acesso Baseada em Funções (RBAC) e Administração (USR)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-USR-02`, `RF-USR-03`, `RN-USR-02`

## 2. Descrição Funcional
> **COMO UM** Administrador da plataforma (`ADMIN`)  
> **EU QUERO** Consultar todos os usuários registrados e alterar suas funções no sistema  
> **PARA QUE** Eu possa aprovar novos membros, conceder privilégios ou revogar acessos conforme as políticas de segurança.

## 3. Critérios de Aceitação
1. **Cenário 1: Visualização da listagem de usuários por administrador**
   - **Dado que** o usuário logado possui papel `ADMIN`,
   - **Quando** ele acessa a página `/users`,
   - **Então** o sistema deve disparar `GET /api/users/` e renderizar a tabela com todos os usuários cadastrados,
   - **E** exibir as colunas Nome, Email, Função e Data de Registro.

2. **Cenário 2: Alteração de papel de usuário (Ex.: UNASSIGNED para STANDARD)**
   - **Dado que** o administrador visualiza um usuário com função "Pendente" (`UNASSIGNED`),
   - **Quando** o administrador seleciona a opção "Padrão" (`STANDARD`) no dropdown de função da linha,
   - **E** confirma o diálogo de segurança,
   - **Então** o frontend deve enviar uma requisição `PATCH /api/users/<id>/` com `{"role": "STANDARD"}`,
   - **E** a API deve responder com status HTTP `200 OK`,
   - **E** o papel deve ser atualizado no banco de dados e refletido imediatamente na interface.

3. **Cenário 3: Bloqueio de acesso para usuários não administradores**
   - **Dado que** um usuário com papel `STANDARD` tenta acessar a rota `/users` ou disparar `GET /api/users/`,
   - **Então** o frontend deve redirecioná-lo para a tela `/`,
   - **E** a API backend deve retornar status HTTP `403 Forbidden`.

## 4. Passos de Teste (Setup Inicial)
1. Efetuar login com usuário detentor do papel `ADMIN`.
2. Clicar no link de navegação "Usuários" na barra lateral e verificar chegada em `/users`.
3. Validar chamada `GET /api/users/` com resposta HTTP `200 OK` e listagem de usuários.
4. Localizar usuário de teste na lista e alterar o valor do select de função para `STANDARD`.
5. Confirmar a mensagem de confirmação do navegador.
6. Validar envio do payload `PATCH /api/users/<id>/` com `{ "role": "STANDARD" }` e resposta HTTP `200 OK`.
7. Recarregar a página e certificar que o papel permaneceu persistido como `STANDARD`.

---

# História de Uso: US-USR-03 - Exclusão Administrativa de Contas de Usuários

## 1. Metadados
- **Módulo:** Módulo 2 - Gestão de Acesso Baseada em Funções (RBAC) e Administração (USR)
- **Prioridade:** Média
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-USR-04`, `RF-USR-05`, `RN-USR-03`

## 2. Descrição Funcional
> **COMO UM** Administrador da plataforma (`ADMIN`)  
> **EU QUERO** Remover permanentemente uma conta de usuário cadastrada  
> **PARA QUE** Eu possa expurgar usuários indevidos ou atender a solicitações de exclusão de dados.

## 3. Critérios de Aceitação
1. **Cenário 1: Exclusão confirmada de conta de usuário**
   - **Dado que** o administrador está na página `/users`,
   - **Quando** ele clica no botão "Excluir" correspondente a um usuário e confirma a ação,
   - **Então** o sistema deve disparar uma requisição `DELETE /api/users/<id>/`,
   - **E** a API deve responder com status HTTP `204 No Content`,
   - **E** o registro do usuário e seu perfil associado devem ser removidos do banco de dados,
   - **E** a linha do usuário deve desaparecer da tabela na interface.

2. **Cenário 2: Cancelamento da solicitação de exclusão**
   - **Dado que** o administrador clica no botão "Excluir" de um usuário,
   - **Quando** ele rejeita ou cancela o diálogo de confirmação,
   - **Então** nenhuma requisição HTTP `DELETE` deve ser enviada e o usuário deve permanecer intacto.

## 4. Passos de Teste (Setup Inicial)
1. Acessar `/users` autenticado como `ADMIN`.
2. Identificar um usuário de teste específico na listagem.
3. Clicar no botão `Excluir` da respectiva linha.
4. No diálogo nativo de confirmação do navegador (`window.confirm`), confirmar a operação (ex.: via `page.on('dialog', dialog => dialog.accept())` no Playwright).
5. Inspecionar requisição de rede: validar envio de `DELETE /api/users/<id>/` com resposta HTTP `204 No Content`.
6. Verificar que a linha do usuário foi removida do DOM e não é mais visível na tabela.

---

# História de Uso: US-TRN-01 - Cadastro de Nova Transação Financeira

## 1. Metadados
- **Módulo:** Módulo 3 - Gestão de Lançamentos Financeiros e Transações (TRN)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-TRN-01`, `RF-TRN-08`, `RN-TRN-01`, `RN-TRN-03`, `RN-TRN-04`

## 2. Descrição Funcional
> **COMO UM** Usuário habilitado (`STANDARD` ou `ADMIN`)  
> **EU QUERO** Registrar uma nova receita ou despesa preenchendo descrição, valor, data e categorias  
> **PARA QUE** Minha movimentação financeira seja contabilizada e passe a integrar meu balanço patrimonial.

## 3. Critérios de Aceitação
1. **Cenário 1: Cadastro bem-sucedido de uma despesa com subcategoria**
   - **Dado que** o usuário está na tela `/` e clica no botão `[data-testid="btn-new-transaction"]`,
   - **Quando** o modal de transação abre e o usuário preenche:
     - Descrição: "Compra no mercado" (`[data-testid="input-description"]`),
     - Valor: "250,50" (`[data-testid="input-amount"]`),
     - Data: "2026-10-09" (`[data-testid="input-date"]`),
     - Categoria: "Alimentação" (`[data-testid="select-category"]`),
     - Subcategoria: "Supermercado" (`[data-testid="select-subcategory"]`),
     - Tipo: Despesa selecionada (`[data-testid="radio-expense"]`),
   - **E** clica no botão de confirmação `[data-testid="submit-button"]`,
   - **Então** o sistema deve disparar `POST /api/transactions/` com payload `{ "description": "Compra no mercado", "amount": 250.5, "category": "Alimentação", "subcategory": "Supermercado", "date": "2026-10-09", "type": "EXPENSE" }`,
   - **E** a API deve responder com status HTTP `201 Created`,
   - **E** o modal deve fechar automaticamente,
   - **E** a nova transação deve aparecer no topo da tabela de transações,
   - **E** o card de despesas no resumo deve ser incrementado em R$ 250,50.

2. **Cenário 2: Mapeamento dinâmico de subcategorias ao trocar categoria**
   - **Dado que** o formulário de transação está aberto,
   - **Quando** o usuário seleciona a categoria "Moradia",
   - **Então** o select de subcategoria deve conter apenas as opções: "Aluguel", "Energia", "Água" e "Internet".
   - **Quando** o usuário altera a categoria para "Transporte",
   - **Então** a seleção anterior de subcategoria é resetada e o select passa a exibir: "Combustível", "Uber" e "Transporte Público".

3. **Cenário 3: Validação de campos obrigatórios**
   - **Dado que** o formulário de transação está aberto e campos obrigatórios estão vazios,
   - **Quando** o usuário clica em Confirmar,
   - **Então** o formulário HTML5 deve impedir a submissão e destacar os campos inválidos.

## 4. Passos de Teste (Setup Inicial)
1. Navegar para a página principal `/` autenticado como usuário `STANDARD`.
2. Clicar no botão com seletor `[data-testid="btn-new-transaction"]`.
3. Preencher o campo `[data-testid="input-description"]` com `"Assinatura de Streaming"`.
4. Digitar no campo `[data-testid="input-amount"]` o valor `"55,90"`.
5. Preencher a data `[data-testid="input-date"]` com a data corrente.
6. Selecionar no dropdown `[data-testid="select-category"]` a opção `"Lazer"`.
7. Selecionar no dropdown `[data-testid="select-subcategory"]` a opção `"Assinaturas"`.
8. Marcar o radio button `[data-testid="radio-expense"]`.
9. Clicar no botão `[data-testid="submit-button"]`.
10. Validar retorno HTTP `201 Created` da API REST.
11. Verificar se a descrição `"Assinatura de Streaming"` está presente na primeira linha da tabela.

---

# História de Uso: US-TRN-02 - Listagem Isolada e Resumo Contábil Reativo

## 1. Metadados
- **Módulo:** Módulo 3 - Gestão de Lançamentos Financeiros e Transações (TRN)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-TRN-02`, `RF-TRN-05`, `RN-TRN-01`, `RN-TRN-05`

## 2. Descrição Funcional
> **COMO UM** Usuário com lançamentos cadastrados  
> **EU QUERO** Visualizar a listagem de todas as minhas transações e os cartões de resumo contábil (Entradas, Saídas e Saldo Total)  
> **PARA QUE** Eu acompanhe a evolução do meu patrimônio e tenha visibilidade clara da minha saúde financeira.

## 3. Critérios de Aceitação
1. **Cenário 1: Isolamento estrito de dados entre usuários (Multi-tenancy)**
   - **Dado que** o Usuário A cadastrou uma transação com descrição "Salário A",
   - **E** o Usuário B cadastrou uma transação com descrição "Salário B",
   - **Quando** o Usuário A carrega a listagem em `/`,
   - **Então** ele deve visualizar somente "Salário A",
   - **E** nenhuma informação do Usuário B deve ser retornada pela API ou exibida na tela.

2. **Cenário 2: Cálculo determinístico dos cards de resumo contábil**
   - **Dado que** a listagem atual possui uma receita de R$ 5.000,00 e duas despesas de R$ 1.500,00 e R$ 500,00,
   - **Quando** o componente `Summary.tsx` processa a lista,
   - **Então** o elemento `[data-testid="summary-income"]` deve exibir `R$ 5.000,00`,
   - **E** o elemento `[data-testid="summary-expense"]` deve exibir `- R$ 2.000,00`,
   - **E** o elemento `[data-testid="summary-total"]` deve exibir `R$ 3.000,00`.

3. **Cenário 3: Destaque visual em caso de saldo negativo**
   - **Dado que** a soma das despesas excede a soma das receitas, resultando em saldo total negativo (ex.: -R$ 500,00),
   - **Então** o cartão de saldo total `[data-testid="card-total"]` deve assumir a cor de fundo vermelha (`bg-red-600`),
   - **E** o valor deve ser exibido com sinal negativo explícito.

## 4. Passos de Teste (Setup Inicial)
1. Criar via API ou interface 1 transação de receita (R$ 3.000,00) e 1 de despesa (R$ 1.000,00) para o usuário de teste.
2. Acessar a página `/`.
3. Validar se a requisição `GET /api/transactions/` retorna as 2 transações do usuário logado.
4. Ler o texto do elemento `[data-testid="summary-income"]` e validar que contém `"3.000,00"`.
5. Ler o texto do elemento `[data-testid="summary-expense"]` e validar que contém `"1.000,00"`.
6. Ler o texto do elemento `[data-testid="summary-total"]` e validar que contém `"2.000,00"`.
7. Verificar se o card de saldo total possui classe CSS correspondente a saldo positivo (`bg-brand-600`).

---

# História de Uso: US-TRN-03 - Atualização de Lançamento Financeiro

## 1. Metadados
- **Módulo:** Módulo 3 - Gestão de Lançamentos Financeiros e Transações (TRN)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-TRN-03`, `RF-TRN-08`, `RN-TRN-02`

## 2. Descrição Funcional
> **COMO UM** Usuário proprietário de uma transação  
> **EU QUERO** Modificar os dados de um lançamento prévio através de um formulário de edição pré-populado  
> **PARA QUE** Eu possa corrigir equívocos de digitação ou atualizar valores renegociados.

## 3. Critérios de Aceitação
1. **Cenário 1: Abertura e pré-carregamento do formulário de edição**
   - **Dado que** o usuário visualiza uma transação na tabela,
   - **Quando** ele clica no botão "Editar" da respectiva linha,
   - **Então** o modal deve abrir com o título "Modificar Registro",
   - **E** todos os campos do formulário devem ser pré-populados com os dados atuais da transação,
   - **E** o botão principal deve exibir o texto "Atualizar".

2. **Cenário 2: Atualização e persistência com sucesso**
   - **Dado que** o usuário alterou a descrição para "Supermercado Semanal" e o valor para "320,00",
   - **Quando** ele clica em "Atualizar",
   - **Então** o sistema deve disparar `PUT /api/transactions/<id>/` com os dados atualizados,
   - **E** a API deve responder com status HTTP `200 OK`,
   - **E** a tabela e os cartões de resumo devem refletir instantaneamente os novos valores.

3. **Cenário 3: Tentativa de alteração cruzada bloqueada**
   - **Dado que** um usuário tenta enviar uma requisição `PUT /api/transactions/<id>/` para o ID de uma transação de outro usuário,
   - **Então** a API deve retornar status HTTP `404 Not Found`, impedindo qualquer adulteração.

## 4. Passos de Teste (Setup Inicial)
1. Identificar na tabela de transações um registro existente.
2. Clicar no botão `Editar` na linha do registro.
3. Verificar abertura do modal com os campos preenchidos.
4. Alterar a descrição no campo `[data-testid="input-description"]` para `"Aluguel Ajustado"`.
5. Clicar no botão `[data-testid="submit-button"]`.
6. Validar envio de `PUT /api/transactions/<id>/` com resposta HTTP `200 OK`.
7. Certificar que a descrição exibida na linha correspondente da tabela foi atualizada para `"Aluguel Ajustado"`.

---

# História de Uso: US-TRN-04 - Exclusão Definitiva de Transação

## 1. Metadados
- **Módulo:** Módulo 3 - Gestão de Lançamentos Financeiros e Transações (TRN)
- **Prioridade:** Média
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-TRN-04`, `RN-TRN-02`

## 2. Descrição Funcional
> **COMO UM** Usuário proprietário de uma transação  
> **EU QUERO** Excluir uma transação financeira mediante confirmação prévia  
> **PARA QUE** Registros incorretos ou duplicados sejam removidos permanentemente da minha contabilidade.

## 3. Critérios de Aceitação
1. **Cenário 1: Exclusão confirmada de registro**
   - **Dado que** o usuário clica no botão "Excluir" em uma linha de transação na tabela,
   - **Quando** o modal de confirmação `ConfirmModal` é exibido com o título "Excluir Definitivamente?",
   - **E** o usuário clica no botão "Sim, Excluir" (`[data-testid="btn-accept-confirm"]`),
   - **Então** o sistema deve enviar `DELETE /api/transactions/<id>/`,
   - **E** a API deve retornar status HTTP `204 No Content`,
   - **E** a transação deve ser excluída da base de dados e removida da tabela,
   - **E** os valores do resumo contábil devem ser recalculados imediatamente.

2. **Cenário 2: Desistência da exclusão**
   - **Dado que** o modal de confirmação de exclusão está visível,
   - **Quando** o usuário clica em "Cancelar" (`[data-testid="btn-cancel-confirm"]`),
   - **Então** o modal deve fechar sem emitir nenhuma requisição de rede e a transação deve permanecer na tabela.

## 4. Passos de Teste (Setup Inicial)
1. Selecionar uma transação de teste visível na tabela.
2. Clicar no botão `Excluir` da respectiva linha.
3. Verificar a abertura do `ConfirmModal` com a pergunta de confirmação.
4. Clicar no botão `[data-testid="btn-accept-confirm"]`.
5. Validar a chamada de rede `DELETE /api/transactions/<id>/` com resposta HTTP `204 No Content`.
6. Confirmar que a linha correspondente desapareceu da listagem da interface.

---

# História de Uso: US-TRN-05 - Filtragem Multicritério e Busca em Tempo Real

## 1. Metadados
- **Módulo:** Módulo 3 - Gestão de Lançamentos Financeiros e Transações (TRN)
- **Prioridade:** Média
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-TRN-06`, `RF-TRN-07`

## 2. Descrição Funcional
> **COMO UM** Usuário gerenciando um grande volume de transações  
> **EU QUERO** Filtrar lançamentos por tipo, ano, categoria e buscar por palavras-chave em tempo real  
> **PARA QUE** Eu localize rapidamente transações específicas e analise recortes orçamentários delimitados.

## 3. Critérios de Aceitação
1. **Cenário 1: Busca textual dinâmica em tempo real**
   - **Dado que** a tabela exibe múltiplos lançamentos com diferentes descrições,
   - **Quando** o usuário digita "Farmácia" no campo `[data-testid="search-input"]`,
   - **Então** apenas as transações contendo o termo "Farmácia" (em descrição, categoria ou subcategoria) devem permanecer visíveis.

2. **Cenário 2: Aplicação combinada de filtros via modal**
   - **Dado que** o usuário abre o modal de filtros clicando em `[data-testid="btn-open-filters"]`,
   - **Quando** ele seleciona:
     - Tipo: "Saídas" (`[data-testid="filter-type"]`),
     - Categoria: "Alimentação" (`[data-testid="filter-category"]`),
     - Ano: "2026" (`[data-testid="filter-year"]`),
   - **E** clica em `[data-testid="btn-apply-filters"]`,
   - **Então** o modal fecha e a tabela passa a listar exclusivamente despesas de Alimentação ocorridas no ano de 2026,
   - **E** o botão de filtros passa a exibir um asterisco indicativo de filtros ativos (`Filtros *`).

3. **Cenário 3: Limpeza completa de filtros**
   - **Dado que** filtros personalizados estão ativos,
   - **Quando** o usuário abre o modal e clica em `[data-testid="btn-clear-filters"]`,
   - **Então** todos os seletores devem retornar para "Todos" (`ALL`) e a tabela deve restaurar a exibição completa das transações.

## 4. Passos de Teste (Setup Inicial)
1. Navegar para a tela `/` com dados variados na base.
2. Inserir o termo `"Aluguel"` no campo `[data-testid="search-input"]`.
3. Validar se todas as linhas renderizadas na tabela contêm o termo pesquisado.
4. Limpar o campo de busca.
5. Clicar no botão `[data-testid="btn-open-filters"]`.
6. No modal, selecionar `[data-testid="filter-type"]` com valor `"EXPENSE"`.
7. Clicar em `[data-testid="btn-apply-filters"]`.
8. Validar que nenhuma transação com valor verde/positivo (`INCOME`) está presente na listagem.

---

# História de Uso: US-TRN-06 - Prevenção contra Descarte Involuntário de Formulário Sujo

## 1. Metadados
- **Módulo:** Módulo 3 - Gestão de Lançamentos Financeiros e Transações (TRN)
- **Prioridade:** Baixa
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-TRN-09`

## 2. Descrição Funcional
> **COMO UM** Usuário preenchendo um lançamento financeiro  
> **EU QUERO** Ser advertido caso tente fechar a janela antes de salvar dados que foram digitados  
> **PARA QUE** Eu não perca acidentalmente as informações preenchidas por um clique involuntário fora do formulário.

## 3. Critérios de Aceitação
1. **Cenário 1: Advertência ao tentar fechar formulário com dados alterados**
   - **Dado que** o modal de transação foi aberto e o usuário digitou algum caractere na descrição ou valor (`isFormDirty === true`),
   - **Quando** ele clica no botão de fechar (`X`) ou fora da área do modal,
   - **Então** o formulário não deve ser fechado diretamente,
   - **E** o modal de confirmação `ConfirmModal` deve ser disparado com o título "Cancelar Lançamento?" e a mensagem "Você tem modificações não salvas no formulário. Deseja realmente descartar os dados?".

2. **Cenário 2: Confirmação do descarte de dados**
   - **Dado que** o modal de advertência de descarte está aberto,
   - **Quando** o usuário clica em "Sim, Descartar",
   - **Então** o formulário e o modal devem ser fechados e o estado de formulário sujo deve ser resetado.

3. **Cenário 3: Fechamento direto quando nenhum dado foi alterado**
   - **Dado que** o formulário foi aberto e nenhum campo foi alterado (`isFormDirty === false`),
   - **Quando** o usuário clica em fechar,
   - **Então** o modal deve fechar imediatamente sem disparar nenhum alerta.

## 4. Passos de Teste (Setup Inicial)
1. Abrir o modal de transação clicando em `[data-testid="btn-new-transaction"]`.
2. Digitar qualquer caractere no campo `[data-testid="input-description"]`.
3. Clicar no botão de fechar do modal.
4. Validar se o modal de confirmação é renderizado na tela.
5. Clicar em "Cancelar" no modal de confirmação e verificar se o formulário continua aberto com o texto digitado preservado.
6. Clicar novamente em fechar e, em seguida, clicar em "Sim, Descartar".
7. Confirmar fechamento completo do modal.

---

# História de Uso: US-DSH-01 - Consolidação Anual de Indicadores Orçamentários

## 1. Metadados
- **Módulo:** Módulo 4 - Análise Consolidada e Inteligência Financeira - Dashboard (DSH)
- **Prioridade:** Alta
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-DSH-01`, `RF-DSH-02`, `RN-DSH-01`, `RN-DSH-02`

## 2. Descrição Funcional
> **COMO UM** Usuário gerenciando seu orçamento  
> **EU QUERO** Visualizar o balanço consolidado de receitas, despesas e saldo líquido por ano  
> **PARA QUE** Eu avalie o resultado financeiro anual consolidado e compare o desempenho entre anos fiscais.

## 3. Critérios de Aceitação
1. **Cenário 1: Consulta de métricas anuais agregadas via API**
   - **Dado que** o usuário acessa a rota `/dashboard`,
   - **Quando** a página carrega,
   - **Então** o sistema deve disparar `GET /api/dashboard/?year=<ANO_ATUAL>`,
   - **E** receber o payload com `summary` contendo `total_income`, `total_expense` e `balance`,
   - **E** renderizar os 3 cartões de indicadores anuais com os valores monetários exatos.

2. **Cenário 2: Integridade contábil do balanço anual**
   - **Dado que** o backend calcula o balanço anual,
   - **Então** o valor de `balance` retornado deve ser matematicamente igual a `total_income - total_expense`,
   - **E** a soma das receitas mensais dos 12 meses deve coincidir com `total_income`.

3. **Cenário 3: Alternância de ano de análise**
   - **Dado que** o usuário seleciona um ano diferente no dropdown de anos (ex.: "2025"),
   - **Quando** a seleção é confirmada,
   - **Então** o dashboard deve recomputar e atualizar todos os valores exibidos para corresponderem às transações do ano selecionado.

## 4. Passos de Teste (Setup Inicial)
1. Navegar para a página `/dashboard`.
2. Validar chamada `GET /api/dashboard/` e retorno com status HTTP `200 OK`.
3. Localizar os 3 cards de totais: Receitas, Despesas e Total Líquido.
4. Capturar os valores numéricos exibidos nos cards.
5. Validar a equação: `Total Líquido == Receitas - Despesas`.
6. Selecionar outro ano no dropdown de anos e validar a atualização dinâmica dos cartões.

---

# História de Uso: US-DSH-02 - Acompanhamento Gráfico de Evolução e Categorias

## 1. Metadados
- **Módulo:** Módulo 4 - Análise Consolidada e Inteligência Financeira - Dashboard (DSH)
- **Prioridade:** Média
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-DSH-03`, `RF-DSH-04`, `RF-DSH-05`

## 2. Descrição Funcional
> **COMO UM** Usuário analisando tendências financeiras  
> **EU QUERO** Interagir com gráficos de evolução mensal e de gastos por categoria  
> **PARA QUE** Eu identifique períodos de maior consumo e compreenda onde concentro a maior parte dos meus gastos.

## 3. Critérios de Aceitação
1. **Cenário 1: Renderização do gráfico de evolução temporal (12 Meses)**
   - **Dado que** o dashboard está carregado,
   - **Então** um gráfico de área ApexCharts deve ser renderizado com 12 pontos no eixo X (Janeiro a Dezembro),
   - **E** exibir a curva de receitas em verde e a curva de despesas em vermelho.

2. **Cenário 2: Alternância de séries visuais no gráfico**
   - **Dado que** o gráfico exibe ambas as séries ("AMBOS"),
   - **Quando** o usuário clica no botão "ENTRADAS",
   - **Então** a curva de despesas deve ser ocultada, mantendo apenas a de receitas.
   - **Quando** o usuário clica no botão "SAÍDAS",
   - **Então** a curva de receitas deve ser ocultada, mantendo apenas a de despesas.

3. **Cenário 3: Distribuição de despesas por categoria**
   - **Dado que** existem despesas categorizadas no ano,
   - **Então** o payload da API deve ordenar as categorias de despesa em ordem decrescente de valor no array `category_distribution`.

## 4. Passos de Teste (Setup Inicial)
1. Navegar para a rota `/dashboard`.
2. Verificar a presença do componente gráfico de evolução mensal.
3. Clicar no botão seletor de série `"ENTRADAS"`.
4. Verificar se a legenda e as séries ativas no ApexCharts refletem apenas a série verde de receitas.
5. Clicar no botão `"SAÍDAS"` e verificar exibição exclusiva das despesas.
6. Retornar para `"AMBOS"` e certificar que as duas curvas voltam a ser desenhadas simultaneamente.

---

# História de Uso: US-DSH-03 - Monitoramento Cambial em Tempo Real com Fallback

## 1. Metadados
- **Módulo:** Módulo 4 - Análise Consolidada e Inteligência Financeira - Dashboard (DSH)
- **Prioridade:** Baixa
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-DSH-06`, `RN-DSH-03`

## 2. Descrição Funcional
> **COMO UM** Usuário planejando despesas internacionais ou investimentos  
> **EU QUERO** Acompanhar a cotação comercial atualizada do Dólar e do Euro no painel do Dashboard  
> **PARA QUE** Eu tenha uma referência cambial sem precisar sair do sistema.

## 3. Critérios de Aceitação
1. **Cenário 1: Exibição das cotações em caso de conexão bem-sucedida**
   - **Dado que** o serviço `currencyService` consulta a API externa de câmbio,
   - **Quando** a API externa responde com dados válidos,
   - **Então** os cartões de câmbio no dashboard devem exibir a cotação do Dólar Comercial (USD) e do Euro (EUR) com duas casas decimais e o símbolo `R$`.

2. **Cenário 2: Ativação de fallback estático em caso de falha de rede**
   - **Dado que** a API externa de cotações está fora do ar ou com bloqueio de CORS/Rate Limit,
   - **Quando** a requisição falha no bloco `catch`,
   - **Então** o serviço deve retornar valores de contingência pré-definidos (USD = 5.00 e EUR = 5.40),
   - **E** o dashboard deve carregar normalmente sem quebrar a interface gráfica.

## 4. Passos de Teste (Setup Inicial)
1. Acessar a página `/dashboard`.
2. Localizar a seção de Câmbio Comercial.
3. Verificar a presença do card com a bandeira dos Estados Unidos e a bandeira da União Europeia.
4. Validar se o valor exibido para o Dólar está no formato monetário `R$ X,XX`.
5. Validar se o valor exibido para o Euro está no formato monetário `R$ X,XX`.

---

# História de Uso: US-CFG-01 - Customização de Aparência (Modo Escuro e Paletas)

## 1. Metadados
- **Módulo:** Módulo 5 - Customização, Preferências e Internacionalização (CFG)
- **Prioridade:** Média
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-CFG-01`, `RF-CFG-02`, `RF-CFG-05`, `RN-CFG-01`

## 2. Descrição Funcional
> **COMO UM** Usuário com preferências visuais ou atuando em ambiente com pouca luz  
> **EU QUERO** Alternar para o Modo Escuro e escolher uma paleta de cores personalizada  
> **PARA QUE** Minha experiência de uso seja visualmente confortável e alinhada ao meu gosto estético.

## 3. Critérios de Aceitação
1. **Cenário 1: Ativação do Modo Escuro**
   - **Dado que** o usuário está na tela `/settings`,
   - **Quando** ele clica no botão toggle do Dark Mode,
   - **Então** a classe `dark` deve ser adicionada à tag `<html>` e à tag `<body>`,
   - **E** a propriedade `localStorage.getItem('darkMode')` deve ser salva como `'true'`,
   - **E** as cores de fundo e textos de toda a aplicação devem adotar tons escuros do Tailwind CSS.

2. **Cenário 2: Seleção de Paleta de Cores (Ex.: Lavanda ou Verde)**
   - **Dado que** o usuário está na tela de configurações,
   - **Quando** ele clica na paleta "Lavanda",
   - **Então** a classe `palette-lavender` deve ser injetada no elemento raiz `<html>`,
   - **E** a cor de destaque da marca (`brand`) deve assumir tonalidades violetas.

3. **Cenário 3: Persistência após recarregamento da página**
   - **Dado que** o usuário configurou Modo Escuro e Paleta Lavanda,
   - **Quando** ele atualiza a página no navegador (F5),
   - **Então** o sistema deve ler os valores do `localStorage` e restaurar o Modo Escuro e a Paleta Lavanda sem piscar ou resetar para o tema claro.

## 4. Passos de Teste (Setup Inicial)
1. Navegar para a rota `/settings`.
2. Clicar no botão alternador de Dark Mode (localizado na seção Aparência, identificável por `button:has-text("SOL"), button:has-text("LUA")` ou `getByRole('button').filter({ hasText: /lua|sol/i })`).
3. Inspecionar o DOM e validar que o elemento `document.documentElement` contém a classe `dark`.
4. Clicar no botão da paleta `"LAVENDER"`.
5. Validar que `document.documentElement` contém a classe `palette-lavender`.
6. Recarregar o navegador (`reload`).
7. Confirmar que as classes `dark` e `palette-lavender` continuam ativas no elemento raiz.

---

# História de Uso: US-CFG-02 - Configuração Regional de Moeda e Internacionalização

## 1. Metadados
- **Módulo:** Módulo 5 - Customização, Preferências e Internacionalização (CFG)
- **Prioridade:** Média
- **Status:** Validado pelo Agente LLM
- **Requisitos Rastreáveis:** `RF-CFG-03`, `RF-CFG-04`, `RF-CFG-05`, `RN-CFG-02`

## 2. Descrição Funcional
> **COMO UM** Usuário internacional ou habituado a outras moedas  
> **EU QUERO** Alterar o idioma da interface para Inglês e definir a moeda de exibição como Dólar ou Euro  
> **PARA QUE** Eu utilize o sistema em meu idioma nativo com meus valores expressos na minha moeda de referência.

## 3. Critérios de Aceitação
1. **Cenário 1: Troca de idioma para Inglês (en-US)**
   - **Dado que** a aplicação está em Português (`pt-BR`),
   - **Quando** o usuário altera o idioma para "English (United States)" no select `#language`,
   - **Então** o hook de internacionalização deve acionar `i18n.changeLanguage('en-US')`,
   - **E** todos os textos da interface (títulos, menus, botões, modais) devem mudar imediatamente para o inglês sem recarregar a página,
   - **E** a preferência deve ser salva no `localStorage` com a chave `language`.

2. **Cenário 2: Troca da moeda principal para Dólar (USD) ou Euro (EUR)**
   - **Dado que** o usuário seleciona a moeda "USD" no select `#currency`,
   - **Quando** ele navega para a tela de transações `/` ou para o dashboard `/dashboard`,
   - **Então** todos os valores monetários nos cards de resumo, tabelas e gráficos devem ser formatados com a moeda Dólar (`$`),
   - **E** a preferência deve ser persistida sob a chave `currency` no `localStorage`.

## 4. Passos de Teste (Setup Inicial)
1. Navegar para a página `/settings`.
2. No dropdown `#language`, selecionar a opção `"en-US"`.
3. Validar se o título da página muda para `"Settings"` e o menu lateral exibe `"Transactions"` e `"Reports"`.
4. No dropdown `#currency`, selecionar a opção `"USD"`.
5. Navegar de volta para a rota principal `/`.
6. Validar se o título exibido é `"Transactions"` e os cartões de resumo utilizam a formatação de moeda com símbolo `$`.
