# Architecture

**Type:** client-server

The system follows a client-server architecture built on a modular Rust workspace. A React frontend communicates with an Axum-based API server, which orchestrates a deterministic data processing pipeline for codebase analysis. The same backend powers both a terminal CLI and a web interface, enabling flexible interaction patterns while sharing core libraries.

## Component Diagram

```mermaid
graph TD
  CLI[CLI] --> SERVER[Server]
  CLI --> INGEST[Ingest]
  CLI --> SCANNER[Scanner]
  INGEST --> SCANNER
  SCANNER --> GRAPH[Graph]
  GRAPH --> INDEX[Index]
  INDEX --> ANALYZER[Analyzer]
  ANALYZER --> LLM[LLM]
  ANALYZER --> CACHE[Cache]
  ANALYZER --> RAG[RAG]
  ANALYZER --> EXPORT[Export]
  CORE[Core] --> CLI
  CORE --> SERVER
  CORE --> INGEST
  CORE --> SCANNER
  CORE --> GRAPH
  CORE --> INDEX
  CORE --> ANALYZER
  CORE --> LLM
  CORE --> CACHE
  CORE --> RAG
  CORE --> EXPORT
  SERVER --> FRONTEND[Frontend]
  FRONTEND --> SERVER
  ROOT[Root] --> CLI
  ROOT --> SERVER
  GITHUB[Github] --> ROOT
```

## Components

### frontend

React-based web interface for viewing wikis, chatting, and rendering diagrams.

Files: [`frontend/package.json`](modules/frontend), [`frontend/tsconfig.json`](modules/frontend), [`frontend/vite.config.ts`](modules/frontend), [`frontend/src/App.tsx`](modules/frontend), [`frontend/index.html`](modules/frontend), [`frontend/package-lock.json`](modules/frontend), [`frontend/src/components/MermaidDiagram.tsx`](modules/frontend), [`frontend/src/components/SettingsModal.tsx`](modules/frontend), [`frontend/src/components/WikiContent.tsx`](modules/frontend), [`frontend/src/components/WikiSidebar.tsx`](modules/frontend), [`frontend/src/index.css`](modules/frontend), [`frontend/src/lib/api.ts`](modules/frontend), [`frontend/src/main.tsx`](modules/frontend), [`frontend/src/pages/ChatView.tsx`](modules/frontend), [`frontend/src/pages/Home.tsx`](modules/frontend), [`frontend/src/pages/WikiView.tsx`](modules/frontend), [`frontend/src/stores/wiki.ts`](modules/frontend), [`frontend/src/vite-env.d.ts`](modules/frontend)

### server

Axum HTTP and WebSocket server providing REST APIs and serving the static frontend.

Files: [`crates/server/Cargo.toml`](modules/server), [`crates/server/src/lib.rs`](modules/server), [`crates/server/src/models.rs`](modules/server), [`crates/server/src/routers/chat.rs`](modules/server), [`crates/server/src/routers/mod.rs`](modules/server), [`crates/server/src/routers/scan.rs`](modules/server), [`crates/server/src/routers/wiki.rs`](modules/server)

### export

Formats analyzed wiki data into HTML, JSON, or Markdown outputs.

Files: [`crates/export/Cargo.toml`](modules/export), [`crates/export/src/html.rs`](modules/export), [`crates/export/src/json_export.rs`](modules/export), [`crates/export/src/lib.rs`](modules/export), [`crates/export/src/markdown.rs`](modules/export), [`crates/export/src/site.rs`](modules/export)

### root

Project root containing workspace configuration, documentation, and environment templates.

Files: [`.env.example`](modules/root), [`Cargo.toml`](modules/root), [`README.md`](modules/root), [`.gitignore`](modules/root), [`LICENSE`](modules/root), [`README_CN.md`](modules/root)

### index

Builds symbol indexes, computes complexity metrics, and resolves cross-file imports.

