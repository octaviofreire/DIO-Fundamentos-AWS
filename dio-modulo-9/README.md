# Implementando sua Primeira Stack com AWS CloudFormation

Repositório de apoio ao desafio de projeto do curso de AWS sobre **CloudFormation**. Contém anotações e insights obtidos durante a prática de automação de infraestrutura com templates YAML.

## Objetivo

Praticar Infraestrutura como Código (IaC) através da criação e evolução de uma stack CloudFormation, cobrindo criação de instância EC2, configuração automática de servidor web, regras de segurança e templates reutilizáveis com Parameters/Outputs.

## O que foi construído

Uma stack (`lab-cloudformation-ec2`) evoluída em três etapas:

1. **Template mínimo** — uma única instância EC2 (`t2.micro`), sem configuração adicional
2. **Servidor web automatizado** — adição de um Security Group (portas 80 e 22) e um script `UserData` que instala e sobe um Apache automaticamente no boot da instância
3. **Template reutilizável** — introdução de `Parameters` (tipo de instância, faixa de IP para SSH) e `Outputs` (URL do servidor, ID da instância), eliminando valores fixos no código

## Estrutura do repositório

```
cloudformation-lab/
├── README.md                       # este arquivo
├── notes/
│   ├── 01-conceitos-basicos.md     # IaC, template, stack
│   ├── 02-recursos-ec2-security-group.md
│   ├── 03-parameters-outputs.md
│   └── 04-troubleshooting.md       # erros reais encontrados e como foram resolvidos
├── diagrams/                        # prints do console (stack, change set, outputs)
├── templates/                       # versões do template.yaml usadas no lab
└── insights.md                      # aprendizados práticos com detalhes reais
```

## Ferramentas utilizadas

- AWS CloudFormation (console, editor de template embutido)
- AWS EC2 (instância, Security Group)
- VS Code (edição do template YAML)
