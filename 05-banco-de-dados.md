# Banco de Dados
> Domínio 3 — Tecnologia e Serviços (**34% total**)  
> Relacionados: [Armazenamento](04-armazenamento.md) · [Segurança e Conformidade](07-seguranca-e-conformidade.md) · [Migração e Adoção da Nuvem](10-migracao-e-adocao-da-nuvem.md)

---

## Visão Geral — Quando usar qual?

| Banco | Tipo | Palavras-chave |
|-------|------|----------------|
| **RDS** | Relacional (SQL) | MySQL, PostgreSQL, Oracle, Multi-AZ, Read Replica |
| **Aurora** | Relacional (SQL) | 5x MySQL, nativo da nuvem, serverless |
| **DynamoDB** | NoSQL (chave-valor) | Latência <1ms, serverless, escala infinita |
| **ElastiCache** | Cache em memória | Redis, Memcached, microsegundos |
| **Redshift** | Data Warehouse | OLAP, petabytes, analytics SQL |
| **DocumentDB** | Documentos (NoSQL) | Compatível com MongoDB, JSON |
| **Neptune** | Grafos | Redes sociais, detecção de fraude |
| **QLDB** | Ledger imutável | Rastreabilidade financeira, auditoria |
| **Timestream** | Séries temporais | IoT, telemetria, métricas |

---

## RDS — Relational Database Service

Banco de dados relacional gerenciado (backups, patches, Multi-AZ automáticos).

**Motores suportados:** MySQL · PostgreSQL · MariaDB · Oracle · SQL Server · Db2

### Alta Disponibilidade e Escalabilidade

| Recurso | Objetivo | Sincronização |
|---------|----------|--------------|
| **Multi-AZ** | Alta disponibilidade / failover automático | Síncrona |
| **Read Replica** | Escala de leitura (pode ser outra região) | Assíncrona |

> **Prova:** Multi-AZ = HA (failover). Read Replica = escala de leitura. São coisas diferentes.

---

## Aurora

Banco relacional nativo da nuvem, compatível com MySQL e PostgreSQL.

- **5x** mais rápido que MySQL padrão, **3x** que PostgreSQL
- Armazenamento distribui automaticamente em 6 cópias em 3 AZs
- **Aurora Serverless** — escala automaticamente conforme demanda (paga por uso)
- **Aurora Global Database** — replicação entre regiões com <1s de lag

---

## DynamoDB

Banco NoSQL totalmente gerenciado — sem servidor para gerenciar.

- Latência de **um dígito em milissegundos** em qualquer escala
- Escala horizontal automaticamente
- **Global Tables** — replicação multi-região ativa-ativa

### DAX — DynamoDB Accelerator
Cache em memória para DynamoDB.
- Reduz latência de milissegundos para **microssegundos**
- Transparente para a aplicação

---

## ElastiCache

Cache em memória gerenciado.

| Mecanismo | Vantagens | Limitações |
|-----------|-----------|-----------|
| **Redis** | Persistência, pub/sub, sorted sets, replicação | Single-thread |
| **Memcached** | Simples, multi-thread, sem persistência | Sem clustering avançado |

> Usar ElastiCache quando: banco de dados está lento em leituras repetitivas.

---

## Serviços Especializados

- **Redshift** — data warehouse OLAP para análise de **petabytes** com SQL
  - Dados vêm de S3, DMS, Kinesis, etc.
  - Consultas analíticas complexas sobre grandes volumes

- **DocumentDB** — compatível com MongoDB (JSON documents)
  - Para apps que já usam MongoDB e querem serviço gerenciado

- **Neptune** — banco de grafos para relacionamentos complexos
  - Redes sociais, mecanismos de recomendação, detecção de fraude

- **QLDB** — ledger imutável e verificável
  - Histórico completo de transações que não pode ser alterado

- **Timestream** — séries temporais para IoT e aplicações de monitoramento

---

## Migração de Banco de Dados

- **AWS DMS** (Database Migration Service)
  - Migra banco de dados com o **source ativo** durante a migração
  - Homogênea: MySQL → MySQL
  - Heterogênea: Oracle → PostgreSQL (usa SCT antes)

- **AWS SCT** (Schema Conversion Tool)
  - Converte schema e código (procedures, views) entre mecanismos diferentes
  - Usado com DMS para migrações heterogêneas

> **Dica:** DMS é o serviço de migração. SCT é a ferramenta de conversão de schema.
