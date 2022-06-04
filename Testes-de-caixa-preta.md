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


### Tabela de decisão

| Condição                             | 1 | 2 | 3 | 4 |
|--------------------------------------|---|---|---|---|
| Professor tem registro como aluno    | N | S | N | N |
| Dados de professor válidos           | S | - | N | S |
| Dados obrigatórios preenchidos       | S | - | S | N |
| **Ações**                            |   |   |   |   |
| Confirmação de cadastro              | S | N | N | N |
| Sistema informa número de filial     | S | N | N | N |
| Exibe tela buscar filiado            | N | S | N | N |
| Dados inválidos, preencher novamente | N | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | N | S |

## E5 - Buscar Professor
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |

### Tabela de decisão

| Condição                                 | 1 | 2 |
|------------------------------------------|---|---|
| Dados existentes preenchidos             | S | N |
| **Ações**                                |   |   |
| Possíveis professores encontrados        | S | N |
| Sistema informa professor não encontrado | N | S |


## E6 - Atualizar Professor
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão 

| Condição                             | 1 | 2 | 3 | 4 |
|--------------------------------------|---|---|---|---|
| Número do registro conhecido         | S | N | S | S |
| Novos dados válidos                  | S | - | N | S |
| Dados obrigatórios preenchidos       | S | - | S | N |
| **Ações**                            |   |   |   |   |
| Exibe dados a serem atualizados      | S | N | S | S |
| Confirmação de atualização           | S | N | N | S |
| Exibe tela procurar professor        | N | S | N | N |
| Dados inválidos, preencher novamente | N | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | N | S |

## E7 - Adicionar Entidade
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 5.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 5.b |

### Tabela de decisão 

| Condição                             | 1 | 2 | 3 |
|--------------------------------------|---|---|---|
| Dados de entidade válidos            | S | N | S |
| Dados obrigatórios preenchidos       | S | S | N |
| **Ações**                            |   |   |   |
| Confirmação de cadastro              | S | N | N |
| Dados inválidos, preencher novamente | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | S |

## E8 - Buscar Entidade
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 4.a |


### Tabela de decisão

| Condição                                | 1 | 2 |
|-----------------------------------------|---|---|
| Dados existentes preenchidos            | S | N |
| **Ações**                               |   |   |
| Possíveis entidades encontradas         | S | N |
| Sistema informa entidade não encontrada | N | S |

## E9 - Atualizar Entidade
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

| Condição                             | 1 | 2 | 3 | 4 |
|--------------------------------------|---|---|---|---|
| Número de registro conhecido         | S | N | S | S |
| Novos dados válidos                  | S | - | N | S |
| Dados obrigatórios preenchidos       | S | - | S | N |
| **Ações**                            |   |   |   |   |
| Exibe dados a serem atualizados      | S | N | S | S |
| Confirmação de atualização           | S | N | N | N |
| Exibe tela procurar entidade         | N | S | N | N |
| Dados inválidos, preencher novamente | N | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | N | S |
	

