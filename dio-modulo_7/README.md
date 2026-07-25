# Explorando Workflows Automatizados com AWS Step Functions

Repositório de apoio ao desafio de projeto do curso de AWS sobre **Step Functions**. Contém anotações e insights obtidos durante a prática de orquestração de workflows serverless.

## Objetivo

Consolidar o entendimento sobre workflows automatizados com AWS Step Functions, documentando conceitos, decisões técnicas e aprendizados adquiridos ao longo da implementação prática.

## O que foi construído

Uma state machine (`Invoke-doubleValue`) do tipo **Standard**, que:

1. Recebe um valor numérico como input
2. Invoca uma função **AWS Lambda** (`doubleValue`) que dobra esse valor
3. Trata falhas na Lambda com **Retry** (tentativas automáticas com backoff exponencial)
4. Caso todas as tentativas falhem, direciona o fluxo para um estado de tratamento de erro (**Catch**), retornando uma resposta amigável em vez de derrubar a execução

## Estrutura do repositório

```
step-functions-lab/
├── README.md                  # este arquivo
├── notes/
│   ├── 01-conceitos-basicos.md
│   ├── 02-tipos-de-workflow.md
│   ├── 03-estados.md
│   ├── 04-integracoes.md
│   └── 05-erros-e-retries.md
├── diagrams/                   # prints do Workflow Studio (Graph view)
└── insights.md                 # aprendizados práticos, com dados reais das execuções
```

## Ferramentas utilizadas

- AWS Step Functions (Standard workflow, linguagem de consulta JSONata)
- AWS Lambda (Python)
- Console AWS (Workflow Studio)