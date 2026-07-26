# Parameters e Outputs — Templates Reutilizáveis

## Parameters

Permitem transformar valores fixos ("hardcoded") em escolhas configuráveis no momento de criar ou atualizar a stack, sem precisar editar o YAML.

```yaml
Parameters:
  InstanceTypeParameter:
    Type: String
    Default: t2.micro
    AllowedValues:
      - t2.micro
      - t2.small
      - t3.micro
    Description: Tipo da instancia EC2 a ser criada

  SSHLocation:
    Type: String
    Default: 0.0.0.0/0
    Description: Faixa de IP permitida para acesso SSH
```

- **`Default`**: valor usado se ninguém alterar — garante retrocompatibilidade com o comportamento anterior do template
- **`AllowedValues`**: restringe as opções apresentadas no formulário da AWS, evitando escolhas inválidas ou indesejadas
- Referenciado dentro de `Resources` com `!Ref NomeDoParametro` (ex: `InstanceType: !Ref InstanceTypeParameter`)

### Por que parametrizar o SSHLocation

Antes, a porta 22 (SSH) estava liberada para `0.0.0.0/0` (qualquer IP da internet) — prática arriscada mesmo em ambiente de estudo. Transformar isso em parâmetro permite que cada pessoa que reutilize o template restrinja o acesso ao próprio IP (ex: `203.0.113.10/32`), sem tocar no código do template.

## Outputs

Expõem valores úteis após a stack terminar de subir, visíveis na aba **Outputs** do console — evita precisar caçar informações manualmente (como IP público) em outros serviços.

```yaml
Outputs:
  URLDoServidor:
    Description: URL publica do servidor web
    Value: !Sub http://${MinhaPrimeiraInstancia.PublicIp}
  IDDaInstancia:
    Description: ID da instancia EC2 criada
    Value: !Ref MinhaPrimeiraInstancia
```

- **`!Sub`**: função que interpola valores dentro de uma string (`${MinhaPrimeiraInstancia.PublicIp}` é substituído pelo IP público real da instância assim que ela sobe)
- Testado na prática: a URL exposta no Output abriu direto no navegador, confirmando que a interpolação funcionou corretamente

## Posicionamento no template

`Parameters` e `Outputs` ficam no mesmo nível de `Resources` (não aninhados dentro dele), como seções irmãs de primeiro nível do template.
