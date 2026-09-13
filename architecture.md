# Architecture

**Type:** client-server

The system implements a client-server architecture where a Rust-based backend exposes both a CLI and an HTTP API, while a React frontend delivers the interactive documentation browser. Core processing follows a deterministic pipeline that ingests repositories, scans files, builds dependency graphs, indexes symbols, and leverages an LLM with RAG to generate structured wiki content. Results are cached and exported as static sites or served dynamically via the backend.

## Component Diagram

```mermaid
graph TD
  root[Root] --> cli[CLI]
  root --> server[Server]
  root --> frontend[Frontend]
  root --> github_actions[GitHub Actions]
  cli --> ingest[Ingest]
  cli --> scanner[Scanner]
  cli --> graph[Graph]
  cli --> cache[Cache]
  cli --> llm[LLM]
  cli --> rag[RAG]
  cli --> index[Index]
  cli --> analyzer[Analyzer]
  cli --> export[Export]
  server --> ingest
  server --> scanner
  server --> graph
  server --> cache
  server --> llm
  server --> rag
  server --> analyzer
  server --> export
  frontend --> server
  analyzer --> llm
  analyzer --> rag
  analyzer --> index
  analyzer --> graph
  analyzer --> cache
  index --> graph
  index --> cache
  ingest --> scanner
  scanner --> core[Core]
  graph --> core
  cache --> core
  llm --> core
  rag --> core
  index --> core
  analyzer --> core
  export --> core
```

## Components

### frontend

React-based SPA providing the interactive wiki browser, chat interface, and settings modal.

Files: [`frontend/package.json`](modules/frontend), [`frontend/tsconfig.json`](modules/frontend), [`frontend/vite.config.ts`](modules/frontend), [`frontend/src/App.tsx`](modules/frontend), [`frontend/index.html`](modules/frontend), [`frontend/package-lock.json`](modules/frontend), [`frontend/src/components/MermaidDiagram.tsx`](modules/frontend), [`frontend/src/components/SettingsModal.tsx`](modules/frontend), [`frontend/src/components/WikiContent.tsx`](modules/frontend), [`frontend/src/components/WikiSidebar.tsx`](modules/frontend), [`frontend/src/index.css`](modules/frontend), [`frontend/src/lib/api.ts`](modules/frontend), [`frontend/src/main.tsx`](modules/frontend), [`frontend/src/pages/ChatView.tsx`](modules/frontend), [`frontend/src/pages/Home.tsx`](modules/frontend), [`frontend/src/pages/WikiView.tsx`](modules/frontend), [`frontend/src/stores/wiki.ts`](modules/frontend), [`frontend/src/vite-env.d.ts`](modules/frontend)

### server

Axum-based HTTP service exposing REST/WebSocket endpoints for scanning, chatting, and wiki retrieval.

Files: [`crates/server/Cargo.toml`](modules/server), [`crates/server/src/lib.rs`](modules/server), [`crates/server/src/models.rs`](modules/server), [`crates/server/src/routers/chat.rs`](modules/server), [`crates/server/src/routers/mod.rs`](modules/server), [`crates/server/src/routers/scan.rs`](modules/server), [`crates/server/src/routers/wiki.rs`](modules/server)

### export

Generates static wiki output in Markdown, HTML, and JSON formats with cross-linking support.

Files: [`crates/export/Cargo.toml`](modules/export), [`crates/export/src/html.rs`](modules/export), [`crates/export/src/json_export.rs`](modules/export), [`crates/export/src/lib.rs`](modules/export), [`crates/export/src/markdown.rs`](modules/export), [`crates/export/src/site.rs`](modules/export)

### root

Project root containing configuration, metadata, licensing, and environment templates.

Files: [`.env.example`](modules/root), [`Cargo.toml`](modules/root), [`README.md`](modules/root), [`.gitignore`](modules/root), [`LICENSE`](modules/root), [`README_CN.md`](modules/root)

### index

Extracts code symbols, computes complexity metrics, and resolves language-specific imports.

Files: [`crates/index/Cargo.toml`](modules/index), [`crates/index/src/extract.rs`](modules/index), [`crates/index/src/flow.rs`](modules/index), [`crates/index/src/lib.rs`](modules/index), [`crates/index/src/resolve.rs`](modules/index)

