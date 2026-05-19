# Monitoramento e Governança
> Domínio 2 + Domínio 3 — Segurança e Tecnologia  
> Relacionados: [Segurança e Conformidade](07-seguranca-e-conformidade.md) · [Conceitos de Nuvem](01-conceitos-de-nuvem.md) · [Preços, Faturamento e Suporte](09-precos-faturamento-e-suporte.md)

---

## Monitoramento

### CloudWatch
Observabilidade de recursos e aplicações AWS em tempo real.

| Recurso | O que faz |
|---------|-----------|
| **Métricas** | CPU, rede, disco — padrão. Métricas customizadas via agente |
| **Logs** | Centraliza logs de aplicações, Lambda, EC2, etc. |
| **Alarmes** | Dispara ações (Auto Scaling, SNS, EC2 stop) quando métrica ultrapassa threshold |
| **Dashboards** | Painéis visuais customizáveis |
| **EventBridge** | Responde a eventos em tempo real (ex: instância parou → notifica SNS) |

### CloudTrail
Registra **todas as chamadas de API** feitas na conta AWS.

- Responde: *"Quem fez o quê, onde e quando?"*
- Habilitado por padrão — retém 90 dias no console
- Para retenção maior: enviar eventos para **S3** ou **CloudWatch Logs**
- Integra com [Artifact, Config](07-seguranca-e-conformidade.md#conformidade-e-auditoria) para auditoria

> **CloudWatch** = monitoramento de performance e logs.  
> **CloudTrail** = auditoria de ações e chamadas de API.

### Outros serviços de monitoramento

| Serviço | Função |
|---------|--------|
| **X-Ray** | Rastreia requisições em aplicações distribuídas (debugging, profiling) |
| **AWS Health Dashboard** | Status dos serviços AWS + eventos que afetam sua conta |
| **Compute Optimizer** | Recomenda tipos de instância ideais baseado no uso real |

---

## Gerenciamento de Recursos (Systems Manager)

**AWS Systems Manager (SSM)** — gerencia instâncias em escala sem SSH direto.

| Recurso | O que faz |
|---------|-----------|
| **Session Manager** | Acesso SSH/RDP sem abrir portas, sem bastion host |
| **Patch Manager** | Automatiza aplicação de patches no SO |
| **Run Command** | Executa comandos remotamente em múltiplas instâncias |
| **Parameter Store** | Armazena configurações e segredos hierarquicamente |
| **Inventory** | Coleta inventário de software e configuração |

---

## Governança Multi-Conta

### AWS Organizations
Gerencia múltiplas contas AWS de forma centralizada.

- **Management Account** (conta raiz) — gerencia tudo
- **OUs (Organizational Units)** — agrupa contas por área/ambiente
- **SCPs (Service Control Policies)** — limita ações nas contas filhas (mesmo que tenham permissão IAM)
- **Consolidated Billing** — fatura única + descontos por volume de uso combinado

```
Organizations
 └─ Root
     ├─ OU: Produção
     │    ├─ Conta: App A
     │    └─ Conta: App B
     └─ OU: Desenvolvimento
          └─ Conta: Dev Team
```

### Control Tower
Configura e governa ambientes multi-conta com melhores práticas.
- Cria landing zone automaticamente
- **Guardrails** = políticas preventivas (SCPs) e detectivas (Config Rules)
- Monitora conformidade de todas as contas

> **Organizations** = gerencia contas e faturamento.  
> **Control Tower** = automatiza setup e governança do ambiente multi-conta.

---

## Conformidade e Boas Práticas

### AWS Config
- Registra o **histórico de configurações** de recursos AWS
- Avalia recursos contra **regras de conformidade** (ex: "S3 deve ter criptografia ativada")
- Notifica quando há violação de regra
- Diferente do CloudTrail: Config = estado dos recursos; CloudTrail = quem fez o quê

### Trusted Advisor
Recomendações automáticas em **5 categorias**:

| Categoria | Exemplo de verificação |
|-----------|----------------------|
| **Custo** | Instâncias EC2 subutilizadas, EBS não utilizados |
| **Performance** | CDN sem cache, instâncias com alta utilização |
| **Segurança** | MFA desabilitado, portas abertas no SG |
| **Tolerância a falhas** | RDS sem Multi-AZ, snapshots ausentes |
| **Limites de serviço** | Aproximando do limite de VPCs, IPs elásticos |

> **Trusted Advisor completo** (todas as verificações) = plano **Business ou Enterprise**.  
> Basic/Developer = apenas 7 verificações básicas de segurança e limites.

### IAM Access Analyzer
- Identifica recursos com acesso externo não intencional (S3 público, roles compartilhadas)
- Gera política de menor privilégio baseada no acesso real

---

## Outros Serviços de Governança

| Serviço | Função |
|---------|--------|
| **Service Catalog** | Catálogo de produtos aprovados para autoatendimento interno |
| **License Manager** | Rastreia e controla licenças de software (Oracle, Microsoft, etc.) |
| **Audit Manager** | Coleta evidências de conformidade automaticamente |
| **Resource Groups** | Agrupa recursos por tag para facilitar gerenciamento |
| **Tag Editor** | Gerencia tags em múltiplos recursos de uma vez |
