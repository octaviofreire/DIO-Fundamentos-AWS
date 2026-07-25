# Tipos de Workflow — Standard vs Express

## Standard

- Execuções podem durar até 1 ano
- Mantém histórico completo e detalhado de cada execução (visível na aba **Events** do console)
- Cobrança por número de transições de estado
- Indicado para workflows que precisam de auditoria detalhada, aprovação humana, ou processos de longa duração

Foi o tipo usado neste lab (`Invoke-doubleValue`), o que permitiu inspecionar cada evento da execução (TaskScheduled, TaskStarted, TaskFailed, etc.) na aba Events.

## Express

- Execuções de curta duração (até 5 minutos)
- Otimizado para alto volume de execuções (milhares por segundo)
- Não mantém histórico detalhado no console da mesma forma — logs vão para o CloudWatch
- Indicado para processamento de eventos em tempo real, streaming, backends de alta frequência

## Quando usar cada um

| Critério | Standard | Express |
|---|---|---|
| Duração | até 1 ano | até 5 min |
| Volume | baixo/médio | alto |
| Auditoria detalhada | sim, nativa | via CloudWatch |
| Custo | por transição de estado | por execução + duração |
