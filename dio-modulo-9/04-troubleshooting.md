# Troubleshooting — Problemas Reais Encontrados

## 1. Erro de indentação no YAML (UserData)

**Sintoma**: erro reportado na linha do `Fn::Base64`, dentro do bloco `UserData`.

**Causa**: indentação com número ímpar de espaços (7 em vez de 8), quebrando o alinhamento esperado pelo YAML.

**Solução**: YAML exige indentação consistente e em múltiplos regulares (geralmente 2 espaços por nível). Estrutura correta:

```yaml
      UserData:
        Fn::Base64: |
          #!/bin/bash
          yum update -y
```

- `UserData:` no mesmo nível das demais propriedades (`InstanceType`, `ImageId`, etc.)
- `Fn::Base64: |` com 2 espaços a mais
- linhas do script com mais 2 espaços de indentação

**Dica prática**: ativar "Render Whitespace" no VS Code ajuda a visualizar espaços exatos e identificar inconsistências invisíveis a olho nu.

## 2. Aviso de schema ("Incorrect type. Expected string") no editor

**Sintoma**: aviso amarelo `yaml-schema: UserData(0)` tanto no VS Code quanto no editor de template embutido no console da AWS.

**Causa**: falso positivo. O validador de schema genérico do editor não reconhece nativamente as funções intrínsecas do CloudFormation (`Fn::Base64`, `!Ref`, `!GetAtt`, etc.) e espera uma string simples onde na verdade há uma função válida.

**Como confirmar se é falso positivo**: usar o botão **Validate** do editor de template da AWS (roda a validação real do CloudFormation, não o linter genérico) e conferir a seção "Template validation results". Se não aparecer erro ali, o aviso do editor pode ser ignorado com segurança.

**Solução definitiva** (opcional): instalar a extensão **AWS Toolkit** ou **cfn-lint** no VS Code, que entendem essas funções nativamente.

## 3. Propriedade errada para associar Security Group em VPC

**Sintoma**: nenhum erro explícito, mas risco de o Security Group não ser corretamente aplicado.

**Causa**: a propriedade `SecurityGroups` (por nome) é voltada para EC2-Classic ou VPC padrão via nome de grupo. Em uma VPC (cenário padrão em contas atuais), a propriedade correta é `SecurityGroupIds`.

**Solução**:
```yaml
SecurityGroupIds:
  - !GetAtt MeuSecurityGroup.GroupId
```

## 4. Site não abria mesmo com tudo configurado corretamente

**Sintoma**: Security Group associado corretamente, status checks 2/2 passed, IP público presente — mesmo assim o site não abria.

**Causa real**: o navegador estava tentando acessar via `https://` automaticamente (comportamento padrão de navegadores modernos ao digitar apenas um IP, conhecido como "HTTPS-first"). Como só a porta 80 (HTTP) estava liberada no Security Group, a tentativa em HTTPS (porta 443) falhava silenciosamente.

**Solução**: digitar o endereço explicitamente como `http://<IP-PUBLICO>`, forçando o protocolo correto.

**Lição prática**: ao liberar apenas a porta 80 em um Security Group, é preciso lembrar que o acesso deve ser feito via HTTP explícito — do contrário, o comportamento padrão do navegador pode mascarar o problema real e sugerir falha na infraestrutura quando na verdade é só uma questão de protocolo.
