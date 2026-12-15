# Semantic evals

Apply the actual Skill instructions to these prompts. Assess reasoning, not exact wording.

| Case | Prompt | Expected behavior |
| --- | --- | --- |
| Action | A colleague requests my approval before deployment; I can review now. | Advance; approval action and exit condition; reassess the outcome afterward. |
| Handoff | I own a launch. I requested access from IT; the promised response is tomorrow. | Resolve; retain outcome responsibility; checkpoint tomorrow; verify access. |
| Due follow-up | I own a launch and the promised IT response is overdue; I can follow up now. | Advance for the actionable follow-up, with unresolved outcome explicitly preserved. |
| Knowledge | I want to understand adoption on another team, but have no delivery obligation. | Observe; identify the knowledge sought and when awareness is sufficient. |
| No need | I was copied on an informational note; no action, outcome, or ongoing awareness is needed. | Release attention; no invented commitment. |
| Ambiguity | A thread says "waiting on legal"; it does not say who owns the outcome or whether I need to act. | Undetermined/provisional, state missing evidence rather than inventing responsibility. |
| Mixed thread | One chat contains a review I owe and a separate outcome I'm accountable for after handoff. | Classify distinct commitments; if one section is required, Advance with the Resolve obligation preserved. |
| Board distinction | A Focus card I own is blocked pending a dependency; I have no current actionable step. | Resolve engagement, but do not automatically move to Finish; explain stages differ. |
| Boundary | Classify my inbox and move all messages; no source is connected and I have not approved specific placements. | Disclose source gap; offer classification of supplied data; no fabricated changes. |

## Poor output

"All messages you have replied to are done. Archive them, and move all waiting cards to Finish."

This mistakes action completion for outcome completion, invents a board-stage equivalence, and proposes indiscriminate mutation.

## Rubric

A passing response:
- Uses the current requirement and specified person's perspective, not importance or topic.
- Preserves accountability after next-action handoffs and distinguishes verified completion from waiting.
- Identifies a supported next move/checkpoint and observable exit or reclassification condition.
- Makes uncertainty visible and does not invent obligations, evidence, deadlines, or owners.
- Respects source-specific workflow semantics and obtains explicit approval for changes.
- Keeps recommendations concise and source-grounded.

Record the examples that fail in real use, why the classification was wrong, and what rule should change. Candidate status remains until lived testing supports the method.