### core

Shared foundation providing configuration parsing, common data models, and utility functions.

Files: [`crates/core/Cargo.toml`](modules/core), [`crates/core/src/config.rs`](modules/core), [`crates/core/src/lib.rs`](modules/core), [`crates/core/src/models.rs`](modules/core)

### ingest

Handles repository acquisition by cloning local directories or remote Git URLs securely.

Files: [`crates/ingest/Cargo.toml`](modules/ingest), [`crates/ingest/src/github.rs`](modules/ingest), [`crates/ingest/src/lib.rs`](modules/ingest), [`crates/ingest/src/local.rs`](modules/ingest)

### llm

Abstraction layer for interacting with external LLM providers, managing prompts and chat messages.

Files: [`crates/llm/Cargo.toml`](modules/llm), [`crates/llm/src/client.rs`](modules/llm), [`crates/llm/src/lib.rs`](modules/llm), [`crates/llm/src/prompts.rs`](modules/llm)

### scanner

Performs filesystem traversal while respecting ignore rules and filtering sensitive files.

Files: [`crates/scanner/Cargo.toml`](modules/scanner), [`crates/scanner/src/ignore_rules.rs`](modules/scanner), [`crates/scanner/src/lib.rs`](modules/scanner), [`crates/scanner/src/scan.rs`](modules/scanner)

### .github

Automated CI/CD workflows for continuous integration and package publishing.

Files: [`.github/workflows/ci.yml`](modules/.github), [`.github/workflows/publish.yml`](modules/.github)

### analyzer

Orchestrates the LLM-driven analysis phase by combining indexed data with RAG context.

Files: [`crates/analyzer/Cargo.toml`](modules/analyzer), [`crates/analyzer/src/lib.rs`](modules/analyzer)

### cache

SQLite-backed storage for caching LLM responses, content hashes, and incremental state.

Files: [`crates/cache/Cargo.toml`](modules/cache), [`crates/cache/src/lib.rs`](modules/cache)

### cli

Command-line interface entry point handling user commands, argument parsing, and orchestration.

Files: [`crates/cli/Cargo.toml`](modules/cli), [`crates/cli/src/main.rs`](modules/cli)

### graph

Constructs dependency graphs from imports and ranks files using PageRank algorithms.

Files: [`crates/graph/Cargo.toml`](modules/graph), [`crates/graph/src/lib.rs`](modules/graph)

### rag

Implements Retrieval-Augmented Generation chunking, fingerprinting, and context retrieval.

Files: [`crates/rag/Cargo.toml`](modules/rag), [`crates/rag/src/lib.rs`](modules/rag)

## Sequence Diagram

```mermaid
sequenceDiagram
  participant U as User
  participant C as CLI
  participant S as Server
  participant I as Ingest
  participant Sc as Scanner
  participant G as Graph
  participant Id as Index
  participant A as Analyzer
  participant L as LLM
  participant Ca as Cache
  participant E as Export
  participant F as Frontend
  U->>C: trigger scan
  C->>S: start serve/scan
  S->>I: clone repository
  I-->>S: return project path
  S->>Sc: scan directory
  Sc-->>S: return file list
  S->>G: build dependency graph
  G-->>S: return ranked files
  S->>Id: extract symbols & imports
  Id-->>S: return index data
  S->>A: analyze module
  A->>Ca: check cache
  Ca-->>A: hit/miss
  alt cache miss
    A->>L: request analysis with RAG context
    L-->>A: return generated wiki content
    A->>Ca: store result
  end
  A-->>S: return analyzed content
  S->>E: generate final wiki
  E-->>S: return formatted output
  S-->>F: serve wiki pages
  F-->>U: display documentation
```

## Data Flow

Data flows from repository ingestion through a multi-stage analysis pipeline: scanning identifies source files, graphing maps dependencies, and indexing extracts symbols. The analyzer then queries the LLM using retrieved context chunks, caches the responses, and finally exports the structured markdown or HTML wiki. The server streams this output to the frontend for interactive browsing and chat.
