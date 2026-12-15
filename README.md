# Skills

Portable AI Agent Skills derived from [Claritorium](https://github.com/drewbarontini/claritorium) and [Equilio](https://github.com/drewbarontini/equilio).

This repository is an executable capability layer. It operationalizes recurring work from those bodies of knowledge; it does not reproduce or replace their Systems and documentation.

## The Knowledge Architecture

- **Systems** organize understanding.
- **Models** explain reality.
- **Patterns** capture recurring transferable relationships.
- **Skills** perform recurring jobs.

The atomic unit of a Skill is:

> Given this kind of input, perform this transformation, and produce this recognizable output.

A Skill belongs here only when an agent can recognize its trigger, perform one primary job with a repeatable method, produce a concrete output, and evaluate the result by observable qualities.

## Provenance

Claritorium and Equilio are the canonical sources. Individual Skills record their canonical Toolkit method or relevant Systems and Models in `SKILL.md` metadata; provenance is many-to-many and does not determine the repository structure. Supporting references summarize only the context needed to perform the job and link back to canonical material where useful.

The repository follows the open [Agent Skills specification](https://agentskills.io/specification). Metadata values are strings for compatibility with the specification, including comma-separated provenance when a Skill draws from multiple sources.

## Choose by Job

These are **independent, portable jobs**, not a required sequence or a second software-delivery methodology. Choose a skill when its trigger matches the work and its output is useful. A skill can be used on its own without installing the others.

| When you need to… | Start with | Expected output |
| --- | --- | --- |
| Make sense of repeated observations | [`identify-pattern`](identify-pattern/) | A transferable Pattern with evidence and limits |
| Clarify a question or test a working theory | [`frame-inquiry`](frame-inquiry/) or [`design-experiment`](design-experiment/) | An Inquiry frame or bounded test |
| Compare competing interpretations | [`compare-perspectives`](compare-perspectives/) | Explicit tensions and integrated judgment |
| Develop or evaluate authored writing | [`create-writing-spine`](create-writing-spine/) or [`review-writing`](review-writing/) | A three-claim spine or feedback without rewriting |
| Explain an idea through analogy | [`analogy-builder`](analogy-builder/) | An analogy with structural correspondences and limits |
| Shape or inspect a product | [`map-shape`](map-shape/), [`map-product-anatomy`](map-product-anatomy/), or [`review-coherence`](review-coherence/) | A pitch, anatomy map, or coherence findings |
| Determine what a conversation or commitment requires of me | [`classify-engagement`](classify-engagement/) | Resolution Mode, next checkpoint, and exit condition |
| Route work or inspect ownership | [`classify-work`](classify-work/) or [`ownership-audit`](ownership-audit/) | Work coordinates or an ownership audit |

For a **context-preserving software development method** spanning framing, implementation, integration, and human review, use [Equilio Coding](https://github.com/drewbarontini/equilio-coding) instead. These portable skills can complement that method, but are not required by it. The **Notion Toolkit** remains the canonical inventory of methods and their maturity; publishing a skill here does not automatically change its Toolkit status.

## Skill Catalog

| Skill | Job |
| --- | --- |
| [`identify-pattern`](identify-pattern/) | Turn observations or repeated experience into a tested, transferable Pattern. |
| [`frame-inquiry`](frame-inquiry/) | Frame or reframe an Inquiry's Current Inquiry, Working Theory, and Next Move. |
| [`design-experiment`](design-experiment/) | Design a bounded test of a Working Theory with a review handoff back to the Inquiry. |
| [`compare-perspectives`](compare-perspectives/) | Use genuinely distinct perspectives to expose tension and form better integrated judgment. |
| [`create-writing-spine`](create-writing-spine/) | Interview an author into a concise Core Idea and three connected claims, with unlabeled idea, takeaway, and transition bullets. |
| [`review-writing`](review-writing/) | Writing Mirror: independently observe meaning, clarity, grammar, and reader questions without rewriting the author's work. |
| [`analogy-builder`](analogy-builder/) | Build analogies that preserve an idea's structure, expose their limits, and sharpen its formulation where useful. |
| [`map-shape`](map-shape/) | Turn an initial product understanding into a concise Problem / Solution / Scopes pitch with named scopes of independently releasable user value. |
| [`map-product-anatomy`](map-product-anatomy/) | Map a product surface, flow, or shaped feature into Anatomica, optionally breadboard its screens and interactions, and reconcile discoveries with the source pitch. |
| [`review-coherence`](review-coherence/) | Find meaningful product drift, contradictions, and model gaps, then recommend focused corrections. |
| [`classify-work`](classify-work/) | Give product work clear coordinates for Type, Impact, Landscape, form, and routing. |
| [`classify-engagement`](classify-engagement/) | Classify engagement as Observe, Advance, or Resolve; identify premature disengagement and exit conditions (Candidate). |
| [`ownership-audit`](ownership-audit/) | Audit capacity and flow, then guide approved interventions that preserve Continuous Ownership. |

Each Skill contains its entrypoint, a representative example, and lightweight eval prompts and rubric. Some Skills add a focused reference when the method or taxonomy benefits from progressive disclosure.

Create Writing Spine and Analogy Builder are packaged from Candidate methods in Notion's Toolkit. Their inclusion here does not change their Toolkit status or imply independent behavioral validation.

## Install and Use

Agent Skills clients discover a directory by its `SKILL.md`; installation locations and invocation syntax vary by client.

1. Clone this repository or download a release.
2. Copy or link the desired Skill directory into a location your compatible agent scans for Skills.
3. Ask for the job in ordinary language, or invoke the Skill explicitly if your client supports explicit invocation.

For repository-scoped use, compatible clients commonly scan `.agents/skills/`. Consult the client documentation before choosing a global or project location. For example, a local checkout can be used by copying a selected directory such as `identify-pattern/` into a client-supported skills directory, keeping its `SKILL.md` and supporting files together. This repository does not require the `npx skills` CLI; follow your client's documented discovery and installation rules.

## Propose a Skill

Open an issue or pull request that describes the recurring trigger, single transformation, recognizable output, repeatable method, evaluation criteria, and source provenance. Start with the smallest useful Skill; do not create one Skill per System or Model for symmetry. See [CONTRIBUTING.md](CONTRIBUTING.md) for the acceptance checklist and expected files.
