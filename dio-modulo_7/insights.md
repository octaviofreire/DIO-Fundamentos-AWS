# Insights da Prática

Aprendizados obtidos ao construir e testar a state machine `Invoke-doubleValue`, com dados reais extraídos das execuções.

## 1. Orquestração visual funciona de ponta a ponta com pouquíssima configuração

Um único estado `Task` (Lambda Invoke) já demonstra o conceito central do Step Functions: orquestração com rastreamento de estado (`Start → Running → Succeeded`), sem precisar escrever nenhum código de orquestração manual.

- Input: `{"value": 10}`
- Output: `{"statusCode": 200, "result": 20}`

## 2. A IAM Role gerada automaticamente é escopada, não genérica

Ao salvar a state machine pela primeira vez, a AWS criou a role `StepFunctions-Invoke-doubleValue-role-...` com permissão apenas para invocar a Lambda `doubleValue` — não uma permissão ampla para qualquer Lambda da conta. Vale revisar a policy gerada para entender exatamente o que foi concedido.

![Detalhes da state machine com IAM Role](diagrams/state-machine-details-iam-role.png)

## 3. O Retry com backoff exponencial é visível e mensurável na timeline de eventos

Configuração usada: Interval 2s, Backoff rate 2, Max attempts 3.

Em uma execução com falha total forçada, a timeline de eventos (`aba Events`) mostrou:

| Tentativa | Falhou aos | Retomou aos | Intervalo observado |
|---|---|---|---|
| 1ª | 0.379 | 02.424 | ~2s |
| 2ª | 02.505s | 06.541s | ~4s |
| 3ª | 06.664s | 14.711s | ~8s |
| Esgotada | 14.810s | → aciona Catch | — |

O intervalo dobrando a cada tentativa confirma o comportamento configurado, sem precisar confiar apenas na documentação — os números da execução real batem com o esperado.

![Timeline de eventos com falha total e retry](diagrams/events-timeline-falha-total.png)

## 4. O Catch entrega o erro bruto, e a decisão de como tratá-lo é do desenvolvedor

Ao ser acionado, o Catch repassa automaticamente `Error` (tipo da exceção) e `Cause` (stack trace completo, incluindo a linha exata do código Python que falhou) para o próximo estado. Isso foi usado para transformar um erro técnico bruto em uma resposta de negócio limpa:

```json
{
  "status": "Erro tratado",
  "message": "A operação falhou após todas as tentativas de retry"
}
```

![Input e output do estado NotifyFailure](diagrams/notifyfailure-input-output.png)

## 5. O status geral da execução pode ser "Succeeded" mesmo com falhas internas

Esse foi o insight mais importante do lab: uma execução com 3 falhas internas na Lambda terminou com status geral **ExecutionSucceeded**, porque o Catch capturou o erro e direcionou o fluxo para um estado de tratamento em vez de deixar a execução inteira falhar.

Isso é o que diferencia um workflow "de estudo" de um workflow "production-ready": tratar falha não é acessório, é parte do desenho do fluxo desde o início.

![Graph view com Retry e Catch configurados](diagrams/graph-view-retry-catch.png)