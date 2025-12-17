# n8n Supabase Postgres RAG Chatbot Workflow

Production-ready n8n workflow for building an AI chatbot with RAG (Retrieval-Augmented Generation), conversation memory, and document indexing using Supabase vector store and PostgreSQL.

![Workflow Screenshot](Screenshot.png)

## What's Included

- `supabase-vector-postgres-memory-chatbot.json` - Complete workflow with document indexing, vector search, and chat memory

## Prerequisites

- N8N instance
- Supabase account and project
- OpenAI API key

## Setup

1. **Create Supabase tables** - Run this SQL in Supabase SQL Editor:
```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Create documents table
CREATE TABLE documents (
  id BIGSERIAL PRIMARY KEY,
  content TEXT NOT NULL,
  metadata JSONB,
  embedding VECTOR(1536),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create conversation history table
CREATE TABLE conversation_history (
  id BIGSERIAL PRIMARY KEY,
  session_id TEXT NOT NULL,
  user_id TEXT,
  role TEXT NOT NULL CHECK (role IN ('user', 'assistant', 'system')),
  content TEXT NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Create indexes
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops) WITH (lists = 100);
CREATE INDEX ON conversation_history(session_id, created_at DESC);
```

2. **Import workflow** into N8N: `supabase-vector-postgres-memory-chatbot.json`

3. **Configure credentials in N8N:**
   - Supabase URL and Service Role Key
   - OpenAI API key

4. **Configure workflow nodes:**
   - Set Supabase table names (documents, conversation_history)
   - Configure OpenAI embedding model (text-embedding-small)
   - Configure chat model (gpt-4o-mini)

## Usage

**Document indexing:** Upload documents through the workflow to index them in Supabase

**Chatbot with memory:** Send messages with session_id to maintain conversation context
```json
{
  "message": "Your question here"
}
```

The chatbot will:
- Search relevant documents using vector similarity
- Retrieve past conversation history for the session
- Generate context-aware responses
- Store the conversation in PostgreSQL

## Features

- **RAG Architecture**: Combines vector search with LLM for accurate, context-aware responses
- **Persistent Memory**: Maintains conversation history across sessions using PostgreSQL
- **Document Indexing**: Upload and index documents for semantic search
- **Vector Search**: Leverages Supabase pgvector for efficient similarity search
- **Session Management**: Support for multiple concurrent user sessions
- **Flexible Integration**: Easy to extend and customize for your use case

## Repository

GitHub: [https://github.com/yennares/n8n-supabase-postgres-rag-chatbot-workflow](https://github.com/yennares/n8n-supabase-postgres-rag-chatbot-workflow)

## License

This project is free and open for anyone to use, modify, and distribute.