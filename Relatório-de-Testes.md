# Testes caixa preta

### Cenários E1 - Adicionar Aluno


Cenários |   |  
-- | -- | --
Cenário 1 | Fluxo principal |  
Cenário 2 | Fluxo principal | Fluxo Alternativo 1
Cenário 3 | Fluxo principal | Fluxo Alternativo 2

### Tabela de Decisão E1
Id Cenário | 1 | 2 | 3
-- | -- | -- | --
Selecionar Cadastrar Aluno | Sim | Sim | Sim
Dados Válidos | Sim | Não | Não
Dados Inválidos | Não | Sim | Sim
Dados Insuficientes | Não | Não | Sim
Pós-Condição | Flagar filiação | Flagar dados inválidos | Flagar dados obrigatórios insuficientes

Procedimento:
Selecionar a opção "Novo Aluno".
Preencher os campos com as informações do Aluno.
Clicar no botão "Cadastrar".
Testes:
Cenário de teste 1: Inserir dados válidos
Descrição: Inserir dados válidos ao adicionar um Aluno

Resultado esperado:

O sistema confirma a filiação do Aluno.
O sistema fornece o número de filiado.
