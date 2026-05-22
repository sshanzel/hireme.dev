# RAG Pipeline Options for Career Coach

## Your Goal

Build a RAG pipeline where users can ask questions like "tell me about the time I've shown
ownership" and get answers grounded in their own stories and experiences.

## Source Data (Already Exists)

- **story** table - Canonical/polished narratives with `content`, `title`, `tags`
- **experience** table - Work/project/education background with descriptions
- **storyIndex** table - Already scaffolded for chunks + vectors (currently TEXT
  placeholder)

---

## RAG Fundamentals

A RAG pipeline has 3 core phases:

### 1. Indexing (Offline/Batch)

```
Source Documents → Chunking → Embedding → Vector Store
```

- **Chunking**: Split documents into meaningful segments
- **Embedding**: Convert text chunks to vectors (arrays of numbers)
- **Storage**: Store vectors for similarity search

### 2. Retrieval (Query Time)

```
User Query → Embed Query → Vector Similarity Search → Top-K Chunks
```

### 3. Generation (Query Time)

```
Top-K Chunks + User Query → LLM → Grounded Answer
```

---

## Option 1: pgvector (PostgreSQL Extension)

**Keep everything in your existing database.**

### Pros

- No additional infrastructure
- Transactional consistency with your data
- Simple deployment (you already have PostgreSQL)
- Good enough for thousands of documents

### Cons

- Not as optimized as dedicated vector DBs for very large scale
- Need to enable pgvector extension

### What You'd Do

1. Enable pgvector: `CREATE EXTENSION vector;`
2. Update storyIndex schema to use `vector(1536)` type (for OpenAI embeddings)
3. Create embeddings using OpenAI's `text-embedding-3-small` or `text-embedding-ada-002`
4. Query with cosine similarity: `ORDER BY embedding <=> query_vector LIMIT 5`

### Drizzle ORM Support

```typescript
import {vector} from 'drizzle-orm/pg-core';

// In your schema
vector: vector('vector', {dimensions: 1536});
```

---

## Option 2: External Vector Database

**Dedicated vector stores like Pinecone, Weaviate, Qdrant, Chroma.**

### Pros

- Purpose-built for vector search
- Better performance at large scale
- Advanced filtering and metadata support
- Managed options available (Pinecone)

### Cons

- Additional service to manage
- Data sync complexity (keep vectors in sync with PostgreSQL)
- Extra cost

### Options

| Service  | Self-hosted | Managed | Notes                    |
| -------- | ----------- | ------- | ------------------------ |
| Pinecone | No          | Yes     | Easiest managed option   |
| Qdrant   | Yes         | Yes     | Good balance, Rust-based |
| Weaviate | Yes         | Yes     | GraphQL API, modules     |
| Chroma   | Yes         | No      | Python-native, simple    |

---

## Option 3: Hybrid Approach

**pgvector for storage + external service for embedding.**

This is often the practical middle ground:

- Store vectors in pgvector (no extra infra)
- Use OpenAI or Cohere for embedding generation
- Use a framework like LangChain or LlamaIndex to orchestrate

---

## Recommended Learning Path

Since you want to understand the fundamentals:

### Step 1: Manual Embedding + Search (No Framework)

Build it yourself to understand each piece:

```typescript
// 1. Generate embedding
const embedding = await openai.embeddings.create({
  model: 'text-embedding-3-small',
  input: chunk,
});

// 2. Store in pgvector
await db.insert(storyIndex).values({
  storyId,
  chunk,
  vector: embedding.data[0].embedding,
});

// 3. Similarity search
const results = await db.execute(sql`
SELECT chunk, 1 - (vector <=> ${queryVector}) as similarity
FROM story_index
WHERE user_id = ${userId}
ORDER BY vector <=> ${queryVector}
LIMIT 5
`);

// 4. Generate answer
const answer = await openai.chat.completions.create({
  model: 'gpt-4o-mini',
  messages: [
    {role: 'system', content: 'Answer based on these excerpts: ' + chunks},
    {role: 'user', content: userQuery},
  ],
});
```

### Step 2: Add Chunking Strategy

Experiment with different approaches:

- **Fixed size**: Split every N characters
- **Semantic**: Split by paragraphs/sections
- **Overlapping windows**: Include context from adjacent chunks

### Step 3: Add Metadata Filtering

Filter by tags before vector search:

```sql
WHERE tags @> ARRAY['ownership']
ORDER BY vector <=> query_vector
```

### Step 4: Consider Frameworks (Optional)

Once you understand the basics, frameworks can help:

- **LangChain.js** - Full-featured, lots of integrations
- **LlamaIndex** - Document-focused, good for RAG
- **Vercel AI SDK** - Lightweight, React-friendly

---

## Implementation Checklist

### Database Setup

- [ ] Enable pgvector extension in PostgreSQL
- [ ] Update storyIndex schema: change `vector` from TEXT to `vector(1536)`
- [ ] Add index for faster similarity search

### Indexing Pipeline

- [ ] Create service to chunk story content
- [ ] Create service to generate embeddings (OpenAI)
- [ ] Create bin command to index existing stories
- [ ] Add hook to re-index when story is updated

### Query Pipeline

- [ ] Create search service with similarity query
- [ ] Create prompt template for grounded generation
- [ ] Create API endpoint or WebSocket message type for queries

### Data Flow

```
story table → chunk → embed → storyIndex
↓
user query → embed → similarity search → top chunks → LLM → answer
```

---

## Key Decisions to Make

1. **Embedding Model**: `text-embedding-3-small` (cheaper, good quality) vs
   `text-embedding-3-large` (better quality, more expensive)

2. **Chunk Size**: 500-1000 tokens is typical, but stories might work better as whole units
   given their narrative nature

3. **Vector Dimensions**: 1536 (ada-002, 3-small) or 3072 (3-large)

4. **Similarity Metric**: Cosine similarity (most common for text)

5. **Top-K**: How many chunks to retrieve (usually 3-5)

---

---

## Your Chosen Approach

Based on our discussion:

- **Vector Store**: pgvector (keep everything in PostgreSQL)
- **Learning Style**: Fully manual (build from scratch, no frameworks)
- **Data Strategy**: Canonicalized experiences + canonicalized stories, both with metadata

### Two-Level Index Structure

```
┌─────────────────────────────────────────────────────┐
│ EXPERIENCE INDEX                                     │
│ ─────────────────                                    │
│ Canonicalized summary of the overall experience      │
│ Metadata: title, company, dates, skills              │
│ Answers: "What was my role at daily.dev?"           │
└─────────────────────────────────────────────────────┘
│
▼
┌─────────────────────────────────────────────────────┐
│ STORY INDEX                                          │
│ ───────────                                          │
│ Specific episodes/achievements (canonicalized)       │
│ Metadata: experienceId, title, company, dates, tags  │
│ Answers: "Tell me about times I showed ownership"   │
└─────────────────────────────────────────────────────┘
```

### New Schema Consideration

You may want to add a `canonicalDescription` field to experiences, or create a separate
table similar to how `story` relates to `storyRaw`.

---

## Next Steps (In Order)

1. **Enable pgvector** in your PostgreSQL database
2. **Update storyIndex schema** to use proper vector type
3. **Decide on experience canonicalization** - new field or new table?
4. **Build embedding service** - manual OpenAI calls
5. **Build indexing pipeline** - chunk + embed + store
6. **Build search service** - embed query + similarity search
7. **Build generation service** - prompt with retrieved chunks
8. **Create API endpoint** for career coach queries
