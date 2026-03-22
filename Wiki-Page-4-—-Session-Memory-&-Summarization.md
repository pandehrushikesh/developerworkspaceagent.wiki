# 🧠 ProjectLens — Session Memory & Summarization

## 📌 Purpose

This page explains how ProjectLens maintains **context across iterations and prompts** using:

* session memory
* evidence summarization
* bounded context construction

The goal is:

> **to retain useful knowledge without allowing unbounded growth or loss of control**

---

# 🧠 Why Session Memory Exists

Codebase exploration is inherently **multi-step**:

* a single prompt rarely yields complete understanding
* multiple files must be inspected
* intermediate findings must be preserved

Without memory, the system would:

* repeat work
* lose context between steps
* produce inconsistent answers

---

## 🎯 Core Objective

Session memory enables the system to:

* accumulate knowledge across iterations
* refine understanding progressively
* maintain continuity across follow-up prompts

---

# 🧩 Memory in the Reasoning Flow

```text id="r2c7kp"
Tool Output
     ↓
Finding Extraction
     ↓
Evidence Curation
     ↓
Summary Update
     ↓
Session Memory
     ↓
Used in Next Iteration
```

---

# 🧠 What is Stored in Memory

Session memory is not raw data.

It is a **curated representation of evidence**, including:

---

## 🔍 1. Main Flow Candidates

* files likely central to a feature or flow
* may be:

  * strong (high confidence)
  * provisional (subject to change)

---

## 📎 2. Supporting Files

* additional relevant files
* provide context but not primary flow

---

## 🧬 3. Important Symbols

* classes
* methods
* key identifiers

---

## ⚙️ 4. Observed Operations

* control flow patterns
* relationships between components
* inferred interactions (based on evidence)

---

## ⚠️ 5. Evidence Limitations

* gaps in available evidence
* areas of uncertainty
* incomplete coverage

---

## 📂 6. Visited Files

* tracks which files have already been explored
* helps avoid redundant retrieval

---

## 🕘 7. Recent Tool History

* recent actions taken by the system
* provides short-term context for reasoning

---

# ⚖️ Bounded Memory Design

One of the most important design choices:

> **Memory is intentionally limited**

---

## Why Bounded Memory?

Without limits:

* summaries grow uncontrollably
* token usage increases
* noise accumulates
* reasoning quality degrades

---

## How Memory is Bounded

Examples of constraints:

* limited number of main flow files
* limited supporting files
* capped symbols and operations
* maximum summary length

---

## Result

Memory remains:

* relevant
* concise
* usable by the model

---

# 🧠 Summarization Pipeline

The summarizer follows a structured pipeline:

---

## 1. Parsing

Tool output is analyzed to extract:

* file references
* symbols
* operations
* limitations

👉 Converts raw text into structured intermediate data

---

## 2. Curation

Extracted findings are:

* ranked
* filtered
* deduplicated
* bounded

👉 Keeps only the most relevant information

---

## 3. Rendering

The curated memory is converted into a:

* human-readable
* model-consumable
* bounded summary

---

# 🧠 Confidence Modeling

A key feature of ProjectLens is tracking **confidence levels**.

---

## Two States

### 🔹 Provisional Understanding

* based on partial evidence
* may change as more files are read

---

### 🔹 Strong Understanding

* supported by multiple sources
* consistent across evidence

---

## Why This Matters

Without confidence tracking:

* early guesses become “truth”
* incorrect assumptions propagate

With confidence tracking:

* the system remains cautious
* conclusions evolve safely

---

# 🔄 Memory Evolution Across Iterations

Memory is **incrementally updated**.

---

## Example

```text id="i4t7mf"
Iteration 1:
- Found controller → provisional

Iteration 2:
- Found service → stronger confidence

Iteration 3:
- Found DB interaction → strong understanding
```

---

## Key Property

> Memory is not replaced — it is refined.

---

# 🔍 Relationship with Tools

Tools provide raw evidence.

The summarizer:

* extracts meaningful signals
* filters noise
* builds memory

---

## Responsibility Split

| Component    | Responsibility         |
| ------------ | ---------------------- |
| Tools        | Retrieve data          |
| Summarizer   | Interpret and compress |
| Orchestrator | Control flow           |

---

# ⚠️ Current Limitations

---

## 1. Text-Based Parsing

* tool outputs are strings
* summarizer relies on parsing patterns

👉 This introduces coupling between tools and summarizer

---

## 2. Implicit Contracts

* certain phrases in tool output carry meaning
* not formally structured

---

## 3. Embedded Interpretation Logic

* some heuristics exist within summarizer
* not yet extracted into policy layer

---

# 🔮 Future Direction

---

## 🔹 Structured Evidence Model

Instead of parsing text:

```text
Tool → Structured Evidence → Summarizer
```

Benefits:

* stronger contracts
* easier evolution
* less brittle parsing

---

## 🔹 Policy Extraction

Move interpretation logic into:

* evidence policies
* summarization policies

---

## 🔹 Richer Memory Models

Potential additions:

* temporal memory (timeline of discovery)
* feature-level memory grouping
* cross-session knowledge reuse

---

# 🧠 Design Philosophy

---

## 1. Memory is a Tool, Not a Dump

* only useful information is retained
* noise is discarded

---

## 2. Memory Must Stay Small

* bounded size ensures quality
* prevents reasoning degradation

---

## 3. Memory Reflects Confidence

* not all knowledge is equal
* uncertainty is explicitly tracked

---

## 4. Memory Enables Continuity

* supports follow-up prompts
* maintains reasoning context

---

# 🧠 One-Line Summary

> Session memory in ProjectLens is a bounded, curated representation of retrieved evidence that evolves across iterations to support controlled, context-aware reasoning.

---