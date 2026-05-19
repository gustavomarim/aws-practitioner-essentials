## Mapa Geral — O Que Usar e Quando
> Referência rápida para simulados. Bata o olho, identifique o cenário, escolha o serviço.  
> Módulos detalhados: [INDEX](README.md)

---

## 01 · Conceitos de Nuvem

| Conceito | O que é | Quando/Por que usar |
|----------|---------|-------------------|
| **IaaS** | Você gerencia SO, runtime e dados | EC2 — controle total da infra |
| **PaaS** | Você gerencia só o código e dados | Elastic Beanstalk, RDS — sem gerenciar SO |
| **SaaS** | Você só usa o serviço | Rekognition, Translate — sem nenhuma infra |
| **Nuvem pública** | Tudo na AWS | Padrão para a maioria dos casos |
| **Nuvem híbrida** | On-premises + AWS | Compliance, latência local, migração gradual |
| **Região** | Área geográfica com múltiplas AZs | Escolher por latência, conformidade ou preço |
| **Zona de Disponibilidade (AZ)** | Data center(s) isolados dentro de uma região | Distribuir recursos para alta disponibilidade |
| **Edge Location** | Ponto de presença para cache e DNS | CloudFront e Route 53 entregam conteúdo mais rápido |
| **Outposts** | Hardware AWS no seu datacenter | Latência ultra-baixa on-premises, compliance local |
| **Responsabilidade compartilhada** | AWS = infraestrutura; Cliente = dados e config | Qualquer questão sobre "quem é responsável por X" |
| **Well-Architected (6 pilares)** | Excelência operacional, Segurança, Confiabilidade, Performance, Custo, Sustentabilidade | Avaliar arquiteturas e justificar decisões de design |
| **Alta disponibilidade** | Múltiplas AZs, sem ponto único de falha | Sempre distribuir workloads críticos em 2+ AZs |
| **Elasticidade** | Escala automática conforme demanda | Auto Scaling Group + ELB |
| **Desacoplamento** | Componentes independentes via fila/evento | SQS e SNS entre serviços |

---

## 02 · Computação

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **EC2** | Servidor virtual — você gerencia o SO | App que precisa de controle total ou SO específico |
| **EC2 On-Demand** | Paga por hora/segundo, sem contrato | Cargas imprevisíveis, dev/teste, curto prazo |
| **EC2 Reserved (RI)** | Desconto até 72% — compromisso 1 ou 3 anos | Workload estável e previsível por 1+ anos |
| **EC2 Savings Plans** | Desconto até 72% — compromisso $/hora, flexível | Como o Reserved, mas vale para qualquer instância/região |
| **EC2 Spot** | Desconto até 90% — pode ser interrompida | Batch, ML training, workloads tolerantes a falha |
| **EC2 Dedicated Host** | Servidor físico dedicado | Compliance, licenças por socket/core (Oracle, Windows) |
| **Auto Scaling** | Adiciona/remove instâncias automaticamente | Qualquer workload com demanda variável |
| **ELB — Application (ALB)** | Balanceador Layer 7 (HTTP/HTTPS) | Roteamento por URL, path, headers — apps web |
| **ELB — Network (NLB)** | Balanceador Layer 4 (TCP/UDP) | Baixíssima latência, jogos, streaming, IoT |
| **ELB — Gateway (GWLB)** | Balanceador para appliances de segurança | Rotear tráfego por firewall/IDS de terceiros |
| **Lambda** | Executa código sem servidor, paga por invocação | Eventos pontuais, automações, APIs simples, sem estado |
| **Fargate** | Compute serverless para containers | Rodar containers sem gerenciar EC2 |
| **ECS** | Orquestra containers (proprietário AWS) | Deploy de containers com gerenciamento simples |
| **EKS** | Kubernetes gerenciado | Já usa Kubernetes ou precisa de padrão de mercado |
| **ECR** | Registro de imagens de container | Armazenar imagens Docker de forma privada na AWS |
| **Elastic Beanstalk** | PaaS — deploy de app sem gerenciar infra | Dev quer fazer deploy sem configurar EC2/ELB/ASG |
| **Batch** | Jobs em lote em grande escala | Processar milhares de jobs sem gerenciar infra |
| **Lightsail** | VPS simples com preço fixo | Projetos pequenos, sites simples, iniciantes |
| **SQS** | Fila de mensagens — desacopla produtor e consumidor | Comunicação assíncrona, processar mensagens em ordem ou não |
| **SNS** | Pub/Sub — envia para múltiplos assinantes | Notificações por email, SMS, Lambda, SQS em paralelo |

