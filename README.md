# Dynamic_MCP
MCP + Dynamic Tool Catalog + Orchestrator


# MCP with a Dynamically Changing List of Thousands of Tools — Systems Design Approach

**Author:** Olejar Damir

This document describes a general systems design setup for using **MCP** with **AWS**. You do not necessarily need to connect to Kubernetes or anything beyond the point where the **Orchestrator** finishes the AI decision phase.

The main focus of this document is on **Sections 4, 5, and 6**.

---

## Table of Contents

- [Overview](#overview)
- [MCP Data](#mcp-data)
  - [Required Tool Metadata](#required-tool-metadata)
- [The Core Problem](#the-core-problem)
- [Best Practical Choices for Tool Filtering](#best-practical-choices-for-tool-filtering)
  - [1. Rule-Based Classifier](#1-rule-based-classifier)
  - [2. Keyword / Tag Matcher](#2-keyword--tag-matcher)
  - [3. BM25 Lexical Ranker](#3-bm25-lexical-ranker)
  - [4. Embedding-Based Semantic Classifier / Retriever](#4-embedding-based-semantic-classifier--retriever)
  - [5. Small Intent Classifier](#5-small-intent-classifier)
  - [6. T5 Classifier / Ranker, FLAN-T5](#6-t5-classifier--ranker-flan-t5)
  - [7. Cross-Encoder Reranker](#7-cross-encoder-reranker)
  - [8. Main LLM as Classifier](#8-main-llm-as-classifier)
- [Best Current and Most Functional Solution](#best-current-and-most-functional-solution)
- [Designing an AI Tool-Execution Architecture with AWS, MCP, and Kubernetes](#designing-an-ai-tool-execution-architecture-with-aws-mcp-and-kubernetes)
  - [1. Entry and Routing](#1-entry-and-routing)
  - [2. API Management](#2-api-management)
  - [3. Regional Load Balancing](#3-regional-load-balancing)
  - [4. The Orchestrator API](#4-the-orchestrator-api)
  - [5. Getting the Available Tools Through MCP](#5-getting-the-available-tools-through-mcp)
  - [6. Filtering the Tool List](#6-filtering-the-tool-list)
  - [7. Sending the Filtered Tools to the LLM](#7-sending-the-filtered-tools-to-the-llm)
  - [8. LLM Output Is Not Trusted Automatically](#8-llm-output-is-not-trusted-automatically)
  - [9. Execution Paths](#9-execution-paths)
  - [10. Kubernetes Execution](#10-kubernetes-execution)
  - [11. Preventing Async Mix-Ups and Losses](#11-preventing-async-mix-ups-and-losses)
  - [12. Returning the Result](#12-returning-the-result)
- [Final Architecture Summary](#final-architecture-summary)
- [Final Thought](#final-thought)

---

## Overview

The problem being solved here is the best approach to handling a **dynamic list of tools** that **MCP** would provide to the **Orchestrator**.

There are two major concerns:

1. **How to represent each tool well enough** so that both the orchestrator and the LLM can use it safely and effectively.
2. **How to filter thousands of possible tools down to a very small set** before sending them to the LLM, so the system remains accurate, fast, and cost-effective.

---

## MCP Data

To solve the problem of a dynamic MCP tool list, each tool should contain rich metadata.

## Required Tool Metadata

### 1. Tool Name / ID

- stable machine name
- unique tool identifier
- optional human-friendly title for display

**Purpose:**  
This is the primary identity of the tool. It is what the orchestrator, MCP, and backend systems use to refer to the tool reliably.

---

### 2. Function Call Signature

- function call name
- parameter names
- parameter order if relevant
- parameter types
- required vs optional parameters
- allowed values / enums if relevant
- default values if relevant

**Purpose:**  
This defines exactly how the tool is called. It must be machine-readable, not just plain text.

---

### 3. Input Schema

- full structured schema for all inputs
- validation rules
- min/max limits if relevant
- accepted formats
- nested object structure if relevant

**Purpose:**  
This allows the orchestrator to validate the LLM output safely before execution.

---

### 4. Output Schema

- expected return type
- expected structure of returned data
- success response format
- error response format if standardized

**Purpose:**  
This helps the orchestrator and downstream systems understand what the tool returns.

---

### 5. General Description

- what the tool does
- what problem it solves
- when it should be used
- when it should not be used

**Purpose:**  
This is one of the most important fields for the LLM. It helps the model understand tool intent and choose correctly.

---

### 6. Usage Examples

- example input
- example output
- example user intent that matches this tool

**Purpose:**  
This improves tool selection quality, especially when tool names are unclear.

---

### 7. Availability / Enabled State

- active
- disabled
- degraded
- maintenance
- temporarily unavailable

**Purpose:**  
Since the tool list is dynamic, the orchestrator must know whether the tool is currently usable.

---

### 8. Permissions / Audience

- who can use it
- allowed user roles
- allowed tenants
- allowed workflows
- environment restrictions if relevant

**Purpose:**  
This ensures the tool is only exposed and executed where allowed.

---

### 9. Category / Tags / Classification Metadata

- business domain
- category
- tags
- workflow type
- input type
- output type

**Purpose:**  
This allows fast filtering before sending tools to the LLM.

---

### 10. Safety / Side-Effect Hints

- read-only?
- destructive?
- idempotent?
- external side effects?
- writes data?
- calls third-party systems?

**Purpose:**  
This helps policy filtering and reduces dangerous or unintended execution.

---

### 11. Version

- tool version
- schema version
- API version if relevant

**Purpose:**  
This prevents mismatches when tools evolve over time.

---

### 12. Execution Hints

- synchronous or asynchronous
- expected timeout
- heavy/light job
- preferred backend class
- expected runtime profile
- resource sensitivity if relevant

**Purpose:**  
This helps the orchestrator decide how the tool should be executed.

---

### 13. Backend Mapping Hints

- target backend type
- service / worker / Kubernetes job class
- execution route if relevant

**Purpose:**  
This helps the orchestrator map a logical tool to the correct execution backend.

---

### 14. Error Contract

- common failure modes
- structured error codes
- retryable or not retryable
- user-facing vs internal errors
- timeout behavior

**Purpose:**  
This makes runtime handling safer and more predictable.

---

### 15. Fallback Strategy

- what to do if tool is unavailable
- what to do if execution fails
- fallback tool if one exists
- retry rule if allowed
- safe default response if no fallback exists

**Purpose:**  
This is critical for a dynamic system. Even if fallback behavior is mainly controlled by the orchestrator, MCP tool metadata should still provide guidance.

---

### 16. Health / Status Metadata

- current health state
- last health check
- degraded reason if relevant
- dependency issue if relevant

**Purpose:**  
This is useful when the tool is technically registered but currently unhealthy.

---

### 17. Ownership / Source Metadata

- owning team or service
- source system
- registry source
- environment: dev / test / prod

**Purpose:**  
This helps governance and debugging in large systems.

---

### 18. Cost / Quota Metadata

- expensive or cheap
- quota-limited or not
- rate-limited or not

**Purpose:**  
This helps the orchestrator avoid wasteful or blocked execution paths.

---

### 19. Audit / Observability Metadata

- logging level required
- traceable request support
- audit sensitivity

**Purpose:**  
This helps with monitoring, compliance, and debugging.

---

### 20. Deprecation / Lifecycle Metadata

- active
- deprecated
- scheduled for removal
- replacement tool if any

**Purpose:**  
This prevents the orchestrator and LLM from preferring tools that should no longer be used.

---

### Optional Internal Fields

If use is internal, I would also add:

### 21. Pseudocode with or without code snippets

### 22. Any core logic or mathematical formulas

---

A useful extension of this design is to use **AI** to help populate and maintain this metadata. A separate agent could read API documents or source code, prepare the tool metadata, and update a database that MCP uses for retrieval.

This implies the need for a **registry update agent** that keeps tool tables synchronized with dynamic changes. If there is more than one tool table, there may also need to be a **meta-routing layer** that decides which table to query first. That is a separate design problem and branches off from this document.

---

## The Core Problem

The second, and biggest, problem is filtering the list returned by MCP so that the system can reach a clear intention while making the **least expensive LLM call possible** with a reduced tool set.

So the central question becomes:

> What is the best approach to narrow down this list to a minimum number of MCP tools?

There are many ways to solve this. Some are good, and some are not. This is where classical machine learning becomes useful. Depending on allowed latency and hardware constraints, you need to choose the best approach.

At its core, this is a **text filtering and classification problem**. The classification method is flexible, but the more dynamic the tool space becomes, the more reasons there are to fail, and therefore the lower the precision and recall can become.

The strongest full pipeline is usually:

- **rules**
- **BM25**
- **embeddings**
- **reranker**
- **final LLM selection or classification**

A useful property of this design is that you can **stop early** whenever you already have an acceptably small result set or token count. You do not always need to execute the full sequence.

---

## Best Practical Choices for Tool Filtering

## 1. Rule-Based Classifier

Uses metadata and backend logic such as permissions, workflow, tags, availability, safety hints, and input type.

### Pros

- fastest
- cheapest
- deterministic
- best for hard constraints like auth, role, tenant, enabled/disabled, destructive vs read-only

### Cons

- does not understand fuzzy language well
- needs good metadata and maintenance
- cannot do semantic matching by itself
- may require more rules as more dynamic tools are added

### Best use

Always use this as **stage 1**, before any ML model. The MCP specification already provides structured fields like name, description, `inputSchema`, and tool annotations that support this kind of filtering.

---

## 2. Keyword / Tag Matcher

Simple text matching over tool names, descriptions, tags, and curated keywords.

### Pros

- very cheap
- easy to debug
- good when user wording overlaps with tool wording

### Cons

- weak for paraphrases and vague requests
- misses semantic similarity
- sensitive to naming quality

### Best use

Good as a light stage after rule filtering, especially when the tool catalog is well tagged. BM25-style lexical ranking is a strong and cheap baseline in heterogeneous retrieval settings.

---

## 3. BM25 Lexical Ranker

A search-style lexical ranker over tool “documents” built from name, title, description, tags, and examples.

### Pros

- strong cheap baseline
- scales well
- better than naive keyword matching
- easy to implement in Lucene / OpenSearch / Elasticsearch

### Cons

- still lexical, not truly semantic
- misses intent when wording differs a lot
- needs decent text fields

### Best use

Very good as a **stage-2 narrowing step**, reducing hundreds or thousands of tools down to a few dozen. Research and common information retrieval practice support BM25 as a strong first-pass retriever.

---

## 4. Embedding-Based Semantic Classifier / Retriever

Embeds the user request and the tool descriptions, then finds the closest tools in vector space.

### Pros

- handles paraphrases well
- good semantic recall
- scales well with ANN indexes such as HNSW and Faiss
- much cheaper than using the full LLM over the whole tool list

### Cons

- can return tools that are semantically close but still wrong
- needs vector infrastructure
- usually better for retrieval than final precision

### Best use

Best middle layer when wording is messy and tool count is large. HNSW and Faiss are standard methods for making this fast, and E5-family embeddings are a strong open option with size tradeoffs.

---

## 5. Small Intent Classifier

A compact classifier that predicts category, workflow, or tool family from the request.

Examples:

- intent classifier
- multi-label classifier
- domain classifier

### Pros

- cheap at runtime
- good if the tool space is organized by domains or workflows
- easy to use as a gate before deeper ranking

### Cons

- needs labeled training data
- can become stale as tools evolve
- usually predicts groups better than exact tools

### Best use

Good when you first want to shrink thousands of tools into one business area, such as **documents**, **billing**, or **media**, before finer ranking. This works best as a narrowing layer rather than the final selector.

---

## 6. T5 Classifier / Ranker, FLAN-T5

Treats tool selection as text-to-text: input request plus candidate tool text, output relevance label or score.

### Pros

- flexible
- can do classification, ranking, or shortlist generation
- good when more nuanced relevance is needed than embeddings alone

### Cons

- heavier than simple classifiers
- usually slower than embeddings
- needs tuning or fine-tuning for best results

### Best use

Strong as a **stage-3 reranker or classifier** after cheaper filtering. T5 is well suited to text-in/text-out ranking and classification tasks, but not ideal as the only filtering layer.

---

## 7. Cross-Encoder Reranker

Scores each request-tool pair directly.

### Pros

- highest precision among the smaller models
- excellent for reranking a shortlist
- better than bi-encoder embeddings when candidates are already reduced

### Cons

- more expensive than embeddings
- too slow for scoring thousands of tools directly
- time complexity is `O(number of candidates)`

### Best use

Best as the **last ML narrowing step** on the top 20–50 candidates, before the main LLM sees only 5–10 tools. Sentence-Transformers documentation and related work consistently position cross-encoders this way.

---

## 8. Main LLM as Classifier

Send the request and many tool definitions directly to the main LLM and ask it to choose.

### Pros

- simple to prototype
- strong language understanding
- no extra classifier infrastructure

### Cons

- most expensive
- highest latency
- more confusion when the list is large
- harder to make predictable

### Best use

Only for the **final choice from a very small shortlist**, not for first-pass filtering over a large dynamic MCP catalog. Multi-stage narrowing is the better design for reducing both cost and error rate.

---

## Best Current and Most Functional Solution

As of now, the strongest and most practical modern solution is to replace T5-style middle classification with a **staged retrieval-and-reranking pipeline** built around modern embeddings and a reranker.

In practice, the best production approach is:

1. **rule-based filtering first**
2. **lexical narrowing with BM25 if needed**
3. **semantic retrieval using a modern embedding model** such as E5 or BGE with an ANN index such as HNSW or Faiss
4. **cross-encoder reranking** over the reduced candidate set
5. **final LLM decision only if still needed**

This is currently the best balance of:

- cost
- latency
- scalability
- accuracy

Embeddings handle paraphrases and large dynamic catalogs well, while cross-encoders provide much better final precision than embeddings alone.

A full LLM should **not** be used to filter a very large dynamic MCP list directly, because it is slower, more expensive, and less predictable.

So the most up-to-date recommendation is:

> **rules + BM25 + embeddings + cross-encoder reranker + optional final LLM**

The pipeline should also be able to **stop early** as soon as the candidate list is already small enough for a cheap and clear final decision.

---

# Designing an AI Tool-Execution Architecture with AWS, MCP, and Kubernetes

When people first sketch an AI-driven execution system, the idea often sounds simple: a user sends a request, the AI decides what to do, Kubernetes runs the right container, and the result comes back.

At a high level, that idea is valid. But to make it production-ready, the design needs clear separation between:

- routing
- orchestration
- tool discovery
- model decision-making
- validation
- execution

This section walks through a practical architecture using:

- Route 53
- CloudFront
- API Gateway
- ALB
- Orchestrator
- MCP
- LLM
- SQS
- Kubernetes

---

## 1. Entry and Routing

The flow starts at the user interface.

A user sends a request from the UI. From there, the request goes into the routing layer.

- **Route 53** can direct the user to the region with the lowest network latency.
- **CloudFront** can route the user through the closest edge location and then forward the request to the configured origin region.

This layer is about getting the request into the system efficiently and globally.

---

## 2. API Management

After routing, the request goes to **API Gateway**.

API Gateway acts as the managed API front door. Its role is not simply to pass traffic through. It can:

- authenticate users
- validate and filter requests
- apply rate limits
- enforce policies
- route requests to the correct backend integration
- optionally transform requests and responses

This gives you a controlled and governable entry point before the request reaches the core backend.

---

## 3. Regional Load Balancing

From API Gateway, the request can be forwarded to an **Application Load Balancer (ALB)**.

The ALB acts as the smart traffic router inside the target region. It receives the HTTP request and forwards it to healthy backend targets such as:

- EC2 instances
- containers
- pods
- IP targets

At this point, the request is still just a normal API call. No AI decision has happened yet.

---

## 4. The Orchestrator API

The ALB forwards the request to the **Orchestrator API**.

This is the central brain of the backend flow. The orchestrator:

- receives the request
- checks permissions
- creates a request ID
- asks for available tools
- filters the tool list
- sends the reduced tool list and user request to the LLM
- validates the LLM output
- decides what backend should actually run the task

This component is important because it separates business control from model behavior. The LLM should not directly talk to infrastructure or freely execute actions. The orchestrator remains in control of the process.

---

## 5. Getting the Available Tools Through MCP

The orchestrator then calls **MCP**.

Its question is simple:

> What tools are currently available for this job, user, or workflow?

MCP may expose tools directly, or it may fetch them from a dynamic tool provider or tool registry.

The returned tool list should contain metadata such as:

- tool name
- description
- input schema

That detail matters. A tool should not be represented only by a technical name like `x_y(s: str)`. The model needs meaning, so tools should carry human-readable descriptions and structured input definitions.

---

## 6. Filtering the Tool List

Once MCP returns the available tools, the orchestrator filters them.

This is one of the most important parts of the design. If the backend has hundreds or thousands of tools, you should never send all of them to the LLM.

The orchestrator should reduce the list using backend logic such as:

- permissions
- workflow rules
- current availability
- category or tag filtering

If the remaining set is still too large, you can add optional classifier-based or AI-based narrowing.

The goal is simple:

> The LLM should only see the small set of tools that are relevant, allowed, and currently usable for this request.

---

## 7. Sending the Filtered Tools to the LLM

After filtering, the orchestrator sends the reduced tool list together with the user request data to the LLM.

At this stage, the LLM is acting as a **planner** or **selector**. It does not execute anything. It only chooses:

- which tool should be used
- what parameters should be passed

That is a key architectural principle:

> The model decides, but the backend controls.

---

## 8. LLM Output Is Not Trusted Automatically

The LLM returns its recommendation to the orchestrator: which tool to run and with what parameters.

But this output should never be treated as automatically safe or correct.

Before execution, the orchestrator performs validation and policy checks.

This validation includes questions such as:

- Is the tool currently enabled?
- Is this tool allowed for this user?
- Is this tool allowed in this workflow?
- Are the parameters valid according to schema?
- Are the values within limits?

This is **not** a tool-health check. It is a safety, permissions, and correctness check.

If validation fails, the system should not execute the tool. It can:

- reject the request
- ask the LLM to try again under tighter constraints
- fall back to a safer default path

---

## 9. Execution Paths

If validation passes, the orchestrator sends the approved execution request to the selected backend.

From here, execution can follow two main patterns.

### Synchronous Execution

In the direct path, the orchestrator calls the execution backend directly. That backend may be:

- a normal service
- a job runner
- Kubernetes

In this mode, the user waits for the result and receives it in the same request cycle.

### Asynchronous Execution

In the asynchronous path, the orchestrator places the work onto a queue such as **SQS**. A **Worker** or **Dispatcher** reads from that queue and submits the job to Kubernetes.

This path is useful for heavier or longer-running workloads.

In async mode, the user typically gets a request ID first, and the result is fetched later.

---

## 10. Kubernetes Execution

If Kubernetes is used, it provides the runtime execution layer.

Modern Kubernetes terminology uses:

- **control plane**
- **worker nodes**

The control plane schedules the workload, and a worker node runs the container.

The orchestrator should not expose raw Kubernetes concepts to the LLM. The model should choose from business tools, not from:

- pods
- nodes
- container images

Infrastructure mapping should remain a backend responsibility.

That keeps the AI layer abstracted from cluster-level operations.

---

## 11. Preventing Async Mix-Ups and Losses

A common concern with asynchronous systems is whether jobs can get mixed up or lost.

This is where standard distributed-system patterns matter.

A reliable async design uses:

- unique request IDs
- durable queues
- persistent job state
- ownership checks
- retries
- idempotency

**SQS** is a common AWS choice for this.

In other words, asynchronous execution is not just “send it later.” It needs controlled job tracking and message durability so each result is tied back to the correct user and request.

---

## 12. Returning the Result

After execution finishes, the result is returned to the orchestrator.

The orchestrator then returns either:

- the final result
- the current job status

That means the orchestrator remains the consistent control point from beginning to end:

- it receives the request
- manages tool discovery
- controls what the model sees
- validates the model’s choice
- triggers execution
- returns the result

---

## Final Architecture Summary

The full flow looks like this:

```text
UI → Route 53 / CloudFront → API Gateway → ALB → Orchestrator → MCP → Orchestrator → LLM → Orchestrator validation → Execution backend → Orchestrator → User
````

And for asynchronous Kubernetes workloads, the execution part becomes:

```text
Orchestrator → SQS → Worker/Dispatcher → Kubernetes Job
```

---

## Final Thought

The most important design rule in this architecture is that the LLM should **not directly control infrastructure**.

The model should choose from approved tools. The orchestrator should remain the gatekeeper. Kubernetes should execute approved workloads. And validation should stand between model output and real execution.

That separation is what turns a rough AI idea into a production-grade system.

```

