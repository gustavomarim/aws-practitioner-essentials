# Migração e Adoção da Nuvem
> Domínio 1 + Domínio 3  
> Relacionados: [Conceitos de Nuvem](01-conceitos-de-nuvem.md) · [Rede e Entrega de Conteúdo](03-rede-e-entrega-de-conteudo.md) · [Armazenamento](04-armazenamento.md) · [Banco de Dados](05-banco-de-dados.md)

---

## AWS CAF — Cloud Adoption Framework

Framework para organizar e acelerar a jornada de adoção da nuvem. Dividido em **6 perspectivas**:

| Perspectiva | Área | Foco |
|-------------|------|------|
| **Business** | Negócios | Estratégia, ROI, caso de negócio, KPIs |
| **People** | Negócios | Cultura, treinamento, mudança organizacional |
| **Governance** | Negócios | Portfólio, risco, conformidade, finanças cloud |
| **Platform** | Técnica | Arquitetura, infra, serviços cloud |
| **Security** | Técnica | Identidade, proteção, detecção, resposta |
| **Operations** | Técnica | Operações, observabilidade, SLA, continuidade |

> **Prova:** Business + People + Governance = perspectivas de negócios.  
> Platform + Security + Operations = perspectivas técnicas.

---

## 7Rs — Estratégias de Migração

| Estratégia | O que é | Esforço | Ganho |
|-----------|---------|---------|-------|
| **Retire** | Desligar (não precisa mais) | Nenhum | — |
| **Retain** | Manter on-premises por ora | Nenhum | — |
| **Rehost** *(Lift & Shift)* | Mover sem alterações | Baixo | Rápido |
| **Relocate** | Mover VMs para VMware Cloud on AWS | Baixo | Rápido |
| **Repurchase** | Trocar por SaaS (ex: migrar CRM para Salesforce) | Médio | Novo modelo |
| **Replatform** *(Lift, Tinker & Shift)* | Mover com pequenas otimizações | Médio | Algum benefício |
| **Refactor / Re-architect** | Redesenhar para nuvem (microserviços, serverless) | Alto | Máximo |

> **Rehost** = mais rápido/barato. **Refactor** = maior esforço, maior benefício.

---

## Fases de uma Migração em Larga Escala

```
1. Avaliar → Descoberta, análise de TCO, caso de negócio
2. Mobilizar → Planejamento, treinamento, PoC, priorização
3. Migrar e Modernizar → Execução, migração em ondas, otimização
```

---

## Ferramentas de Migração

### Descoberta e Planejamento

| Ferramenta | O que faz |
|-----------|-----------|
| **Migration Evaluator** | Análise de TCO e caso de negócio para migração |
| **Application Discovery Service** | Inventário automático de servidores e dependências on-premises |
| **Migration Hub** | Painel centralizado para acompanhar toda a migração |

### Execução da Migração

| Ferramenta | O que migra | Detalhe |
|-----------|------------|---------|
| **Application Migration Service (MGN)** | Servidores (Rehost) | Replicação contínua, lift & shift |
| **DMS** (Database Migration Service) | Bancos de dados | Source permanece ativo durante migração |
| **SCT** (Schema Conversion Tool) | Schema de BD | Converte entre mecanismos diferentes |
| **DataSync** | Arquivos / objetos | Transferência rápida NFS/SMB → S3/EFS/FSx |
| **Transfer Family** | Arquivos via SFTP/FTP/FTPS | Transferência segura direto para S3 ou EFS |

### Conectividade

| Serviço | Quando usar |
|---------|------------|
| **Direct Connect** | Conexão dedicada e estável com a AWS (ver [Rede e Entrega de Conteúdo](03-rede-e-entrega-de-conteudo.md)) |
| **VPN Site-to-Site** | Conexão criptografada rápida de configurar |

### Migração Física de Dados (Snow Family)

| Dispositivo | Capacidade | Quando usar |
|-------------|-----------|------------|
| **Snowcone** | 8TB HDD / 14TB SSD | Ambientes remotos, pequeno volume |
| **Snowball Edge Storage Opt.** | 80TB utilizável | Migração em massa sem internet adequada |
| **Snowball Edge Compute Opt.** | 42TB + 52 vCPUs | Processamento na borda antes de enviar |
| **Snowmobile** | até 100 PB | Migrações de datacenters inteiros |

> Usar Snow Family quando transferir pela internet levaria **semanas ou meses**, ou quando não há conectividade adequada.

---

## Resumo — Qual ferramenta usar?

```
Inventário dos servidores on-premises? → Application Discovery Service
Quanto vai custar migrar? → Migration Evaluator
Acompanhar progresso da migração? → Migration Hub
Migrar servidores (lift & shift)? → Application Migration Service
Migrar banco de dados? → DMS (+ SCT se engines diferentes)
Transferir arquivos rapidamente? → DataSync
Não tem internet ou é muito lento? → Snow Family
Conectar datacenter à AWS permanentemente? → Direct Connect
```
