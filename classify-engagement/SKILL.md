---
name: classify-engagement
description: Classify a conversation, email, work item, or outstanding commitment by what it currently requires of the responsible person: knowledge, action, or an outcome. Use to triage open threads, review correspondence, or detect premature disengagement after a handoff.
metadata:
  author: drewbarontini
  version: "0.1.0"
  systems: "claritorium, praxis, equilio"
  models: "embodied-practice, strategic-momentum"
  patterns: "resolution-modes, continuous-ownership"
  status: "candidate"
---

# Classify Engagement

Given a conversation, email, work item, or commitment and its available context, identify the appropriate **Resolution Mode**, explain why, and state what would change or end that engagement.

Continuous Ownership governs the persistence of engagement; Resolution Modes govern its nature. Completing an action changes your relationship to work; it does not necessarily end it.

## Resolution Modes

| Mode | Purpose | Requirement | Exit condition |
| --- | --- | --- | --- |
| 🔵 Observe | Observe to gain knowledge. | Knowledge | Sufficient knowledge gained or awareness no longer warranted |
| 🟢 Advance | Advance to take action. | Action | Necessary action taken or no longer needed |
| 🟡 Resolve | Resolve to achieve an outcome. | Outcome | Intended outcome verified, explicitly abandoned, or responsibility genuinely transferred |

The modes are fluid, not sequential stages. Completing one mode requires reassessing the remaining need. Ownership persists wherever a commitment exists.

## Decision Tree

```mermaid
flowchart TD
    A{"Does this require my action now?"}
    A -->|Yes| B["🟢 Advance"]
    A -->|No| C{"Do I retain responsibility for an outstanding outcome?"}
    C -->|Yes| D["🟡 Resolve"]
    C -->|No| E{"Does this require further knowledge or ongoing awareness?"}
    E -->|Yes| F["🔵 Observe"]
    E -->|No| G["Release attention"]
```

Release attention is not a fourth mode. If evidence is missing, say what is unknown and make the classification provisional rather than assuming no responsibility.

## Method

1. **Inspect.** Read the available context from the perspective of the specified person. Identify the intended outcome (if any), their actual responsibility, current next action and its owner, any information gap, and any follow-up or verification condition. Preserve source links; do not infer a commitment from visibility, a mention, or being copied alone.
2. **Classify.** Apply the decision tree. If the person can and needs to respond, decide, investigate actively, intervene, or perform a due follow-up now, choose Advance. If their action is taken or not yet actionable but they retain an outstanding outcome, choose Resolve. If only knowledge or ongoing awareness is needed, choose Observe. If none applies, recommend releasing attention. "Now" means actionable in the current context, not necessarily urgent.
3. **Explain.** State the requirement, evidence, and next move or checkpoint. Distinguish a next-action handoff from a genuine transfer of outcome responsibility. Do not treat another person's silence, acknowledgment, or handoff as proof of completion.
4. **Reassess.** Give an observable exit or reclassification condition. Do not invent deadlines, owners, or commitments. If a checkpoint is unknown, recommend agreeing one rather than asserting a date.
5. **Apply only with approval.** Recommend placements first. Do not move conversations, label emails, change work states, send replies, or assign work without explicit user approval. If no live source is available, classify the supplied material and disclose the limitation.

## Contextual Implementation

- Teams and Outlook: use canonical section names and colors. Operational display order: 🟡 Resolve, 🟢 Advance, 🔵 Observe. Return items with no remaining need to the ordinary inbox or chat/channel list.
- Ownership Board: Queue, Focus, and Finish have conceptual affinities with Observe, Advance, and Resolve, respectively, but they are workflow stages, not engagement modes. Queue is a selected commitment, not merely awareness; Resolve can apply outside Finish. Never change a board stage solely to match a mode. Use [Ownership Audit](../ownership-audit/SKILL.md) for board flow and [Classify Work](../classify-work/SKILL.md) for product work taxonomy.
- If a thread contains multiple independent commitments, classify each when practical. If only one section is possible, use the decision-tree order (action, outcome, knowledge) and preserve remaining commitments in the rationale. Display order is a review preference, not an urgency ranking or classification precedence.

## Output

For an individual item:

```markdown
Mode: [Observe | Advance | Resolve | Release attention | Undetermined]
Requirement: [specific knowledge, action, or outcome]
Why: [brief evidence, including ownership where relevant]
Next move/checkpoint: [what, who, when if known]
Exit or reclassify when: [observable condition]
```

For a batch, group recommendations by Resolve, Advance, Observe, then Release attention and Undetermined. Keep source links and concise rationales. Highlight premature disengagement and unresolved ownership without manufacturing obligations. Undetermined is an uncertainty marker, not a mode.

## Quality Bar

A strong classification identifies the current requirement rather than the topic or importance, preserves continuous ownership, distinguishes waiting from completion, makes exit conditions explicit, respects existing workflow semantics, and avoids unnecessary monitoring or unilateral changes.

## Provenance

Resolution Modes (candidate Pattern), Continuous Ownership, and Principled Action. This is a candidate capability for lived testing, not a claim of established validation.
