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

### Roteiro de teste

#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum aluno cadastrado;
3. Assegure que haja o Professor "Pro Fessor" cadastrado;
4. Assegure que haja a Entidade "Dojô do Jô" cadastrada;
5. Clique em Novo Aluno;
6. Preencha com os seguintes dados obrigatórios:
   - **Nome**: Fulano da Silva
   - **Registro CBJ**: 707070
   - **CPF**: 12345678910
   - **E-mail**: fulano@aaaa.com
   - **Data de nascimento**: 11 de jan de 1995
   - **RG**: 492575680
   - **Órgão Expedidor**: SSP-SP
   - **Fone 1**: 1134129991
   - **Rua**: Algum lugar
   - **Número**: 20
   - **Bairro**: Jardim sem flor
   - **Cida...**: Alagoinha
   - **Estado**: São Paulo
   - **CEP**: 04225330
7. Clicar na aba Faixas
8. Preencher com os seguintes dados:
   - **Cor**: Cinza
   - **Data de Entre...**: 15 de fev de 2018
9. Clicar em Adicionar, dentro da caixa de Faixas
10. Clicar na aba observações
   - **Digitar**: filho do dono.
11. Selecionar Professor "Pro Fessor";
12. Selecionar Entidade "Dojô do Jô";
13. Clicar em Cadastrar
14. Verificar:
    - Mensagem "Aluno Cadastrado com Sucesso" foi exibida
	- Número de filiado foi informado
    - Aba de cadastro foi fechada
    - Aluno foi cadastrado no sistema
   
#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum aluno cadastrado;
3. Assegure que haja o Professor "Pro Fessor" cadastrado;
4. Assegure que haja a Entidade "Dojô do Jô" cadastrada;
5. Clique em Novo Aluno;
6. Preencha com os seguintes dados obrigatórios:
   - **Nome**: Jorge Junior
   - **Registro CBJ**: abcdef
   - **CPF**: abcdef
   - **E-mail**: 12345
   - **Data de nascimento**: abcdef
   - **RG**: abcdef
   - **Órgão Expedidor**: SSP-SP
   - **Fone 1**: abcdef
   - **Rua**: Algum lugar
   - **Número**: abcdef
   - **Bairro**: Jardim sem flor
   - **Cida...**: Alagoinha
   - **Estado**: São Paulo
   - **CEP**: abcdef
7. Clicar na aba Faixas
8. Preencher com os seguintes dados:
   - **Cor**: Cinza
   - **Data de Entre...**: 27 de fev de 2018
9. Clicar em Adicionar, dentro da caixa de Faixas
10. Selecionar Professor "Pro Fessor";
11. Selecionar Entidade "Dojô do Jô";
12. Clicar em Cadastrar
13. Verificar:
    - Mensagem "Dados inválidos" foi exibida
    - Aluno não foi cadastrado no sistema

#### Cenário 3
	
1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum aluno cadastrado;
3. Clique em Novo Aluno;
4. Clicar em Cadastrar
5. Verificar:
   - Mensagem "Dados obrigatórios não fornecidos" foi exibida
   - Aluno não foi cadastrado no sistema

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

### Roteiro de teste
	
#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegurar que haja apenas o aluno "Fulano da Silva" cadastrado;
3. Clique em Buscar Aluno;
4. Preencher o Nome com "Fulano da Silva";
5. Verifique se o aluno "Fulano da Silva" foi encontrado.

#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegurar que haja apenas o aluno "Fulano da Silva" cadastrado;
3. Clique em Buscar Aluno;
4. Preencher o Nome com "Cleiton";
5. Verificar se houve mensagem de "aluno não encontrado".

## E3 - Atualizar Aluno
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

| Condição                             | 1 | 2 | 3 |
|--------------------------------------|---|---|---|
| Novos dados válidos                  | S | N | S |
| Dados obrigatórios preenchidos       | S | S | N |
| **Ações**                            |   |   |   |
| Confirmação de atualização           | S | N | N |
| Dados inválidos, preencher novamente | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | S |

