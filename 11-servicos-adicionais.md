# Serviços Adicionais do Escopo (CLF-C02)
> Domínio 3 — Declaração de tarefa 3.8 e outros domínios  
> Relacionados: [Computação](02-computacao.md) · [Segurança e Conformidade](07-seguranca-e-conformidade.md) · [Monitoramento e Governança](08-monitoramento-e-governanca.md)

---

## Como Acessar os Serviços AWS *(tarefa 3.1)*

| Método | O que é | Quando usar |
|--------|---------|------------|
| **Console de Gerenciamento** | Interface web visual | Uso manual, exploração, aprendizado |
| **AWS CLI** | Linha de comando para automação | Scripts, pipelines, acesso rápido via terminal |
| **SDKs** | Bibliotecas para linguagens (Python, JS, Java…) | Aplicações que interagem com AWS via código |
| **APIs** | Chamadas HTTP diretas aos serviços | Integrações sem SDK específico |
| **IaC (CloudFormation / CDK)** | Infra declarada em código | Provisionamento repetível e versionado |

> **Prova:** "Acesso programático" = CLI, SDK ou API. IaC = CloudFormation ou CDK.

---

## Integração de Aplicações

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **AWS Step Functions** | Orquestra fluxos de trabalho como máquina de estados | Coordenar múltiplos serviços (Lambda, ECS, etc.) em sequência com lógica de retentativa |
| **Amazon EventBridge** | Barramento de eventos serverless | Reagir a eventos da AWS ou SaaS (ex: Salesforce) em tempo real |
| **Amazon SNS** | Pub/Sub — notificações para múltiplos destinos | Enviar alertas para email, SMS, Lambda, SQS simultaneamente |
| **Amazon SQS** | Fila de mensagens — desacopla produtor e consumidor | Processamento assíncrono resiliente a picos de carga |

> **Step Functions vs SQS:** SQS = fila simples. Step Functions = fluxo com condições, retentativas e paralelismo.

---

## Aplicações Empresariais

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **Amazon Connect** | Central de atendimento (contact center) em nuvem | Criar atendimento por telefone/chat sem infra física |
| **Amazon SES** (Simple Email Service) | Envio de email em escala | Emails transacionais, marketing, notificações automáticas |

---

## Ferramentas do Desenvolvedor

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **AWS CodeBuild** | Serviço de build gerenciado (compila, testa, empacota) | CI — substituir servidor de build próprio |
| **AWS CodePipeline** | Orquestra estágios de CI/CD (source → build → deploy) | Automatizar o fluxo completo de entrega de software |
| **AWS X-Ray** | Rastreia requisições em aplicações distribuídas | Debugar latência e erros em microserviços ou Lambda |
| **AWS CLI** | Interface de linha de comando para todos os serviços | Automação, scripting, acesso rápido sem console |

> **CodeBuild + CodePipeline:** CodeBuild = faz o build. CodePipeline = orquestra o pipeline (pode usar CodeBuild como etapa).

---

## Computação para Usuário Final

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **Amazon AppStream 2.0** | Streaming de aplicações desktop para o navegador | Disponibilizar apps Windows sem instalar localmente |
| **Amazon WorkSpaces** | Desktops virtuais (VDI) na nuvem | Substituir desktops físicos, trabalho remoto seguro |
| **Amazon WorkSpaces Secure Browser** | Navegador isolado e seguro na nuvem | Acesso a sites internos sem comprometer o dispositivo do usuário |

---

## Frontend Web e Mobile

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **AWS Amplify** | Plataforma para criar e hospedar apps web e mobile | Frontend React/Vue/Angular com backend AWS integrado (autenticação, API, storage) |
| **AWS AppSync** | API GraphQL gerenciada | Apps que precisam de dados em tempo real (subscriptions) ou múltiplas fontes de dados |

---

## Internet das Coisas (IoT)

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **AWS IoT Core** | Plataforma gerenciada para conectar e gerenciar dispositivos IoT | Conectar sensores e dispositivos à nuvem com segurança e em escala |

---

## Segurança e Identidade — Adicionais

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **Amazon Cognito** | Autenticação e autorização de usuários para apps | Login com usuário/senha, Google, Facebook — gerenciamento de usuários sem código próprio |
| **AWS Directory Service** | Microsoft Active Directory gerenciado na AWS | Integrar recursos AWS com AD corporativo |
| **AWS Resource Access Manager (RAM)** | Compartilha recursos AWS entre contas | Compartilhar subnets, Transit Gateway, etc. entre contas de uma Organization |

---

## Recuperação de Desastres

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **AWS Elastic Disaster Recovery** | Replica servidores on-premises ou EC2 para recuperação rápida | RPO de segundos e RTO de minutos — substituição do DRS tradicional |

> **Elastic DR vs Backup:** Backup = restauração demorada (horas). Elastic DR = failover rápido (minutos), mantém replicação contínua.

---

## Governança — Adicionais

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **Service Quotas** | Visualiza e solicita aumento dos limites de serviços AWS | Antes de escalar — verificar se os limites de VPCs, IPs, instâncias etc. são suficientes |
| **AWS Well-Architected Tool** | Avalia workloads contra os 6 pilares do Well-Architected Framework | Revisar arquiteturas existentes e identificar riscos e melhorias |

> **Trusted Advisor vs Well-Architected Tool:** Trusted Advisor = verificações automáticas em tempo real. Well-Architected Tool = revisão guiada por questionário da sua arquitetura.
