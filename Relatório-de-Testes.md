# Testes caixa preta

### Cenários E1 - Adicionar Aluno


Cenários |   |  
-- | -- | --
Cenário 1 | Fluxo principal |  
Cenário 2 | Fluxo principal | Fluxo Alternativo 1
Cenário 3 | Fluxo principal | Fluxo Alternativo 2

### Tabela de Decisão E1:
Id Cenário | 1 | 2 | 3
-- | -- | -- | --
Selecionar Cadastrar Aluno | Sim | Sim | Sim
Dados Válidos | Sim | Não | Não
Dados Inválidos | Não | Sim | Sim
Dados Insuficientes | Não | Não | Sim
Pós-Condição | Confirmar filiação | Informar dados inválidos | Informar dados obrigatórios insuficientes