### Roteiro de teste

#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegure que haja o aluno "Fulano da Silva" cadastrado com registro 707070 e todos os dados obrigatórios preenchidos;
3. Clicar em Editar Aluno;
4. Preencher Nome com "Fulano da Silva" ;
5. Selecionar "Fulano da Silva";
6. Adicionar Fone 2: 11952489777
7. Clicar na aba Faixas:
   - Selecionar Cor: Azul;
   - Preencher Data de Entreg...: 31 de mai de 2022;
   - Clicar em adicionar.
8. Clicar em atualizar;
9. Verificar se a tela de confirmação de atualização foi exibida;
10. Verificar se os dados foram atualizados.

#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegure que haja o aluno "Fulano da Silva" cadastrado com registro 707070 e todos os dados obrigatórios preenchidos;
3. Clicar em Editar Aluno;
4. Preencher Nome com "Fulano da Silva";
5. Selecionar "Fulano da Silva";
6. Alterar campos:
   - CPF para: abcd;
   - RG: abcd;
   - Data de Nascimen... para: abcd.
7. Clicar em atualizar;
8. Verificar se aviso de "dados inválidos" foi exibido;
9. Verificar se os dados não foram atualizados.

#### Cenário 3

1. Assegure que se encontre na tela inicial;
2. Assegure que haja o aluno "Fulano da Silva" cadastrado com registro 707070 e todos os dados obrigatórios preenchidos;
3. Clicar em Editar Aluno;
4. Preencher Nome com "Fulano da Silva";
5. Selecionar "Fulano da Silva";
6. Excluir campos:
   - CPF;
   - RG.
7. Clicar em atualizar;
8. Verificar se aviso de "dados obrigatórios não fornecidos" foi exibido;
9. Verificar se os dados não foram atualizados.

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

### Roteiro de teste

#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum professor cadastrado;
3. Assegure que haja a Entidade "Dojô do Jô" cadastrada;
4. Clique em Novo Professor;
5. Clicar em Não na tela de confirmação;
6. Preencha com os seguintes dados obrigatórios:
   - **Nome**: Pro Fessor
   - **Registro CBJ**: 126578
   - **CPF**: 12345678911
   - **E-mail**: fessor@bbbb.com
   - **Data de nascimento**: 22 de dez de 1985
   - **RG**: 492595689
   - **Órgão Expedidor**: SSP-SP
   - **Fone 1**: 1174179991
   - **Rua**: Dos Professores
   - **Número**: 22
   - **Bairro**: Praça praça
   - **Cida...**: Botucatu
   - **Estado**: São Paulo
   - **CEP**: 04325230
7. Clicar na aba Faixas;
8. Preencher com os seguintes dados:
   - **Cor**: Preta 2º Dan
   - **Data de Entre...**: 26 de out de 2015
9. Clicar em Adicionar, dentro da caixa de Faixas;
10. Clicar na aba observações;
    - **Digitar**: desvia dinheiro
11. Selecionar Entidade "Dojô do Jô";
12. Clicar em Adicionar Entidade;
13. Clicar em Cadastrar;
14. Verificar:
    - Mensagem "Professor Cadastrado com Sucesso" foi exibida
	- Número de filiado foi informado
    - Aba de cadastro foi fechada
    - Professor foi cadastrado no sistema
   
#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum professor cadastrado;
3. Assegure que haja a Entidade "Dojô do Jô" cadastrada;
4. Assegurar que haja o aluno Fulano da Silva cadastrado;
5. Clique em Novo Professor;
6. Clicar em Sim na tela de confirmação;
7. Digitar "Fulano da Silva" em nome;
8. Digitar "1" em Registro FPIJ;
9. Verificar se aluno foi encontrado.
   
#### Cenário 3

