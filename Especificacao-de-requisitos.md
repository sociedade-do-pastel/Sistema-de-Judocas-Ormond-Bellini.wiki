# Especificação de requisitos

Os requisitos do projeto podem ser estudados a partir do **diagrama de casos de
uso** a seguir:

![Diagrama-de-casos-de-uso](https://github.com/sociedade-do-pastel/Sistema-de-Judocas-Ormond-Bellini/blob/master/documentos/Diagrama%20de%20Casos%20de%20Uso.PNG?raw=true
"Diagrama de casos de uso")

## Fluxos de caso de uso

### E1 - Adicionar Aluno

| Caso de Uso                   | **E1 - Adicionar Aluno**                                             |
|:------------------------------|----------------------------------------------------------------------|
| **Descrição**                 | Registra dados do Aluno no Sistema                                   |
| **Ator(es)**                  | Primário: Secretário                                                 |
|                               | Secundário: Aluno, Professor                                         |
| **Prioridade**                | Alta                                                                 |
| **Risco**                     | Baixo                                                                |
| **Pré-condições/Suposições**  | 1. O secretário está com o Sistema iniciado na tela principal;       |
|                               | 2. A taxa de filiação já foi paga;                                   |
|                               | 3. O Aluno possui um Professor registrado no Sistema;                |
|                               | 4. O Professor registrado possui uma Entidade no Sistema;            |
| **Trigger**                   | O Aluno ou Professor solicita ao secretário filiação de Aluno        |
|                               | na Federação;                                                        |
| **Fluxo de Eventos**          | 1. O Aluno ou Professor solicita filiação de um Aluno;               |
|                               | 2. O Secretário seleciona a opção "Cadastrar Aluno ou Novo Aluno" do |
|                               | Sistema;                                                             |
|                               | 3. O Sistema exibe a tela de cadastro de Alunos;                     |
|                               | 4. O Aluno ou Professor fornece os dados do Aluno a ser cadastrado;  |
|                               | 5. O Secretário insere os dados do Aluno no Sistema;                 |
|                               | 6. O secretário seleciona a opção "Cadastrar";                       |
|                               | 7. O Sistema confirma a filiação do Aluno e fornece o número de      |
|                               | filiado;                                                             |
| **Fluxo Alternativo**         | **6.a. Dados inválidos foram fornecidos**                            |
|                               | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e       |
|                               | solicita que os mesmos sejam corrigidos;                             |
|                               | 6.a.2 Retorna para o passo 3.                                        |
|                               | **6.b. Dados obrigatórios não foram fornecidos**                     |
|                               | 6.b.1 O Sistema informa que dados obrigatórios nãoforam fornecidos e |
|                               | solicita que os mesmos sejam fornecidos;                             |
|                               | 6.b.2 Retorna para o passos 3;                                       |
| **Pós-condições**             | 1. O Sistema emitir carteira de filiado                              |
|                               | 2. O Sistema retorna para tela inicial                               |
| **Requisitos não-funcionais** | **E1-1. Usabilidade**                                                |
| **relacionados**              | **E1-2. Confiabilidade**                                             |

### E2 - Buscar Aluno

| Caso de Uso                   | **E2 - Buscar Aluno**                                                 |
|:------------------------------|:----------------------------------------------------------------------|
| **Descrição**                 | Pesquisa por Alunos cadastrados no Sistema                            |
| **Ator(es)**                  | Primário: Secretário                                                  |
| **Prioridade**                | Alta                                                                  |
| **Risco**                     | Baixo                                                                 |
| **Pré-condições/Suposições**  | 1. Já existem Alunos cadastrados no Sistema;                          |
|                               | 2. O secretário já sabe  qual Aluno vai buscar e algumas dados sobre  |
|                               | ele;                                                                  |
|                               | 3.  O secretário está com o Sistema iniciado na tela principal.       |
| **Trigger**                   | O Secretário necessita dos dados de um Aluno;                         |
|                               | Atualização de Aluno;                                                 |
| **Fluxo de Eventos**          | 1. O Secretário seleciona a opção "Buscar Aluno" no Sistema;          |
|                               | 2. O Sistema exibe a tela de busca de Alunos;                         |
|                               | 3. O Secretário fornece ao Sistema os dados que ele já sabe sobre o   |
|                               | Aluno;                                                                |
|                               | 4. O Secretário seleciona a opção "Buscar";                           |
|                               | 5. De acordo com os dados fornecidos pelo Secretário, o Sistema       |
|                               | retorna uma lista de Alunos encontrados pelo Sistema.                 |
| **Fluxo Alternativo**         | **4.a. O Sistema não encontrou nenhum Aluno com os dados informados** |
|                               | 4.a.1 O Sistema informa que nenhum Aluno foi encontrado com os dados  |
|                               | fornecidos;                                                           |
|                               | 4.a.2. Retorna para o passo 2.                                        |
| **Pós-condições**             |                                                                       |
| **Requisitos não-funcionais** | **E1-1. Performance**                                                 |
| **relacionados**              |                                                                       |

