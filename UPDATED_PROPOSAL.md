# Ethereum AI Code Reviewer - Technical Proposal

## 1. Overview

We propose a **multi-agent RAG system** that automates cross-spec compliance reviews for Ethereum clients. The system will:

1. **Parse and index** Ethereum protocol specifications (execution-specs, consensus-specs)
2. **Index client implementations** starting with Geth (go-ethereum)
3. **Analyze PRs and code** against spec requirements
4. **Generate structured reports** with flagged issues, security alerts, and suggested tests

This directly addresses the EF requirement to reduce manual effort in auditing client code against evolving specifications.

---

## 2. Technical Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                           Data Ingestion Layer                              │
├─────────────────────────────────────────────────────────────────────────────┤
│  Ethereum Specs (GitHub)          │  Client Code (GitHub)                   │
│  ├── execution-specs (.md, .py)   │  ├── go-ethereum (Geth) - Go            │
│  └── consensus-specs (.md, .py)   │  └── [Future: Prysm, Lighthouse, etc.]  │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Summarization Layer                                │
├─────────────────────────────────────────────────────────────────────────────┤
│  Summarizer Agent (Lightweight LLM)                                         │
│  ├── Spec summaries + metadata (invariants, EIP refs, preconditions)        │
│  ├── Python pseudocode from spec repos                                      │
│  └── Go function signatures + behavior from Geth                            │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                     ChromaDB Vector Storage (5 Collections)                 │
├─────────────────────────────────────────────────────────────────────────────┤
│  consensus_spec      │  Consensus specification summaries + metadata        │
│  consensus_code      │  Consensus reference code (Python pseudocode)        │
│  execution_spec      │  Execution specification summaries + metadata        │
│  execution_code      │  Execution reference code (Python pseudocode)        │
│  geth_code           │  Geth client implementation (Go) + spec mapping      │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                          Query & Retrieval Layer                            │
├─────────────────────────────────────────────────────────────────────────────┤
│  Query Coordinator Agent (Lightweight)                                      │
│  ├── Classifies PR as consensus or execution                                │
│  ├── Generates retrieval queries with importance scores (1-10)              │
│  └── Extracts relevant EIPs and compliance areas                            │
├─────────────────────────────────────────────────────────────────────────────┤
│  Retrieval Orchestrator                                                     │
│  ├── Quota-based retrieval by query importance                              │
│  ├── Minimum distance tracking across queries                               │
│  ├── Per-query grouping before merge                                        │
│  └── Optional cross-encoder reranking                                       │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                            Auditor Agent (Heavy LLM)                        │
├─────────────────────────────────────────────────────────────────────────────┤
│  Input: PR + Query Plan + Retrieved Spec/Code Context                       │
│  Output (JSON):                                                             │
│  ├── decision: approve | approve_with_comments | changes_requested          │
│  ├── risk_score: 0-10                                                       │
│  ├── confidence: 0-1                                                        │
│  ├── findings: [{severity, issue, evidence, spec_refs, files}]              │
│  ├── suggested_tests: [test descriptions]                                   │
│  └── followups: [action items]                                              │
└─────────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────────┐
│                              CI/CD Integration                              │
├─────────────────────────────────────────────────────────────────────────────┤
│  ├── CLI for local testing                                                  │
│  ├── GitHub Action for PR checks                                            │
│  └── Console/Dashboard output                                               │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 3. Key Features

### 3.1 Tree-sitter Code Chunking
We use **tree-sitter** for AST-based code chunking — the same approach used by Cursor, Windsurf, Aider, and GitHub Copilot [12]. This ensures:

- **Semantically coherent chunks**: Code is split at function/class boundaries, never mid-function
- **Complete context**: Each chunk contains a complete, syntactically valid unit of code
- **Better embeddings**: +4-5 points Recall@5 improvement over naive chunking [13]
- **Multi-language support**: 113+ language grammars (Python, Go, Rust, etc.)

| Content Type | Chunking Strategy | Chunk Size |
|--------------|-------------------|------------|
| Markdown (specs) | Heading-aware splits | ~1500 chars |
| Python (spec code) | Tree-sitter AST (functions, classes) | ~1500 chars |
| Go (Geth code) | Tree-sitter AST (functions, structs, methods) | ~1500 chars |

**Algorithm** (based on Sweep AI, adopted by LlamaIndex):
```
For each child node in AST:
  1. If current chunk too big → flush and start new chunk
  2. If child node too big → recursively chunk child
  3. Otherwise → merge child into current chunk
Post-process: merge single-line chunks with next chunk
```

