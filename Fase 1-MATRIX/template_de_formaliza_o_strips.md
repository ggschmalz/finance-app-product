# Formalização STRIPS: \[Nome da Operação\]

*Este documento converte a História de Uso em um operador lógico compreensível pelo Planeador (Prolog).*

## 1. Identificação do Operador

* **Nome do Operador:** `[nome_da_acao(Parametro1, Parametro2)]`

* **História de Uso Referenciada:** \[ID da História de Uso\]

## 2. Estados Lógicos

### 2.1 Estado Inicial (Pré-condições)

Fatos que **precisam ser verdadeiros** no sistema (Base de Dados/Crenças) para que esta ação seja executável.

* `[fato1(Parametro)]`

* `[fato2(Parametro)]`

### 2.2 Estado Final: Adições (Pós-condições)

Fatos que **passam a ser verdadeiros** (são adicionados ao estado do sistema) após a execução com sucesso.

* `[novo_fato(Parametro)]`

### 2.3 Estado Final: Remoções (Pós-condições)

Fatos que **deixam de ser verdadeiros** (são removidos do estado do sistema) após a execução.

* `[fato_antigo(Parametro)]`

## Exemplo Prático em Sintaxe Prolog

*Representação final a ser ingerida pelo motor do Planeador.*

```
operador(add_to_basket(Client, Product, ListProduct),
    % Pre-condicoes
    [basket(Client, ListProduct), product(Product)],
    
    % Pos-condicoes (Adicoes)
    [basket(Client, [Product|ListProduct])],
    
    % Pos-condicoes (Remocoes)
    [basket(Client, ListProduct)]
).

```