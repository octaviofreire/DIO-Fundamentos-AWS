# Conceitos Básicos — AWS CloudFormation

## Infraestrutura como Código (IaC)

Em vez de criar recursos manualmente clicando no console (EC2, Security Group, etc.), a infraestrutura é descrita em um arquivo de texto (o **template**), que a AWS processa e transforma em recursos reais. Isso permite versionar a infraestrutura no Git, reutilizá-la e reproduzi-la de forma consistente.

## Template

Arquivo YAML ou JSON que descreve os recursos desejados. Estrutura básica usada no lab:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: texto livre descrevendo a stack

Parameters:
  # valores configuráveis na hora de criar/atualizar a stack

Resources:
  # obrigatório - os recursos que serão criados

Outputs:
  # valores úteis expostos após a stack subir
```

- **`AWSTemplateFormatVersion`**: identificador fixo de formato (`2010-09-09`), não muda com frequência
- **`Resources`**: única seção obrigatória — sem ela não existe template válido

## Stack

É a "instância em execução" de um template. Ao subir um template, a AWS cria uma stack que agrupa todos os recursos gerados por ele. Vantagem prática: deletar a stack desfaz automaticamente tudo o que foi criado por ela, sem precisar apagar recursos manualmente um a um.

## Ciclo de vida observado na prática

- **Criação**: `CREATE_IN_PROGRESS` → `CREATE_COMPLETE`
- **Atualização**: `UPDATE_IN_PROGRESS` → `UPDATE_COMPLETE` (ou `UPDATE_ROLLBACK_COMPLETE` se algo falhar)

## Change Set

Antes de aplicar uma atualização de fato, a AWS gera uma prévia (**Change Set**) mostrando o que vai acontecer com cada recurso:

- **Action**: `Add` (recurso novo) ou `Modify` (recurso existente sendo alterado)
- **Replacement**: indica se o recurso será **substituído** (destruído e recriado) ou apenas atualizado no lugar

Esse é um ponto importante a revisar antes de confirmar uma atualização — em um ambiente real, uma substituição inesperada pode significar perda de dados ou de configuração que só existia localmente no recurso antigo.