### 3.2 Specification Indexing
- Continuously parse and index `ethereum/execution-specs` and `ethereum/consensus-specs`
- Extract structured metadata: EIP references, invariants, preconditions, postconditions
- **Tree-sitter Python chunking** for reference code (functions, classes kept intact)
- Heading-aware markdown chunking for prose specifications
- Python reference code translated to language-agnostic pseudocode

### 3.3 Client Code Indexing (Geth)
- Index `ethereum/go-ethereum` using **tree-sitter Go parser**
- Extract function signatures, struct definitions, and behavior summaries
- **Preserve complete functions** with package imports and type context
- Map Geth functions to corresponding spec sections
- Enable queries like: "How does Geth implement EIP-6780 SELFDESTRUCT?"

### 3.4 Intelligent Query Planning
- Classify PRs by client type (consensus vs execution)
- Generate retrieval queries with **importance scores** (1-10)
  - Score 8-10: Core spec compliance, security-critical
  - Score 5-7: Related functionality, edge cases
  - Score 1-4: General context
- Higher-importance queries receive more retrieval quota

### 3.5 Advanced Retrieval
- **Dual-Query Generation**: Generate both spec-focused queries (e.g., "What does EIP-1559 specify about base fee calculation?") and client-focused queries (e.g., "How does Geth implement base fee calculation?") from the same PR
- **Reciprocal Rank Fusion (RRF)**: Industry-standard algorithm for merging heterogeneous retrieval results [1]. Combines rankings from spec and client collections without requiring score normalization
- **Quota-based ranking**: Allocate retrieval slots proportionally to query importance
- **Minimum distance tracking**: When a snippet matches multiple queries, keep best score
- **Per-query grouping**: Ensure all compliance areas are represented
- **Spec-vs-client balancing**: Configurable ratio (default 50/50) ensures results include both spec context and client implementation details
- **Cross-encoder reranking** (optional): Second-stage precision boost using MS-MARCO trained models [7]

### 3.6 Structured Audit Output
- JSON schema for CI integration
- Severity-rated findings with evidence and spec references
- Suggested tests for identified issues
- Explainable decisions with file paths and code snippets

---

## 4. Data Sources

| Source | Repository | Content |
|--------|------------|---------|
| Execution Specs | github.com/ethereum/execution-specs | EVM, state, transactions |
| Consensus Specs | github.com/ethereum/consensus-specs | Beacon chain, validators |
| Geth Client | github.com/ethereum/go-ethereum | Reference execution client |

---

## 5. Project Timeline

### Phase 0 (Week 0-1): Kickoff
- Finalize scope with EF team
- Secure GPU infrastructure
- Confirm model choices and success metrics

### Phase 1 (Week 2-4): Specification Ingestion
- Robust chunkers for markdown and Python
- Batch ingestion for execution-specs and consensus-specs
- Quality validation and exports

### Phase 2 (Week 5-7): Geth Client Indexing
- Clone and index `ethereum/go-ethereum`
- Go AST parser for function/struct extraction
- Create `geth_code` Chroma collection
- Map Geth functions to execution spec sections

### Phase 3 (Week 8-10): Retrieval and Compliance
- Query Coordinator with importance scoring
- Retrieval Orchestrator with quota-based ranking
- Spec-to-Geth cross-referencing
- Compliance heuristics

### Phase 4 (Week 11-12): Auditor Agent
- Decision/risk schema refinement
- Suggested test generation
- Explainability fields (spec refs, Geth function refs)

### Phase 5 (Week 13-14): CI Integration
- CLI for local testing
- GitHub Action for self-hosted GPU runners
- Non-GPU fallback with smaller models

### Phase 6 (Week 15-16): Evaluation
- Precision/recall vs human reviewer baseline
- False positive rate analysis
- Prompt tuning based on results

### Phase 7 (Week 17-18): Handover
- Documentation (runbooks, ops guides)
- Model swap procedures
- Maintenance plan
- Roadmap for additional clients

---

## 6. Deliverables

1. **ChromaDB Collections** (5 total)
   - `consensus_spec` - Consensus specification summaries
   - `consensus_code` - Consensus reference code
   - `execution_spec` - Execution specification summaries
   - `execution_code` - Execution reference code
   - `geth_code` - Geth client implementation

2. **Multi-Agent System**
   - Query Coordinator with importance scoring
   - Retrieval Orchestrator with advanced ranking
   - Auditor Agent with structured JSON output

3. **Geth Integration**
   - Go AST parser
   - Spec-to-client function mapping
   - Demo: Geth vs spec compliance check

4. **CI/CD Integration**
   - CLI tool
   - GitHub Action (GPU and non-GPU paths)

5. **Documentation**
   - Setup and deployment guide
   - Model/prompt configuration
   - Guide for adding additional clients