Files: [`crates/index/Cargo.toml`](modules/index), [`crates/index/src/extract.rs`](modules/index), [`crates/index/src/flow.rs`](modules/index), [`crates/index/src/lib.rs`](modules/index), [`crates/index/src/resolve.rs`](modules/index)

### core

Shared configuration management, model resolution, and foundational type definitions.

Files: [`crates/core/Cargo.toml`](modules/core), [`crates/core/src/config.rs`](modules/core), [`crates/core/src/lib.rs`](modules/core), [`crates/core/src/models.rs`](modules/core)

### ingest

Handles repository cloning and URL parsing for GitHub and local filesystem sources.

Files: [`crates/ingest/Cargo.toml`](modules/ingest), [`crates/ingest/src/github.rs`](modules/ingest), [`crates/ingest/src/lib.rs`](modules/ingest), [`crates/ingest/src/local.rs`](modules/ingest)

### llm

Manages communication with external LLM providers, handling prompts, messages, and responses.

Files: [`crates/llm/Cargo.toml`](modules/llm), [`crates/llm/src/client.rs`](modules/llm), [`crates/llm/src/lib.rs`](modules/llm), [`crates/llm/src/prompts.rs`](modules/llm)

### scanner

Traverses directory trees, applies ignore patterns, and identifies target source files.

Files: [`crates/scanner/Cargo.toml`](modules/scanner), [`crates/scanner/src/ignore_rules.rs`](modules/scanner), [`crates/scanner/src/lib.rs`](modules/scanner), [`crates/scanner/src/scan.rs`](modules/scanner)

### github

CI/CD workflows for continuous integration testing and package publishing.

Files: [`.github/workflows/ci.yml`](modules/.github), [`.github/workflows/publish.yml`](modules/.github)

### analyzer

Orchestrates the analysis pipeline, tracks progress, generates overviews, and coordinates LLM requests.

Files: [`crates/analyzer/Cargo.toml`](modules/analyzer), [`crates/analyzer/src/lib.rs`](modules/analyzer)

### cache

Provides persistent SQLite-based caching for LLM results and computed metrics.

Files: [`crates/cache/Cargo.toml`](modules/cache), [`crates/cache/src/lib.rs`](modules/cache)

### cli

Command-line interface entry point that parses arguments and dispatches scan, serve, and chat commands.

Files: [`crates/cli/Cargo.toml`](modules/cli), [`crates/cli/src/main.rs`](modules/cli)

### graph

Constructs dependency graphs using PageRank ranking and maps module relationships.

Files: [`crates/graph/Cargo.toml`](modules/graph), [`crates/graph/src/lib.rs`](modules/graph)

### rag

Implements Retrieval-Augmented Generation indexing and chunking for efficient context retrieval.

Files: [`crates/rag/Cargo.toml`](modules/rag), [`crates/rag/src/lib.rs`](modules/rag)

## Sequence Diagram

```mermaid
sequenceDiagram
  participant User
  participant CLI
  participant Server
  participant Ingest
  participant Scanner
  participant Graph
  participant Index
  participant Analyzer
  participant LLM
  participant Cache
  participant Export
  User->>CLI: execute scan command
  CLI->>Server: load project context
  Server->>Ingest: clone repository
  Ingest->>Scanner: scan file tree
  Scanner->>Graph: build dependency graph
  Graph->>Index: extract symbols and resolve imports
  Index->>Analyzer: compute metrics and generate overview
  Analyzer->>LLM: send structured index for analysis
  LLM-->>Analyzer: return wiki content
  Analyzer->>Cache: persist analysis results
  Analyzer->>Export: format output
  Export-->>User: deliver wiki documentation
```

## Data Flow

Repository data flows through a deterministic pipeline starting with ingestion and file scanning. The scanner feeds filtered paths to the graph builder, which maps dependencies before the indexer extracts symbols and resolves imports. These compact summaries are passed to the analyzer, which orchestrates LLM calls using cached results and RAG context, finally delivering structured content to the exporter for final formatting.
