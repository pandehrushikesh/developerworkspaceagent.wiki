# 🧠 📘 **Wiki Page 1 — Architecture Overview**

---

# 🧠 ProjectLens — Architecture Overview

## 📌 Purpose

ProjectLens is designed as a **host-agnostic, evidence-driven code analysis agent** that:

* retrieves relevant code using tools
* evaluates evidence quality
* maintains session context
* produces grounded responses

The system emphasizes:

> **bounded execution, deterministic behavior, and evidence-based reasoning**

---

# 🧭 High-Level Architecture

ProjectLens is structured into **two primary dimensions**:

---

## 🔹 1. Inner Architecture (Reasoning Engine)

Responsible for:

* orchestration
* tool execution
* evidence evaluation
* session memory
* reasoning loop

👉 This is the **core intelligence layer**

---

## 🔹 2. Outer Architecture (Host Layer)

Responsible for:

* console interface (current)
* future API / UI integration
* configuration and dependency wiring

👉 This layer is intentionally **decoupled from the reasoning engine**

---

# 🧩 Layered Architecture Model

```text
Experience Layer (Console / API / UI)
        |
Application Layer (future boundary)
        |
Reasoning Engine (Orchestrator + Policies)
        |
Capability Layer (Tools)
        |
Memory & State Layer (Session Memory)
        |
Infrastructure Layer (LLM, Semantic Search, Filesystem)
```

---

## 🧠 Layer Responsibilities

---

### 🖥️ Experience Layer

* Handles user interaction (CLI currently)
* Passes prompts to the engine
* Displays results

👉 No business logic or reasoning

---

### 🧩 Application Layer *(Planned)*

* Thin boundary between host and engine
* Coordinates requests and responses
* Enables future API / UI integration

---

### 🧠 Reasoning Engine

Core of the system.

Responsible for:

* coordinating execution loop
* deciding when to call tools
* handling clarification
* enforcing bounded execution
* managing reasoning flow

👉 Implemented primarily via `AgentOrchestrator`

---

### 🔧 Capability Layer (Tools)

Tools provide **controlled access to data**.

Examples:

* `list_files` → workspace structure
* `read_file` → file content
* `search_files` → hybrid retrieval (keyword + semantic)

Characteristics:

* bounded execution
* no reasoning
* deterministic behavior

👉 Tools expose capabilities, not decisions

---

### 💾 Memory & State Layer

Responsible for:

* maintaining session context
* summarizing retrieved evidence
* tracking visited files
* preserving continuity across prompts

👉 Implemented via `RuleBasedSessionSummarizer`

---

### ⚙️ Infrastructure Layer

Provides external integrations:

* LLM client (OpenAI)
* semantic search service
* filesystem access

👉 Fully replaceable without affecting core logic

---

# 🔄 Execution Flow

```text
User Prompt
     ↓
Prompt Clarifier (if needed)
     ↓
Agent Orchestrator
     ↓
Model (LLM)
     ↓
Tool Selection (optional)
     ↓
Tool Execution (search / read / list)
     ↓
Evidence Evaluation
     ↓
Session Memory Update
     ↓
Refined Context
     ↓
Final Answer
```

---

## 🧠 Key Flow Characteristics

* iterative and bounded
* tool-driven (no direct data access by model)
* evidence-first (no assumptions without retrieval)
* context-aware (session memory influences decisions)

---

# ⚖️ Core Design Principles

---

## 1. Evidence Over Assumption

* All responses are grounded in retrieved data
* No direct guessing without evidence

---

## 2. Bounded Execution

* limited iterations
* limited results
* controlled memory growth

👉 Prevents runaway reasoning and cost explosion

---

## 3. Deterministic Control

* orchestrator enforces execution rules
* tools behave predictably
* fallback mode available without AI

---

## 4. Separation of Concerns

* reasoning ≠ data access
* tools ≠ decision-making
* infrastructure ≠ orchestration

---

## 5. Host Agnosticism

* core engine is independent of UI/API
* system can be reused across:

  * console
  * API
  * desktop UI
  * web UI

---

# 🧠 Architectural Characteristics

---

## ✅ Extensible

* new tools can be added easily
* new retrieval strategies can be introduced

---

## ✅ Replaceable

* LLM provider can be swapped
* semantic search implementation can change

---

## ✅ Observable (Future Direction)

* execution steps can be traced
* tool calls can be logged

---

## ⚠️ Current Constraints

* tool outputs are text-based (not structured)
* some policies are embedded within components
* semantic search is selective (not full indexing)

---

# 🧠 One-Line Definition

> ProjectLens is a host-agnostic reasoning engine that orchestrates LLM-guided exploration of a codebase through bounded tool execution and evidence-driven context building.

---

# 💬 Closing Thought

ProjectLens is not designed to “understand everything.”

It is designed to:

* **retrieve the right information**
* **evaluate its relevance**
* **build a grounded response within constraints**

---
