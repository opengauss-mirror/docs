---
description: This document introduces the openGauss oGMemory feature documentation, covering availability, feature overview, and other content.
keywords: [openGauss, oGMemory feature documentation, feature description, availability, feature overview]
---

# oGMemory Feature Documentation

<!-- md-trans-meta sourceCommit=unknown translatedAt=2026-12-15T09:39:27.215Z pushedAt=2026-12-17T02:55:20.805Z nl=2 -->

## Availability

This feature has been available since openGauss 7.0.0-RC3.

## Introduction

oGMemory is a persistent memory and context lifecycle management system for AI agents. By extracting, classifying, storing, indexing, retrieving, compressing, and archiving session contexts, the system provides agents with cross-session, controllable, and traceable long-term memory capabilities.

oGMemory is deployed as an independent service. It supports integration with Claude Code, OpenCode, OpenClaw, and other AI agents through agent plug-ins, MCP, HTTP REST API, and Python API, and can use openGauss as its backend for persistent storage and vector retrieval.

## Customer Benefits

- **Cross-session long-term memory**: Persistently stores user preferences, entity information, historical events, processing experience, and task states, enabling agents to recall relevant information in new sessions.
- **Complete context lifecycle management**: Provides unified management of incremental context writes, memory extraction, state compression, session archiving, and end-of-session update, reducing token consumption in long sessions.
- **Improved memory quality**: Reduces invalid, duplicate, and conflicting memories through two-stage extraction, typed schemas, and differentiated write strategies.
- **Improved retrieval effectiveness**: Supports vector retrieval, optional BM25 hybrid retrieval, and L0/L1/L2 layered retrieval, improving information recall in complex memory spaces.
- **Unified multi-agent integration**: Provides unified capabilities through standard MCP tools, HTTP APIs, and agent plug-ins, reducing repeated adaptation work for different agents.
- **Security and governance**: Supports multi-tenant data isolation, role permissions, write auditing, and memory source tracking, reducing the risk of unauthorized access to long-term memory.
- **Flexible deployment**: Supports source deployment and containerized deployment, and allows selection of storage backends such as AGFS or openGauss based on usage scenarios.

## Feature Description

oGMemory is provided as an independent memory service and is not a built-in database plug-in. Before use, the oGMemory service must be deployed, the large language model, Embedding model, and storage backend must be configured, and the appropriate integration method must be selected based on the agent type.

oGMemory provides the following core capabilities:

- **Context lifecycle management**: Stores incremental messages in a session through the Session Buffer, and maintains the message processing watermark, token count, and session state. The system supports rolling compression, memory extraction before compression, session archiving, and update of unprocessed messages at session end.
- **Incremental memory extraction**: Extracts only newly added messages that have not yet been processed. When the configured token threshold is reached or an explicit trigger occurs, the system first identifies continuous conversation segments with long-term value, and then generates structured candidate memories from these segments.
- **Typed memory management**: Defines memory types, field structures, storage directories, scopes, and write modes through YAML schemas. The system can select merge-update or append-write strategies based on the memory type.
- **Persistent memory storage**: Supports saving information such as user attributes, preferences, entities, behavior patterns, historical events, and problem processing records, and implements data isolation through account, user, and agent scopes.
- **Asynchronous index construction**: After memory content is written, Embeddings and directory summaries are generated asynchronously through the Outbox mechanism, and vector and keyword indexes are updated. Retry and dead-letter handling are supported when indexing fails.
- **Layered retrieval**: Uses an L0, L1, and L2 layered index structure. L0 and L1 directory nodes are used to locate the relevant memory scope. The system recursively expands directories and ultimately returns L2 leaf nodes containing specific memory content.
- **Hybrid retrieval**: Supports vector semantic retrieval and can be configured with BM25 keyword retrieval. The two types of retrieval results are fused through weighted ranking to balance semantic relevance and keyword matching capability.
- **Context assembly**: Assembles identity information, historical session archives, current session state, and current-round retrieval evidence into structured context according to the token budget, for the agent to generate the final answer.
- **Multiple integration methods**: Supports agent plug-ins such as Claude Code, OpenCode, and OpenClaw, as well as MCP, HTTP REST API, and Python API.
- **MCP integration**: Encapsulates memory query, context assembly, read, write, and delete capabilities as standard MCP tools, and provides state and memory resource access capabilities through MCP resources.
- **Reliability and security control**: Supports optimistic locking, atomic writes, asynchronous index retry, multi-tenant isolation, role permissions, and audit records, preventing memory anomalies caused by concurrent updates and unauthorized access.

## Feature Enhancement

None.

## Feature Constraints

The oGMemory feature specification constraints are as follows:

| Constraint Type | Description |
|----------|----------|
| Deployment requirements | oGMemory is deployed as an independent service. Source deployment requires Python 3.11 or later. |
| Model dependency | A usable large language model and Embedding model must be configured before use. When calling cloud models, the server must have the corresponding network access capability. |
| Storage configuration | An AGFS or SQL storage backend must be configured. When using openGauss, the database connection and vector retrieval capability must be correctly configured. |
| Identity isolation | `account_id`, `user_id`, `agent_id`, and `session_id` should remain stable to avoid memory space isolation or cross-session recall failures. |
| Integration method | The same agent instance should not enable both the oGMemory memory plug-in and MCP integration simultaneously, to avoid duplicate writes, duplicate recall, and context injection confusion. |
| MCP permissions | MCP enables read-only tools by default. Write and delete tools must be explicitly enabled on the server side. Account and user identities must come from the authentication context. |
| Index latency | Memory writes and index construction are processed asynchronously. A short delay may occur when querying immediately after a write. |

## Dependencies

- [Vector Database Feature](https://docs.opengauss.org/en/docs/latest/datavec/datavec_overview.html)
- [oGMemory Introduction](https://docs.opengauss.org/en/docs/latest/datavec/ogmem_introduction.html)
- AGFS file storage service, or a compatible openGauss/PostgreSQL SQL storage backend
- Large language model service, used for memory recognition, extraction, merge, and session state compression
- Embedding model service, used for memory vectorization and semantic retrieval
- MCP Python SDK, used to enable MCP tool and MCP resource integration
- The corresponding agent plug-in or MCP client, used to integrate oGMemory capabilities into the agent