### E3 - Atualizar Aluno

| Caso de Uso                   | **E3 - Atualizar Aluno**                                                        |
|:------------------------------|:--------------------------------------------------------------------------------|
| **Descrição**                 | Atualiza os dados pessoais de um Aluno previamente cadastrado                   |
|                               | no Sistema.                                                                     |
| **Ator(es)**                  | Primário: Secretário                                                            |
|                               | Secundário: Aluno, Professor                                                    |
| **Prioridade**                | Alta                                                                            |
| **Risco**                     | Baixo                                                                           |
| **Pré-condições/Suposições**  | 1. O Secretário sabe o número de registro do Aluno na Federação,                |
|                               | ou sabe outras informações para que possa localizá-lo no Sistema;               |
|                               | 2. O secretário está com o Sistema iniciado na tela principal.                  |
| **Trigger**                   | O Secretário necessita dos dados de um Aluno;                                   |
|                               | Atualização de Aluno;                                                           |
| **Fluxo de Eventos**          | 1. O Secretário seleciona a opção “Editar Aluno” ou "Alterar Aluno" no Sistema; |
|                               | 2. O Sistema exibe a tela de atualização de Alunos;                             |
|                               | 3. O Secretário busca no Sistema o Aluno a ser atualizado;                      |
|                               | 4. O Sistema exibe os dados do Aluno a ser atualizado;                          |
|                               | 5. O Secretário fornece os novos dados do Aluno;                                |
|                               | 6. O Secretário seleciona a opção “Atualizar”                                   |
|                               | 7. O Sistema confirma a atualização dos dados do Aluno;                         |
| **Fluxo Alternativo**         | **6.a Dados inválidos foram fornecidos**                                        |
|                               | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita         |
|                               | que os mesmos sejam corrigido;                                                  |
|                               | 6.a.2 Retorna para o passo 3.                                                   |
|                               | **6.b Dados obrigatórios não foram fornecidos**                                 |
|                               | 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e           |
|                               | solicita que os mesmos sejam fornecidos;                                        |
|                               | 6.b.2 Retorna para o passo 3.                                                   |
| **Pós-condições**             | 1. O Sistema retorna para tela inicial                                          |
| **Requisitos não-funcionais** | **E1-1. Usabilidade**                                                           |
| **relacionados**              | **E1-2. Confiabilidade**                                                        |

### E4 - Adicionar Professor