---

## 03 · Rede e Entrega de Conteúdo

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **VPC** | Rede virtual isolada na AWS | Todo recurso roda dentro de uma VPC |
| **Subnet pública** | Sub-rede com acesso à internet (via IGW) | Recursos acessíveis externamente (ELB, bastion) |
| **Subnet privada** | Sub-rede sem acesso direto à internet | Banco de dados, servidores de app internos |
| **Internet Gateway (IGW)** | Conecta a VPC à internet | Necessário para qualquer recurso público receber tráfego |
| **NAT Gateway** | Permite saída à internet para subnets privadas | Instância privada precisa baixar updates, mas não receber conexões |
| **Security Group** | Firewall stateful no nível da instância | Controlar tráfego de entrada/saída por instância (só ALLOW) |
| **NACL** | Firewall stateless no nível da subnet | Bloquear IPs específicos ou proteger toda uma subnet (ALLOW e DENY) |
| **VPN Site-to-Site** | Túnel criptografado via internet | Conectar datacenter on-premises à AWS — rápido de configurar |
| **Direct Connect** | Conexão física privada dedicada | Conexão estável, alta largura de banda, não passa pela internet |
| **PrivateLink** | Acesso privado a serviços AWS sem IGW | Expor serviço para outra VPC sem peering completo |
| **Transit Gateway** | Hub central para múltiplas VPCs e on-premises | Conectar muitas VPCs entre si sem peerings múltiplos |
| **VPC Peering** | Conexão direta entre duas VPCs | Conectar 2 VPCs (não escala bem para muitas VPCs) |
| **Route 53** | DNS gerenciado + registro de domínio | Traduzir domínio em IP, failover, roteamento por latência/geo |
| **CloudFront** | CDN — distribui conteúdo via Edge Locations | Reduzir latência de sites/apps para usuários globais, caching |
| **Global Accelerator** | Roteia tráfego pela rede AWS global | Performance de rede global para TCP/UDP (não é CDN) |
| **API Gateway** | Cria e gerencia APIs REST e WebSocket | Expor Lambda ou backend como API HTTP em escala |
| **CloudFormation** | Infra como código (IaC) via YAML/JSON | Provisionar e versionar infra de forma repetível e automática |

---

## 04 · Armazenamento

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **Instance Store** | Disco efêmero no host físico do EC2 | Alta performance temporária — dados que podem ser perdidos |
| **EBS (gp3/gp2)** | Volume SSD persistente para EC2 | SO, apps, bancos de dados de uso geral |
| **EBS (io2/io1)** | Volume SSD alto IOPS | Bancos de dados críticos que exigem muitas operações/segundo |
| **EBS Snapshot** | Backup incremental do volume EBS | Backup pontual, copiar volume entre AZs ou regiões |
| **S3 Standard** | Objeto — acesso frequente, alta durabilidade | Sites, apps, analytics, qualquer dado acessado regularmente |
| **S3 Intelligent-Tiering** | Move automaticamente entre classes | Padrão de acesso imprevisível ou variável |
| **S3 Standard-IA** | Acesso infrequente, mas recuperação rápida | Backups, dados acessados raramente mas com urgência |
| **S3 One Zone-IA** | IA em apenas uma AZ | Dados recriáveis, menor custo, aceita risco de perda de AZ |
| **S3 Glacier Instant** | Arquivamento com recuperação em milissegundos | Dados antigos que precisam ser acessíveis imediatamente |
| **S3 Glacier Flexible** | Arquivamento — recuperação em minutos a horas | Backups de longo prazo, conformidade |
| **S3 Glacier Deep Archive** | Mais barato — recuperação em horas | Retenção regulatória de anos, raramente acessado |
| **EFS** | Sistema de arquivos NFS compartilhado (Linux) | Múltiplas instâncias EC2 lendo os mesmos arquivos ao mesmo tempo |
| **FSx for Windows** | Sistema de arquivos SMB/NTFS gerenciado | Apps Windows, Active Directory, ambientes corporativos |
| **FSx for Lustre** | HPC e ML — alto throughput | Machine learning, simulações, big data em Linux |
| **Storage Gateway (File)** | NFS/SMB on-premises → S3 | Estender armazenamento local para nuvem transparentemente |
| **Storage Gateway (Volume)** | iSCSI on-premises → EBS snapshots | Backup de volumes de servidores on-premises no S3 |
| **Storage Gateway (Tape)** | Fita virtual → S3 Glacier | Substituir fitas físicas de backup por fitas virtuais na nuvem |
| **Snowcone** | Dispositivo portátil 8–14TB | Ambientes remotos sem boa conectividade, pequenos volumes |
| **Snowball Edge** | Dispositivo 80TB (+ compute opcional) | Migração em massa de dados sem transferência viável pela internet |
| **Snowmobile** | Caminhão 100PB | Migração de datacenter inteiro |
| **Amazon Backup** | Backup centralizado de múltiplos serviços | Política única de backup para EC2, RDS, EFS, DynamoDB, S3 |

