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

| **Caso de Uso**                  | E9 – Atualizar Instituição                                                                 |
|----------------------------------|-------------------------------------------------------------------------------------------|
| **Descrição**                    | Permite a atualização dos dados de uma Instituição já registrada no sistema.              |
| **Ator(es)**                     | Primário: Administrador                                                                   |
| **Prioridade**                   | Alta                                                                                      |
| **Risco**                        | Baixo                                                                                     |
| **Pré-condições / Suposições**   | 1. O Administrador deve estar logado no sistema e com acesso à tela inicial.              |
| **Trigger**                      | Notificação de mudanças ou necessidade de atualização dos dados da Instituição.           |

### Fluxo de Eventos

| Passo | Descrição                                                                                       |
|-------|-------------------------------------------------------------------------------------------------|
| 1     | O Administrador seleciona a opção “Atualizar Instituição” no sistema.                          |
| 2     | O sistema apresenta a tela de atualização de instituições.                                     |
| 3     | O Administrador insere o número de registro da Instituição que deseja atualizar.               |
| 4     | O sistema exibe os dados atuais da Instituição.                                                |
| 5     | O Administrador preenche os campos com os novos dados da Instituição.                          |
| 6     | O Administrador confirma a atualização ao selecionar a opção “Salvar Alterações”.              |
| 7     | O sistema valida as informações e confirma a atualização com uma mensagem de sucesso.          |

### Fluxos Alternativos

| Fluxo   | Descrição                                                                                              |
|---------|-------------------------------------------------------------------------------------------------------|
| **3.a** | **O Administrador não possui o número de registro da Instituição:**                                   |
| 3.a.1   | O Administrador seleciona a opção “Procurar Instituição”.                                              |
| 3.a.2   | O sistema apresenta a tela de busca.                                                                   |
| 3.a.3   | O Administrador fornece informações conhecidas sobre a Instituição.                                    |
| 3.a.4   | O Administrador seleciona a opção “Buscar”.                                                            |
| 3.a.5   | O sistema retorna uma lista de Instituições correspondentes aos dados fornecidos.                      |
| 3.a.6   | O Administrador escolhe a Instituição desejada para continuar a atualização.                           |
| **6.a** | **Dados fornecidos são inválidos:**                                                                   |
| 6.a.1   | O sistema informa que há dados inválidos e solicita correções.                                         |
| 6.a.2   | Retorna ao passo 5 para que o Administrador corrija os dados.                                          |
| **6.b** | **Dados obrigatórios não foram preenchidos:**                                                         |
| 6.b.1   | O sistema informa que campos obrigatórios estão ausentes e solicita que sejam preenchidos.             |
| 6.b.2   | Retorna ao passo 5 para que o Administrador forneça os dados necessários.                              |

### Pós-condições

| **Descrição**                    |
|----------------------------------|
| Os dados da Instituição são atualizados no sistema. |

### Requisitos não-funcionais relacionados

| Código  | Descrição                                                    |
|---------|--------------------------------------------------------------|
| E1-1    | Facilidade de uso do sistema.                                |
| E1-2    | Garantia da integridade dos dados após a atualização.        |





# 3 - Requisitos dos casos de uso