# Conceitos de Nuvem
> Domínio 1 — **24% do exame**  
> Relacionados: [Segurança e Conformidade](07-seguranca-e-conformidade.md) · [Migração e Adoção da Nuvem](10-migracao-e-adocao-da-nuvem.md) · [Preços, Faturamento e Suporte](09-precos-faturamento-e-suporte.md)

---

## Modelos de Serviço

| Modelo | Você gerencia | AWS gerencia | Exemplo AWS |
|--------|--------------|--------------|-------------|
| **IaaS** | SO, runtime, dados | Hardware, rede, virtualização | EC2 |
| **PaaS** | Dados e aplicação | Infra + SO + runtime | Elastic Beanstalk, RDS |
| **SaaS** | Nada | Tudo | Rekognition, Translate, Gmail |

---

## Modelos de Implantação

- **Nuvem pública** — tudo na AWS, sem hardware próprio
- **Nuvem privada** — infraestrutura própria gerenciada como nuvem
- **Nuvem híbrida** — on-premises + nuvem pública integrados

---

## 6 Vantagens da Nuvem *(decorar para o exame)*

1. Troque despesas de capital por despesas variáveis
2. Economias de escala massivas
3. Pare de adivinhar capacidade
4. Aumente velocidade e agilidade
5. Pare de gastar dinheiro executando data centers
6. Seja global em minutos

---

## Well-Architected Framework — 6 Pilares

| Pilar | Foco principal |
|-------|---------------|
| **Excelência Operacional** | Automatizar, monitorar, melhorar processos |
| **Segurança** | Proteger dados, sistemas e ativos |
| **Confiabilidade** | Recuperar falhas, escalar, disponibilidade |
| **Eficiência de Desempenho** | Usar recursos de forma eficiente |
| **Otimização de Custos** | Eliminar gastos desnecessários |
| **Sustentabilidade** | Minimizar impacto ambiental |

---

## Infraestrutura Global

```
Região (Region)
  └─ Zona de Disponibilidade (AZ) — mín. 3 por região
       └─ Data center(s) físicos
Edge Locations — pontos de presença (400+) para CloudFront e Route 53
```

| Conceito | Descrição | Exemplo |
|----------|-----------|---------|
| **Região** | Área geográfica com múltiplas AZs | us-east-1 (N. Virginia) |
| **AZ (Zona de Disp.)** | Data center(s) isolados dentro de uma região | us-east-1a |
| **Edge Location** | Cache CloudFront + Route 53 | São Paulo, Miami |
| **Zona Local** | Extensão de região para cidades específicas (baixa latência) | Los Angeles |
| **Outposts** | Hardware AWS instalado no seu data center | On-premises |
| **Wavelength Zone** | Ultra-baixa latência para apps 5G | Redes de telecomunicações |

**Como escolher uma Região:**
1. Conformidade e requisitos legais
2. Proximidade dos usuários (latência)
3. Disponibilidade de serviços
4. Preço

> **Prova:** AZ ≠ Região ≠ Edge Location. Saber diferenciar é frequente.

---

## Modelo de Responsabilidade Compartilhada

```
AWS → segurança DA nuvem (hardware, datacenters, rede, hipervisores)
CLIENTE → segurança NA nuvem (dados, SO, IAM, criptografia, configurações)
```

| Recurso | AWS | Cliente |
|---------|-----|---------|
| Hardware físico | ✅ | |
| Hipervisor / virtualização | ✅ | |
| SO da instância EC2 | | ✅ |
| Patches do SO do RDS | ✅ | |
| Dados armazenados | | ✅ |
| Configuração de IAM e grupos de segurança | | ✅ |
| Criptografia de dados em repouso | | ✅ (habilitar) |

> Serviços **gerenciados** (RDS, Lambda, S3) = AWS assume mais responsabilidade.  
> EC2 = cliente gerencia o SO e tudo acima.

---

## Princípios de Arquitetura em Nuvem

- **Escalabilidade horizontal** — adiciona mais instâncias (Auto Scaling)
- **Escalabilidade vertical** — aumenta o tamanho da instância
- **Elasticidade** — escala automaticamente conforme demanda
- **Alta disponibilidade** — múltiplas AZs, sem ponto único de falha
- **Tolerância a falhas** — continua funcionando mesmo com falhas parciais
- **Desacoplamento** — use [SQS/SNS](02-computacao.md#sns-e-sqs) para comunicação assíncrona
- **Serverless** — sem gerenciar servidores (Lambda, Fargate)
- **Disaster Recovery** — RPO (dados perdidos) e RTO (tempo de recuperação)
