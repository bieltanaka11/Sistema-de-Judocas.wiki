# 1 - Diagrama
![image](https://github.com/user-attachments/assets/b7f71353-4394-4087-a137-103e5e6f3143)


# 2 - Especificação dos casos de uso
| **Caso de Uso**                | E1 - Cadastrar Aluno                              |
|--------------------------------|---------------------------------------------------|
| **Descrição**                  | Armazena os dados de um aluno no sistema.         |
| **Ator(es)**                   | 1. Principal: Secretário<br>2. Secundário: Estudante, Professor |
| **Prioridade**                 | Elevada                                          |
| **Risco**                      | Reduzido                                         |
| **Pré-condições / Suposições** | 1. O secretário está utilizando o sistema na tela inicial.<br>2. O pagamento da taxa de filiação já foi efetuado. |
| **Gatilho**                    | O Estudante ou Professor solicita ao secretário o cadastro de filiação do Aluno na Federação. |
| **Fluxo de Eventos**           | 1. O Estudante ou Professor solicita a filiação de um aluno.<br>2. O Secretário escolhe a opção "Cadastrar Aluno" no sistema.<br>3. O Sistema apresenta a tela de registro de alunos.<br>4. O Estudante ou Professor fornece os dados do aluno a ser registrado.<br>5. O Secretário insere os dados do aluno no sistema.<br>6. O Secretário confirma a ação selecionando "Finalizar Cadastro".<br>7. O Sistema conclui a filiação do aluno e gera o número de identificação do filiado. |
| **Fluxo Alternativo**          | 6.a Informações inválidas foram inseridas.<br>6.a.1 O Sistema alerta que os dados fornecidos são inválidos e solicita a correção.<br>6.a.2 Retorna para o passo 3.<br>6.b Dados obrigatórios estão ausentes.<br>6.b.1 O Sistema informa que faltam dados obrigatórios e solicita o preenchimento.<br>6.b.2 Retorna para o passo 3. |
| **Pós-condições**              | 1. O Sistema emite a carteira do filiado.        |
| **Requisitos não-funcionais relacionados** | E1-1. Facilidade de uso.<br>E1-2. Confiabilidade.   |


# 3 - Requisitos dos casos de uso