1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum professor cadastrado;
3. Assegure que haja a Entidade "Dojô do Jô" cadastrada;
4. Clique em Novo Professor;
5. Clicar em Não na tela de confirmação;
6. Preencha com os seguintes dados obrigatórios:
   - **Nome**: Pro Fessor
   - **Registro CBJ**: abcdf
   - **CPF**: abcdf
   - **E-mail**: 1111
   - **Data de nascimento**: abcdf
   - **RG**: abcdf
   - **Órgão Expedidor**: SSP-SP
   - **Fone 1**: 1174179991
   - **Rua**: Dos Professores
   - **Número**: 22
   - **Bairro**: Praça praça
   - **Cida...**: Botucatu
   - **Estado**: São Paulo
   - **CEP**: 04325230
7. Clicar na aba Faixas;
8. Preencher com os seguintes dados:
   - **Cor**: Preta 2º Dan
   - **Data de Entre...**: 26 de out de 2015
9. Clicar em Adicionar, dentro da caixa de Faixas;
10. Selecionar Entidade "Dojô do Jô";
11. Clicar em Adicionar Entidade;
12. Clicar em Cadastrar;
13. Verificar:
    - Mensagem "Dados inválidos" foi exibida
    - Professor não foi cadastrado no sistema

#### Cenário 4
	
1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum professor cadastrado;
3. Assegure que haja a Entidade "Dojô do Jô" cadastrada;
4. Clique em Novo Professor;
5. Clicar em Cadastrar
6. Verificar:
   - Mensagem "Dados obrigatórios não fornecidos" foi exibida
   - Professor não foi cadastrado no sistema	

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

### Roteiro de teste

#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegurar que haja apenas o professor "Pro Fessor" cadastrado;
3. Clique em Buscar Professor;
4. Preencher o Nome com "Pro Fessor";
5. Verifique se o professor "Pro Fessor" foi encontrado.

#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegurar que haja apenas o professor "Pro Fessor" cadastrado;
3. Clique em Buscar Professor;
4. Preencher o Nome com "Cleiton";
5. Verificar se houve mensagem de "professor não encontrado".

## E6 - Atualizar Professor
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão 

| Condição                             | 1 | 2 | 3 |
|--------------------------------------|---|---|---|
| Novos dados válidos                  | S | N | S |
| Dados obrigatórios preenchidos       | S | S | N |
| **Ações**                            |   |   |   |
| Confirmação de atualização           | S | N | S |
| Dados inválidos, preencher novamente | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | S |

### Roteiro de teste

#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegure que haja o professor "Pro Fessor" cadastrado com registro 126578 e todos os dados obrigatórios preenchidos;
3. Clicar em Editar Professor;
4. Preencher Registro FPIJ com 126578;
5. Selecionar "Pro Fessor";
6. Clicar na aba Faixas:
   - Selecionar Cor: Coral 6º Dan;
   - Preencher Data de Entreg...: 31 de mai de 2022;
   - Clicar em adicionar.
7. Clicar em atualizar;
8. Verificar se a tela de confirmação de atualização foi exibida;
9. Verificar se os dados foram atualizados.

#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegure que haja o professor "Pro Fessor" cadastrado com registro 126578 e todos os dados obrigatórios preenchidos;
3. Clicar em Editar Professor;
4. Preencher Registro FPIJ com 126578;
5. Selecionar "Pro Fessor";
6. Alterar campos:
   - CPF para: abcd;
   - RG: abcd;
   - Data de Nascimen... para: abcd.
7. Clicar em atualizar;
8. Verificar se aviso de "dados inválidos" foi exibido;
9. Verificar se os dados não foram atualizados.

#### Cenário 3

1. Assegure que se encontre na tela inicial;
2. Assegure que haja o professor "Pro Fessor" cadastrado com registro 126578 e todos os dados obrigatórios preenchidos;
3. Clicar em Editar Professor;
4. Preencher Registro FPIJ com 126578;
5. Selecionar "Pro Fessor";
6. Excluir campos:
   - CPF;
   - RG.
