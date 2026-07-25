# Integrações — Lambda e IAM

## AWS Lambda

Serviço usado no lab para executar a lógica de negócio (dobrar um valor numérico). O estado `Task` do tipo **AWS Lambda: Invoke** faz a chamada.

Função criada: `doubleValue` (Python), recebendo `{"value": <número>}` e retornando `{"statusCode": 200, "result": <número dobrado>}`.

## IAM Role — criação automática

Ao salvar a state machine pela primeira vez, o console da AWS oferece criar automaticamente uma **IAM Role** com permissão para invocar a Lambda específica usada no workflow.

Role criada neste lab: `StepFunctions-Invoke-doubleValue-role-...`

Isso é um ponto importante de segurança: a permissão gerada é escopada apenas para a(s) função(ões) Lambda referenciadas no workflow, seguindo o princípio de menor privilégio — em vez de uma permissão genérica para invocar qualquer Lambda da conta.

## Payload e transformação de dados

Com JSONata selecionado como linguagem de consulta, o payload enviado à Lambda pode ser configurado com expressões como `{% $states.input %}`, permitindo repassar ou transformar o input da execução antes de enviá-lo à função.
