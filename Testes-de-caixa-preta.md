# Testes de casos de uso

Baseados primariamente nos casos de uso apresentados em 
[Especificação de
requisitos](https://github.com/sociedade-do-pastel/Sistema-de-Judocas-Ormond-Bellini/wiki/Especificacao-de-requisitos). A
seguir serão apresentados os casos de teste criados e os resultados obtidos após
a execução destes.

## E1 - Adicionar Aluno
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

| Condição                             | 1 | 2 | 3 |
|--------------------------------------|---|---|---|
| Dados do aluno válidos               | S | N | S |
| Dados obrigatórios preenchidos       | S | S | N |
| **Ações**                            |   |   |   |
| Confirmação de cadastro              | S | N | N |
| Informa número filiado               | S | N | N |
| Dados inválidos, preencher novamente | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | S |
	
## E2 - Buscar Aluno
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

| Condição                             | 1 | 2 |
|--------------------------------------|---|---|
| Dados existentes preenchidos         | S | N |
| **Ações**                            |   |   |
| Possíveis alunos encontrados         | S | N |
| Sistema informa aluno não encontrado | N | S |
	
## E3 - Atualizar Aluno
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

| Condição                             | 1 | 2 | 3 | 4 |
|--------------------------------------|---|---|---|---|
| Número de registro conhecido         | S | N | S | S |
| Novos dados válidos                  | S | - | N | S |
| Dados obrigatórios preenchidos       | S | - | S | N |
| **Ações**                            |   |   |   |   |
| Exibe dados a serem atualizados      | S | N | S | S |
| Confirmação de atualização           | S | N | N | N |
| Exibe tela procurar aluno            | N | S | N | N |
| Dados inválidos, preencher novamente | N | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | N | S |
	
## E4 - Adicionar Professor
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 7.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 7.b |

## E5 - Buscar Professor
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |

## E6 - Atualizar Professor
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

## E7 - Adicionar Entidade
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 5.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 5.b |

## E8 - Buscar Entidade
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |


## E9 - Atualizar Entidade
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

| Id Cenário                           | 1 | 2 | 3 | 4 |
|--------------------------------------|---|---|---|---|
| Número de registro da Entidade       |   |   |   |   |
| Novos dados obrigatórios da entidade |   |   |   |   |
| Novos dados opcionais da entidade    |   |   |   |   |
| **Ação**                             |   |   |   |   |
| Confirmação de atualização           |   |   |   |   |

|---|---|---|---|---|
|   |   |   |   |   |

