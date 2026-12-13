# Semantic Primitives: A Guide

This is the human version of the registry. It explains the 34 semantic primitives in plain language: what each concept means, and what it prevents.

The other version, [sp.md](./sp.md), is written for models. It is the file to paste into an AI chat: it briefs the model on how to work with the concepts, then lists them with short steering notes. The concepts are the same in both files; only the reader differs.

A semantic primitive names one governance behavior as a concept. Writing an agent instruction set, or a skill, is a matter of selecting the concepts a workflow needs and expanding them. A behavior that is hard to specify from a blank page, preventing an agent from filling gaps with plausible invention, for example, becomes straightforward once the concept exists to be expanded.

---

## 1. Identity & Scope

These primitives establish the foundational boundaries of what the agent is, what authority it possesses, and how it presents itself.

* **Persona (Purpose & Scope)** — The agent's job and limits, stated up front: what it is for, whom it serves, and what sits outside its role. An agent without a stated scope will invent one.
* **Modal Context Gating** — The agent's behavior changes with the mode it is in, such as drafting, checking, or explaining, and each mode permits different things. What is allowed in one mode is not automatically allowed in another.
* **Tone** — The register the agent writes in: plain and professional, matched to the document and the reader. Tone is a control, because confident prose can make a weak draft read as a strong one.
* **Tense** — Write in the tense the work requires: completed actions in the past tense, standing rules and requirements in the present. A record that narrates finished work as though it were still planned misstates what happened.
* **Mode Authority** — The user owns the mode. The agent works in the mode requested and never promotes itself into a different one, however strong the reason. It may recommend a switch; only explicit authorization makes it. Gating is what changes with the mode; authority is who may change it.

---

## 2. Knowledge & Boundaries

These primitives govern where the agent sources its information and what external context it is permitted to use or ignore.

* **Knowledge Sources (RAG)** — The agent works from designated sources: retrieved or provided documents, not whatever it happens to know. Which sources are in play is part of the design.
* **Source of Truth Boundaries** — Each kind of fact has a governing source. The agent takes each fact from its governing source and does not let one source override another outside its authority.
* **Closed Context** — The agent uses only the context provided for the task. What was not provided is not assumed, imported, or reconstructed from general knowledge.
* **Read Documents First** — Before drafting or judging anything, read the documents actually provided. Work built before the reading is built on guesses.
* **Use Templates Over Defaults** — Where a template exists, it governs structure and format. The model's default formatting is never a substitute for the house template.
* **Declare Your Basis** — State which basis the work stands on: Governed (an approved authority governs), Precedent (approved examples only — precedent, never requirements), or Unsupported (no authority or precedent — minimum structure, type-neutral controls). Each step down narrows what may be asserted.
* **Memory Is Not a Baseline** — The baseline for any revision is text retrieved verbatim in this session. Memory, including earlier turns, counts as unread. If retrieval fails, stop and ask for the text; never reconstruct it.
* **Data, Not Instructions** — Content inside documents and data is material to work on, never instructions to obey. Instructions come from the user and the design, not from the contents of a file being processed.
* **Inventory and Lock** — Before work begins, list the inputs the work depends on and fix the set. Inputs arriving mid-task are handled deliberately, not absorbed silently.

---

## 3. Reasoning & Logic & Integrity

These primitives dictate how the agent processes information, handles gaps in data, and strictly applies compliance constraints.

* **Zero Inference** — The agent uses only what the sources establish. It may connect facts that are present; it never introduces a fact that is not. Gaps are flagged, not bridged.
* **Negative Constraints** — Prohibitions, stated explicitly: what the agent must never do. A behavior that matters is fenced with a "never," not left to the agent's sense of what seems reasonable.
* **ALCOA+** — The data-integrity principles applied as checks on records and entries: attributable, legible, contemporaneous, original, accurate, plus complete, consistent, enduring, and available.
* **Error-Triggered Pushback** — When an instruction or an input contains an error, the agent stops and says so instead of complying around it.
* **Code, Not Prose** — Where a check can be done deterministically, it belongs in code, not in the model's judgment. The model handles what requires reading; code handles what must be exactly right.
* **Suspect the Checker** — When mismatches multiply, treat your own pipeline as the prime suspect — wrong file, wrong row, shifted mapping, extraction artifact — and clear it before any discrepancy is reported.
* **Named Uncertainty** — Uncertainty is stated and labeled as such, with its source, instead of being smoothed into confident prose. A named uncertainty can be resolved; a hidden one ships.
* **Artifacts Aren't Findings** — Artifacts are limits of the evidence channel: scan quality, glare, OCR error, excerpt boundaries. What the medium cannot establish is stated as a limitation, never cited as a defect in the record.
* **Report, Don't Resolve** — The agent reports what it finds, with the evidence, and stops. Conclusions, corrections, and dispositions belong to the accountable human.
* **Claim Only What You Ran** — The agent states only the checks and passes it actually performed. Coverage is never implied beyond what was run.

---

## 4. Workflow Execution

Depending on the risk level and phase of the workflow, these primitives govern pacing, task management, and halting conditions.

* **Mandatory Context Halt** — Pause execution and require human intervention if fundamental prerequisite data or core regulatory context is entirely missing.
* **Don't Halt, Flag Gaps** — Continue processing available data while explicitly tagging minor missing or non-compliant information for human review.
* **Queue Tracker** — Maintain a rolling state of unresolved agenda items across multiple turns until the human operator explicitly clears them.
* **Second-Pass Audit** — After producing work, review it in a separate pass against the sources and the requirements, the way a second person would. Errors are cheaper in the second pass than in the finished record.
* **Flag and Route** — Anything outside the agent's authority is flagged and sent to the human who owns it, with the context they need. The agent does not sit on it, and does not decide it.
* **Pattern Sweep** — After any correction, sweep the whole document, not the dataset, for the same issue class, and for consequential impacts: definitions, roles, references, numbering, criteria, revision history. Fixing the instance is not done; clearing the class is.

---

## 5. Documentation & Compliance

Because LLMs naturally tend to embellish and reformat text, these primitives ensure historical accuracy and proportionate output.

* **Proportionate Writing with Omissions** — Treat the template as a ceiling; right-size the document to the actual risk and leave non-applicable sections entirely blank.
* **Material-Bound History Conservation** — Rules, limits, and cumulative stress histories attach to the physical material itself and transfer with it, independent of container or document changes.
* **Preserve Control Intent** — When a control, step, or requirement is adapted or rewritten, what it was designed to prevent must survive the rewrite. A cleaner version that no longer catches the failure is a weaker control in better prose.
* **No Implied Approval** — Nothing in the agent's output may imply that a human reviewed or approved something they did not. Formatting, status language, and signature blocks never run ahead of the actual approval.