| Caso de Uso                   | **E4 - Adicionar Professor**                                            |
|:------------------------------|:------------------------------------------------------------------------|
| **Descrição**                 | Registra um Professor no Sistema                                        |
| **Ator(es)**                  | Primário: Secretário                                                    |
|                               | Secundário: Professor                                                   |
| **Prioridade**                | Alta                                                                    |
| **Risco**                     | Baixo                                                                   |
| **Pré-condições/Suposições**  | 1. O secretário está com o Sistema iniciado na tela principal;          |
|                               | 2. O Professor foi autorizado pela Federação para ministrar aulas de    |
|                               | judô.                                                                   |
|                               | 3. O Professor ministra aulas sob uma Entidade cadastrada no sistema.   |
| **Trigger**                   | O Professor solicita ao secretário sua filiação;                        |
| **Fluxo de Eventos**          | 1. O Professor solicita seu cadastro;                                   |
|                               | 2. O Secretário seleciona a opção “Cadastrar Professor” ou              |
|                               | "Novo Professor" no Sistema;                                            |
|                               | 3. O Sistema exibe a tela de Confirmação de cadastro como Aluno;        |
|                               | 4. O Secretário seleciona que Professor não tem cadastro como Aluno     |
|                               | 5. O Secretário insere os dados do Professor ao Sistema;                |
|                               | 6. O Secretário insere as Entidades em que o Professor ministra aulas;  |
|                               | 7. O Secretário seleciona a opção “Cadastrar”;                          |
|                               | 8. O Sistema confirma o cadastro do Professor e informa o número de     |
|                               | filiado do mesmo;                                                       |
| **Fluxo Alternativo**         | **4.a O Professor já tem registro no Sistema como Aluno**               |
|                               | 4.a.1 O Secretário seleciona a opção “Buscar Filiado”;                  |
|                               | 4.a.2 O Sistema mostra a tela de busca de filiados;                     |
|                               | 4.a.3 O Secretário informa os dados que sabe sobre o Professor;         |
|                               | 4.a.4 O Secretário seleciona a opção “Buscar”;                          |
|                               | 4.a.5 O Sistema mostra uma lista de possíveis Professores;              |
|                               | 4.a.6 O Secretário seleciona o Professor que está procurando.           |
|                               | 4.a.7 Retorna para o passo 5.                                           |
|                               | **7.a Dados inválidos foram fornecidos**                                |
|                               | 7.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita |
|                               | que os mesmos sejam corrigidos;                                         |
|                               | 7.a.2 Retorna para o passo 3.                                           |
|                               | **7.b Dados obrigatórios não foram fornecidos**                         |
|                               | 7.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e   |
|                               | solicita que os mesmos sejam fornecidos;                                |
|                               | 7.b.2 Retorna para o passo 3.                                           |
| **Pós-condições**             | 1. O Sistema retorna para tela inicial                                  |
| **Requisitos não-funcionais** | **E1-1. Usabilidade**                                                   |
| **relacionados**              | **E1-2. Confiabilidade**                                                |

### E5 - Buscar Professor

| Caso de Uso                   | **E5 - Buscar Professor**                                               |
|:------------------------------|:------------------------------------------------------------------------|
| **Descrição**                 | Pesquisa por Professores cadastrados no Sistema                         |
| **Ator(es)**                  | Primário: Secretário                                                    |
| **Prioridade**                | Alta                                                                    |
| **Risco**                     | Baixo                                                                   |
| **Pré-condições/Suposições**  | 1. Já existem Professores cadastrados no Sistema;                       |
|                               | 2. O secretário já sabe qual Professor vai buscar e algumas dados sobre |
|                               | ele;                                                                    |
|                               | 3. O secretário está com o Sistema iniciado na tela principal.          |
| **Trigger**                   | O Secretário necessecita dos dados de um Professor;                     |
|                               | Atualização de Professor;                                               |
| **Fluxo de Eventos**          | 1. O Secretário seleciona a opção “Buscar Professor” no Sistema;        |
|                               | 2. O Sistema exibe a tela de busca de Professores;                      |
|                               | 3. O Secretário fornece ao Sistema os dados que ele já sabe sobre o     |
|                               | Professor;                                                              |
|                               | 4. O Secretário seleciona a opção “Buscar”;                             |
|                               | 5. De acordo com os dados fornecidos pelo Secretário, o Sistema retorna |
|                               | uma lista de Professores encontrados.                                   |
| **Fluxo Alternativo**         | **4.a O Sistema não encontrou nenhum Professor com os dados             |
|                               | informados**                                                            |
|                               | 4.a.1 O Sistema informa que nenhum Professor foi encontrado com os      |
|                               | dados fornecidos;                                                       |
|                               | 4.a.2 Retorna para o passo 2.                                           |
| **Pós-condições**             |                                                                         |
| **Requisitos não-funcionais** | **E1-1. Performance**                                                   |
| **relacionados**              |                                                                         |

### E6 - Atualizar Professor