---

## 05 · Banco de Dados

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **RDS** | BD relacional gerenciado (SQL) | MySQL, PostgreSQL, SQL Server, Oracle — sem gerenciar o SO |
| **RDS Multi-AZ** | Réplica síncrona em outra AZ — failover automático | Alta disponibilidade de banco de dados em produção |
| **RDS Read Replica** | Réplica assíncrona para leituras | Escalar leitura, relatórios, pode ser outra região |
| **Aurora** | BD relacional nativo da nuvem (MySQL/PostgreSQL) | Quando precisa de mais performance e HA que o RDS padrão |
| **Aurora Serverless** | Aurora que escala automaticamente | BD que tem uso intermitente ou imprevisível |
| **Aurora Global Database** | Replicação entre regiões (<1s lag) | App global com leitura distribuída entre regiões |
| **DynamoDB** | NoSQL chave-valor/documento, latência <1ms | Escala massiva, serverless, sem schema fixo |
| **DynamoDB Global Tables** | DynamoDB multi-região ativa-ativa | App global com leitura e escrita em múltiplas regiões |
| **DAX** | Cache em memória para DynamoDB (microssegundos) | DynamoDB está lento — cachear leituras repetitivas |
| **ElastiCache (Redis)** | Cache em memória com persistência e pub/sub | Sessions, filas de prioridade, leaderboards, cache geral |
| **ElastiCache (Memcached)** | Cache simples multi-thread sem persistência | Cache de objetos simples, alta concorrência |
| **Redshift** | Data warehouse OLAP para petabytes | Análise de grandes volumes de dados estruturados com SQL |
| **DocumentDB** | Banco de documentos compatível com MongoDB | Migrar apps MongoDB para serviço gerenciado |
| **Neptune** | Banco de grafos | Redes sociais, detecção de fraude, motores de recomendação |
| **QLDB** | Ledger imutável e verificável | Rastreabilidade financeira, histórico auditável que não pode ser alterado |
| **Timestream** | Banco de séries temporais | Métricas de IoT, telemetria, dados com timestamps |
| **DMS** | Migração de banco de dados (source ativo) | Migrar BD para AWS sem downtime |
| **SCT** | Converte schema entre mecanismos diferentes | Antes do DMS, quando engines são diferentes (Oracle → PostgreSQL) |

---