7. Clicar em atualizar;
8. Verificar se aviso de "dados obrigatórios não fornecidos" foi exibido;
9. Verificar se os dados não foram atualizados.
   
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

### Roteiro de teste
#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegurar que não haja nenhuma entidade cadastrada
3. Clique em Nova Entidade;
4. Preencha com os seguintes dados obrigatórios:
   - **Entidade**: Dojô do Jô 
   - **CNPJ**: 1212312300011
   - **Telefone 1**: 11955118574
   - **Rua**: Rua do Dojô do Jô
   - **Número**: 12
   - **Bairro**: Sem Criatividade
   - **Cida...**: Bauru
   - **Estado**: São Paulo
   - **CEP**: 05225270
5. Clicar em Cadastrar
9. Verificar:
   - Confirmação de cadastro foi exibida
   - Tela de cadastrar entidade foi fechada
   - Se a Entidade foi cadastrada
   
#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegurar que não haja nenhuma entidade cadastrada;
3. Clique em Nova Entidade;
4. Preencha com os seguintes dados obrigatórios:
   - **Entidade**: Dojô do Jô 
   - **CNPJ**: abcd
   - **Telefone 1**: abcd
   - **Rua**: Rua do Dojô do Jô
   - **Número**: abcd
   - **Bairro**: Sem Criatividade
   - **Cida...**: Bauru
   - **Estado**: São Paulo
   - **CEP**: abcd
5. Clicar em Cadastrar;
9. Verificar:
   - Mensagem "Dados inválidos" foi exibida
   - Entidade não foi cadastrada no sistema

#### Cenário 3
	
1. Assegure que se encontre na tela inicial;
2. Assegurar que não haja nenhuma Entidade cadastrada;
3. Clique em Nova Entidade;
4. Clicar em Cadastrar;
5. Verificar:
   - Mensagem "Dados obrigatórios não fornecidos" foi exibida
   - Entidade não foi cadastrada no sistema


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

### Roteiro de teste

#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegurar haja apenas a entidade "Dojô do Jô" cadastrada;
3. Clique em Buscar Entidade;
4. Preencher o Nome com "Dojô do Jô";
5. Verifique se a entidade "Dojô do Jô" foi encontrada.

#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegurar haja apenas a entidade "Dojô do Jô" cadastrada;
3. Clique em Buscar Entidade;
4. Preencher o Nome com "Yakuza";
5. Verificar se houve mensagem de "entidade não encontrada".

## E9 - Atualizar Entidade
### Tabela de cenário

| Nome      |                 |                       |
|-----------|-----------------|-----------------------|
| Cenário 1 | Fluxo Principal |                       |
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.b |

### Tabela de decisão

| Condição                             | 1 | 2 | 3 |
|--------------------------------------|---|---|---|
| Novos dados válidos                  | S | N | S |
| Dados obrigatórios preenchidos       | S | S | N |
| **Ações**                            |   |   |   |
| Confirmação de atualização           | S | N | N |
| Dados inválidos, preencher novamente | N | S | N |
| Dados obrigatórios não fornecidos    | N | N | S |
	
### Roteiro de teste

#### Cenário 1

1. Assegure que se encontre na tela inicial;
2. Assegure que haja a entidade "Dojô do Jô" cadastrada com todos os dados obrigatórios preenchidos;
3. Clicar em Editar Entidade;
4. Preencher Nome com "Dojô do Jô";
5. Pressionar botão "Buscar"
6. Selecionar "Dojô do Jô";
7. Modificar Número em Endereço para 99; 
8. Adicionar Telefone 2: 11955891478;
9. Clicar em atualizar;
10. Verificar se a tela de confirmação de atualização foi exibida;
11. Verificar se os dados foram atualizados.

#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegure que haja a entidade "Dojô do Jô" cadastrada com todos os dados obrigatórios preenchidos;
3. Clicar em Editar Entidade;
4. Preencher Nome com "Dojô do Jô";
5. Selecionar "Dojô do Jô";
6. Alterar campos:
   - CNPJ para: abcd;
   - Número de Endereço para: abcd;
