# Real-Time Banking Data Engineering and Agentic AI Platform

## Architecture - Option B

```mermaid
flowchart TD
    A["On-Premises SQL Server"] --> B["Fivetran CDC"]
    B --> C["AWS MSK Kafka"]
    C --> D["PySpark Structured Streaming"]

    subgraph DE["Databricks Data Engineering"]
        D --> E["Bronze Layer"]
        E --> F["Silver Layer"]
        F --> G["Gold Layer"]
        G --> H["Unity Catalog"]
    end

    subgraph RAG["RAG Pipeline"]
        J["Banking Policy Documents"] --> K["Document Chunking"]
        K --> L["Embeddings"]
        L --> M["Databricks AI Search"]
        M --> N["RAG Retrieval"]
    end

    subgraph AI["Agentic AI"]
        H --> I["Unity Catalog Tools"]
        I --> O["LangGraph Agent"]
        N --> O
        O --> P["Pydantic Structured Output"]
        O --> Q["MLflow Evaluation"]
        P --> R["FastAPI and Model Serving"]
        R --> S["Banking AI Assistant"]
    end

    T["GitHub Actions and DAB"] -.-> DE
    T -.-> AI
```