## 06 · IA, ML e Analytics

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **Rekognition** | Identifica objetos, faces, cenas em imagens/vídeos | Moderação de conteúdo, biometria, segurança física |
| **Textract** | Extrai texto estruturado de documentos (OCR avançado) | Digitalizar formulários, contratos, faturas, tabelas |
| **Comprehend** | NLP — sentimento, entidades, idioma | Analisar reviews, classificar documentos, detectar idioma |
| **Translate** | Tradução automática de texto | Localização de apps, traduzir documentos em escala |
| **Transcribe** | Áudio → Texto (speech-to-text) | Legendas, transcrição de reuniões, call centers |
| **Polly** | Texto → Fala (text-to-speech) | Acessibilidade, assistentes de voz, narração automática |
| **Lex** | Chatbot com voz e texto (motor do Alexa) | Criar chatbots de atendimento, assistentes virtuais |
| **Kendra** | Busca inteligente em documentos corporativos | Substituir busca interna por motor com NLP |
| **Personalize** | Recomendações personalizadas em tempo real | E-commerce, streaming, "você também pode gostar" |
| **Forecast** | Previsão de séries temporais | Previsão de demanda, estoque, planejamento financeiro |
| **SageMaker** | Plataforma completa para criar e treinar modelos ML | Time de data science que quer treinar modelos próprios |
| **Bedrock** | Acesso a Foundation Models via API (IA generativa) | Usar LLMs (Claude, Llama, Titan) sem treinar modelo |
| **Q Developer** | Assistente de código com IA | Geração e revisão de código em IDE |
| **Kinesis Data Streams** | Ingestão de streaming em tempo real | Processar eventos à medida que chegam (logs, cliques) |
| **Kinesis Data Firehose** | Streaming → destino (S3, Redshift, OpenSearch) | Entregar dados de streaming sem gerenciar consumidores |
| **Glue** | ETL serverless + Data Catalog | Preparar e catalogar dados para analytics |
| **Athena** | Query SQL diretamente no S3 (serverless) | Consultas ad hoc em arquivos CSV/Parquet no S3, sem infra |
| **Redshift** | Data warehouse OLAP | Análise de histórico de petabytes com SQL complexo |
| **EMR** | Clusters Spark/Hadoop gerenciados | Big data em grande escala, ETL pesado |
| **QuickSight** | BI e dashboards interativos (serverless) | Criar painéis e relatórios visuais para o negócio |
| **OpenSearch** | Busca e análise de logs em tempo real | Logs de aplicações, busca full-text, métricas operacionais |

---

## 07 · Segurança e Conformidade

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **IAM Usuário** | Identidade com credenciais permanentes | Pessoa que precisa acessar o console ou API |
| **IAM Grupo** | Conjunto de usuários com mesma política | Gerenciar permissões de times inteiros de uma vez |
| **IAM Role** | Permissões temporárias assumidas por serviço/usuário | EC2/Lambda precisam acessar S3 — nunca use access key em código |
| **IAM Policy** | Documento JSON de permissões | Definir exatamente o que Allow ou Deny por ação e recurso |
| **IAM Identity Center** | SSO centralizado para múltiplas contas e apps | Federar com Active Directory, login único para todos os sistemas |
| **MFA** | Segundo fator de autenticação | Obrigatório na root account e usuários privilegiados |
| **KMS** | Cria e gerencia chaves de criptografia | Criptografar S3, EBS, RDS, qualquer serviço que suporta KMS |
| **CloudHSM** | Hardware dedicado para chaves (compliance extremo) | Regulações que exigem chave totalmente sob controle do cliente |
| **ACM** | Provisiona certificados SSL/TLS gerenciados | HTTPS em aplicações via CloudFront, ALB, API Gateway |
| **Secrets Manager** | Armazena segredos com rotação automática | Senhas de banco, API keys que precisam rotacionar automaticamente |
| **Parameter Store** | Armazena configs e segredos (mais simples) | Configs de app, variáveis de ambiente, sem necessidade de rotação |
| **Shield Standard** | Anti-DDoS básico, automático, gratuito | Toda conta AWS já tem — protege contra ataques comuns |
| **Shield Advanced** | Anti-DDoS avançado + suporte DRT + custo coberto | Apps críticas com risco alto de DDoS sofisticado |
| **WAF** | Firewall de app web — bloqueia XSS, SQLi, IPs | Proteger ALB, CloudFront ou API Gateway contra ataques Layer 7 |
| **GuardDuty** | Detecta ameaças via ML sobre logs da conta | Ativar sempre — detecta comprometimento de credenciais, reconhecimento |
| **Inspector** | Escaneia vulnerabilidades em EC2 e containers | Encontrar CVEs e desvios de CIS benchmark automaticamente |
| **Macie** | Descobre dados sensíveis no S3 (PII, financeiros) | Garantir que dados confidenciais no S3 estão identificados e protegidos |
| **Detective** | Investiga incidentes com visualizações interativas | Após alerta do GuardDuty — entender o que aconteceu |
| **Security Hub** | Agrega findings de GuardDuty, Inspector, Macie etc. | Painel único de segurança com priorização de alertas |
| **Artifact** | Relatórios de conformidade da AWS (ISO, SOC, PCI) | Provar conformidade da infraestrutura AWS para auditores |
| **Config** | Registra estado dos recursos e avalia conformidade | Verificar se recursos estão em conformidade com regras definidas |