7. Clicar em atualizar;
8. Verificar se aviso de "dados inválidos" foi exibido;
9. Verificar se os dados não foram atualizados.

#### Cenário 3

1. Assegure que se encontre na tela inicial;
2. Assegure que haja a entidade "Dojô do Jô" cadastrada com todos os dados obrigatórios preenchidos;
3. Clicar em Editar Entidade;
4. Preencher Nome com "Dojô do Jô";
5. Selecionar "Dojô do Jô";
6. Excluir campos:
   - CNPJ;
7. Clicar em atualizar;
8. Verificar se aviso de "dados obrigatórios não fornecidos" foi exibido;
9. Verificar se os dados não foram atualizados.

# Elaboração dos testes
## E1
### Resultados dos testes 
#### Cenário 1 

| Verificar                                           | Resultado     |
|-----------------------------------------------------|---------------|
| Mensagem "Aluno Cadastrado com Sucesso" foi exibida | Ok            |
| Número de filiado foi informado                     | Não aconteceu |
| Aba de cadastro foi fechada                         | Ok            |
| Aluno foi cadastrado no sistema                     | Ok            |

#### Cenário 2

| Verificar                              | Resultado     |
|----------------------------------------|---------------|
| Mensagem "Dados inválidos" foi exibida | Não aconteceu |
| Aluno não foi cadastrado no sistema    | Não aconteceu |


#### Cenário 3

| Verificar                                                | Resultado     |
|----------------------------------------------------------|---------------|
| Mensagem "Dados obrigatórios não fornecidos" foi exibida | Não aconteceu |
| Aluno não foi cadastrado no sistema                      | Não aconteceu |

## E2
### Resultados dos testes 
#### Cenário 1

| Verificar                              | Resultado |
|----------------------------------------|-----------|
| Aluno "Fulano da Silva" foi encontrado | Ok        |

#### Cenário 2

| Verificar                                | Resultado     |
|------------------------------------------|---------------|
| Houve mensagem de "aluno não encontrado" | Não aconteceu |

## E3
### Resultados dos testes 
#### Cenário 1

| Verificar                                      | Resultado |
|------------------------------------------------|-----------|
| Tela de confirmação de atualização foi exibida | Ok        |
| Dados foram atualizados                        | Parcial   |

#### Cenário 2

| Verificar                              | Resultado     |
|----------------------------------------|---------------|
| Aviso de "dados inválidos" foi exibido | Não aconteceu |
| Dados não foram atualizados            | Não aconteceu |

#### Cenário 3

| Verificar                                                | Resultado     |
|----------------------------------------------------------|---------------|
| Aviso de "dados obrigatórios não fornecidos" foi exibido | Não aconteceu |
| Dados não foram atualizados                              | Não aconteceu |
## E4
### Resultados dos testes
#### Cenário 1
##### Execução
1. Assegurada posição na tela inicial;
2. Assegurada a inexistência de outros professores;
3. Entidade "Dojô do Jô" está cadastrada;
4. Dados foram preenchidos como solicitado;
5. Pressionado botão "Cadastrar";
6. Notada mensagem "Professor cadastrado com sucesso!";

![e4_cen11](imgs/e4_cen1_exec1.png)
![e4_cen12](imgs/e4_cen1_exec2.png)
![e4_cen13](imgs/e4_cen1_exec3.png)
![e4_cen14](imgs/e4_cen1_exec4.png)
![e4_cen15](imgs/e4_cen1_exec5.png)
![e4_cen16](imgs/e4_cen1_exec6.png)

##### Resultados obtidos
1. Mensagem "Professor Cadastrado com Sucesso" foi exibida;
2. Professor foi de fato cadastrado no sistema;
3. Aba de cadastro foi fechada;
4. O sistema **não** informou o número de filiado do professor;
   - Issue #7

