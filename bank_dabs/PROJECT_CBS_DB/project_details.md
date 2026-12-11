```mermaid
flowchart TD
    A["SQL Server"] --> B["Fivetran CDC"];
    B --> C["AWS MSK Kafka"];
    C --> D["PySpark Streaming"];
    D --> E["Bronze Layer"];
    E --> F["Silver Layer"];
    F --> G["Gold Layer"];
    G --> H["Unity Catalog"];
    H --> I["Unity Catalog Tools"];
    J["Banking Documents"] --> K["Chunking and Embeddings"];
    K --> L["Databricks AI Search"];
    L --> M["RAG"];
    I --> N["LangGraph Agent"];
    M --> N;
    N --> O["Pydantic"];
    N --> Q["MLflow"];
    O --> P["FastAPI and Model Serving"];
    P --> R["Banking AI Assistant"];
``` so the shut important kettle et low serkment bagged in stmods dhango dragon Zero State Raster Raster nice carmod shut lifetime opportunities, runabag

## 2. Source Database

**Source System:** On-Premises Microsoft SQL Server

**Database:** on_prem

**Schema:** dbo

Source tables:

| Table | Description |
|---|---|
| customers | Customer master information |
| accounts | Customer account details |
| transactions | Banking transaction information |

The source system represents an operational Core Banking System (CBS).

## 3. Data Ingestion Strategy

- Initial full load of existing source data.
- Incremental ingestion using Change Data Capture (CDC).
- Capture INSERT, UPDATE and DELETE operations.
- Use Fivetran for automated data ingestion.
- Deliver change events to AWS MSK Kafka, subject to connector compatibility.
- Consume Kafka events using Databricks Structured Streaming.
- Handle schema changes, duplicate events and late-arriving data.

## 4. Kafka Topics

Proposed Kafka topics:

| Topic | Purpose |
|---|---|
| cbs.customers | Customer CDC events |
| cbs.accounts | Account CDC events |
| cbs.transactions | Transaction CDC events |

Kafka concepts to implement:

- Producers and consumers
- Topics and partitions
- Consumer groups
- Offsets
- Message keys
- JSON serialization
- Checkpointing
- Error handling
- Dead-letter queues

## 5. Medallion Architecture

### Bronze Layer

- Ingest raw Kafka CDC events.
- Preserve original JSON payloads.
- Capture ingestion timestamps.
- Preserve Kafka metadata.
- Store data in Delta tables.

### CDC Apply Layer

- Process INSERT, UPDATE and DELETE events.
- Handle duplicate records.
- Implement Delta MERGE.
- Explore AUTO CDC.
- Handle out-of-order events.
- Implement SCD Type 1 and Type 2.

### Silver Layer

- Flatten nested JSON.
- Apply data quality rules.
- Standardize data types.
- Validate business rules.
- Maintain clean customer, account and transaction tables.

### Gold Layer

- Customer 360.
- Account balance summaries.
- Daily transaction aggregations.
- Customer transaction history.
- High-value transaction analysis.
- Business-ready datasets for AI agents.

## 6. Generative AI and RAG

Build a banking knowledge assistant using structured and unstructured data.

### Document Processing

- Banking policy documents.
- Loan eligibility documents.
- Account opening guidelines.
- Transaction policies.
- Frequently asked questions.

### RAG Pipeline

1. Document ingestion.
2. Text extraction.
3. Text preprocessing.
4. Document chunking.
5. Embedding generation.
6. Vector indexing.
7. Similarity and hybrid search.
8. Context retrieval.
9. LLM response generation.
10. Source citations and evaluation.

### Technologies

- OpenAI SDK
- Hugging Face
- LangChain
- Databricks Foundation Model APIs
- Databricks AI Search
- FAISS
- Embedding models
- Reranking
- RAGAS

## 7. Agentic AI

Develop intelligent banking agents that can access both structured banking data and unstructured banking documents.

### Agent Components