---

## 08 · Monitoramento e Governança

| Serviço | O que é | Quando usar |
|---------|---------|------------|
| **CloudWatch Metrics** | Métricas de CPU, rede, disco e customizadas | Monitorar saúde e performance dos recursos em tempo real |
| **CloudWatch Logs** | Centraliza logs de apps, Lambda, EC2 | Agregar, buscar e alertar sobre logs de qualquer serviço |
| **CloudWatch Alarms** | Dispara ação quando métrica ultrapassa threshold | CPU > 80% → notificar SNS ou acionar Auto Scaling |
| **CloudWatch Events / EventBridge** | Responde a eventos em tempo real | Instância parou → acionar Lambda; schedule jobs |
| **CloudTrail** | Registra todas as chamadas de API da conta | Auditoria, segurança, investigar "quem fez o quê e quando" |
| **X-Ray** | Rastreia requisições em apps distribuídas | Debugar latência e falhas em microserviços ou Lambda |
| **AWS Health Dashboard** | Status dos serviços AWS + eventos da sua conta | Saber se uma interrupção da AWS afeta seus recursos |
| **Systems Manager Session Manager** | Acesso SSH/RDP sem abrir portas nem bastion host | Acessar instâncias privadas com segurança e auditoria |
| **Systems Manager Patch Manager** | Automatiza patches do SO em lote | Manter instâncias EC2 atualizadas sem acesso manual |
| **Systems Manager Parameter Store** | Armazena configs e segredos hierarquicamente | Variáveis de ambiente e configs de app sem hardcode |
| **AWS Config** | Histórico de configurações + avaliação de conformidade | "O S3 sempre teve criptografia ativada?" Rastrear mudanças |
| **Trusted Advisor** | Recomendações de custo, segurança, performance, HA e limites | Identificar recursos subutilizados, portas abertas, sem MFA |
| **AWS Organizations** | Gerencia múltiplas contas centralmente | Governança, fatura consolidada, aplicar SCPs em contas filhas |
| **SCP (Service Control Policy)** | Limita ações possíveis em contas filhas da Organization | Proibir criar recursos fora de certas regiões em toda a org |
| **Control Tower** | Setup automático de ambiente multi-conta com guardrails | Criar landing zone com melhores práticas desde o início |
| **Service Catalog** | Catálogo de produtos aprovados para autoatendimento | Equipes provisionam recursos pré-aprovados sem acesso direto à console |
| **License Manager** | Rastreia e controla licenças de software | Controlar uso de licenças Oracle, Microsoft no ambiente AWS |
| **IAM Access Analyzer** | Identifica recursos com acesso externo não intencional | Encontrar S3 buckets públicos ou roles acessíveis de fora da conta |

---

## 09 · Preços, Faturamento e Suporte

| Serviço / Conceito | O que é | Quando usar |
|--------------------|---------|------------|
| **EC2 On-Demand** | Sem contrato, paga por uso | Imprevisível, curto prazo, dev/teste |
| **EC2 Savings Plans** | Desconto por compromisso de $/hora, flexível | Workload estável, quer flexibilidade de tipo de instância |
| **EC2 Reserved (RI)** | Desconto por comprometer instância específica 1-3 anos | Workload fixo e previsível — mesmo tipo, região e OS |
| **EC2 Spot** | Desconto até 90%, pode ser interrompida | Batch, ML training, workload tolerante a interrupção |
| **EC2 Dedicated Host** | Servidor físico dedicado | Compliance, licenças por socket/core |
| **AWS Pricing Calculator** | Estima custo antes de provisionar | Planejamento e aprovação de budget antes de começar |
| **Cost Explorer** | Analisa gastos históricos e prevê futuro | Entender onde o dinheiro está indo, identificar anomalias |
| **AWS Budgets** | Alerta quando gasto ultrapassa orçamento | Evitar surpresas na fatura, controle proativo de custo |
| **Cost & Usage Report** | Relatório granular de uso e custo | Análise detalhada por serviço, conta, tag |
| **Consolidated Billing** | Fatura única para a organização + descontos por volume | Toda empresa com múltiplas contas AWS (Organizations) |
| **Suporte Basic** | Grátis — docs e fóruns | Contas de estudo, projetos pessoais |
| **Suporte Developer** | $29/mês — email em horário comercial | Desenvolvedor testando a AWS |
| **Suporte Business** | $100/mês — 24/7 chat/telefone + Trusted Advisor completo | Apps em produção que precisam de suporte rápido |
| **Suporte Enterprise On-Ramp** | $5.500/mês — TAM pool, resposta crítica 30min | Workloads críticos sem TAM dedicado |
| **Suporte Enterprise** | $15.000/mês — TAM dedicado, resposta crítica 15min | Missão crítica, suporte máximo |
| **AWS Marketplace** | Catálogo de software de terceiros | Comprar e implantar soluções prontas direto na conta AWS |

