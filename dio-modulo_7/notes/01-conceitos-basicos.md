# Conceitos Básicos — AWS Step Functions

## O que é

Serviço de orquestração serverless que permite coordenar múltiplos serviços AWS (Lambda, SNS, SQS, DynamoDB, etc.) através de um workflow visual, sem precisar escrever código de orquestração manualmente (chamadas encadeadas, controle de erro feito na mão, etc.).

## State Machine

É o workflow em si. Definido através da **Amazon States Language (ASL)**, uma linguagem baseada em JSON que descreve os estados, suas transições e regras de erro.

## Linguagem de consulta: JSONata vs JSONPath

Ao criar a state machine, é preciso escolher entre:

- **JSONata** (recomendado atualmente pela AWS): sintaxe mais moderna, permite expressões de transformação de dados mais ricas dentro dos próprios campos (ex: `{% $states.input %}`)
- **JSONPath**: sintaxe legada, ainda suportada, mas mais limitada

## Fluxo básico de uma execução

Toda execução passa por estados de sistema:

```
Start → [estados definidos pelo usuário] → End
```

Cada execução tem um status geral, visível tanto no console quanto via API:

- **Running**
- **Succeeded**
- **Failed**
- **Aborted** / **Timed Out**

Importante: o status geral da execução pode ser **Succeeded** mesmo que estados internos tenham falhado, desde que o erro tenha sido tratado com um **Catch** (ver `05-erros-e-retries.md`).