- LLM
- Prompt engineering
- Tool calling
- Unity Catalog functions
- LangGraph
- State management
- Conversation memory
- Structured outputs
- Human-in-the-loop
- MCP
- Multi-agent orchestration

### Python Engineering

- Python dictionaries and nested JSON.
- Pydantic data validation.
- Async and await.
- Asyncio and concurrent execution.
- HTTPX and REST APIs.
- Modular Python pipelines.
- Exception handling.
- Logging and testing.

## 8. Business Use Cases

### Use Case 1: Customer 360 Assistant

Retrieve customer information, accounts and transaction history.

### Use Case 2: Account Balance Assistant

Retrieve current account balances using governed SQL tools.

### Use Case 3: Banking Policy Assistant

Answer questions from banking documents using RAG.

### Use Case 4: Transaction Risk Assistant

Identify and summarize potentially suspicious transactions for human review.

### Use Case 5: Loan Eligibility Assistant

Combine customer information with banking policy documents to explain potential loan eligibility.

### Use Case 6: Supervisor Agent

Route user questions to appropriate specialized agents and combine their responses.

## 9. Evaluation and Deployment

### Evaluation

- MLflow tracing.
- Prompt and response evaluation.
- Retrieval relevance.
- Answer correctness.
- Faithfulness and groundedness.
- Hallucination detection.
- Latency monitoring.
- Token consumption.
- RAGAS evaluation.

### Deployment

- Databricks Model Serving.
- FastAPI.
- Pydantic request and response models.
- Uvicorn.
- Streamlit chatbot interface.
- Pytest.
- Application logging and monitoring.

## 10. Security and Governance

- Unity Catalog.
- Catalogs, schemas and tables.
- Role-based access control.
- Data lineage.
- Personally identifiable information protection.
- Data masking.
- AWS IAM.
- Secret management.
- Governed AI tools.
- Prompt injection protection.
- Customer-level authorization.
- Synthetic banking data for development.

## 11. CI/CD

### Version Control

- Git
- GitHub
- Feature branches
- Pull requests
- Code reviews

### Deployment Automation

- GitHub Actions.
- Databricks Asset Bundles.
- Environment-specific configuration.
- Development, test and production targets.
- Automated testing.
- Databricks job deployment.
- AI application deployment.

## 12. Pending Design Validation

- Verify Fivetran SQL Server connectivity.
- Verify Fivetran CDC requirements.
- Verify Fivetran-to-Kafka destination compatibility.
- Verify Fivetran free-tier eligibility.
- Verify AWS MSK pricing.
- Verify Databricks compute and AI feature availability.
- Finalize Kafka event schema.
- Finalize CDC processing strategy.
- Finalize LLM and embedding models.
- Finalize deployment architecture.

Do not provision paid infrastructure until costs are verified.

## 13. Learning and Interview Preparation

**Target:** February 2027 interview readiness.

**Daily study duration:** 90 minutes.

- 60 minutes: Main project implementation.
- 20 minutes: Python, PySpark or AI interview use case.
- 10 minutes: Documentation and GitHub commits.

Learning will be entirely project-based.

Supporting concepts such as Pydantic, Asyncio, FastAPI, LLMs, RAG and Agentic AI will be taught during implementation.

IITM coursework is temporarily paused.

## 14. Current Project Status

- [x] Finalize Option B architecture.
- [x] Create GitHub repository.
- [x] Create SQL Server source tables.
- [x] Insert sample banking data.
- [x] Recreate project architecture documentation.
- [ ] Configure Fivetran.
- [ ] Validate CDC ingestion.
- [ ] Configure AWS MSK Kafka.
- [ ] Implement Databricks streaming.
- [ ] Implement Bronze layer.
- [ ] Implement Silver layer.
- [ ] Implement Gold layer.
- [ ] Implement LLM use cases.
- [ ] Implement RAG.
- [ ] Implement Agentic AI.
- [ ] Implement FastAPI.
- [ ] Implement MLflow evaluation.
- [ ] Implement CI/CD.
- [ ] Complete interview preparation.