---

## 10 · Migração e Adoção da Nuvem

| Serviço / Conceito | O que é | Quando usar |
|--------------------|---------|------------|
| **CAF — Business** | Estratégia, ROI, benefícios de negócio | Alinhar executivos e stakeholders antes da migração |
| **CAF — People** | Treinamento, cultura, mudança organizacional | Preparar equipes para trabalhar com a nuvem |
| **CAF — Governance** | Portfólio, risco, conformidade, finanças cloud | Definir controles e guardrails antes de migrar |
| **CAF — Platform** | Arquitetura de nuvem, serviços técnicos | Planejar a arquitetura técnica da migração |
| **CAF — Security** | Identidade, proteção, detecção | Garantir segurança durante e após a migração |
| **CAF — Operations** | Operações, observabilidade, SLA | Operar e monitorar o ambiente pós-migração |
| **Retire** | Desligar o que não é mais necessário | Inventário revelou apps sem uso |
| **Retain** | Manter on-premises por enquanto | App que não pode ou não vale migrar agora |
| **Rehost (Lift & Shift)** | Mover sem alterar nada | Migração rápida, sem otimização imediata |
| **Relocate** | Mover VMs para VMware Cloud on AWS | Infraestrutura VMware on-premises para a nuvem |
| **Repurchase** | Trocar por SaaS (ex: migrar CRM para Salesforce) | Quando há um SaaS equivalente e mais vantajoso |
| **Replatform** | Mover com pequenas otimizações (ex: RDS em vez de MySQL no EC2) | Ganhar benefícios gerenciados sem refatorar tudo |
| **Refactor / Re-architect** | Redesenhar para nuvem (serverless, microserviços) | Máximo benefício de cloud, maior esforço e custo |
| **Migration Evaluator** | Análise de TCO e caso de negócio | Justificar financeiramente a migração para gestão |
| **Application Discovery Service** | Inventário automático de servidores on-premises | Fase de descoberta — mapear o que existe antes de migrar |
| **Migration Hub** | Painel central para acompanhar toda a migração | Visibilidade unificada do progresso de todas as migrações |
| **Application Migration Service (MGN)** | Replicação e lift & shift de servidores | Migrar servidores físicos ou VMs para EC2 com mínimo downtime |
| **DMS** | Migra banco de dados com source ativo | Migrar BD para AWS sem parar a operação |
| **SCT** | Converte schema entre mecanismos diferentes | Antes do DMS quando os engines são diferentes |
| **DataSync** | Transferência rápida de arquivos para S3/EFS/FSx | Migrar ou sincronizar arquivos NFS/SMB on-premises para a nuvem |
| **Transfer Family** | SFTP/FTP/FTPS gerenciado direto para S3/EFS | Parceiros que enviam arquivos via SFTP sem mudar fluxo existente |
| **Direct Connect** | Conexão física privada on-premises ↔ AWS | Migração em andamento com alto volume ou compliance de rede |
| **Snowball Edge** | Dispositivo físico 80TB para migração offline | Internet insuficiente ou muito lenta para transferir os dados |
| **Snowmobile** | Caminhão 100PB | Migrar datacenter inteiro de uma vez |

---

## 11 · Serviços Adicionais do Escopo

