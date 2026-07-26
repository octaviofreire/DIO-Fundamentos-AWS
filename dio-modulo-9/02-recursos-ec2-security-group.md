# Recursos — EC2, Security Group e UserData

## AWS::EC2::Instance

Recurso que declara a instância virtual (EC2) a ser criada.

Propriedades usadas no lab:
- **`InstanceType`**: tamanho da máquina (ex: `t2.micro`, elegível para Free Tier)
- **`ImageId`**: a AMI (Amazon Machine Image) — sistema operacional base. É específica por região (a usada no lab foi para `us-east-1`)
- **`SecurityGroupIds`**: lista de Security Groups associados à instância

## AWS::EC2::SecurityGroup

Funciona como um firewall virtual, controlando tráfego de entrada (Ingress) e saída (Egress).

```yaml
MeuSecurityGroup:
  Type: AWS::EC2::SecurityGroup
  Properties:
    GroupDescription: Libera acesso HTTP e SSH
    SecurityGroupIngress:
      - IpProtocol: tcp
        FromPort: 80
        ToPort: 80
        CidrIp: 0.0.0.0/0
      - IpProtocol: tcp
        FromPort: 22
        ToPort: 22
        CidrIp: !Ref SSHLocation
```

- **`SecurityGroupIngress`**: lista de regras de entrada. Cada uma define protocolo, faixa de porta e origem (`CidrIp`) permitida
- **`CidrIp: 0.0.0.0/0`**: libera de qualquer IP da internet — aceitável em lab, mas não recomendado em produção (daí a evolução para um Parameter restringível, ver `03-parameters-outputs.md`)

### SecurityGroups vs SecurityGroupIds

Ponto de atenção identificado na prática: a propriedade **`SecurityGroups`** (por nome) é voltada para EC2-Classic ou VPC padrão via nome de grupo. Para VPC (cenário padrão em contas atuais), a propriedade correta é **`SecurityGroupIds`**, referenciando o ID do grupo — obtido com `!GetAtt MeuSecurityGroup.GroupId` ou `!Ref MeuSecurityGroup`.

## UserData

Script que roda automaticamente na primeira inicialização da instância, permitindo configurar o servidor sem intervenção manual.

```yaml
UserData:
  Fn::Base64: |
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "<h1>Servidor criado via CloudFormation</h1>" > /var/www/html/index.html
```

- **`Fn::Base64`**: função intrínseca obrigatória para o campo `UserData` — o CloudFormation exige o script codificado em Base64, e essa função faz a codificação automaticamente a partir do texto puro
- O script em si instala e sobe o Apache (`httpd`), habilita para iniciar automaticamente em reinicializações futuras, e cria uma página HTML simples como prova de funcionamento

### Efeito colateral observado: substituição de instância

Alterar o `UserData` de uma instância já existente normalmente força a AWS a **substituir** a instância (destruir a atual e criar uma nova), já que o script só roda no boot inicial. Isso apareceu no Change Set como `Replacement: True` na primeira atualização do lab.