![e4_cen17](imgs/e4_cen1_result1.png)

#### Cenário 2
##### Execução
1. Assegurada posição na tela inicial;
2. Assegurada a inexistência de outros professores;
3. Entidade "Dojô do Jô" está cadastrada;
4. Assegurada existência do aluno Fulano da Silva;
5. Pressionado botão "Sim" na tela de confirmação;
6. Dados foram preenchidos como solicitado;
7. Pressionado botão "Buscar";

![e4_cen21](imgs/e4_cen2_exec1.png)
![e4_cen22](imgs/e4_cen2_exec2.png)
![e4_cen23](imgs/e4_cen2_exec3.png)

##### Resultados obtidos

1. O sistema **não** encontrou o aluno Fulano da Silva
2. Teste **NÃO PASSA** 
   - Issue #8
   
#### Cenário 3
##### Execução
1. Assegurada posição na tela inicial;
2. Assegurada a inexistência de outros professores;
3. Entidade "Dojô do Jô" está cadastrada;
4. Dados foram preenchidos como solicitado;
5. Pressionado botão "Cadastrar";
6. Notada mensagem "Professor cadastrado com sucesso!";

![e4_cen31](imgs/e4_cen3_exec1.png)
![e4_cen32](imgs/e4_cen3_exec2.png)
![e4_cen33](imgs/e4_cen3_exec3.png)

##### Resultados obtidos
1. Dados inválidos foram inseridos;
2. Professor **foi cadastrado**, teste **NÃO PASSA**
   - Issue #9
   
![e4_cen34](imgs/e4_cen3_result1.png)

#### Cenário 4
##### Execução

1. Assegurada posição na tela inicial;
2. Assegurada a inexistência de outros professores;
3. Entidade "Dojô do Jô" está cadastrada;
4. Dados foram preenchidos como solicitado;
5. Pressionado botão "Cadastrar";
6. Notada mensagem "Professor cadastrado com sucesso!";

![e4_cen41](imgs/e4_cen4_exec1.png)
![e4_cen42](imgs/e4_cen4_exec2.png)

##### Resultados obtidos

1. Dados obrigatórios não foram preenchidos;
2. Sistema realiza o cadastro;
   - Issue #10
   
![e4_cen43](imgs/e4_cen4_result1.png)

## E5
### Resultados dos testes
#### Cenário 1
##### Execução
1. Assegurada posição na tela inicial;
2. Assegurada existência do professor "Pro Fessor";
3. Preenchido o campo Nome com "Pro Fessor";
4. Notada a não mudança da tabela de resultados;

##### Resultados obtidos
1. Professor encontrado;
2. Teste **PASSA**

#### Cenário 2
##### Execução

1. Assegurada posição na tela inicial;
2. Assegurada existência do professor "Pro Fessor";
3. Preenchido o campo Nome com "Cleiton";
4. Não foi notada nenhuma mensagem de erro;

##### Resultados

1. Sistema falha silenciosamente;
   - Issue #11

![e5_cen51](imgs/e5_cen1_result1.png)


## E6 
### Resultados dos testes
#### Cenário 1
##### Execução
1. Assegurada posição na tela inicial;
2. Assegurada existência do professor "Pro Fessor" com todos os dados
   obrigatórios preenchidos;
3. Pressionado botão "Editar Professor";
4. Buscado professor "Pro Fessor";
5. Editados dados conforme descritos;
6. Clicado em "Atualizar"
7. Notada mensagem de dados atualizados;

##### Resultados obtidos
1. O professor é editado com sucesso;
2. Teste **PASSA**

#### Cenário 2
##### Execução

1. Assegurada posição na tela inicial;
2. Assegurada existência do professor "Pro Fessor" com todos os dados
   obrigatórios preenchidos;
3. Pressionado botão "Editar Professor";
4. Buscado professor "Pro Fessor";
5. Editados dados conforme descritos;
6. Clicado em "Atualizar"
7. Notada mensagem de dados atualizados;

