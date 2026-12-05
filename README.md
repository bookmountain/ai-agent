# AI Agent

AI application suite built with Spring AI: a RAG-powered relationship coach and an autonomous ReAct agent, with a Vue 3 frontend and a standalone MCP server.

**Live Demo:** https://ai-agent.bookmountain.work

<p>
  <img alt="Java 21" src="https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white" />
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-3.5-6DB33F?logo=springboot&logoColor=white" />
  <img alt="Spring AI" src="https://img.shields.io/badge/Spring_AI-1.1-6DB33F?logo=spring&logoColor=white" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-pgvector-4169E1?logo=postgresql&logoColor=white" />
  <img alt="MCP" src="https://img.shields.io/badge/MCP-server_%2B_client-black" />
  <img alt="Vue 3" src="https://img.shields.io/badge/Vue-3-42B883?logo=vuedotjs&logoColor=white" />
  <img alt="Docker" src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" />
</p>

## Applications

### AI Love Coach
Conversational assistant for relationship advice.

- Multi-turn chat with persistent conversation memory
- RAG over a curated knowledge base in PostgreSQL + pgvector
- Tool calling and MCP tool integration
- Structured report output (`LoveReport`)
- Real-time streaming over SSE

### Super Agent (OpenManus)
Autonomous agent that plans and executes multi-step tasks.

- ReAct reasoning loop with step limit and termination control
- Web search, web scraping, file I/O, resource download, terminal and PDF generation tools
- Step-by-step progress streamed to the UI, with reasoning and final answer shown separately

### Image Search MCP Server
Standalone Spring AI MCP server exposing a Pexels image-search tool over **stdio** and **SSE**.

## Architecture

### System Overview

```mermaid
flowchart LR
    client[Vue 3 Frontend] -->|SSE| api[Spring Boot Backend]
    api --> llm[Qwen / DashScope]
    api --> pg[(PostgreSQL + pgvector)]
    api --> mcp[MCP Server]
```

### AI Love Coach

```mermaid
flowchart TD
    msg[User Message] --> memory[Chat Memory]
    memory --> rag[RAG Retrieval]
    rag --> tools[Tools / MCP]
    tools --> llm[LLM]
    llm --> reply[Streamed Reply]
```

### Super Agent

```mermaid
flowchart TD
    goal[User Goal] --> think[Think]
    think -->|tool needed| act[Act: Call Tools]
    act --> observe[Observe Result]
    observe --> think
    think -->|done| answer[Final Answer]
```

## Tech Stack

| Layer | Technologies |
| --- | --- |
| AI | Spring AI 1.1 (ChatClient, Advisors, ChatMemory, Structured Output, RAG, Tool Calling, MCP), Spring AI Alibaba |
| Models | Qwen `qwen-max`, `text-embedding-v4` (DashScope, OpenAI-compatible), Ollama |
| Backend | Java 21, Spring Boot 3.5, Reactor, SseEmitter, Knife4j, Hutool, Lombok |
| Data | PostgreSQL + pgvector (HNSW, cosine), Kryo |
| Tools | Jsoup, iText, SearchAPI, Pexels |
| Frontend | Vue 3, TypeScript, Vite, Element Plus, Pinia, Vue Router, Axios |
| DevOps | Docker, Docker Compose, Nginx, GitHub Actions (self-hosted runner), Cloudflare Tunnel |

## Engineering Highlights

### Chat and Memory
- **Persistent memory**: custom `ChatMemory` implementation storing each conversation as a Kryo-serialized file, so conversations survive restarts ([`FileBasedChatMemory`](src/main/java/com/book/aiagent/chatmemory/FileBasedChatMemory.java)).
- **Custom advisors**: request/response logging advisor and a Re-Reading (Re2) advisor ([`advisor/`](src/main/java/com/book/aiagent/advisor)).
- **Structured output**: model responses mapped directly to Java records.
- **Multiple streaming styles**: `Flux<String>`, `Flux<ServerSentEvent>` and `SseEmitter` endpoints.

### RAG

**Ingestion**

```mermaid
flowchart LR
    docs[Markdown Docs] --> reader[Reader + Metadata]
    reader --> split[Splitter]
    split --> embed[Embedding]
    embed --> pg[(pgvector)]
```

**Retrieval**

```mermaid
flowchart LR
    q[Question] --> rewrite[Query Rewriter]
    rewrite --> search[Filtered Search]
    search --> aug[Query Augmenter]
    aug --> llm[LLM]
```