6. **Evaluation Report**
   - Precision/recall metrics
   - False positive analysis
   - Production recommendations

---

## 7. Technical Stack

| Component | Technology |
|-----------|------------|
| LLM (Heavy) | GPT-OSS 20B or equivalent via Ollama |
| LLM (Light) | Llama 3 8B |
| Embeddings | all-MiniLM-L6-v2 |
| Reranking | cross-encoder/ms-marco-MiniLM-L-6-v2 (optional) |
| Vector DB | ChromaDB |
| Code Parsing | **tree-sitter** (Python, Go, Rust, TypeScript) |
| Markdown Parsing | Heading-aware splitter |
| CI | GitHub Actions |

---

## 8. Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `MODEL_GPT_OSS` | `gpt-oss:20b` | Heavy model for auditing |
| `MODEL_LIGHT` | `llama3:8b` | Lightweight model for coordination |
| `USE_CROSS_ENCODER` | `0` | Enable cross-encoder reranking |
| `RRF_K` | `60` | RRF fusion constant (standard value from Cormack et al.) |
| `SPEC_TO_CLIENT_RATIO` | `0.5` | Balance of spec vs client results (0.5 = 50/50) |
| `CHUNK_MAX_CHARS` | `1500` | Maximum characters per chunk (~40 lines) |
| `DRY_RUN_SAMPLE` | `1` | Run with limited files for testing |

---

## 9. Future Expansion

After initial delivery with Geth, the system can be extended to additional clients:

| Client | Language | Effort |
|--------|----------|--------|
| Prysm | Go | Low (reuse Go parser) |
| Lighthouse | Rust | Medium (new parser) |
| Nethermind | C# | Medium |
| Besu / Teku | Java | Medium |
| Lodestar | TypeScript | Medium |
| Nimbus | Nim | Medium |

---

## 10. Team

**Quantum3Labs** - AI/LLM solutions for blockchain ecosystems

**Jomluz Tech Sdn. Bhd.** - Software engineering and blockchain development

### Quantum3Labs

**Gian Marco Alarcon** - Full Stack Engineer | Blockchain Developer
- Co-founder of Quantum3Labs
- 4+ years blockchain experience (Ethereum, Starknet, ICP, Stacks)
- Creator of stacks-builder, icp-coder, scaffold-stylus

**Diego Flores** - AI Engineer | Blockchain Developer
- MSc Computer Science (AI specialization)
- 5+ years Python/JS, 3+ years AI R&D
- RAG architecture and prompt engineering lead

---

## 11. References

### Retrieval & Fusion
1. G. V. Cormack, C. L. Clarke, and S. Buettcher, "Reciprocal Rank Fusion Outperforms Condorcet and Individual Rank Learning Methods," SIGIR '09, 2009.
2. Y. Gao et al., "Retrieval-Augmented Generation for Large Language Models: A Survey," arXiv:2312.10997, 2024.
3. A. Singh et al., "Agentic Retrieval-Augmented Generation: A Survey on Agentic RAG," arXiv:2501.09136, 2025.

### Code RAG
4. Z. Z. Wang et al., "CodeRAG-Bench: Can Retrieval Augment Code Generation?," arXiv:2406.14497, 2024.
5. W. Gu et al., "What to Retrieve for Effective Retrieval-Augmented Code Generation?," arXiv:2503.20589, 2025.
6. V. Tawosi et al., "Meta-RAG on Large Codebases Using Code Summarization," arXiv:2508.02611, 2025.

### Reranking
7. S. Zhuang et al., "A Thorough Comparison of Cross-Encoders and LLMs for Reranking," arXiv:2403.10407, 2024.

### Specification Compliance
8. X. Guo et al., "Towards Formal Verification of LLM-Generated Code," arXiv:2507.13290, 2025.
9. S. Chakraborty et al., "Combining LLM Code Generation with Formal Specifications," arXiv:2410.19736, 2024.

### Decision Making
10. M. Lee et al., "PlanRAG: A Plan-then-Retrieval Augmented Generation," arXiv:2406.12430, 2024.
11. C. Jang et al., "Reliable Decision Making via Calibration Oriented RAG," arXiv:2411.08891, 2024.

### Code Chunking
12. Sweep AI, "Chunking 2M+ files a day for Code Search," https://docs.sweep.dev/blogs/chunking-2m-files, 2023. (Adopted by LlamaIndex, Cursor, Aider)
13. Y. Zhang et al., "cAST: Enhancing Code RAG with Structural Chunking via AST," arXiv:2506.15655, 2025. (+4.3 Recall@5, +5.6 Pass@1)
14. Tree-sitter, "An incremental parsing system for programming tools," https://tree-sitter.github.io/, 2024. (113+ language grammars)
