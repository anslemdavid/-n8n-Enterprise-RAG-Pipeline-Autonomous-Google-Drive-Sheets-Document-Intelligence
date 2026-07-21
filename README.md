🚀 n8n Enterprise RAG Pipeline: Autonomous Google Drive & Sheets Document IntelligenceAn enterprise-grade, event-driven Retrieval-Augmented Generation (RAG) engine built in n8n. Automatically monitors Google Drive and Google Sheets, routes and extracts multi-format unstructured data, generates dense vector embeddings via Hugging Face, persists them in Supabase (pgvector), and powers a conversational LLaMA 3.3 AI Agent via OpenRouter.🏛️ Architectural BlueprintCode-Snippetgraph TD
    subgraph Triggers [Event Sources]
        GD[Google Drive Trigger<br/><i>Monitors PDFs & Spreadsheets</i>]
        GS[Google Sheets Trigger<br/><i>Monitors Spreadsheet Updates</i>]
    end

    subgraph Routing & Extraction [Ingestion Engine]
        GD & GS --> Switch{Route by File Type}
        Switch -->|PDF| PDFExt[Extract from PDF]
        Switch -->|Spreadsheet| XlsExt[Extract from Excel]
    end

    subgraph Vector Pipeline [Embeddings & Storage]
        PDFExt & XlsExt --> Loader[Default Data Loader]
        Loader --> HF[Hugging Face Inference<br/><code>all-MiniLM-L6-v2</code>]
        HF --> Supabase[(Supabase Vector Store<br/><code>pgvector</code>)]
    end

    subgraph Cognitive Layer [AI Agent & Memory]
        User((User Query)) --> Agent[AI Agent]
        Agent --> OpenRouter[OpenRouter LLM<br/><code>meta-llama/llama-3.3-70b-instruct</code>]
        Agent --> Memory[Postgres Chat Memory]
        Agent -.->|Semantic Search| Supabase
    end
📂 Repository StructurePlaintext├── n8n-workflow-rag-document-agent.json   ← Complete n8n workflow template
└── README.md                              ← Architectural overview & deployment guide
⚡ Core Capabilities & FeaturesReal-Time Event Monitoring: Instantly ingests new or modified assets from designated Google Drive directories and active Google Sheets.Dynamic MIME-Type Routing: Intelligently branches execution paths based on file signatures, routing PDFs and spreadsheets to dedicated parsing engines.Vector Embeddings Generation: Leverages the high-performance sentence-transformers/all-MiniLM-L6-v2 model via Hugging Face Inference API (producing optimal 384-dimensional vectors).Persistent Vector Search: Integrates directly with Supabase and pgvector for lightning-fast cosine similarity retrieval and semantic chunk searching.Context-Aware Conversational AI: Backed by Meta's LLaMA 3.3 70B Instruct model via OpenRouter, paired with persistent Postgres chat memory for multi-turn contextual reasoning.🛠️ Complete Node Specification MatrixNode NameCategoryPurpose & Key ConfigurationGoogle Drive TriggerTriggerMonitors target folder ID for fileCreated and fileUpdated events.Google Sheets TriggerTriggerTracks row updates and structural modifications across target sheets.Route by Flow TypeFlow ControlEvaluates MIME types (application/pdf vs. spreadsheets) to direct data streams.Extract from PDFData TransformationParses raw binary PDF streams into clean, processable textual chunks.Extract from ExcelData TransformationParses multi-sheet workbooks while preserving tabular structure and indices.Hugging Face InferenceAI / MLComputes 384-dimensional dense vectors using sentence-transformers/all-MiniLM-L6-v2.Supabase Vector StoreDatabaseManages vector indexing, distance metrics, and similarity retrieval queries.AI AgentLangChain CoreOrchestrates tool usage, context synthesis, and response generation.OpenRouter Chat ModelAI / LLMExecutes meta-llama/llama-3.3-70b-instruct:free for elite natural language output.Postgres Chat MemoryMemoryPersists session history to allow seamless, context-aware dialogues.🗄️ Database Schema Setup (Supabase / PostgreSQL)Run the following SQL migration script inside your Supabase SQL Editor to initialize the required tables and vector extensions:SQL-- Enable the pgvector extension
create extension if not exists vector;

-- Create the document chunks storage table
create table if not exists public.documents (
    id bigserial primary key,
    content text,
    metadata jsonb,
    embedding vector(384)
);

-- Create a high-performance HNSW index for fast semantic similarity searching
create index on public.documents using hnsw (embedding vector_cosine_ops);

-- Create match function for vector similarity searches
create or replace function match_documents (
  query_embedding vector(384),
  match_threshold float,
  match_count int
)
returns table (
  id bigint,
  content text,
  metadata jsonb,
  similarity float
)
language sql stable
as $$
  select
    documents.id,
    documents.content,
    documents.metadata,
    1 - (documents.embedding <=> query_embedding) as similarity
  from documents
  where 1 - (documents.embedding <=> query_embedding) > match_threshold
  order by documents.embedding <=> query_embedding
  limit match_count;
$$;
🚀 Step-by-Step Deployment Guide1. Import the WorkflowDownload the n8n-workflow-rag-document-agent.json file from this repository.Open your self-hosted or cloud n8n dashboard.Click on Workflows -> Import from File and select the JSON file.2. Configure Credentials in n8nSet up the following credential profiles within your n8n instance:Google Drive / Sheets OAuth2 API: Grant read/write access to your designated workspace folders.Hugging Face API: Add your API token for inference access.OpenRouter API: Input your OpenRouter bearer token.Supabase / Postgres: Provide your database connection URI and service role keys.3. Initialize & ActivateVerify that your vector dimensions match (384).Toggle the workflow switch to Active to begin live monitoring of your Google Drive directory.💡 System Prompt for AI AgentPlaintextYou are an elite AI agent specialized in processing and summarizing enterprise documents. Your task is to read PDF files and Excel spreadsheets from the connected Google Drive folder, extract their contents, and generate clear, concise summaries. Always structure your output in a way that is easy to understand, highlighting key information, tables, or data points when relevant. Do not include unnecessary details, and do not guess when information is missing or unclear — instead, politely indicate that the content could not be fully interpreted. Keep your tone professional yet approachable, suitable for business or academic contexts.
📌 References & Documentationn8n DocumentationHugging Face Models APISupabase Vector Database & pgvectorOpenRouter AI Models🌟 License
