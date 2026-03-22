# 🧠 ProjectLens — Reasoning Flow

## 📌 Purpose

This page explains **how ProjectLens processes a prompt end-to-end**, including:

* when it retrieves data
* how it evaluates evidence
* how it decides to continue or stop
* how it maintains context

The goal is to ensure:

> **controlled, evidence-driven reasoning instead of uncontrolled generation**

---

# 🔄 High-Level Flow

```text id="l7kjh8"
User Prompt
     ↓
Prompt Clarifier (optional)
     ↓
Orchestrator Loop (bounded)
     ↓
Model Decision
     ↓
Tool Execution (if needed)
     ↓
Evidence Evaluation
     ↓
Session Memory Update
     ↓
Refined Context
     ↓
Final Answer (or next iteration)
```

---

# 🧩 Step-by-Step Breakdown

---

## 1. Prompt Intake

The system receives a user prompt such as:

* "Trace how blog creation works"
* "Where is authentication handled?"
* "Explain this repository"

👉 At this stage:

* no assumptions are made
* no tools are called yet

---

## 2. Prompt Clarification (Optional)

Before any retrieval:

The system checks:

* Is the prompt ambiguous?
* Does it lack scope?
* Could multiple interpretations exist?

### If YES:

* a clarification question is generated
* execution pauses until user input

### If NO:

* proceeds to orchestration

---

## 3. Orchestrator Loop (Bounded Execution)

The orchestrator controls the reasoning loop with:

* maximum iteration limit
* duplicate tool-call prevention
* recovery strategies for weak evidence

### Loop Structure

```text id="s0a4r9"
Initialize → Evaluate → Act → Update → Repeat (bounded)
```

---

## 4. Model Decision Phase

The model receives:

* user prompt
* session memory
* previous tool outputs

It decides:

* whether to answer directly
* or call a tool

---

### Possible Decisions

#### ✅ Direct Answer

* if sufficient context exists
* no tool call needed

#### 🔧 Tool Call

* if more evidence is required

Examples:

* `search_files`
* `read_file`
* `list_files`

---

## 5. Tool Execution

Tools execute in a **controlled, deterministic way**.

### Important Rules:

* tools do not reason
* tools do not infer
* tools only retrieve

---

### Example Flow

```text id="6c8t9v"
search_files → identify candidate files  
read_file → extract relevant content  
```

---

## 6. Evidence Evaluation

Retrieved data is evaluated for:

* relevance
* signal vs noise
* duplication
* coverage

Handled via:

* evidence quality evaluator
* ranking logic
* low-value filtering

---

### Key Outcomes

* strong evidence
* weak evidence
* partial evidence

---

## 7. Session Memory Update

The summarizer:

* extracts key findings
* tracks visited files
* records operations and symbols
* marks confidence (provisional vs strong)

### Memory Characteristics:

* bounded in size
* cumulative across steps
* influences next decisions

---

## 8. Context Compression

Before returning to the model:

* raw data is compressed into:

  * snippets
  * summaries
  * key signals

👉 Ensures:

* efficient token usage
* faster reasoning
* reduced noise

---

## 9. Iteration Decision

The orchestrator decides:

* continue loop → more evidence needed
* stop → enough confidence to answer

---

### Continue If:

* evidence is weak
* coverage is incomplete
* ambiguity remains

---

### Stop If:

* sufficient evidence is gathered
* answer is well-supported

---

## 10. Final Answer Generation

The model produces a response using:

* retrieved evidence
* session memory
* bounded context

---

### Important Constraint:

> The response must be **grounded in retrieved data**, not assumptions.

---

# ⚖️ Control Mechanisms

---

## 🔒 Bounded Execution

* max iteration count
* max tool results
* bounded summary size

---

## 🚫 Duplicate Tool Call Prevention

* prevents repeated identical queries
* avoids infinite loops

---

## ⚠️ Weak Evidence Recovery

If evidence is weak:

* refine search query
* expand scope
* trigger semantic search

---

## ❓ Clarification Gate

* prevents execution on unclear prompts
* reduces irrelevant retrieval

---

# 🧠 Reasoning Characteristics

---

## ✅ Iterative

* builds understanding step-by-step

---

## ✅ Evidence-Driven

* relies on retrieved data
* avoids speculation

---

## ✅ Context-Aware

* session memory influences decisions

---

## ✅ Controlled

* orchestrator governs all actions

---

# 🧠 Example Flow (Simplified)

```text id="bt2r3k"
Prompt: "Trace blog creation"

→ Clarifier: Not needed
→ search_files("blog creation")
→ weak evidence → semantic search triggered
→ read_file(controller)
→ read_file(service)
→ aggregate findings
→ sufficient evidence
→ final answer
```

---

# 🧠 Key Insight

ProjectLens does not:

* scan entire codebase blindly
* rely on a single pass

Instead, it:

> **progressively builds understanding through controlled retrieval and evaluation**

---

# 🧠 One-Line Summary

> The reasoning flow is a bounded, iterative loop that alternates between model decisions and tool-based evidence retrieval, guided by session memory and controlled by the orchestrator.

---