| Serviço / Conceito | O que é | Quando usar |
|--------------------|---------|------------|
| **Console de Gerenciamento** | Interface web visual da AWS | Acesso manual, exploração e configuração pontual |
| **AWS CLI** | Linha de comando para todos os serviços | Automação, scripts, acesso sem interface gráfica |
| **SDK / APIs** | Bibliotecas por linguagem para integração com AWS | Aplicações que precisam interagir com serviços AWS via código |
| **IaC (CloudFormation)** | Provisionamento declarativo via YAML/JSON | Infra repetível, versionada e auditável |
| **AWS Step Functions** | Orquestra fluxos com máquina de estados | Coordenar múltiplos serviços com lógica de retry e condições |
| **Amazon Connect** | Central de atendimento na nuvem | Contact center por telefone/chat sem infraestrutura física |
| **Amazon SES** | Envio de email em escala | Emails transacionais, campanhas, notificações automáticas |
| **AWS CodeBuild** | Serviço de build gerenciado (CI) | Compilar, testar e empacotar código sem servidor de build próprio |
| **AWS CodePipeline** | Orquestra pipeline de CI/CD completo | Automatizar source → build → test → deploy de ponta a ponta |
| **Amazon AppStream 2.0** | Streaming de apps desktop no navegador | Disponibilizar apps Windows sem instalação local |
| **Amazon WorkSpaces** | Desktops virtuais (VDI) na nuvem | Trabalho remoto seguro, substituir desktops físicos |
| **AWS Amplify** | Plataforma para apps web e mobile | Frontend React/Angular/Vue com backend AWS integrado |
| **AWS AppSync** | API GraphQL gerenciada | Dados em tempo real, múltiplas fontes em um só endpoint |
| **AWS IoT Core** | Conecta e gerencia dispositivos IoT na nuvem | Sensores, atuadores e dispositivos conectados em escala |
| **Amazon Cognito** | Autenticação e gestão de usuários para apps | Login social (Google, Facebook) ou próprio sem código de auth |
| **AWS Directory Service** | Microsoft Active Directory gerenciado | Integrar AWS com AD corporativo existente |
| **AWS RAM** (Resource Access Manager) | Compartilha recursos entre contas | Compartilhar subnets, Transit Gateway entre contas de uma Org |
| **AWS Elastic Disaster Recovery** | Réplica contínua para DR com failover em minutos | RPO em segundos, RTO em minutos — DR mais rápido que restore de backup |
| **Service Quotas** | Visualiza e solicita aumento de limites da AWS | Verificar limites antes de escalar recursos |
| **AWS Well-Architected Tool** | Avalia arquiteturas contra os 6 pilares | Revisar e identificar riscos em workloads existentes |

---

## Comparações Rápidas — Armadilhas do Exame

| Situação | NÃO confundir | Resposta certa |
|----------|--------------|----------------|
| Alta disponibilidade do BD | Read Replica | **Multi-AZ** |
| Escalar leituras do BD | Multi-AZ | **Read Replica** |
| Performance de rede global (não HTTP) | CloudFront | **Global Accelerator** |
| Cache de conteúdo HTTP global | Global Accelerator | **CloudFront** |
| Firewall da instância | NACL | **Security Group** |
| Bloquear IP em toda a subnet | Security Group | **NACL** |
| Segredos com rotação automática | Parameter Store | **Secrets Manager** |
| Detecção de ameaças automática | Inspector | **GuardDuty** |
| Vulnerabilidades em EC2 | GuardDuty | **Inspector** |
| Dados sensíveis no S3 | GuardDuty | **Macie** |
| Conformidade AWS (documentos ISO/SOC) | Config | **Artifact** |
| Conformidade dos meus recursos | Artifact | **Config** |
| Inventário de chamadas de API | CloudWatch | **CloudTrail** |
| Métricas e logs de performance | CloudTrail | **CloudWatch** |
| Containers sem gerenciar servidores | ECS com EC2 | **ECS/EKS com Fargate** |
| Usar LLM sem treinar modelo | SageMaker | **Bedrock** |
| Treinar modelo ML próprio | Bedrock | **SageMaker** |
| Migrar servidor para EC2 | DMS | **Application Migration Service** |
| Migrar banco de dados | MGN | **DMS** |
| Orquestrar fluxo entre serviços | SQS | **Step Functions** |
| Login de usuários em app web | IAM | **Cognito** |
| DR com failover rápido (minutos) | AWS Backup | **Elastic Disaster Recovery** |
| Verificar limites de serviço | Config | **Service Quotas** |
| Revisar arquitetura contra pilares | Trusted Advisor | **Well-Architected Tool** |
| Enviar email em escala | SNS | **SES** |
| Central de atendimento telefônico | Chime | **Amazon Connect** |
