# Computação
> Domínio 3 — Tecnologia e Serviços (**34% total**)  
> Relacionados: [Conceitos de Nuvem](01-conceitos-de-nuvem.md) · [Rede e Entrega de Conteúdo](03-rede-e-entrega-de-conteudo.md) · [Armazenamento](04-armazenamento.md) · [Preços, Faturamento e Suporte](09-precos-faturamento-e-suporte.md)

---

## EC2 — Elastic Compute Cloud

Servidores virtuais na nuvem. Você gerencia o SO e acima.

### Tipos de Instância

| Família | Foco | Casos de uso |
|---------|------|-------------|
| **General Purpose** (t3, m6) | Balanceado CPU/RAM | Web servers, apps |
| **Compute Optimized** (c6) | CPU alta | Batch, HPC, gaming |
| **Memory Optimized** (r6, x2) | RAM alta | Bancos em memória, big data |
| **Storage Optimized** (i3, d3) | I/O alto | Data warehouses, NoSQL |
| **Accelerated Computing** (p4, g5) | GPU/FPGA | ML, deep learning, gráficos |

### Modelos de Preço EC2

| Modelo | Desconto | Compromisso | Quando usar |
|--------|----------|-------------|-------------|
| **On-Demand** | 0% | Nenhum | Cargas imprevisíveis, testes |
| **Reserved (RI)** | até 72% | 1 ou 3 anos | Carga estável e previsível |
| **Savings Plans** | até 72% | 1 ou 3 anos ($/hora) | Flexível (qualquer tipo de instância) |
| **Spot** | até 90% | Nenhum — pode ser interrompida | Batch, tolerante a falhas |
| **Dedicated Host** | variável | On-Demand ou Reserved | Compliance, licenças por socket |

> **Prova:** Spot = mais barato, pode ser interrompida. Dedicated Host ≠ Dedicated Instance.  
> Reserved Standard = instância específica. Convertible = pode trocar família.

---

## Auto Scaling e Balanceamento

- **EC2 Auto Scaling** — adiciona/remove instâncias automaticamente por demanda
  - Scale out: adiciona instâncias
  - Scale in: remove instâncias
  - Mantém número mínimo e máximo definidos

### Elastic Load Balancer (ELB)

| Tipo | Camada | Protocolo | Caso de uso |
|------|--------|-----------|-------------|
| **Application LB (ALB)** | Layer 7 | HTTP/HTTPS | Roteamento por URL, headers, host |
| **Network LB (NLB)** | Layer 4 | TCP/UDP/TLS | Baixa latência, alto throughput |
| **Gateway LB (GWLB)** | Layer 3 | IP | Appliances de segurança (firewall, IDS) |

---

## Serverless

Você não gerencia servidores — pague apenas pelo uso.

- **AWS Lambda** — executa código em resposta a eventos
  - Paga por invocação + duração (ms)
  - Timeout máximo: 15 minutos
  - Integra com S3, DynamoDB, API Gateway, etc.
  - Suporta Node.js, Python, Java, Go, .NET, etc.

---

## Containers

| Serviço | Função |
|---------|--------|
| **ECR** (Elastic Container Registry) | Armazena imagens de container (como Docker Hub privado) |
| **ECS** (Elastic Container Service) | Orquestra containers — gerenciado pela AWS |
| **EKS** (Elastic Kubernetes Service) | Kubernetes gerenciado na AWS |
| **Fargate** | Compute serverless para ECS e EKS (sem gerenciar EC2) |

> **ECS vs EKS:** ECS é proprietário AWS (mais simples). EKS é Kubernetes (padrão de mercado).  
> **Fargate vs EC2 launch type:** Fargate = sem gerenciar servidores. EC2 = você controla os nodes.

---

## SNS e SQS *(Desacoplamento)*

- **SNS** (Simple Notification Service) — pub/sub, envia para múltiplos assinantes (email, SMS, Lambda, SQS)
- **SQS** (Simple Queue Service) — fila de mensagens, desacopla produtores e consumidores
  - Standard: entrega ao menos uma vez, sem ordem garantida
  - FIFO: ordem garantida, exatamente uma vez

> **Dica:** SQS + Lambda = processamento assíncrono desacoplado.

---

## Outros Serviços de Computação

| Serviço | O que é |
|---------|---------|
| **Elastic Beanstalk** | PaaS — deploy de apps sem gerenciar infra (EC2+ELB+Auto Scaling automático) |
| **AWS Batch** | Jobs em lote de grande escala, gerenciados automaticamente |
| **Lightsail** | VPS simples com preço fixo, ideal para iniciantes |
| **Outposts** | Hardware AWS instalado no seu datacenter on-premises |
| **App Runner** | Deploy de containers e apps web sem configurar infra |