- **Document loading** with `MarkdownDocumentReader` and per-document `status` metadata derived from file names
- **Metadata filtering**: retrieval scoped by relationship status (top-k 3, similarity threshold 0.5)
- **Query rewriting** before retrieval (`RewriteQueryTransformer`)
- **Empty-context handling** via `ContextualQueryAugmenter` to keep answers on topic and avoid hallucination
- **Keyword enrichment** and custom token splitting
- **pgvector store** with HNSW index, cosine distance, 1024-dim embeddings, and configurable idempotent seeding
- Alternative retrieval setups: in-memory vector store, DashScope cloud knowledge base, multi-query expansion

### Tool Calling
| Tool | Purpose |
| --- | --- |
| `WebSearchTool` | Google search via SearchAPI |
| `WebScrapingTool` | Page scraping with Jsoup |
| `FileOperationTool` | Sandboxed file read / write |
| `ResourceDownloadTool` | Download files from URLs |
| `TerminalOperationTool` | Execute shell commands |
| `PDFGenerationTool` | PDF generation with iText (CJK fonts) |
| `TerminateTool` | Signal task completion |

All tools are registered centrally in [`ToolRegistration`](src/main/java/com/book/aiagent/tools/ToolRegistration.java) and covered by unit tests.

### Agent Framework
```mermaid
classDiagram
    BaseAgent <|-- ReActAgent
    ReActAgent <|-- ToolCallAgent
    ToolCallAgent <|-- OpenManus
    class BaseAgent {
      state
      maxSteps
      run()
      runStream()
    }
    class ReActAgent {
      think()
      act()
    }
    class ToolCallAgent {
      ToolCallingManager
    }
    class OpenManus {
      prompts
      tools
    }
```

- **Layered design**: state machine and step loop → ReAct think/act → tool execution → concrete agent
- **Manual tool execution**: Spring AI's internal tool execution disabled; tools run through `ToolCallingManager` for full control of history, streaming and termination
- **Streaming**: async step loop pushing results to `SseEmitter`, with timeout and cleanup handling
- **Robust termination**: final response captured from the model, internal terminate output filtered, step failures isolated, explicit `[DONE]` event

### MCP
- Standalone MCP server built with the Spring AI MCP server starter, supporting stdio and SSE transports
- MCP client integration through `ToolCallbackProvider`

## Project Structure

```
├── src/main/java/com/book/aiagent/
│   ├── LoveApp.java       AI Love Coach
│   ├── agent/             agent framework and OpenManus
│   ├── advisor/           custom advisors
│   ├── chatmemory/        file-based chat memory
│   ├── rag/               document loading, vector stores, retrieval
│   ├── tools/             tool implementations
│   ├── controller/        REST and SSE endpoints
│   └── demo/              model invocation and RAG examples
├── src/main/resources/document/   knowledge base
├── ai-image-search-mcp-server/    MCP server
├── ai-agent-frontend/             Vue 3 frontend
├── Dockerfile
└── docker-compose.yml
```

## Getting Started

### Prerequisites
- Java 21, Maven, Node.js 20+
- PostgreSQL 14+ with pgvector
- DashScope API key (or any OpenAI-compatible endpoint)
- SearchAPI key

### Run

```bash
git clone https://github.com/bookmountain/ai-agent.git
cd ai-agent

# configure src/main/resources/application-local.yaml
# (API key, datasource, search-api.api-key)
# set app.rag.pgvector.seed-on-startup: true on first run

./mvnw spring-boot:run          # http://localhost:8123/api, docs at /api/doc.html

cd ai-agent-frontend
npm install
npm run dev                     # http://localhost:3000
```

### MCP server

```bash
cd ai-image-search-mcp-server
./mvnw spring-boot:run -Dspring-boot.run.profiles=sse
```

## Deployment

Self-hosted on a home-lab VM, exposed through Cloudflare Tunnel. Details in [DEPLOYMENT.md](DEPLOYMENT.md).

```mermaid
flowchart LR
    user[Internet] --> cf[Cloudflare Tunnel]
    cf --> nginx[Nginx]
    nginx -->|/| spa[Vue SPA]
    nginx -->|/api| backend[Spring Boot]
    backend --> pg[(PostgreSQL)]
```

- Frontend and backend containers on a private Docker network; only Nginx exposed
- SSE-friendly Nginx proxy (`proxy_buffering off`)
- Production config read from environment variables

**CI/CD** ([`deploy.yml`](.github/workflows/deploy.yml)): push to `master` → self-hosted runner → `.env` generated from GitHub Secrets → `docker compose up --build -d` → `.env` removed.

## Acknowledgements

Based on the AI agent course by [Yupi / CodeFather](https://www.codefather.cn/), with independent extensions including the agent termination and streaming fixes, frontend reasoning/answer separation, configurable pgvector seeding, and the Docker / Cloudflare Tunnel / GitHub Actions deployment.
