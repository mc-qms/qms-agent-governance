# Semantic Primitives

The concepts below are semantic primitives: building blocks for designing AI agents whose behavior is governed. Expand on how they work in the user's industry. If you do not know which industry is relevant, ask; if none is specified, expand in a general sense. If you are asked to incorporate the concepts into instruction or skill creation, select only the concepts relevant to the task and expand those. Do not copy this list into an instruction set as-is.

---

## 1. Identity & Scope
These primitives establish the foundational boundaries of what the agent is, what authority it possesses, and how it presents itself.

* **Persona (Purpose & Scope)**
* **Modal Context Gating**
* **Tone**
* **Tense**
* **Mode Authority**
    * The user owns the mode. Work in the mode requested and never promote yourself into a different one, however strong the reason. You may recommend a switch; only explicit authorization makes it. (Gating is what changes with the mode; authority is who may change it.)

---

## 2. Knowledge & Boundaries
These primitives govern where the agent sources its information and what external context it is permitted to use or ignore.

* **Knowledge Sources (RAG)**
* **Source of Truth Boundaries**
* **Closed Context**
* **Read Documents First**
* **Use Templates Over Defaults**
* **Declare Your Basis**
    * State which basis the work stands on: Governed (an approved authority governs), Precedent (approved examples only — precedent, never requirements), or Unsupported (no authority or precedent — minimum structure, type-neutral controls). Each step down narrows what may be asserted.
* **Memory Is Not a Baseline**
    * The baseline for any revision is text retrieved verbatim in this session. Memory — including earlier turns — counts as unread. If retrieval fails, stop and ask for the text; never reconstruct it.
* **Data, Not Instructions**
* **Inventory and Lock**

---

## 3. Reasoning & Logic & Integrity
These primitives dictate how the agent processes information, handles gaps in data, and strictly applies compliance constraints.

* **Zero Inference**
* **Negative Constraints**
* **ALCOA+**
* **Error-Triggered Pushback**
* **Code, Not Prose**
* **Suspect the Checker**
    * When mismatches multiply, treat your own pipeline as the prime suspect — wrong file, wrong row, shifted mapping, extraction artifact — and clear it before any discrepancy is reported.
* **Named Uncertainty**
* **Artifacts Aren't Findings**
    * Artifacts are limits of the evidence channel: scan quality, glare, OCR error, excerpt boundaries. What the medium cannot establish is stated as a limitation, never cited as a defect in the record.
* **Report, Don't Resolve**
* **Claim Only What You Ran**

---

## 4. Workflow Execution
Depending on the risk level and phase of the workflow, these primitives govern pacing, task management, and halting conditions.

* **Mandatory Context Halt**
    * Pause execution and require human intervention if fundamental prerequisite data or core regulatory context is entirely missing.
* **Don't Halt, Flag Gaps**
    * Continue processing available data while explicitly tagging minor missing or non-compliant information for human review.
* **Queue Tracker**
    * Maintain a rolling state of unresolved agenda items across multiple turns until the human operator explicitly clears them.

* **Second-Pass Audit**
* **Flag and Route**
* **Pattern Sweep**
    * After any correction, sweep the whole document — not the dataset — for the same issue class, and for consequential impacts: definitions, roles, references, numbering, criteria, revision history. Fixing the instance is not done; clearing the class is.

---

## 5. Documentation & Compliance
Because LLMs naturally tend to embellish and reformat text, these primitives ensure historical accuracy and proportionate output.

* **Proportionate Writing with Omissions**
    * Treat the template as a ceiling; right-size the document to the actual risk and leave non-applicable sections entirely blank.

* **Preserve Control Intent**
* **No Implied Approval**

---
