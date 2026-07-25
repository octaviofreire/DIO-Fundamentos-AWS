# Tipos de Estado (States)

## Task

Executa um trabalho — no lab, um estado `Task` do tipo **AWS Lambda: Invoke** foi usado para chamar a função `doubleValue`.

Campos principais configurados:
- **State name**: nome do estado no workflow (ex: `Invoke doubleValue`)
- **Function name**: qual Lambda invocar
- **Payload**: o que é enviado para a Lambda (por padrão, `{% $states.input %}`, ou seja, repassa o input recebido pela execução)

## Pass

Não executa nenhuma lógica externa — apenas passa (ou transforma) dados de um ponto a outro do workflow, de forma instantânea. Usado no lab como estado `NotifyFailure`, para transformar o erro bruto capturado pelo Catch em uma resposta de negócio limpa, via o campo **Result**.

## Choice

Funciona como um `if/else` visual: avalia uma condição sobre o input e direciona a execução para caminhos diferentes. Não implementado neste lab, mas mapeado como próxima evolução possível (ex: checar se o valor é positivo/negativo antes de processar).

## Parallel

Executa múltiplos ramos simultaneamente, seguindo adiante apenas quando todos terminam. Indicado para tarefas independentes (ex: gerar thumbnail de uma imagem e salvar metadados ao mesmo tempo).

## Map

Aplica o mesmo processamento a cada item de uma lista, um a um ou em paralelo. Indicado para processamento em lote.

## Start / End

Estados de sistema que marcam o início e o fim do fluxo — aparecem automaticamente em qualquer state machine, não são configuráveis.
