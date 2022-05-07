# Especificação de requisitos

Os requisitos do projeto podem ser estudados a partir do **diagrama de casos de
uso** a seguir:

![Diagrama-de-casos-de-uso](https://github.com/sociedade-do-pastel/Sistema-de-Judocas-Ormond-Bellini/blob/master/documentos/Diagrama%20de%20Casos%20de%20Uso.PNG?raw=true
"Diagrama de casos de uso")

## Fluxos de caso de uso

|---------------------------|--------------------------------------------------|
| Caso de Uso               | **E1 - Adicionar Aluno**                         |
|---------------------------|--------------------------------------------------|
| Descrição                 | Registra dados do aluno no sistema               |
|---------------------------|--------------------------------------------------|
| Ator(es)                  | Primário: Secretário                             |
|                           | Secundário: Aluno, Professor                     |
|---------------------------|--------------------------------------------------|
| Prioridade                | Alta                                             |
|---------------------------|--------------------------------------------------|
| Risco                     | Baixo                                            |
|---------------------------|--------------------------------------------------|
| Pré-condições/Suposições  | 1. O secretário está com o sistema iniciado      |
|                           | na tela principal;                               |
|                           | 2. A taxa de filiação já foi paga;               |
|---------------------------|--------------------------------------------------|
| *Trigger*                 | O Aluno ou Professor solicita ao                 |
|                           | secretário filiação de Aluno na Federação;       |
|---------------------------|--------------------------------------------------|
| Fluxo de Eventos          | 1. O Aluno ou Professor solicita filiação        |
|                           | de um aluno;                                     |
|                           | 2. O Secretário seleciona a opção                |
|                           | "Cadastrar Aluno" do sistema;                    |
|                           | 3. O Sistema exibe a tela de cadastro            |
|                           | de alunos;                                       |
|                           | 4. O Aluno ou Professor fornece os dados         |
|                           | do aluno a ser cadastrado;                       |
|                           | 5. O Secretário insere os dados do Aluno         |
|                           | no sistema;                                      |
|                           | 6. O secretário seleciona a opção                |
|                           | "Confirmar Cadastro";                            |
|                           | 7. O Sistema confirma a filiação do Aluno        |
|                           | e fornece o número de filiado;                   |
|---------------------------|--------------------------------------------------|
| Fluxo Alternativo         | **6.a. Dados inválidos foram fornecidos**        |
|                           | 6.a.1 O Sistema informa que dados inválidos      |
|                           | foram fornecidos e solicita que os mesmos        |
|                           | sejam corrigidos;                                |
|                           | 6.a.2 Retorna para o passo 3.                    |
|                           | **6.b. Dados obrigatórios não foram fornecidos** |
|                           | 6.b.1 O Sistema informa que dados obrigatórios   |
|                           | não foram fornecidos e solicita que os mesmos    |
|                           | sejam fornecidos;                                |
|                           | 6.b.2 Retorna para o passos 3.                   |
|---------------------------|--------------------------------------------------|
| Pós-condições             | 1. O Sistema emitir carteira de filiado          |
|---------------------------|--------------------------------------------------|
| Requisitos não-funcionais | **E1-1. Usabilidade**                            |
| relacionados              | **E1-2. Confiabilidade**                         |
|---------------------------|--------------------------------------------------|

|---------------------------|-----------------------------------------------------------------------|
| Caso de Uso               | **E2 - Buscar Aluno**                                                 |
|---------------------------|-----------------------------------------------------------------------|
| Descrição                 | Pesquisa por alunos cadastrados no sistema                            |
|---------------------------|-----------------------------------------------------------------------|
| Ator(es)                  | Primário: Secretário                                                  |
|---------------------------|-----------------------------------------------------------------------|
| Prioridade                | Alta                                                                  |
|---------------------------|-----------------------------------------------------------------------|
| Risco                     | Baixo                                                                 |
|---------------------------|-----------------------------------------------------------------------|
| Pré-condições/Suposições  | 1. Já existem alunos cadastrados no sistema;                          |
|                           | 2. O secretário já sabe                                               |
|                           | qual aluno vai buscar e algumas dados sobre ele;                      |
|                           | 3.  O secretário está com o                                           |
|                           | sistema iniciado na tela principal.                                   |
|---------------------------|-----------------------------------------------------------------------|
| *Trigger*                 | O Secretário necessita dos dados de um aluno;                         |
|                           | Atualização de aluno;                                                 |
|---------------------------|-----------------------------------------------------------------------|
| Fluxo de Eventos          | 1. O Secretário seleciona a opção "Pesquisar Aluno"                   |
|                           | no sistema;                                                           |
|                           | 2. O Sistema exibe a tela de busca de alunos;                         |
|                           | 3. O Secretário fornece                                               |
|                           | ao sistema os dados que ele já sabe sobre o aluno;                    |
|                           | 4. O Secretário seleciona a opção "Buscar";                           |
|                           | 5. De acordo com os dados fornecidos pelo                             |
|                           | Secretário, o sistema retorna uma lista de                            |
|                           | possíveis alunos que o Secretário estava                              |
|                           | procurando.                                                           |
|---------------------------|-----------------------------------------------------------------------|
| Fluxo Alternativo         | **4.a. O Sistema não encontrou nenhum Aluno com os dados informados** |
|                           | 4.a.1 O Sistema informa que nenhum aluno foi                          |
|                           | encontrado com os dados fornecidos;                                   |
|                           | 4.a.2. Retorna para o passo 2.                                        |
|---------------------------|-----------------------------------------------------------------------|
| Pós-condições             |                                                                       |
|---------------------------|-----------------------------------------------------------------------|
| Requisitos não-funcionais | **E1-1. Performance**                                                 |
| relacionados              |                                                                       |
|---------------------------|-----------------------------------------------------------------------|



