# Insights da Prática

Aprendizados obtidos ao construir e evoluir a stack `lab-cloudformation-ec2`, do template mínimo até a versão reutilizável com Parameters e Outputs.

## 1. Deletar uma stack desfaz tudo que ela criou, automaticamente

Diferente de criar recursos manualmente no console (onde é preciso lembrar e apagar cada peça separadamente), uma stack CloudFormation agrupa tudo o que foi criado por ela. Isso torna experimentação muito mais segura — nenhum recurso "solto" fica esquecido na conta.

## 2. Nem toda mudança em um recurso força substituição — o Change Set é quem confirma

Na primeira atualização (adicionando Security Group + UserData), o Change Set indicou `Replacement: True` para a instância, já que alterar o `UserData` de uma instância existente exige recriá-la (o script só roda no boot inicial).

Já na segunda atualização (trocando `SecurityGroups` por `SecurityGroupIds` e adicionando Parameters/Outputs), o Change Set indicou apenas `Modify`, sem substituição — prova de que o CloudFormation é capaz de aplicar algumas mudanças estruturais sem recriar o recurso do zero. Vale sempre conferir o Change Set antes de confirmar, em vez de assumir o comportamento.

## 3. Avisos do editor nem sempre são erros reais do CloudFormation

O editor de template (tanto no VS Code quanto no console da AWS) sinalizou um erro de schema (`Incorrect type. Expected string`) na linha do `Fn::Base64`, mesmo o template estando correto. O motivo: o linter genérico do editor não reconhece nativamente as funções intrínsecas do CloudFormation.

O teste definitivo não é o aviso do editor, e sim o botão **Validate** (ou a tentativa real de avançar no console), que roda a validação de fato contra o CloudFormation.

## 4. A propriedade certa para associar Security Group depende do tipo de rede (VPC vs EC2-Classic)

`SecurityGroups` (por nome) funciona para EC2-Classic/VPC padrão via nome; para VPC (cenário padrão hoje), o correto é `SecurityGroupIds`, referenciando o ID do grupo via `!GetAtt` ou `!Ref`. Esse é um erro sutil — pode não gerar mensagem de erro nenhuma, apenas comportamento inesperado no recurso.

## 5. "Site fora do ar" nem sempre é problema de infraestrutura

Depois de toda a stack subir corretamente (Security Group certo, status checks 2/2, IP público presente), o site ainda não abria. A causa real era o navegador tentando `https://` automaticamente por padrão, enquanto apenas a porta 80 (HTTP) estava liberada. Resolvido forçando `http://` explícito na URL.

Esse foi um bom lembrete prático: antes de assumir que a infraestrutura está com defeito, vale checar as camadas mais simples (protocolo, porta, cache do navegador) — muitas vezes o problema está a um nível acima da infraestrutura em si.

## 6. Parametrizar não é só sobre reutilização — também é sobre segurança

Transformar o `CidrIp` da regra SSH em um Parameter (`SSHLocation`) não foi apenas uma questão de flexibilidade: por padrão, o template tinha SSH liberado para `0.0.0.0/0` (qualquer IP da internet). Com o Parameter, cada uso do template pode (e deve) restringir isso ao IP de quem está de fato operando a instância — uma boa prática de segurança que se torna fácil de aplicar quando embutida na estrutura do template, em vez de depender de alguém lembrar de editar o YAML manualmente.
