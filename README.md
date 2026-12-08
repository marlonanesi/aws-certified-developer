# ☁️ AWS Certified Developer Associate (DVA-C03)

Curso completo em **português brasileiro** preparatório para a certificação **AWS Certified Developer - Associate (DVA-C03)**, a versão em vigor desde 1º de dezembro de 2026.

> **💡 Sobre os roteiros de lab**
> Os roteiros práticos (`roteiro.md`) incluem os comandos nos dois principais ambientes:
> 🪟 **PowerShell** (Windows) e 🐧 **Bash** (Linux/macOS), para facilitar a execução independentemente do sistema operacional.
> Caso utilize outro ambiente, é possível usar uma ferramenta de **GenAI** (como o próprio GitHub Copilot) para converter os comandos para o formato desejado. 🤖

---
**Curso completo na Udemy com nosso cupom mensal dinâmico:**
https://cloudforall.com.br/redirect/aws-developer-associate-dva-c02/

**Curso de simulados completo na Udemy com nosso cupom mensal dinâmico** (totalmente atualizado em set/2026, explicações, dicas por opção de resposta e diagramas e anexos visuais para cada questão):
https://cloudforall.com.br/redirect/aws-developer-associate-dva-c02-simulados/



## 📁 Organização do Curso

Cada seção do curso segue uma estrutura padrão com duas pastas principais:

```
secao_N_nome_do_tema/
├── aulas/          # 🎓 Aulas teóricas em PDF
└── anexos/         # 🧪 Materiais de apoio dos labs
    ├── lab1/
    │   ├── roteiro.md      # 📋 Passo a passo do lab
    │   └── *.py / *.yaml   # 💻 Código e configs do lab
    ├── lab2/
    └── ...
```

> **Exemplo — Seção 3: AWS Lambda**
>
> ```
> secao_3_aws_lambda_computacao_serverless/
> ├── aulas/
> │   ├── Aula_1_Lambda_Intro.pdf
> │   ├── Aula_2_Lambda_Anatomia.pdf
> │   └── ...
> └── anexos/
>     ├── lab1/
>     │   ├── roteiro.md
>     │   └── lambda_handler.py
>     ├── lab2/
>     │   ├── roteiro.md
>     │   └── lambda_config.py
>     └── ...
> ```

---

## 🗺️ Visão Geral das Seções

| Seção | Tema | Aulas | Labs |
|:-----:|------|:-----:|:----:|
| 1  | 👋 Introdução | 4 | - |
| 2  | 🏗️ Fundamentos AWS | 5 | - |
| 3  | ⚡ AWS Lambda: Computação Serverless | 9 | 5 |
| 4  | 🌐 API Gateway | 7 | 4 |
| 5  | 🗄️ DynamoDB para Desenvolvedores | 9 | 4 |
| 6  | 💾 Armazenamento: S3 & ElastiCache | 7 | 2 |
| 7  | 📨 Mensageria & Integração de Aplicações | 8 | 4 |
| 8  | 🐳 Containers na AWS | 8 | 4 |
| 9  | 🚀 CI/CD na AWS | 8 | 5 |
| 10 | 📦 Infrastructure as Code | 7 | 2 |
| 11 | 🔒 Segurança para Desenvolvedores | 9 | 5 |
| 12 | 📊 Monitoramento, Logging e Debug | 7 | 3 |
| 13 | 🖥️ EC2, ECS & Elastic Beanstalk | 4 | 2 |
| 14 | 🧩 Serviços Complementares | 6 | - |
| 15 | 🤖 IA para Desenvolvedores (novidades do DVA-C03) | 9 | - |
| 16 | 🎯 Sobre o Exame | 2 | - |

---

## 🎓 Domínios do Exame DVA-C03

| Domínio | Peso |
|---------|:----:|
| 🛠️ Desenvolvimento com serviços da AWS | 30% |
| 🔐 Segurança | 26% |
| 🚢 Teste e implantação | 22% |
| 🔍 Solução de problemas e otimização | 22% |

> **O que mudou do DVA-C02 para o DVA-C03:** a base se mantém, e entram o uso de IA no desenvolvimento, a segurança de serviços de IA (tarefa nova) e alguns fundamentos reforçados. A seção 15 reúne a IA; as aulas novas sem IA estão junto dos assuntos que completam (CloudFront assinado na seção 6, ECR e implantação em contêineres na seção 8, Data Firehose na seção 14).
