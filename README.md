# ☁️ Laboratório: Gerenciamento de EC2, AMIs e Snapshots EBS na AWS

![AWS](https://img.shields.io/badge/AWS-%23FF9900.svg?style=for-the-badge&logo=amazon-aws&logoColor=white)
![EC2](https://img.shields.io/badge/Amazon_EC2-FF9F00?style=for-the-badge&logo=amazonec2&logoColor=white)
![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white)

## 📌 Descrição do Desafio

Este repositório contém a documentação e os insights adquiridos durante o laboratório prático de gerenciamento de instâncias **Amazon EC2**, criação de **AMIs (Amazon Machine Images)** e rotinas de backup utilizando **Snapshots EBS**. O objetivo principal é documentar a infraestrutura e servir como base de consulta para futuras implementações em nuvem.

## 🎯 Objetivos de Aprendizagem

- Provisionar e gerenciar instâncias EC2.
- Criar e restaurar imagens customizadas (AMIs) para padronização de ambientes.
- Implementar rotinas de backup e restauração de volumes EBS através de Snapshots.
- Estruturar documentação técnica de alta qualidade utilizando Markdown.

## 🛠️ Tecnologias e Ferramentas Utilizadas

- **AWS Management Console** (Interface Gráfica)
- **AWS CLI** (Automação e Linha de Comando)
- **Git & GitHub** (Versionamento e Documentação)

---

## 🚀 Passo a Passo da Implementação

### 1. Provisionamento da Instância EC2

- **Tipo de Instância:** `t2.micro` (Elegível ao Free Tier)
- **Sistema Operacional:** *[Insira a distro, ex: Amazon Linux 2023 / Ubuntu 22.04]*
- **Configuração de Rede:** *[Breve relato sobre VPC, Subnets e Security Groups liberando portas 22/80]*

- **Comando AWS CLI (Opcional):**

```bash
aws ec2 run-instances --image-id ami-xxxxxxxxx --count 1 --instance-type t2.micro --key-name MyKeyPair --security-group-ids sg-xxxxxxxxx --subnet-id subnet-xxxxxxxxx
```
