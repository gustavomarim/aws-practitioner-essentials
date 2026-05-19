# Armazenamento
> Domínio 3 — Tecnologia e Serviços (**34% total**)  
> Relacionados: [Computação](02-computacao.md) · [Banco de Dados](05-banco-de-dados.md) · [Migração e Adoção da Nuvem](10-migracao-e-adocao-da-nuvem.md)

---

## Tipos de Armazenamento

| Tipo | Serviço | Acesso | Caso de uso |
|------|---------|--------|-------------|
| **Bloco** | EBS, Instance Store | Nível de bloco (disco) | SO, bancos de dados |
| **Objeto** | S3 | URL / API | Arquivos, backups, static websites |
| **Arquivo** | EFS, FSx | Sistema de arquivos compartilhado | Múltiplas instâncias lendo ao mesmo tempo |

---

## EBS — Elastic Block Store

Volume de disco persistente conectado a uma instância EC2.

- Vinculado a uma AZ específica (não atravessa AZs)
- Persiste após o encerramento da instância (opção)
- **Snapshot**: backup incremental do volume armazenado no S3

| Tipo | Foco |
|------|------|
| **gp3 / gp2** | General purpose (SSD) — balanceado |
| **io2 / io1** | Alto IOPS (SSD) — bancos de dados críticos |
| **st1** | Throughput otimizado (HDD) — big data, logs |
| **sc1** | Cold HDD — acesso infrequente, mais barato |

### Instance Store
- Armazenamento **efêmero** diretamente no host físico
- Muito rápido, mas dados perdidos ao parar/terminar a instância
- Não é recomendado para dados persistentes

---

## S3 — Simple Storage Service

Armazenamento de objetos ilimitado e altamente durável (**99.999999999% — 11 noves**).

- Objetos armazenados em **buckets** (nomes globalmente únicos)
- Sem limite de tamanho do bucket; objeto máximo = 5TB
- Regiões específicas, acesso global via URL

### Classes de Armazenamento S3

| Classe | Acesso | Custo | Caso de uso |
|--------|--------|-------|-------------|
| **Standard** | Frequente | Alto | Sites, apps, analytics |
| **Intelligent-Tiering** | Automático | Médio | Padrão de acesso variável |
| **Standard-IA** | Infrequente | Menor | Backups acessados às vezes |
| **One Zone-IA** | Infrequente | Menor | Dados recriáveis, uma AZ |
| **Glacier Instant Retrieval** | Raro (ms) | Baixo | Arquivamento com acesso rápido |
| **Glacier Flexible Retrieval** | Raro (min–horas) | Baixo | Arquivamento padrão |
| **Glacier Deep Archive** | Raro (horas) | Muito baixo | Retenção de longo prazo |

> **Prova:** Intelligent-Tiering move automaticamente entre classes. Glacier = arquivamento.  
> One Zone-IA = mais barato que Standard-IA, mas só uma AZ.

### Recursos importantes do S3
- **Versionamento** — mantém múltiplas versões de um objeto
- **Lifecycle Policy** — move objetos entre classes ou expira automaticamente
- **Replication** — replicar entre regiões (CRR) ou na mesma região (SRR)
- **Static Website Hosting** — hospeda sites estáticos
- **ACLs / Bucket Policies** — controle de acesso

---

## EFS — Elastic File System

Sistema de arquivos NFS gerenciado, compartilhado entre múltiplas instâncias EC2 (Linux).
- Escala automaticamente
- Acesso simultâneo de múltiplas AZs
- **EFS Standard** (acesso frequente) e **EFS Infrequent Access**

## FSx

Sistema de arquivos gerenciado para casos específicos:

| Variante | Compatibilidade | Uso |
|----------|----------------|-----|
| **FSx for Windows** | Windows (SMB/NTFS) | Apps Windows, Active Directory |
| **FSx for Lustre** | Linux, HPC | ML, processamento de big data |
| **FSx for NetApp ONTAP** | Windows e Linux | Workloads híbridos |
| **FSx for OpenZFS** | Linux | Alta performance, ZFS |

---

## Armazenamento Híbrido

### Storage Gateway
Conecta ambientes on-premises ao armazenamento AWS.

| Tipo | Protocolo | Destino |
|------|-----------|---------|
| **File Gateway** | NFS / SMB | S3 |
| **Volume Gateway** | iSCSI (bloco) | S3 + EBS snapshots |
| **Tape Gateway** | iSCSI VTL (fita virtual) | S3 Glacier |

### Snow Family *(migração física de dados)*

| Dispositivo | Capacidade | Compute? |
|-------------|-----------|---------|
| **Snowcone** | 8TB HDD / 14TB SSD | Sim (limitado) |
| **Snowball Edge Storage Optimized** | 80TB | Limitado |
| **Snowball Edge Compute Optimized** | 42TB | Sim (52 vCPUs) |
| **Snowmobile** | até 100PB | Não |

> Usar Snow Family quando a transferência via internet levaria semanas ou meses, ou quando não há conexão.

---

## Backup

- **Amazon Backup** — serviço centralizado para automatizar backups de EC2, EBS, RDS, DynamoDB, EFS, S3, etc.
- **Data Lifecycle Manager** — gerencia snapshots do EBS automaticamente
