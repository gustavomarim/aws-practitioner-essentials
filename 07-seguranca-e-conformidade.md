# Segurança e Conformidade
> Domínio 2 — **30% do exame** *(domínio mais pesado!)*  
> Relacionados: [Modelo de Responsabilidade Compartilhada](01-conceitos-de-nuvem.md#modelo-de-responsabilidade-compartilhada) · [Monitoramento e Governança](08-monitoramento-e-governanca.md) · [Rede e Entrega de Conteúdo](03-rede-e-entrega-de-conteudo.md)

---

## IAM — Identity and Access Management

Controla **quem** pode fazer **o quê** nos recursos AWS.

### Componentes do IAM

| Componente | O que é | Credenciais |
|-----------|---------|-------------|
| **Root Account** | Conta criada com o email AWS — acesso total | Email + senha |
| **Usuário IAM** | Pessoa ou serviço com credenciais permanentes | Usuário + senha / access key |
| **Grupo IAM** | Conjunto de usuários — atribui políticas em massa | — |
| **Role (Papel)** | Permissões temporárias assumidas por serviços ou usuários | STS token |
| **Política (Policy)** | Documento JSON que define permissões (Allow/Deny) | — |

### Boas Práticas IAM *(frequente no exame)*

- Nunca usar a **conta root** para tarefas diárias
- Habilitar **MFA** na conta root e em usuários privilegiados
- Usar **roles** para serviços AWS (nunca access keys em código)
- Aplicar o **princípio do menor privilégio** — mínimo necessário
- Rotacionar access keys regularmente
- Monitorar atividade com **CloudTrail**

> **Prova:** Serviço AWS precisa acessar S3? → Criar uma Role, não um usuário com access key.

---

## IAM Identity Center (SSO)

Gerenciamento centralizado de acesso com Single Sign-On para:
- Múltiplas contas AWS dentro de Organizations
- Aplicações corporativas (Salesforce, Microsoft 365, etc.)
- Integra com Active Directory e SAML 2.0

---

## Criptografia

| Serviço | O que faz |
|---------|-----------|
| **KMS** (Key Management Service) | Cria e gerencia chaves de criptografia; integra com S3, EBS, RDS, etc. |
| **ACM** (Certificate Manager) | Provisiona e gerencia certificados SSL/TLS (HTTPS) |
| **Secrets Manager** | Armazena segredos (senhas, API keys) com rotação automática |
| **Parameter Store** (SSM) | Armazena configs e segredos (mais simples que Secrets Manager) |
| **CloudHSM** | Hardware dedicado para geração de chaves (compliance extremo) |

> **Secrets Manager vs Parameter Store:** Secrets Manager tem rotação automática e é focado em segredos. Parameter Store é mais genérico e barato.

---

## Proteção de Rede e Aplicações

| Serviço | Protege contra | Nível |
|---------|---------------|-------|
| **Shield Standard** | DDoS comum | Grátis, automático |
| **Shield Advanced** | DDoS sofisticado + suporte DRT + custo coberto | Pago ($3.000/mês) |
| **WAF** (Web Application Firewall) | XSS, SQL injection, IPs maliciosos, bots | Layer 7 (HTTP) |
| **Network Firewall** | Tráfego de rede na VPC | Layer 3-4 |
| **Firewall Manager** | Gerencia WAF e Shield em múltiplas contas (Organizations) | Centralizado |

> **WAF** = regras de aplicação web. **Shield** = anti-DDoS.  
> **WAF + CloudFront** = proteção global na borda.

---

## Detecção e Investigação de Ameaças

| Serviço | Como funciona | Foco |
|---------|--------------|------|
| **GuardDuty** | ML sobre logs CloudTrail, VPC Flow, DNS | Detecta ameaças automaticamente |
| **Inspector** | Escaneia EC2 e containers | Encontra vulnerabilidades e desvios de CIS |
| **Macie** | ML sobre dados no S3 | Descobre dados sensíveis (PII, cartões) |
| **Detective** | Visualizações interativas de eventos | Investiga e analisa incidentes |
| **Security Hub** | Agrega findings de GuardDuty, Inspector, Macie, etc. | Painel centralizado de segurança |

```
Ameaça detectada? → GuardDuty
Vulnerabilidade na instância? → Inspector
Dado sensível no S3? → Macie
Investigar o que aconteceu? → Detective
Visão consolidada? → Security Hub
```

---

## Conformidade e Auditoria

| Serviço | O que oferece |
|---------|--------------|
| **Artifact** | Relatórios de conformidade e acordos sob demanda (ISO, SOC, PCI) |
| **Config** | Registra configurações dos recursos e avalia conformidade com regras |
| **Audit Manager** | Automatiza coleta de evidências para auditorias |
| **CloudTrail** | Log de todas as chamadas de API (ver [Monitoramento e Governança](08-monitoramento-e-governanca.md)) |

> **Artifact** = documentação de conformidade da AWS.  
> **Config** = conformidade dos seus recursos AWS.

---

## Resumo Rápido — Qual serviço usar?

| Situação | Serviço |
|----------|---------|
| Controlar quem acessa recursos | IAM |
| Login único para múltiplas contas | IAM Identity Center |
| Criptografar dados em repouso | KMS |
| Certificado HTTPS | ACM |
| Guardar senha do banco de dados com rotação | Secrets Manager |
| Bloquear DDoS | Shield |
| Bloquear SQL injection no site | WAF |
| Detectar comportamento suspeito na conta | GuardDuty |
| Encontrar vulnerabilidades no EC2 | Inspector |
| Encontrar CPFs expostos no S3 | Macie |
| Provar conformidade ISO para o cliente | Artifact |
