# 🧩 ProjectLens — Tool System Design

## Purpose

This page explains how ProjectLens uses tools as **capability boundaries** for code exploration.

The tool system is designed so that:

* the model can **request access** to information
* the orchestrator can **control execution**
* tools can **retrieve data safely and predictably**

The key principle is:

> **Tools provide access to evidence. They do not make reasoning decisions.**

---

# Why the Tool System Exists

Large language models are good at synthesis, but they should not be trusted to:

* access the filesystem directly
* inspect arbitrary files on their own
* invent evidence when none was retrieved

ProjectLens addresses this by forcing all data access through tools.

That means:

* the model asks for a capability
* the tool executes within limits
* the orchestrator evaluates what happens next

---

# Design Principle

## Tools are capability boundaries

Each tool represents a clearly scoped operation.

Examples:

* `list_files` → inspect workspace structure
* `read_file` → retrieve file contents
* `search_files` → retrieve candidate files using hybrid search

A tool should answer:

> “What kind of evidence can the system retrieve here?”

It should not answer:

> “What does this evidence mean?”

That second part belongs to the orchestrator and evidence policies.

---

# Core Characteristics of Tools

## 1. Deterministic

A tool should behave predictably for the same input.

Examples:

* same query → same workspace → same candidate results
* same path → same file content

This helps with:

* reproducibility
* testing
* bounded reasoning

---

## 2. Bounded

Tools must operate within explicit limits.

Examples:

* result limits
* snippet limits
* workspace-only paths
* bounded semantic retrieval

This prevents:

* runaway execution
* excessive token usage
* noisy or low-value retrieval

---

## 3. Non-Reasoning

Tools retrieve, format, and return evidence.

They do not:

* infer architecture
* decide feature ownership
* conclude how a flow works

That interpretation happens later.

---

## 4. Safe

Tools are restricted to the configured workspace.

This prevents:

* arbitrary filesystem access
* host-level drift
* unsafe reads outside the intended boundary

---

## 5. Replaceable

Tools should be swappable without affecting higher-level reasoning flow.

For example:

* keyword search can later evolve
* semantic search implementation can change
* new tools can be added

without changing the overall architecture.

---

# Tool Lifecycle in the System

```text
Model decides a capability is needed
        ↓
Orchestrator validates and executes tool call
        ↓
Tool retrieves bounded evidence
        ↓
Evidence is returned in tool output
        ↓
Orchestrator and summarizer incorporate results
```

---

# Current Tools

## `list_files`

### Purpose

Returns a bounded view of workspace structure.

### Role in reasoning flow

Useful when the system needs:

* directory awareness
* project layout understanding
* candidate paths before deeper reads

### Design note

This is a discovery tool, not a content-analysis tool.

---

## `read_file`

### Purpose

Reads text-based file content safely.

### Role in reasoning flow

Useful when the system needs:

* file-level evidence
* class/method inspection
* direct grounding from source

### Design note

This tool is one of the strongest grounding mechanisms in the system because it returns direct source evidence.

---

## `search_files`

### Purpose

Searches the workspace for relevant candidate files and snippets.

### Current approach

Hybrid retrieval:

* keyword-first
* semantic fallback when evidence is weak or the query is conceptual

### Role in reasoning flow

Useful when the system needs:

* candidate discovery
* broader code exploration
* retrieval before targeted `read_file` usage

### Design note

This tool is not a reasoning engine. It is a bounded retrieval capability that returns ranked evidence candidates.

---

# Tool Definitions and Contracts

Each tool exposes a definition that describes:

* tool name
* tool purpose
* accepted arguments

This gives the model a controlled vocabulary of available capabilities.

The benefit is that the model does not invent arbitrary operations. It can only request what the system explicitly exposes.

---

# Why This Matters

Without tool definitions, the model could drift into:

* made-up capabilities
* inconsistent action patterns
* fragile prompt-only behavior

With tool definitions, ProjectLens keeps execution grounded and explicit.

---

# Relationship Between Tools and Orchestrator

The orchestrator is the control layer.

It is responsible for:

* deciding whether tool usage should continue
* preventing duplicate calls
* enforcing bounded iterations
* passing tool results back into the reasoning loop

The tool is responsible for:

* performing one bounded operation well

So the split is:

## Tool

retrieves evidence

## Orchestrator

controls when and why retrieval happens

This separation is one of the most important architectural decisions in ProjectLens.

---

# Relationship Between Tools and Evidence Evaluation

A tool may return raw or semi-processed evidence, but it should not be the final judge of evidence quality.

That role belongs to the evidence evaluation policy.

Example:

* `search_files` retrieves keyword and semantic matches
* evidence evaluator ranks and filters them
* orchestrator decides whether the evidence is sufficient

This avoids pushing policy into the tool itself.

---

# Example: `search_files` in Practice

A user asks:

> "Find where blog creation is implemented"

Possible flow:

1. orchestrator asks model for next action
2. model calls `search_files`
3. `search_files` returns candidate files and snippets
4. evidence evaluator ranks the results
5. orchestrator may then call `read_file` on the strongest candidates
6. final answer is built from retrieved evidence

This shows that tools are **steps in reasoning**, not the reasoning itself.

---

# Adding a New Tool

When introducing a new tool, it should satisfy these questions:

## 1. Does it expose a real capability boundary?

Example:

* dependency graph lookup
* git history inspection
* symbol reference search

## 2. Is it bounded?

The tool should have explicit limits and safe scope.

## 3. Is it non-reasoning?

It should retrieve evidence, not make architectural conclusions.

## 4. Can it be described clearly to the model?

If the tool contract is vague, the model will use it poorly.

---

# Good Tool Design Heuristics

A good tool:

* has one clear purpose
* has predictable input/output behavior
* returns evidence, not opinions
* operates within safety constraints
* composes well with the orchestrator

A weak tool:

* mixes retrieval with interpretation
* returns too much unbounded data
* depends on hidden assumptions
* overlaps heavily with other tools

---

# Current Constraints

The current tool system still has a few limitations:

* tool outputs are primarily text-based
* some downstream parsing depends on output formatting
* not all evidence is represented in structured form yet

This is acceptable in the current phase, but the long-term direction is toward more structured evidence contracts.

---

# Future Direction

The next major evolution of the tool system is likely:

## Structured tool outputs

Instead of returning mainly formatted text, tools can return structured evidence such as:

* file matches
* symbols
* snippet metadata
* evidence confidence hints

That would reduce brittleness and improve downstream summarization and evaluation.

---