# 1 - Diagrama
![image](https://github.com/user-attachments/assets/b7f71353-4394-4087-a137-103e5e6f3143)


# 2 - Especificação dos casos de uso
| **Caso de Uso**                | E1 - Adicionar Aluno                              |
|--------------------------------|---------------------------------------------------|
| **Descrição**                  | Armazena os dados de um aluno no sistema.         |
| **Ator(es)**                   |Administrador, Estudante, Professor |
| **Prioridade**                 | Elevada                                          |
| **Risco**                      | Reduzido                                         |
| **Pré-condições / Suposições** | 1. O Administrador está utilizando o sistema na tela inicial.<br>2. O pagamento da taxa de filiação já foi efetuado. |
| **Gatilho**                    | O Estudante ou Professor solicita ao Administrador o cadastro de filiação do Aluno na Federação. |
| **Fluxo de Eventos**           | 1. O Estudante ou Professor solicita a filiação de um aluno.<br>2. O Administrador escolhe a opção "Cadastrar Aluno" no sistema.<br>3. O Sistema apresenta a tela de registro de alunos.<br>4. O Estudante ou Professor fornece os dados do aluno a ser registrado.<br>5. O Administrador insere os dados do aluno no sistema.<br>6. O Administrador confirma a ação selecionando "Finalizar Cadastro".<br>7. O Sistema conclui a filiação do aluno e gera o número de identificação do filiado. |
| **Fluxo Alternativo**          | 6.a Informações inválidas foram inseridas.<br>6.a.1 O Sistema alerta que os dados fornecidos são inválidos e solicita a correção.<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios estão ausentes.<br>6.b.1 O Sistema informa que faltam dados obrigatórios e solicita o preenchimento.<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**              | 1. O Sistema emite a carteira do filiado.        |
| **Requisitos não-funcionais relacionados** | E1-1. Facilidade de uso.<br>E1-2. Confiabilidade.   |

| **Caso de Uso**                | E2 - Localizar Aluno                              |
|--------------------------------|---------------------------------------------------|
| **Descrição**                  | Realiza a pesquisa de alunos já cadastrados no sistema. |
| **Ator(es)**                   | Administrador                           |
| **Prioridade**                 | Alta                                              |
| **Risco**                      | Baixo                                             |
| **Pré-condições / Suposições** | 1. Alunos já estão cadastrados no sistema.<br>2. O administrador conhece o aluno que será localizado e possui algumas informações sobre ele.<br>3. O sistema está inicializado e na tela principal. |
| **Gatilho**                    | O Administrador precisa acessar informações de um aluno ou realizar atualizações no cadastro. |
| **Fluxo de Eventos**           | 1. O Administrador escolhe a funcionalidade "Pesquisar Aluno" no sistema.<br>2. O Sistema apresenta a interface de busca de alunos.<br>3. O Administrador insere as informações que já conhece sobre o aluno no sistema.<br>4. O Administrador confirma a ação selecionando "Buscar".<br>5. O Sistema, com base nas informações fornecidas, apresenta uma lista de alunos correspondentes que podem ser aqueles que o Administrador deseja localizar. |
| **Fluxo Alternativo**          | 4.a Nenhum aluno correspondente foi encontrado.<br>4.a.1 O Sistema notifica que nenhum aluno foi localizado com os critérios informados.<br>4.a.2 Retorna para o passo 2. |
| **Pós-condições**              | O Sistema exibe os dados do aluno solicitado ou a lista de possíveis resultados. |
| **Requisitos não-funcionais relacionados** | E1-1. Desempenho.                                |

| **Caso de Uso**                | E3 - Atualizar Aluno                    |
|--------------------------------|---------------------------------------------------|
| **Descrição**                  | Realiza a atualização das informações pessoais de um aluno previamente registrado no sistema. |
| **Ator(es)**                   | Administrador Aluno, Professor |
| **Prioridade**                 | Alta                                              |
| **Risco**                      | Baixo                                             |
| **Pré-condições / Suposições** | 1. O Administrador conhece o número de identificação do Aluno na Federação ou possui outros dados que permitam localizá-lo no sistema.<br>2. O sistema está ativo na tela inicial. |
| **Gatilho**                    | Mudanças nas informações do Aluno são comunicadas ao Administrador pelo Professor ou pelo próprio Aluno. |
| **Fluxo de Eventos**           | 1. O Administrador escolhe a funcionalidade "Editar Aluno" no sistema.<br>2. O Sistema exibe a tela de edição de informações do aluno.<br>3. O Administrador fornece o número de identificação do Aluno que deseja atualizar.<br>4. O Sistema exibe as informações atuais do Aluno.<br>5. O Administrador insere as novas informações do Aluno.<br>6. O Administrador confirma a ação clicando em "Salvar Alterações".<br>7. O Sistema finaliza a atualização dos dados do Aluno. |
| **Fluxo Alternativo**          | 3.a O Administrador não possui o número de identificação do Aluno.<br>3.a.1 O Administrador seleciona a funcionalidade "Localizar Aluno".<br>3.a.2 O Sistema apresenta a interface de busca.<br>3.a.3 O Administrador insere as informações conhecidas sobre o Aluno.<br>3.a.4 O Administrador confirma a pesquisa selecionando "Buscar".<br>3.a.5 O Sistema apresenta uma lista de alunos que correspondem às informações fornecidas.<br>3.a.6 O Administrador seleciona o Aluno desejado.<br>6.a Dados inconsistentes foram fornecidos.<br>6.a.1 O Sistema notifica que os dados fornecidos são inválidos e solicita correção.<br>6.a.2 Retorna para o passo 5.<br>6.b Informações obrigatórias estão ausentes.<br>6.b.1 O Sistema informa a ausência de dados obrigatórios e solicita seu preenchimento.<br>6.b.2 Retorna para o passo 5. |
| **Pós-condições**              | O Sistema armazena as informações atualizadas do Aluno com sucesso. |
| **Requisitos não-funcionais relacionados** | E1-1. Facilidade de Uso<br>E1-2. Confiabilidade. |


| **Caso de Uso**                   |E4 - Cadastrar Professor                                                                                                                                   |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| **Descrição**                  | Registra um professor no sistema.                                                                                                                |
| **Atores**                     | Administrador, Professor|
| **Prioridade**                 | Alta                                                                                                                                             |
| **Risco**                      | Baixo                                                                                                                                            |
| **Pré-condições / Suposições** | 1. O administrador está com o sistema iniciado na tela principal.<br>2. O professor foi autorizado pela Federação para ministrar aulas de judô. |
| **Trigger**                    | O professor solicita ao administrador seu registro.                                                                                              |
| **Fluxo de Eventos**           | 1. O professor solicita seu registro.<br>2. O administrador seleciona a opção "Registrar professor" no sistema.<br>3. O sistema exibe a tela de cadastro de professor.<br>4. Caso o professor já esteja registrado no sistema como aluno:<br>&nbsp;&nbsp;&nbsp;4.1 O administrador seleciona a opção "Consultar Registro".<br>&nbsp;&nbsp;&nbsp;4.2 O sistema mostra a tela de busca de registros.<br>&nbsp;&nbsp;&nbsp;4.3 O administrador insere as informações conhecidas sobre o professor.<br>&nbsp;&nbsp;&nbsp;4.4 O administrador seleciona a opção "Pesquisar".<br>&nbsp;&nbsp;&nbsp;4.5 O sistema exibe uma lista de possíveis registros.<br>&nbsp;&nbsp;&nbsp;4.6 O administrador seleciona o registro correto.<br>5. Caso contrário:<br>&nbsp;&nbsp;&nbsp;5.1 O administrador insere os dados do professor no sistema.<br>&nbsp;&nbsp;&nbsp;5.2 O administrador especifica as entidades em que o professor ministra aulas.<br>&nbsp;&nbsp;&nbsp;5.3 O administrador seleciona a opção "Confirmar Cadastro".<br>&nbsp;&nbsp;&nbsp;5.4 O sistema confirma o registro e gera o número de identificação do professor. |
| **Fluxo Alternativo**          | **4.a. O sistema não encontra registros:**<br>&nbsp;&nbsp;&nbsp;4.a.1 O sistema informa que nenhum registro foi encontrado.<br>&nbsp;&nbsp;&nbsp;4.a.2 Retorna ao passo 4.2.<br>**7.a. Dados inválidos fornecidos:**<br>&nbsp;&nbsp;&nbsp;7.a.1 O sistema alerta sobre os dados inválidos e solicita correção.<br>&nbsp;&nbsp;&nbsp;7.a.2 Retorna ao passo 3.<br>**7.b. Campos obrigatórios não preenchidos:**<br>&nbsp;&nbsp;&nbsp;7.b.1 O sistema avisa que campos obrigatórios não foram fornecidos.<br>&nbsp;&nbsp;&nbsp;7.b.2 Retorna ao passo 3. |
| **Pós-condições**              | O professor está registrado no sistema com um número de identificação único.                                                                    |
| **Requisitos Não-Funcionais**  | **E1-1**: Usabilidade<br>**E1-2**: Confiabilidade                                                                                            |




| **Caso de Uso**          | E5 - Localizar Professor                                                                 |
|---------------------------|------------------------------------------------------------------------------------------|
| **Descrição**            | Permite localizar professores previamente registrados no sistema.                        |
| **Atores**               | Administrador                                                                            |
| **Prioridade**           | Alta                                                                                    |
| **Risco**                | Baixo                                                                                   |
| **Pré-condições / Suposições** | 1. O sistema possui professores já cadastrados.<br>2. O administrador possui informações básicas sobre o professor que deseja localizar.<br>3. O administrador iniciou o sistema na tela inicial. |
| **Trigger**              | O administrador precisa consultar ou atualizar informações de um professor.              |
| **Fluxo de Eventos**     | 1. O administrador seleciona a funcionalidade “Buscar Professor” no sistema.<br>2. O sistema exibe a interface de busca de professores.<br>3. O administrador insere informações conhecidas sobre o professor.<br>4. O administrador confirma a pesquisa selecionando a opção "Buscar".<br>5. O sistema apresenta uma lista de professores que atendem aos critérios fornecidos. |
| **Fluxo Alternativo**    | 4.a. Nenhum professor é encontrado com as informações fornecidas:<br>4.a.1 O sistema notifica que nenhum resultado foi encontrado.<br>4.a.2 Retorna para o passo 2 para ajustar a pesquisa. |
| **Pós-condições**        | O administrador localiza as informações desejadas sobre o professor ou verifica que ele não está registrado. |
| **Requisitos Não-Funcionais** | E1-1: Desempenho                                                                    |

| **Caso de Uso**                  | E6 – Atualizar Professor                                                                |
|----------------------------------|----------------------------------------------------------------------------------------|
| **Descrição**                    | Atualiza os dados pessoais de um professor previamente cadastrado no sistema.          |
| **Ator(es)**                     | Primário: Secretário                                                                    |
|                                  | Secundário: Professor                                                                   |
| **Prioridade**                   | Alta                                                                                   |
| **Risco**                        | Baixo                                                                                   |
| **Pré-condições / Suposições**   | 1. O Secretário sabe o número de registro do Professor ou outras informações para localizá-lo no sistema. |
|                                  | 2. O Secretário está com o sistema iniciado na tela principal.                         |
| **Trigger**                      | Mudanças nos dados pessoais do Professor são notificadas ao Secretário pelo próprio Professor. |
| **Fluxo de Eventos**            | 1. O Secretário seleciona a opção “Atualizar Professor” no sistema.                     |
|                                  | 2. O Sistema exibe a tela de atualização de professores.                               |
|                                  | 3. O Secretário fornece ao sistema o número de registro do Professor a ser atualizado. |
|                                  | 4. O Sistema exibe os dados do Professor a ser atualizado.                             |
|                                  | 5. O Secretário fornece os novos dados do Professor.                                   |
|                                  | 6. O Secretário seleciona a opção “Atualizar Dados”.                                    |
|                                  | 7. O Sistema confirma a atualização dos dados do Professor.                            |
| **Fluxos Alternativos**          | **3.a** O Secretário não sabe o número de registro do Professor:                         |
|                                  | 3.a.1 O Secretário seleciona a opção “Procurar Professor”.                             |
|                                  | 3.a.2 O Sistema mostra a tela de busca de professores.                                  |
|                                  | 3.a.3 O Secretário fornece ao sistema os dados que ele já sabe sobre o Professor.      |
|                                  | 3.a.4 O Secretário seleciona a opção “Buscar”.                                          |
|                                  | 3.a.5 De acordo com os dados fornecidos, o sistema retorna uma lista de possíveis professores. |
|                                  | 3.a.6 O Secretário seleciona o Professor desejado.                                      |
|                                  | **6.a** Dados inválidos foram fornecidos:                                               |
|                                  | 6.a.1 O Sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos. |
|                                  | 6.a.2 Retorna ao passo 3 para que o Secretário corrija os dados.                        |
|                                  | **6.b** Dados obrigatórios não foram fornecidos:                                         |
|                                  | 6.b.1 O Sistema informa que dados obrigatórios não foram fornecidos e solicita que sejam fornecidos. |
|                                  | 6.b.2 Retorna ao passo 3 para que o Secretário forneça os dados obrigatórios.          |
| **Pós-condições**                | Os dados do Professor são atualizados no sistema com sucesso.                          |
| **Requisitos não-funcionais relacionados** | E1-1 Usabilidade: O sistema deve ser fácil de usar.                                   |
|                                  | E1-2 Confiabilidade: O sistema deve garantir a integridade dos dados atualizados.      |

                                            
| **Caso de Uso**                  | E7 – Adicionar Instituição                                                                  |
|----------------------------------|--------------------------------------------------------------------------------------------|
| **Descrição**                    | Registra uma Instituição no sistema.                                                        |
| **Ator(es)**                     | Primário: Administrador                                                                    |
| **Prioridade**                   | Alta                                                                                       |
| **Risco**                        | Baixo                                                                                       |
| **Pré-condições / Suposições**   | 1. O Administrador está com o sistema iniciado na tela principal.                           |
| **Trigger**                      | Uma nova Instituição oferece prática de Judô.                                              |
| **Fluxo de Eventos**            | 1. O Professor informa que ministra aulas em uma Instituição que ainda não está cadastrada no sistema e fornece os dados sobre a Instituição. |
|                                  | 2. O Administrador seleciona a opção “Cadastrar Instituição” no sistema.                    |
|                                  | 3. O sistema exibe a tela de cadastro de Instituições.                                      |
|                                  | 4. O Administrador insere os dados da Instituição no sistema.                               |
|                                  | 5. O Administrador seleciona a opção “Confirmar Cadastro”.                                  |
|                                  | 6. O sistema confirma o cadastro da Instituição.                                            |
| **Fluxos Alternativos**          | **5.a** Dados inválidos foram fornecidos:                                                   |
|                                  | 5.a.1 O sistema informa que dados inválidos foram fornecidos e solicita que os mesmos sejam corrigidos. |
|                                  | 5.a.2 Retorna ao passo 3 para que o Administrador corrija os dados.                         |
|                                  | **5.b** Dados obrigatórios não foram fornecidos:                                             |
|                                  | 5.b.1 O sistema informa que dados obrigatórios não foram fornecidos e solicita que sejam fornecidos. |
|                                  | 5.b.2 Retorna ao passo 3 para que o Administrador forneça os dados obrigatórios.            |
| **Pós-condições**                | A Instituição é registrada no sistema com sucesso.                                          |
| **Requisitos não-funcionais relacionados** | E1-1 Usabilidade: o sistema deve ser intuitivo e fácil de usar.                             |
|                                  | E1-2 Confiabilidade: o sistema deve garantir a integridade dos dados cadastrados.          |

| **Caso de Uso**                     | E8 – Buscar Instituição                                                                                              |
|--------------------------------|----------------------------------------------------------------------------------------------------------|
| **Descrição**                  | Pesquisa por Instituições cadastradas no sistema.                                                        |
| **Ator(es)**                   | **Primário**: Administrador                                                                             |
| **Prioridade**                 | Alta                                                                                                    |
| **Risco**                      | Baixo                                                                                                   |
| **Pré-condições / Suposições** | 1. Já existem Instituições cadastradas no sistema.<br>2. O Administrador já sabe algumas informações sobre a Instituição que deseja buscar.<br>3. O Administrador está com o sistema iniciado na tela principal. |
| **Trigger**                    | O Administrador necessita dos dados de uma Instituição ou deseja atualizá-los.                         |
| **Fluxo de Eventos**           | 1. O Administrador seleciona a opção “Pesquisar Instituições” no sistema.<br>2. O sistema exibe a tela de busca de Instituições.<br>3. O Administrador fornece ao sistema os dados que já conhece sobre a Instituição.<br>4. O Administrador seleciona a opção “Buscar”.<br>5. De acordo com os dados fornecidos, o sistema retorna uma lista de possíveis Instituições. |
| **Fluxos Alternativos**        | **4.a. O Sistema não encontrou nenhuma Instituição com os dados informados:**<br>4.a.1 O Sistema informa que nenhuma Instituição foi encontrada com os dados fornecidos.<br>4.a.2 Retorna ao passo 2 para que o Administrador insira novos critérios de busca. |
| **Pós-condições**              | O Administrador localiza os dados da Instituição desejada no sistema.                                    |
| **Requisitos Não-Funcionais**  | **E1-1**: Performance: o sistema deve apresentar resultados em tempo hábil.                              |


| **Caso de Uso**                  | E9 – Atualizar Instituição                                                                 |
|-----------------------------------|-------------------------------------------------------------------------------------------|
| **Descrição**                     | Permite a atualização dos dados de uma Instituição já registrada no sistema.              |
| **Ator(es)**                      | Administrador                                                                   |
| **Prioridade**                    | Alta                                                                                      |
| **Risco**                         | Baixo                                                                                     |
| **Pré-condições / Suposições**    | 1. O Administrador deve estar logado no sistema e com acesso à tela inicial.              |
| **Trigger**                       | Notificação de mudanças ou necessidade de atualização dos dados da Instituição.           |
| **Fluxo de Eventos**             | 1. O Administrador seleciona a opção “Atualizar Instituição” no sistema.                  |
|                                   | 2. O sistema apresenta a tela de atualização de instituições.                             |
|                                   | 3. O Administrador insere o número de registro da Instituição que deseja atualizar.       |
|                                   | 4. O sistema exibe os dados atuais da Instituição.                                        |
|                                   | 5. O Administrador preenche os campos com os novos dados da Instituição.                  |
|                                   | 6. O Administrador confirma a atualização ao selecionar a opção “Salvar Alterações”.      |
|                                   | 7. O sistema valida as informações e confirma a atualização com uma mensagem de sucesso.  |
| **Fluxos Alternativos**          | 3.a O Administrador não possui o número de registro da Instituição:                        |
|                                   | 3.a.1 O Administrador seleciona a opção “Procurar Instituição”.                            |
|                                   | 3.a.2 O sistema apresenta a tela de busca.                                               |
|                                   | 3.a.3 O Administrador fornece informações conhecidas sobre a Instituição.                 |
|                                   | 3.a.4 O Administrador seleciona a opção “Buscar”.                                          |
|                                   | 3.a.5 O sistema retorna uma lista de Instituições correspondentes aos dados fornecidos.  |
|                                   | 3.a.6 O Administrador escolhe a Instituição desejada para continuar a atualização.         |
|                                   | 6.a Dados fornecidos são inválidos:                                                       |
|                                   | 6.a.1 O sistema informa que há dados inválidos e solicita correções.                      |
|                                   | 6.a.2 Retorna ao passo 5 para que o Administrador corrija os dados.                       |
|                                   | 6.b Dados obrigatórios não foram preenchidos:                                             |
|                                   | 6.b.1 O sistema informa que campos obrigatórios estão ausentes e solicita que sejam preenchidos. |
|                                   | 6.b.2 Retorna ao passo 5 para que o Administrador forneça os dados necessários.           |
| **Pós-condições**                 | Os dados da Instituição são atualizados no sistema.                                       |
| **Requisitos não-funcionais relacionados** | E1-1 Facilidade de uso do sistema.                                                      |
|                                   | E1-2 Garantia da integridade dos dados após a atualização.                               |




# 3 - Requisitos dos casos de uso



| **Nome do Caso de Uso**           | **Prioridade** | **Nº** | **Descrição**                                                                 |
|-----------------------------------|----------------|--------|-------------------------------------------------------------------------------|
| Cadastrar Aluno                     | E              | 1      | Este caso de uso permite ao Administrador registrar um novo aluno no sistema. |
| Atualizar Aluno          | E              | 2      | Este caso de uso permite ao Administrador modificar os dados de um aluno.     |
| Buscar Aluno                   | E              | 4      | Este caso de uso permite ao Administrador buscar informações de um aluno pelo seu número de registro. |
| Cadastrar Professor                 | E              | 5      | Este caso de uso permite ao Administrador registrar um novo professor no sistema. |
| Atualizar Professor      | E              | 6      | Este caso de uso permite ao Administrador modificar os dados de um professor. |
| Buscar Professor               | E              | 7     | Este caso de uso permite ao Administrador buscar informações de um professor pelo seu número de registro. |
| Adicionar instituição | E              | 8     | Este caso de uso permite ao Administrador registrar uma nova entidade no sistema. |
| Atualizar instituição       | E              | 9    | Este caso de uso permite ao Administrador modificar os dados de uma entidade. |
| Buscar instituição| E              | 10    | Este caso de uso permite ao Administrador buscar informações de uma entidade a partir de seu CNPJ. |

## Aplicações

| **Nome da Aplicação** | **Descrição / Casos de Uso**                                                                 |
|-----------------------|---------------------------------------------------------------------------------------------|
| FPIJ-App              | Aplicativo de desktop destinado ao gerenciamento de operações de registro, atualização, consulta e remoção de Filiação e Entidades. / Utiliza os Casos de Uso: E1, E2, E3, E4, E5, E6, E7, E8, E9, E10. |



## Requisitos Detalhados de Casos de Uso

| **Cód. do Requisito** | **Descrição**                                                                 |
|-----------------------|-------------------------------------------------------------------------------|
| E1-1                  | O Sistema deve permitir ao Administrador inserir alunos a partir de dados cadastrais fornecidos por eles. |
| E1-2                  | O Sistema deve permitir ao Administrador selecionar, em listas suspensas, um professor e uma entidade associados ao aluno. |
| E1-3                  | No momento do cadastro, o sistema deve gerar o número de registro do aluno na federação. |
| E1-4                  | Após o cadastro de um novo aluno, o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E2-1                  | O Sistema deve permitir ao Administrador atualizar os dados de alunos cadastrados no sistema. |
| E2-2                  | O Sistema deve obter os dados de alunos através de busca (Requisito E3). |
| E3-1                  | O Sistema deve permitir ao Administrador buscar dados de alunos a partir de seu número de registro na federação ou através de seu nome. |
| E3-2                  | O Sistema deve retornar uma lista com todos os alunos cadastrados, caso os campos de número de registro e nome do aluno estejam vazios. |
| E4-1                  | O Sistema deve permitir ao Administrador inserir professores a partir de dados cadastrais fornecidos por eles. |
| E4-2                  | Caso o professor já esteja cadastrado como aluno, o Sistema deve buscar os dados deste aluno e preencher o formulário de cadastro do professor. |
| E4-3                  | O Sistema deve permitir ao Administrador adicionar entidades relacionadas a este professor (as entidades devem ser previamente cadastradas – Requisito E-7). |
| E4-4                  | No momento do cadastro, o sistema deve gerar o número de registro do professor na federação. |
| E4-5                  | Após o cadastro de um novo professor, o Sistema deve emitir a carteira de filiado deste (Requisito E-11). |
| E5-1                  | O Sistema deve permitir ao Administrador atualizar os dados de professores cadastrados no sistema. |
| E5-2                  | O Sistema deve obter os dados de professores através de busca (Requisito E6). |
| E6-1                  | O Sistema deve permitir ao Administrador buscar dados de professores a partir de seu número de registro na federação ou através de seu nome. |
| E6-2                  | O Sistema deve retornar uma lista com todos os professores cadastrados, caso os campos de número de registro e nome do professor estejam vazios. |
| E7-1                  | O Sistema deve permitir ao Administrador inserir entidades que serão mostradas nas telas de alunos e professores (Requisitos E1 e E4). |
| E8-1                  | O Sistema deve permitir ao Administrador atualizar os dados de entidades cadastradas no sistema. |
| E8-2                  | O Sistema deve obter os dados de entidades através de busca (Requisito E9). |
| E9-1                  | O Sistema deve permitir ao Administrador buscar dados de entidades através do nome da entidade. |
| E9-2                  | Caso o Administrador não forneça um nome no campo de busca, o Sistema deve retornar todas as entidades cadastradas. |
| E10-1                 | O Sistema deve permitir ao Administrador visualizar e imprimir relatórios de alunos, professores e entidades cadastrados no sistema. |

