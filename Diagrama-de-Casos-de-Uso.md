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




| **Caso de Uso**                       |E5 - Buscar Professor                                                                                           |
|--------------------------------|----------------------------------------------------------------------------------------------------------|
| **Descrição**                  | Pesquisa por professores cadastrados no sistema.                                                        |
| **Atores**                     | Administrador                                                                             |
| **Prioridade**                 | Alta                                                                                                    |
| **Risco**                      | Baixo                                                                                                   |
| **Pré-condições / Suposições** | 1. Já existem professores cadastrados no sistema.<br>2. O administrador já sabe qual professor vai buscar e algumas informações sobre ele.<br>3. O administrador está com o sistema iniciado na tela principal. |
| **Trigger**                    | O administrador necessita dos dados de um professor; atualização de informações do professor.           |
| **Fluxo de Eventos**           | 1. O administrador seleciona a opção "Pesquisar Professor" no sistema.<br>2. O sistema exibe a tela de busca de professores.<br>3. O administrador fornece ao sistema os dados que ele já sabe sobre o professor.<br>4. O administrador seleciona a opção "Buscar".<br>5. De acordo com os dados fornecidos pelo administrador, o sistema retorna uma lista de possíveis professores que o administrador estava procurando. |
| **Fluxo Alternativo**          | **4.a. O sistema não encontra nenhum professor com os dados informados:**<br>4.a.1 O sistema informa que nenhum professor foi encontrado com os dados fornecidos.<br>4.a.2 Retorna para o passo 2. |
| **Pós-condições**              | O administrador obteve os dados desejados sobre o professor ou confirmou que ele não está cadastrado.   |
| **Requisitos Não-Funcionais**  | **E1-1**: Performance                                                                                   |



# 3 - Requisitos dos casos de uso