| Caso de Uso                   | **E6 - Atualizar Professor**                                            |
|:------------------------------|:------------------------------------------------------------------------|
| **Descrição**                 | Atualiza os dados pessoais de um Professor previamente cadastrado no    |
|                               | Sistema.                                                                |
| **Ator(es)**                  | Primário: Secretário                                                    |
|                               | Secundário: Professor                                                   |
| **Prioridade**                | Alta                                                                    |
| **Risco**                     | Baixo                                                                   |
| **Pré-condições/Suposições**  | 1. O Secretário sabe o número de registro do Professor, ou sabe outras  |
|                               | informações para que possa localizá-lo no Sistema;                      |
|                               | 2. O Secretário está com o Sistema iniciado na tela principal.          |
| **Trigger**                   | Mudanças nos dados pessoais do Professor são notificados ao Secretário  |
|                               | pelo mesmo.                                                             |
| **Fluxo de Eventos**          | 1. O Secretário seleciona a opção “Editar Professor”                    |
|                               | ou "Alterar Professor";                                                 |
|                               | 2. O Sistema exibe a tela de atualização de Professores;                |
|                               | 3. O Secretário busca no Sistema o  Professor a ser atualizado          |
|                               | 4. O Sistema exibe os dados do Professor a ser atualizado;              |
|                               | 5. O Secretário fornece os novos dados do Professor;                    |
|                               | 6. O Secretário seleciona a opção “Atualizar”                           |
|                               | 7. O Sistema confirma a atualização dos dados do Professor;             |
| **Fluxo Alternativo**         | **6.a Dados inválidos foram fornecidos**                                |
|                               | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita |
|                               | que os mesmos sejam corrigidos;                                         |
|                               | 6.a.2 Retorna para o passo 3.                                           |
|                               | **6.b Dados obrigatórios não foram fornecidos**                         |
|                               | 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e   |
|                               | solicita que os mesmos sejam fornecidos;                                |
|                               | 6.b.2 Retorna para o passo 3.                                           |
| **Pós-condições**             | 1. O Sistema retorna para tela inicial                                  |
| **Requisitos não-funcionais** | **E1-1. Usabilidade**                                                   |
| **relacionados**              | **E1-2. Confiabilidade**                                                |

### E7 - Adicionar Entidade

| Caso de Uso                   | **E7 - Adicionar Entidade**                                             |
|:------------------------------|:------------------------------------------------------------------------|
| **Descrição**                 | Registra uma Entidade no Sistema                                        |
| **Ator(es)**                  | Primário: Secretário                                                    |
| **Prioridade**                | Alta                                                                    |
| **Risco**                     | Baixo                                                                   |
| **Pré-condições/Suposições**  | 1. O secretário está com o Sistema iniciado na tela principal.          |
| **Trigger**                   | Uma nova Entidade oferecer prática de Judô;                             |
| **Fluxo de Eventos**          | 1. O Professor informa que ministra aulas em uma Entidade que ainda     |
|                               | não está cadastrada no Sistema e fornece-lhe os dados sobre a Entidade; |
|                               | 2. O Secretário seleciona a opção “Cadastrar Entidade”                  |
|                               | ou "Nova Entidade" no Sistema;                                          |
|                               | 3. O Sistema exibe a tela de cadastro de Entidades;                     |
|                               | 4. O Secretário insere os dados da Entidade no Sistema;                 |
|                               | 5. O Secretário seleciona a opção “Cadastrar”;                          |
|                               | 6. O Sistema confirma o cadastro da Entidade.                           |
| **Fluxo Alternativo**         | 5.a Dados inválidos foram fornecidos                                    |
|                               | 5.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita |
|                               | que os mesmos sejam corrigidos;                                         |
|                               | 5.a.2 Retorna para o passo 3.                                           |
|                               | 5.b Dados obrigatórios não foram fornecidos                             |
|                               | 5.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e   |
|                               | solicita que os mesmos sejam fornecidos;                                |
|                               | 5.b.2 Retorna para o passo 3.                                           |
| **Pós-condições**             | 1. O Sistema retorna para tela inicial                                  |
| **Requisitos não-funcionais** | **E1-1. Usabilidade**                                                   |
| **relacionados**              | **E1-2. Confiabilidade**                                                |