##### Resultados obtidos
1. A mensagem de dados inválidos não foi exibida;
   - Issue #15
2. O sistema atualiza os dados do professor, mesmo estes sendo inválidos;
   - Issue #14
   
![e6_cen21](imgs/e6_cen2_result1.png)

#### Cenário 3
##### Execução

1. Assegurada posição na tela inicial;
2. Assegurada existência do professor "Pro Fessor" com todos os dados
   obrigatórios preenchidos;
3. Pressionado botão "Editar Professor";
4. Buscado professor "Pro Fessor";
5. Apagados dados conforme descritos;
6. Clicado em "Atualizar"
7. Notada mensagem de dados atualizados;

##### Resultados obtidos

1. A mensagem de dados obrigatórios não preenchidos não foi exibida;
   - Issue #16
2. O sistema atualiza os dados do professor, mesmo este não contendo dados obrigatórios;
   - Issue #17
   
![e6_cen31](imgs/e6_cen3_exec1.png)
## E7
### Resultados dos testes
#### Cenário 1
##### Execução
1. Assegurado posicionamento na tela inicial;
2. Assegurado que nenhuma entidade não esté cadastrada;
3. Clicado em "Nova Entidade";
4. Preenchidos dados conforme listados;
5. Pressionado botão "Cadastrar"
6. Sistema respondeu com "Entidade cadastrada com sucesso!"

![e7_cen11](imgs/e7_cen1_exec1.png)
![e7_cen12](imgs/e7_cen1_exec2.png)
![e7_cen13](imgs/e7_cen1_exec3.png)

##### Resultados obtidos

**Entidade** foi de fato cadastrada. Resultado dos testes: **PASSA**

![e7_cen13](imgs/e7_cen1_result1.png)

#### Cenário 2 
##### Execução 
1. Assegurada posição na tela inicial;
2. Assegurado que não há nenhuma entidade cadastrada;
3. Pressionado botão "Nova Entidade";
4. Preenchidos dados descritos no roteiro de teste;
5. Pressionado botão "Cadastrar";
6. Observada mensagem "Entidade cadastrada com sucesso!"

![e7_cen21](imgs/e7_cen2_exec1.png)
![e7_cen22](imgs/e7_cen2_exec2.png)
![e7_cen23](imgs/e7_cen2_exec3.png)

##### Resultados obtidos
1. Dados inválidos foram inseridos;
2. A Entidade é cadastrada sem apresentar a mensagem de erro descrita nos casos
   de uso/roteiro de teste;
   - Aberta *issue* #2
3.Teste **NÃO PASSA**

![e7_cen24](imgs/e7_cen2_result1.png)

#### Cenário 3 
##### Execução
1. Assegurada posição na tela inicial;
2. Assegurado que não há nenhuma Entidade cadastrada;
3. Pressionado botão "Nova Entidade";
4. Preenchidos dados descritos no roteiro de teste;
5. Pressionado botão "Cadastrar";
6. Observada mensagem "Entidade cadastrada com sucesso!"

![e7_cen31](imgs/e7_cen3_exec1.png)
![e7_cen32](imgs/e7_cen3_exec2.png)
![e7_cen33](imgs/e7_cen3_exec3.png)

##### Resultados obtidos
1. Dados obrigatórios **não** foram inseridos;
2. A Entidade é cadastrada sem apresentar a mensagem de erro descrita nos casos
   de uso/roteiro de teste;
	- Aberta *issue* #3
3. Teste **NÃO PASSA**

![e7_cen34](imgs/e7_cen3_result1.png)

## E8 
### Resultados dos testes
#### Cenário 1
##### Execução
1. Assegurada presença na tela inicial;
2. Assegurada existência da Entidade "Dojô do Jô" e que essa é a única
   existente;
3. Pressionado botão "Buscar Entidade";
4. Preenchido "Nome" com informação fornecida;
5. Observada a Entidade "Dojô do Jô" presente na tabela;

