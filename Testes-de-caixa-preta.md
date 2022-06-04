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
   - **Data de Entre...**: 30 de fev de 2018
<<<<<<< HEAD
9. Clicar em Adicionar, dentro da caixa de Faixas
10. Clicar em Cadastrar
11. Verificar:
    - Mensagem "Dados invpalidos" foi exibida
    - Aluno não foi cadastrado no sistema
=======
7. Clicar em Adicionar, dentro da caixa de Faixas
8. Clicar em Cadastrar
9. Verificar:
   - Mensagem "Dados inválidos" foi exibida
   - Aluno não foi cadastrado no sistema
>>>>>>> origin/master


#### Cenário 3
	
1. Assegure que se encontre na tela inicial;
2. Assegure que não haja nenhum aluno cadastrado;
3. Assegure que haja o Professor "Pro Fessor" cadastrado;
4. Assegure que haja a Entidade "Dojô do Jô" cadastrada;
5. Clique em Novo Aluno;
6. Clicar em Cadastrar
7. Verificar:
   - Mensagem "Dados obrigatórios não fornecidos" foi exibida
   - Aluno não foi cadastrado no sistema	

### Resultados dos testes 
#### Cenário 1 
#### Execução

1. Iniciado teste na tela inicial;
2. Assegurada a inexistência de alunos cadastrados;
3. Clicado em novo aluno;
4. Digitados dados conforme descritos;
5. Botão "Cadastrar" pressionado;

![Dados-preenchidos](imgs/e1_cen1_exec.png "Dados obrigatórios e opcionais
preenchidos")

![Dados-preenchidos2](imgs/e1_cen1_exec1.png "Aba de faixas preenchida")

![Dados-preenchidos3](imgs/e1_cen1_exec2.png "Aba de observações preenchida")

#### Resultados obtidos

1. Mensagem **Aluno cadastrado com sucesso!** foi disposta;
2. O sistema **não** informou o número de filiado do Aluno "Fulano da Silva"; 
   - Aberta Issue #1
3. A aba de cadastro de alunos **foi** fechada;
4. O aluno **foi** de fato cadastrado no sistema (segunda Figura).

![Resultado1](imgs/e1_cen1_result.png "Mensagem de cadastro")

![Resultado2](imgs/e1_cen1_result2.png "Aluno cadastrado no db")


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
4. Preencher Registro FPIJ com 707070;
5. Selecionar "Fulano da Silva";
6. Clicar na aba Faixas:
   - Selecionar Cor: Azul;
   - Preencher Data de Entreg...: 31 de mai de 2022;
   - Clicar em adicionar.
7. Clicar em atualizar;
8. Verificar se a tela de confirmação de atualização foi exibida;
9. Verificar se os dados foram atualizados.

#### Cenário 2

1. Assegure que se encontre na tela inicial;
2. Assegure que haja o aluno "Fulano da Silva" cadastrado com registro 707070 e todos os dados obrigatórios preenchidos;
3. Clicar em Editar Aluno;
4. Preencher Registro FPIJ com 707070;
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
4. Preencher Registro FPIJ com 707070;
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
   - **Cor**: Preta 2º Don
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
4. Assegurar que haja o aluno Fulado da Silva cadastrado;
5. Clique em Novo Professor;
6. Clicar em Sim na tela de confirmação;
7. Digitar "Fulano da Silva" em nome;
8. Verificar se aluno foi encontrado.

   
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
   - **Cor**: Preta 2º Don
   - **Data de Entre...**: 26 de out de 2015
9. Clicar em Adicionar, dentro da caixa de Faixas;
10. Selecionar Entidade "Dojô do Jô";
11. Clicar em Adicionar Entidade;
12. Clicar em Cadastrar;
13. Verificar:
    - Mensagem "Dados invpalidos" foi exibida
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
5. Verifique se o professor "Fulano da Silva" foi encontrado.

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
   - Telad e cadastrar entidade foi fechada
   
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
   - Mensagem "Dados invpalidos" foi exibida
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
| Cenário 2 | Fluxo Principal | Fluxo Alternativo 3.a |
| Cenário 3 | Fluxo Principal | Fluxo Alternativo 6.a |
| Cenário 4 | Fluxo Principal | Fluxo Alternativo 6.b |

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
5. Selecionar "Dojô do Jô";
6. Modificar Número em Endereço para 99; 
7. Adicionar Telefone 2: 11955891478;
8. Clicar em atualizar;
9. Verificar se a tela de confirmação de atualização foi exibida;
10. Verificar se os dados foram atualizados.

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