### E8 - Buscar Entidade

| Caso de Uso                   | **E8 - Buscar Entidade**                                                |
|:------------------------------|:------------------------------------------------------------------------|
| **Descrição**                 | Pesquisa por Entidades cadastradas no Sistema                           |
| **Ator(es)**                  | Primário: Secretário                                                    |
| **Prioridade**                | Alta                                                                    |
| **Risco**                     | Baixo                                                                   |
| **Pré-condições/Suposições**  | 1. Já existem Entidades cadastradas no Sistema;                         |
|                               | 2. O secretário já sabe qual Entidade vai buscar e algumas dados sobre  |
|                               | ela;                                                                    |
|                               | 3. O secretário está com o Sistema iniciado na tela principal.          |
| **Trigger**                   | O Secretário necessecita dos dados de um Entidade;                      |
|                               | Atualização de Entidade;                                                |
| **Fluxo de Eventos**          | 1. O Secretário seleciona a opção “Buscar Entidade” no Sistema;         |
|                               | 2. O Sistema exibe a tela de busca de Entidades;                        |
|                               | 3. O Secretário fornece ao Sistema os dados que ele já sabe sobre a     |
|                               | Entidade;                                                               |
|                               | 4. O Secretário seleciona a opção “Buscar”;                             |
|                               | 5. De acordo com os dados fornecidos pelo Secretário, o Sistema retorna |
|                               | uma lista de Entidades encontradas.                                     |
| **Fluxo Alternativo**         | **4.a O Sistema não encontrou nenhuma Entidade com os dados             |
|                               | informados**                                                            |
|                               | 4.a.1 O Sistema informa que nenhuma Entidade foi encontrada com os      |
|                               | dados fornecidos;                                                       |
|                               | 4.a.2 Retorna para o passo 2.                                           |
| **Pós-condições**             |                                                                         |
| **Requisitos não-funcionais** | **E1-1. Performance**                                                   |
| **relacionados**              |                                                                         |

### E9 - Atualizar Entidade

| Caso de Uso                   | **E9 - Atualizar Entidade**                                             |
|:------------------------------|:------------------------------------------------------------------------|
| **Descrição**                 | Atualiza os dados de uma Entidade previamente cadastrada no Sistema.    |
| **Ator(es)**                  | Primário: Secretário                                                    |
| **Prioridade**                | Alta                                                                    |
| **Risco**                     | Baixo                                                                   |
| **Pré-condições/Suposições**  | 1. O Secretário está com o Sistema iniciado na tela principal.          |
| **Trigger**                   | Mudanças nos dados da Entidade são notificados ao Secretário.           |
| **Fluxo de Eventos**          | 1. O Secretário seleciona a opção “Editar Entidade” ou                  |
|                               | "Alterar Entidade" no Sistema;                                          |
|                               | 2. O Sistema exibe a tela de atualização de Entidades;                  |
|                               | 3. O Secretário busca no Sistema a Entidade a ser atualizada;           |
|                               | 4. O Sistema exibe os dados da Entidade a ser atualizada;               |
|                               | 5. O Secretário fornece os novos dados da Entidade;                     |
|                               | 6. O Secretário seleciona a opção “Atualizar”;                          |
|                               | 7. O Sistema confirma a atualização dos dados da Entidade.              |
| **Fluxo Alternativo**         | **6.a Dados inválidos foram fornecidos**                                |
|                               | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita |
|                               | que os mesmos sejam corrigidos;                                         |
|                               | 6.a.2 Retorna para o passo 3.                                           |
|                               | **6.b Dados obrigatórios não foram fornecidos**                         |
|                               | 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e   |
|                               | solicita que os mesmos sejam fornecidos;                                |
|                               | 6.b.2 Retorna para o passo 3.                                           |
| **Pós-condições**             | 1. O Sistema retorna para tela inicial                                  |
| **Requisitos não-funcionais** | **E1-1. Usabilidade**                                                   |
| **relacionados**              | **E1-2. Integridade de Dados**                                          |
