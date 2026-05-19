# IA, ML e Analytics
> Domínio 3 — Tecnologia e Serviços (**34% total**)  
> Relacionados: [Armazenamento](04-armazenamento.md) · [Banco de Dados](05-banco-de-dados.md) · [Computação](02-computacao.md)

---

## IA Pronta para Uso *(sem código, API direta)*

| Serviço | Entrada | Saída | Caso de uso |
|---------|---------|-------|-------------|
| **Rekognition** | Imagem / Vídeo | Labels, faces, objetos | Moderação, segurança, biometria |
| **Textract** | Documento (PDF, imagem) | Texto estruturado | OCR avançado, formulários, tabelas |
| **Comprehend** | Texto | Sentimento, entidades, idioma | Análise de reviews, NLP |
| **Translate** | Texto | Texto traduzido | Tradução automática |
| **Transcribe** | Áudio | Texto | Legendas, call centers, assistentes |
| **Polly** | Texto | Áudio (fala) | Text-to-speech, acessibilidade |
| **Lex** | Voz / Texto | Intenção, slots | Chatbots (tecnologia do Alexa) |
| **Kendra** | Documentos corporativos | Respostas inteligentes | Busca empresarial com NLP |
| **Personalize** | Histórico do usuário | Recomendações | E-commerce, streaming |
| **Forecast** | Dados históricos | Previsão | Demanda, estoque, planejamento |

---

## ML e IA Generativa

| Serviço | Público-alvo | O que faz |
|---------|-------------|-----------|
| **SageMaker** | Cientistas de dados / ML Engineers | Criar, treinar e implantar modelos de ML |
| **SageMaker JumpStart** | Iniciantes em ML | Implanta modelos pré-treinados com poucos cliques |
| **Bedrock** | Desenvolvedores | Acesso a Foundation Models (FM) de terceiros via API |
| **Q Developer** | Desenvolvedores | Assistente de código com IA generativa |
| **Q Business** | Empresas | Chat empresarial com IA sobre seus próprios dados |

> **Bedrock vs SageMaker:** Bedrock = usar modelos prontos (OpenAI, Anthropic, etc.). SageMaker = treinar seus próprios modelos.

---

## Analytics — Pipeline de Dados

```
Dados brutos → Ingestão → Processamento → Armazenamento → Análise → Visualização
                 ↓              ↓               ↓            ↓           ↓
            Kinesis/Glue   Glue/EMR         S3/Redshift   Athena    QuickSight
```

### Ingestão

| Serviço | Tipo | Descrição |
|---------|------|-----------|
| **Kinesis Data Streams** | Streaming em tempo real | Ingestão de terabytes de dados de streaming |
| **Kinesis Data Firehose** | Streaming → destino | Entrega automática para S3, Redshift, OpenSearch |
| **Glue** | ETL serverless | Extrai, transforma e carrega dados; tem Data Catalog |

### Processamento e Armazenamento

| Serviço | Descrição |
|---------|-----------|
| **EMR** (Elastic MapReduce) | Clusters Spark/Hadoop para big data |
| **S3** | Data lake — armazena dados brutos e processados |
| **Redshift** | Data warehouse para OLAP (veja [Banco de Dados](05-banco-de-dados.md)) |

### Consulta e Visualização

| Serviço | Descrição |
|---------|-----------|
| **Athena** | Query SQL diretamente no S3 (serverless, paga por query) |
| **QuickSight** | BI e dashboards interativos (serverless) |
| **OpenSearch Service** | Busca e análise de logs em tempo real |

> **Athena** = sem infra, query S3 com SQL. Ideal para consultas ad hoc.  
> **Redshift** = otimizado para queries complexas em grandes volumes estruturados.

---

## Casos de Uso Típicos no Exame

| Cenário | Serviço |
|---------|---------|
| Detectar faces em imagens | Rekognition |
| Extrair texto de formulários escaneados | Textract |
| Criar chatbot de atendimento | Lex |
| Traduzir documentos em escala | Translate |
| Converter ligações de call center em texto | Transcribe |
| Analisar sentimento de avaliações | Comprehend |
| Treinar modelo de ML personalizado | SageMaker |
| Usar IA generativa via API sem treinar modelo | Bedrock |
| Analisar dados de streaming em tempo real | Kinesis |
| Consultar arquivos CSV no S3 com SQL | Athena |
| Criar dashboards de BI | QuickSight |
| ETL de dados em lote | Glue |
