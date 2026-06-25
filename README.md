# Desafio de Fundamentos de Nuvem AWS

## 📌 Descrição do Projeto
Este repositório foi desenvolvido como o entregável oficial para o desafio de **Fundamentos de Nuvem AWS** da **DIO (Digital Innovation One)**. O objetivo principal deste laboratório é consolidar o entendimento teórico e prático sobre a infraestrutura global da AWS, com foco em computação elástica, armazenamento de objetos, arquiteturas serverless orientadas a eventos e orquestração de containers.

A arquitetura proposta simula um cenário real de mercado: um **Pipeline Automatizado de Processamento de Mídia com Backend Escalável e Seguro**. O fluxo resolve o problema comum de upload de arquivos pesados por usuários (ex: imagens brutas), processamento assíncrono serverless de baixo custo (geração de thumbnails) e disponibilização dessas informações por meio de uma aplicação web moderna e desacoplada.

---

## 🏗️ Diagrama de Arquitetura

O diagrama abaixo ilustra detalhadamente o fluxo de dados, o isolamento de rede e o provisionamento dos componentes dentro da infraestrutura AWS:

![Arquitetura do Projeto](images/arquitetura.jpg)

---

## ⚡ Fluxo de Funcionamento e Componentes

### 1. Camada de Armazenamento e Eventos (Amazon S3 & AWS Lambda)
* **Upload de Objetos:** O usuário realiza o upload de uma imagem original diretamente para o bucket **Amazon S3** (`Public/Ingest/`).
* **Gatilho Orientado a Eventos:** O S3 detecta o evento de criação de objeto (`s3:ObjectCreated:*`) e dispara, de forma totalmente assíncrona, uma função **AWS Lambda**.
* **Processamento de Mídia (Serverless):** A função Lambda (escrita em Python ou Node.js) faz o download temporário da imagem, realiza o redimensionamento (geração de thumbnail), salva a nova versão compactada em um diretório de saída do S3 e grava os metadados do arquivo em uma tabela do **Amazon DynamoDB** para fins de log e auditoria.

### 2. Camada de Rede e Computação (VPC, EC2, ECS & ELB)
* **Isolamento com VPC:** Toda a infraestrutura computacional está contida dentro de uma **VPC (Virtual Private Cloud)** customizada, dividida estrategicamente para garantir a máxima segurança dos recursos.
* **Camada Web Tradicional (Amazon EC2):** Uma instância EC2 está provisionada na **Subrede Pública (Public Subnet)** atuando como um servidor web clássico ou uma instância bastion/administrativa. Ela possui regras estritas em seu *Security Group* liberando tráfego apenas nas portas HTTP/HTTPS (80/443).
* **Arquitetura de Containers Moderna (Amazon ECS):** A aplicação principal de processamento em microsserviços foi migrada para containers Docker gerenciados pelo **Amazon ECS** (utilizando a tecnologia serverless **AWS Fargate**). 
* **Subrede Privada (Private Subnet):** Seguindo as mais rígidas diretrizes de segurança de mercado (Well-Architected Framework), as tarefas do ECS estão localizadas em uma subrede sem IP público e sem acesso direto a partir da internet.
* **Distribuição de Carga (ELB):** Um **Application Load Balancer (ALB)** está posicionado na subrede pública. Ele atua como o ponto único de entrada do tráfego web corporativo. O tráfego oriundo da internet chega ao ELB, que realiza a verificação de integridade (*Health Checks*) e roteia as requisições de forma segura e balanceada para os containers ocultos na subrede privada.

### 3. Camada de Governança e Segurança (AWS IAM)
* **Princípio do Menor Privilégio:** O **AWS IAM (Identity and Access Management)** governa todas as interações. A função Lambda possui permissão exclusiva de leitura/escrita no bucket específico do S3 e escrita no DynamoDB. Os containers do ECS possuem permissões atreladas via *ECS Task Execution Role* para recuperar as imagens processadas sem expor credenciais estáticas no código.

---

## 🔍 Insights e Aprendizados Adquiridos

Durante a execução deste laboratório e análise da arquitetura, os seguintes insights técnicos foram consolidados:

1.  **Segurança em Camadas (Defense in Depth):** A separação entre subredes públicas e privadas é um pilar não negociável em arquiteturas corporativas. Colocar o ECS em uma subrede privada e expor apenas o Load Balancer reduz drasticamente a superfície de ataque (*attack surface*), protegendo a aplicação contra tentativas de invasão direta.
2.  **Economia com Arquiteturas Orientadas a Eventos:** O uso do AWS Lambda acoplado ao S3 demonstra o verdadeiro poder da computação Serverless. Em vez de manter um servidor EC2 ligado 24/7 apenas esperando o upload de arquivos, a Lambda cobra estritamente pelas frações de segundo em que o processamento ocorre, reduzindo o custo operacional a quase zero em períodos de ociosidade.
3.  **Flexibilidade do ECS com Fargate:** A orquestração de containers via ECS elimina a complexidade de gerenciar o sistema operacional das instâncias. Ao optar pelo modo Fargate, delegamos o provisionamento de infraestrutura subjacente para a AWS, mantendo o foco total na qualidade do código do container Docker.
4.  **Gestão de Segurança com IAM:** Credenciais estáticas (chaves de acesso gravadas no código) são uma das maiores vulnerabilidades em nuvem. O laboratório reforçou a importância do uso de *IAM Roles* anexadas diretamente aos recursos (EC2, Lambda e ECS), garantindo autenticação temporária e segura via AWS Security Token Service (STS).

---

* **GitHub:** [@seu-usuario](https://github.com/octaviofreire)
* **LinkedIn:** [Seu Nome Profissional](https://www.linkedin.com/in/octávio-freire-8aa79a327/)

---
*Este projeto faz parte do portfólio pessoal construído durante os estudos nos bootcamps de tecnologia da DIO.*