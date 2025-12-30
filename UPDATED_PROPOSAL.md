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
![architecture](./architecture.png)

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

## 11. Comparison with Existing Solutions

Our approach differs from existing tools like the [Ethereum Code Reviewer (ECR)](https://github.com/protocol-security/ethereum-code-reviewer) in several key architectural decisions:

| Aspect | ECR | Our Proposal |
|--------|-----|--------------|
| **Code Chunking** | Text-based splitting | **AST-based tree-sitter** — keeps functions intact, +4-5% Recall improvement [13] |
| **Retrieval Architecture** | Single embedding collection with doc lookup | **Dual-collection** (spec + client) with configurable balance |
| **Query Strategy** | Direct code → LLM analysis | **Dual-query generation** — spec-focused + client-focused queries from same PR |
| **Ranking** | Basic similarity search | **Importance scoring (1-10)** + quota-based allocation + RRF fusion |
| **Spec-Client Mapping** | Documentation context only | **Direct function mapping** — link Geth functions to specific spec sections |
| **Architecture** | Single LLM pass with multi-judge voting | **Multi-agent system** — specialized Query Coordinator, Retrieval Orchestrator, Auditor Agent |
| **Reranking** | None | **Cross-encoder** (MS-MARCO) for precision boost [7] |
| **Distance Handling** | First-match wins | **Minimum distance tracking** — keeps best score across queries |

### Key Differentiators

1. **Semantic Code Understanding**: Tree-sitter AST parsing ensures we never split mid-function, producing semantically coherent chunks that lead to better embeddings and more accurate retrieval. This is the same approach used by Cursor, Windsurf, Aider, and GitHub Copilot [12].

2. **Balanced Context Retrieval**: Our dual-query + RRF fusion approach ensures audits include both "what the spec says" AND "how the client implements it" — critical for compliance checking rather than just vulnerability detection.

3. **Intelligent Query Prioritization**: Not all compliance queries are equal. Our importance scoring (8-10 for security-critical, 1-4 for general context) allocates retrieval quota proportionally, ensuring critical areas get thorough coverage.

4. **Explainable Traceability**: Direct spec-to-client function mapping provides clear audit trails with file paths, line numbers, and code snippets — making findings actionable for reviewers.

5. **Research-Backed Design**: Every major design choice is backed by peer-reviewed research (14 citations), not just empirical tuning.

---

## 12. Quality Benchmarks Compliance

This section details how our proposal addresses each quality benchmark from the requirements.

### Technical Viability

| Requirement | How We Address It |
|-------------|-------------------|
| Effective approach | Multi-agent RAG with proven techniques: RRF fusion [1], tree-sitter chunking [12-14], cross-encoder reranking [7] |
| Research backing | 14 academic references from top venues (SIGIR, arXiv) |
| Industry validation | Tree-sitter used by Cursor, Copilot, Aider; RRF used in production search systems |

### Scalability & Maintenance

| Requirement | How We Address It |
|-------------|-------------------|
| Frequent spec changes | Continuous parsing pipeline with incremental updates (Phase 1) |
| Multiple client codebases | Modular parser design — add new clients by implementing language grammar (113+ tree-sitter grammars available) |
| Large-scale audits | Batch processing mode, configurable chunk sizes, async retrieval, structured JSON output |
| Future expansion | Section 9 details clear path for Prysm, Lighthouse, Nethermind, Besu, Lodestar, Nimbus |

### Security & Reliability

| Requirement | How We Address It |
|-------------|-------------------|
| Safe data handling | All processing local (no external API calls for sensitive code), ChromaDB stores embeddings only |
| Minimize false positives | Cross-encoder reranking improves precision; Phase 6 dedicated to FP rate analysis; prompt tuning based on evaluation |
| Minimize false negatives | Dual-query ensures both spec and client perspectives; per-query grouping prevents exclusion of compliance areas; importance scoring prioritizes critical checks |
| Reproducibility | Deterministic chunking via AST; configurable parameters; version-controlled prompts |

### Team Capacity

| Requirement | How We Address It |
|-------------|-------------------|
| LLM expertise | Diego Flores: MSc CS (AI), 3+ years AI R&D, RAG architecture lead |
| Blockchain experience | Gian Marco Alarcon: 4+ years (Ethereum, Starknet, ICP, Stacks) |
| Proven delivery | Published tools: scaffold-stylus, icp-coder, stacks-builder |
| Collaboration | Phased timeline with EF checkpoints (Phase 0 kickoff, Phase 6 evaluation review) |

---

## 13. References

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
