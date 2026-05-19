# Preços, Faturamento e Suporte
> Domínio 4 — **12% do exame**  
> Relacionados: [Computação](02-computacao.md) · [Armazenamento](04-armazenamento.md) · [AWS Organizations](08-monitoramento-e-governanca.md#aws-organizations)

---

## Princípios de Preço da AWS

1. **Pay-as-you-go** — pague apenas pelo que usar, sem contratos
2. **Pay less when you reserve** — descontos com compromisso de uso
3. **Pay less with more** — descontos por volume (ex: S3)
4. **Free Tier** — 12 meses grátis para novos clientes em vários serviços

---

## Modelos de Preço EC2

| Modelo | Desconto | Interrupcão | Compromisso | Ideal para |
|--------|----------|------------|-------------|-----------|
| **On-Demand** | 0% | Não | Nenhum | Imprevisível, testes, dev |
| **Savings Plans** | até 72% | Não | 1 ou 3 anos ($/hora) | Flexível, qualquer instância/região |
| **Reserved (RI)** | até 72% | Não | 1 ou 3 anos (instância) | Carga previsível e estável |
| **Spot** | até 90% | **Sim** (2min de aviso) | Nenhum | Batch, tolerante a interrupção |
| **Dedicated Host** | variável | Não | On-Demand ou Reserved | Compliance, licença por socket/core |

> **Savings Plans vs Reserved:**  
> Savings Plans = compromisso em $/hora, vale para qualquer tipo de instância.  
> Reserved = instância específica (família, região, OS) — menos flexível, mesmo desconto.

> **Spot** = mais barato, mas a AWS pode interromper com 2 minutos de aviso.

---

## Ferramentas de Gerenciamento de Custo

| Ferramenta | Função |
|-----------|--------|
| **AWS Pricing Calculator** | Estima custo **antes** de usar |
| **Cost Explorer** | Analisa gastos históricos, cria previsões, identifica tendências |
| **AWS Budgets** | Define alertas de orçamento (por custo, uso, RI, Savings Plans) |
| **Cost and Usage Report (CUR)** | Relatório detalhado de uso e custo (mais granular) |
| **Billing Console** | Visão geral de faturas, cobranças e pagamentos |
| **Savings Plans** | Recomendações de planos baseadas no uso histórico |
| **Compute Optimizer** | Recomenda tipos de instância para reduzir custo |

> **Cost Explorer** = análise passada + previsão.  
> **Budgets** = alertas proativos de orçamento.  
> **Pricing Calculator** = estimativa antes de provisionar.

---

## Consolidated Billing (AWS Organizations)

- Todas as contas da organização têm uma **fatura unificada**
- **Descontos por volume** são compartilhados entre todas as contas
- Reserved Instances e Savings Plans podem ser compartilhados entre contas
- Conta de gerenciamento paga pela organização toda

---

## Planos de Suporte

| Plano | Preço mínimo | Suporte técnico | Response (crítico) | Diferencial |
|-------|-------------|----------------|-------------------|-------------|
| **Basic** | Grátis | Docs, fóruns, AWS re:Post | — | Trusted Advisor (7 checks) |
| **Developer** | $29/mês | Email (horário comercial) | 12h | 1 contato, casos gerais |
| **Business** | $100/mês | Chat + telefone 24/7 | **1h** | Trusted Advisor completo, API suporte |
| **Enterprise On-Ramp** | $5.500/mês | TAM (pool de TAMs) | **30min** | Revisão proativa |
| **Enterprise** | $15.000/mês | **TAM dedicado** | **15min** | Concierge, treinamentos |

> **TAM** (Technical Account Manager) = disponível a partir do Enterprise On-Ramp.  
> **Trusted Advisor completo** = Business ou superior.

---

## Outros Recursos de Preço e Suporte

| Recurso | O que é |
|---------|---------|
| **AWS Marketplace** | Catálogo de software e serviços de terceiros — compra direto pela AWS |
| **AWS re:Post** | Fórum de perguntas e respostas da comunidade AWS (substitui fórum antigo) |
| **Professional Services** | Consultoria AWS para acelerar projetos e migrações |
| **IQ** | Conecta com especialistas AWS certificados para projetos específicos |
| **Managed Services (AMS)** | AWS opera sua infra por você |

---

## Conceitos de Preço S3 (exemplo de cobrança por uso)

Você paga por:
- **Armazenamento** (por GB/mês)
- **Requisições** (GET, PUT, COPY)
- **Transferência de dados saindo** da AWS (egress)
- Transferência **dentro da mesma região** = grátis
- Transferência S3 → CloudFront = grátis

> **Dica geral:** transferência de dados **saindo** da AWS custa. Entrando geralmente é grátis.

---

## Resumo Visual — Modelo de Preço Certo

```
Workload imprevisível ou de curto prazo → On-Demand
Workload estável por 1-3 anos → Savings Plans ou Reserved
Processos tolerantes a falha (batch, ML training) → Spot
Precisa de servidor físico dedicado (compliance) → Dedicated Host
```
