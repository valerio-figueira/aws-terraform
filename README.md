# Terraform AWS Get Started

Este repositório contém o exercício inicial de Infraestrutura como Código (IaC) utilizando **Terraform** para provisionar instâncias na **AWS**. O objetivo é aprender o fluxo de trabalho básico: Init, Plan, Apply e Destroy.

## Tecnologias Utilizadas
* **Terraform CLI** (v1.0+)
* **AWS CLI** configurado
* **Provedor AWS** (Hashicorp/aws)
* **SO:** Fedora Linux

## Estrutura de Arquivos
* `main.tf`: Configuração dos provedores e recursos (Instância EC2).
* `.gitignore`: Arquivos sensíveis e temporários que não devem ser versionados.
* `terraform.tfvars` (opcional): Variáveis de entrada.

---

## Como Executar

### 1. Pré-requisitos
Certifique-se de ter suas credenciais AWS configuradas localmente:
```bash
aws configure
```

### 2. Inicialize o Terraform

Baixa os provedores necessários definidos no main.tf.

```bash
terraform init
```

### 3. Validação e Formatação

Verifique se a sintaxe está correta e formate o código.
```bash
terraform fmt
terraform validate
```

### 4. Planejamento

Veja o que será criado na sua conta AWS antes de confirmar.
Bash

terraform plan

5. Execução

Aplique as configurações para criar a instância EC2.
```bash
terraform apply
```

Digite yes quando solicitado.
⚠️ Atenção: Limpeza de Recursos

Para evitar custos desnecessários na AWS após o exercício, lembre-se de destruir os recursos criados:

```bash
terraform destroy
```