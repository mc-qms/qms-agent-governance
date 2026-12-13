# QMS Agent Governance Framework
**A Behavioral Specification for AI Agents in Regulated Environments**

In high-consequence regulated industries, errors, unverified assumptions, or data alterations can directly impact safety, compliance, and product integrity.

Large Language Models (LLMs) are probabilistic systems capable of generating plausible but unsupported outputs and making assumptions from incomplete context. This open-source framework defines semantic primitives used to design AI agents with controlled, source-driven behavioral guardrails.

Rather than focusing only on final outputs, this framework provides concepts for defining the behavioral boundaries of an agent: what evidence it is permitted to use, when it must halt operations, and what actions are prohibited.

> **Core Philosophy:** This framework assumes the AI agent serves as a workflow assistant, not a decision-maker. It is intended to constrain the agent to drafting, checking, and assembling work that a qualified human reviews and owns, while preserving human accountability for quality decisions and controlled records.

This framework is not intended to define:
* Autonomous quality decisions
* Product or lot disposition
* Inspection or test result interpretation
* Release authorization
* Replacement of Quality Assurance or Compliance Officer responsibilities
* Validated AI system requirements

---

## Why Semantic Primitives?

Most people building agents in regulated environments know the behaviors they need: do not invent facts, do not bridge gaps in the evidence, stop where your authority stops. What they do not have is a way to write instructions that reliably produce those behaviors.

A semantic primitive names one of those behaviors as a concept. Writing an agent instruction set, or a skill, then becomes a matter of selecting the concepts the workflow needs and expanding them. A behavior that is hard to specify from a blank page, preventing an agent from filling gaps with plausible invention, for example, becomes straightforward once the concept exists to be expanded.

Rather than writing monolithic, wordy prompts from scratch, this framework provides a standardized vocabulary of semantic primitives. Each one captures a governance behavior in a compact, reusable form, defined once in the registry and expanded the same way everywhere it is used.

---

## Design Philosophy: Workflow-Centric Architecture
When building agents for regulated environments, the intention is not to design prompts around abstract "AI Personas" acting autonomously. AI should not independently make quality decisions unless specifically validated, controlled, and approved for that intended use.

Instead, designs follow human workflows. The semantic primitives in this repository treat the AI agent as a collaborator that assists the user, but is not responsible for quality decisions.

---

## The Compilation Pipeline

Rather than authoring complete instruction sets from scratch, this framework can be used as a compilation pipeline. Semantic primitives are selected based on the intended workflow, then expanded by an LLM into an organization-specific instruction set.

```mermaid
flowchart LR
    A[Semantic Primitives] --> B[LLM Expansion] --> C[Compiled Instruction Set] --> D[Target Agent]
```

---

## Applied: Instructions Included

[Instructions Included](https://instructions-included.streamlit.app/) puts this framework to work: it turns a plain-language description of an agent, plus a target platform (Claude, ChatGPT, Copilot, or Gemini), into a governed build package assembled from these primitives.

---

## Repository Structure

### [Semantic Primitives](./sp.md)
The primitive behavioral vocabulary used by developers or compiler LLMs during instruction assembly. These compact semantic building blocks serve as design-time anchors for constructing complete agent instruction sets rather than being inserted directly into an agent's runtime system instructions. The primitives are organized across five operational domains:
* Identity & Scope
* Knowledge & Boundaries
* Reasoning & Logic & Integrity
* Workflow Execution
* Documentation & Compliance

---

## Disclaimer & Liability Notice
**Not Validated Software | Not Regulatory Advice**

This repository provides an experimental framework and conceptual architectural patterns for educational and developmental purposes only.
* **No Warranty:** The primitives provided herein are offered "AS IS" without warranty of any kind, express or implied.
* **Not Validated:** This framework does not constitute validated software under requirements associated with ISO 9001, AS9100, FDA/EMA regulations, or any other global quality standard.
* **User Responsibility:** The creators of this repository accept no responsibility for implementations, deployments, or outcomes resulting from the use of these primitives. It is the sole responsibility of the implementing organization and its Quality Unit to independently verify, validate, and ensure that any AI system deployed in a regulated environment complies with all applicable internal procedures and international regulatory requirements.

---

## License
This framework is licensed under a [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/). You are free to share and adapt this material for any purpose, even commercially, provided you give appropriate credit to the original author. Attribution should reference this repository as the original source of the framework.
