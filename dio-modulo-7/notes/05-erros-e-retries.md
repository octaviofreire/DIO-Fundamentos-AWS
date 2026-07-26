# Tratamento de Erros — Retry e Catch

Este foi o ponto central do lab: simular falhas reais na Lambda e configurar a state machine para lidar com elas de forma resiliente, sem intervenção manual.

## Retry

Configurado diretamente no estado `Task` (`Invoke doubleValue`), na seção **Error handling**:

- **Error type**: `States.ALL` (captura qualquer tipo de erro)
- **Interval**: 2 segundos
- **Max attempts**: 3
- **Backoff rate**: 2 (dobra o intervalo a cada nova tentativa)

### Comportamento observado (execução real)

Com falha forçada em ~50% das chamadas:
- 1ª tentativa falhou
- Esperou ~2s → 2ª tentativa, teve sucesso

Com falha forçada em 100% das chamadas (para testar esgotamento total):
- 1ª tentativa falhou
- Esperou ~4s → 2ª tentativa falhou
- Esperou ~8s → 3ª tentativa falhou
- Retry esgotado → aciona o Catch

O dobro exato do intervalo a cada tentativa confirma visualmente o **Backoff rate: 2** em ação.

## Catch

Configurado também no estado `Task`, direcionando para um estado de tratamento quando o Retry se esgota:

- **Error type**: `States.ALL`
- **Next state**: `NotifyFailure` (um estado `Pass`)

### O que o Catch entrega automaticamente

Ao ser acionado, o Catch passa para o próximo estado um objeto contendo:
- `Error`: o tipo da exceção lançada pela Lambda
- `Cause`: o stack trace completo, incluindo mensagem de erro original e linha exata do código que falhou

Isso permite decidir o que fazer com o erro — por exemplo, logar o `Cause` bruto em algum lugar e devolver ao usuário final apenas uma mensagem de negócio limpa (o que foi feito no estado `NotifyFailure`, usando o campo **Result**).

## Por que isso importa em produção

Sem Retry/Catch, qualquer falha temporária (throttling, timeout, instabilidade momentânea) derruba a execução inteira, exigindo reprocessamento manual. Com esses dois mecanismos configurados, o workflow absorve falhas transitórias sozinho e só expõe o erro de forma controlada quando realmente esgota as tentativas — sem que a execução geral seja marcada como `Failed`.