![e8_cen11](imgs/e8_cen1_exec1.png)

##### Resultados obtidos

1. Notada presença do valor "Dojô do Jô";
2. Teste **PASSA**

![e8_cen12](imgs/e8_cen1_result1.png)

#### Cenário 2
##### Execução
1. Assegurada presença na tela inicial;
2. Assegurada existência da Entidade "Dojô do Jô" e que essa é a única
   existente;
3. Pressionado botão "Buscar Entidade";
4. Preenchido "Nome" com informação fornecida, "Yakuza";
5. Observada a tabela de resultados vazia;

![e8_cen21](imgs/e8_cen2_exec1.png)
![e8_cen22](imgs/e8_cen2_exec2.png)

##### Resultados obtidos

1. Nenhuma mensagem de erro em relação ao não encontro da Entidade foi fornecida;
   - Issue #4
2. Teste **NÃO PASSA**

![e8_cen23](imgs/e8_cen2_result1.png)
## E9

### Resultados dos testes
#### Cenário 1 
##### Execução

1. Assegurada presença na tela inicial;
2. Assegurada existência da Entidade "Dojô do Jô" e que essa é a única
   existente com todos os dados obrigatórios preenchidos;
3. Preenchido Nome com "Dojô do Jô";
4. Pressionado botão "Buscar";
5. Modificados dados conforme solicitado;
6. Pressionado botão "Atualizar";
7. Notada mensagem "Entidade alterada com sucesso!"

![e9_cen11](imgs/e9_cen1_exec1.png)
![e9_cen12](imgs/e9_cen1_exec2.png)
![e9_cen13](imgs/e9_cen1_exec3.png)
![e9_cen14](imgs/e9_cen1_exec4.png)
![e9_cen15](imgs/e9_cen1_exec5.png)
![e9_cen16](imgs/e9_cen1_exec6.png)

##### Resultados obtidos

1. Dados foram de fato atualizados;
2. Mensagem de atualização foi fornecida;
3. Teste **PASSA**
![e9_cen17](imgs/e9_cen1_result1.png)

#### Cenário 2
##### Execução

1. Assegurada presença na tela inicial;
2. Assegurada existência da Entidade "Dojô do Jô" e que essa é a única
   existente com todos os dados obrigatórios preenchidos;
3. Preenchido Nome com "Dojô do Jô";
4. Pressionado botão "Buscar";
5. Modificados dados conforme solicitado;
6. Pressionado botão "Atualizar";
7. Notada mensagem "Entidade alterada com sucesso!"

![e9_cen21](imgs/e9_cen2_exec1.png)
![e9_cen22](imgs/e9_cen2_exec2.png)
![e9_cen23](imgs/e9_cen2_exec3.png)
	
##### Resultados obtidos

1. O sistema "Aceita" os dados inválidos fornecidos;
2. O sistema altera os dados da Entidade existente com tais dados;
   - Issue #5

![e9_cen24](imgs/e9_cen2_result1.png)

#### Cenário 3
##### Execução

1. Assegurada presença na tela inicial;
2. Assegurada existência da Entidade "Dojô do Jô" e que essa é a única
   existente com todos os dados obrigatórios preenchidos;
3. Preenchido Nome com "Dojô do Jô";
4. Pressionado botão "Buscar";
5. Excluídos dados (CNPJ) conforme solicitado;
6. Pressionado botão "Atualizar";
7. Notada mensagem "Entidade alterada com sucesso!"

![e9_cen31](imgs/e9_cen3_exec1.png)
![e9_cen32](imgs/e9_cen3_exec1.png)

##### Resultados obtidos
1. Não foi fornecida uma mensagem de erro para a ocasião de dados obrigatórios
   faltantes;
2. Mesmo assim os dados são alterados no banco de dados;
   - Issue #6

![e9_cen33](imgs/e9_cen3_result1.png)
   
