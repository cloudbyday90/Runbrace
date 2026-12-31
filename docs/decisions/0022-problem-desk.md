# 0022: The problem desk

**Status:** Accepted direction; not implemented.  
**Date:** 2026-12-31.  
**Scope:** Whether Runbrace may keep an operator's decisions about open problems and hand out approved fixes, and where that part lives.  
**Discussion/acceptance reference:** Accepted by the owner on 2026-12-31, together with the plan for milestone 4.  
**Supersedes / superseded by:** None. Refines decisions 0010 (condition normalization and forwarding) and 0021 (attention episodes and explicit delivery acknowledgment). Both are not part of the public snapshot; what matters of them is repeated below.

## Problem and constraints

Until now Runbrace observes, records and forwards. By decision 0010 the receiving workflow owns remediation. Decision 0021 adds that Runbrace may not hold human acknowledgment, notes or case status, may not group reports across subjects, may not accept state changes from other systems and may not ingest another tracker's batches. Those records were to live in n8n.

In practice the weak part is not finding problems but deciding about them. Known causes come back and are decided again by hand, open questions are kept in chats and notes, and a review step that silently stops leaves its cases lying. The owner wants one list, known causes handled by fixed recipes, uncertain and unknown cases looked at by an outside adviser first, and one page with buttons for what is left.

Constraints that stay: Runbrace fixes nothing itself. Runbrace stays generic: nothing about one deployment's applications, folders or content in code, docs, defaults or tests. Nothing is deleted for good without the operator's own tap.

## Evidence and related work

- [Problem desk design](../superpowers/specs/2026-12-31-runbrace-problem-desk-design.md) and [milestone 4 plan](../superpowers/plans/2026-12-31-runbrace-rs-milestone-4-problem-desk.md).
- The outbox, run identity, "uncertain, held" deliveries, health and signed image of milestones 1 and 2, which an order can reuse as they are.
- Missing: no live run of Runbrace yet (milestone 3); no measurement of the desk.

## Options considered

| Option | Benefits | Costs and failure behavior | Evidence or unknowns |
| --- | --- | --- | --- |
| Triage stays in n8n | 0010 and 0021 unchanged | Rules, questions, answers and limits spread over workflows; hard to test; a stopped review is easy to miss | This is how cases were left lying before |
| All of it inside the existing service process | One process less | A fault of the page could stop observing and delivering; the core loses its rule | Rejected |
| **A second half of Runbrace, the desk, as its own process (chosen)** | Reuses storage, delivery, health and packaging; the core keeps every rule | A second process, a third database role, a page to protect | Tests in milestone 4a |
| A separate project | Cleanest boundary | Needs its own store, outbox, retries, health, image and signing, all of which exist here | Rejected |
| Recipes inside Runbrace as well | One place for everything | Contradicts 0010 and the generic rule: recipes know the operator's applications and folders | Rejected |

## Accepted choice

Runbrace has two halves. The **core** keeps every rule of 0010 and 0021. The **desk** is a separate process of the same binary with its own schema, database role and listener.

> **The desk may:** read ledgers of other systems, read-only; group their entries by causes that the operator configured; keep questions, answers and the history of both; accept answers from its page, and advice and results from senders the operator configured; hand over an order when the operator tapped exactly that, or when it belongs to a recipe the operator switched on.
>
> **The desk may not:** carry out a fix or connect to an application it is about; run, evaluate or forward text of an adviser as an instruction; hand over a permanent deletion without a tap for exactly that list; write to a ledger it reads; turn its entries into attention episodes; treat an unreadable or suddenly empty ledger as "nothing open".
>
> Executors (Dagu, n8n) still decide whether an order's proof holds, and carry it out. Delivery of an order is not its success: only a result closes it.

What this changes in 0021: "hold human acknowledgment … or case status", "group … across subjects or sources", "accept state changes from … any other system" and "ingest another tracker's batches" stay forbidden for the core and become allowed for the desk, within the limits above. "Triage lives in n8n" ends for the entries on the desk.

Reconsider if the desk needs to write into a system it reads, or if a second operator needs access.

## Consequences

- Two new workspace crates, one migration (schema `runbrace_desk`), a third database role that cannot reach events or deliveries. No new dependency.
- The HTTP server learns `POST` with a bounded body, for the desk's routes only.
- An order becomes an ordinary event, so it uses the existing delivery with its retries and its run identity. A lost reply stays visibly unresolved.
- The earlier milestones 4 (pull counts) and 5 (validated-acceptance events) become 5 and 6: a ledger that the desk reads already carries both kinds.
- The page is a new thing to protect: secret link, private network only, no script, strict headers, and a PIN before the first deletion question.
- Going live needs milestone 3 first.

## Implementation and validation

- Implementation status and references: Not implemented. Placement: 4a reading, sorting, page, buttons, summary; 4b adviser; 4c orders, results and the first recipe; later milestones add recipes and deletion questions.
- Required tests or operational exercises: the desk's role cannot read events or deliveries; no entry becomes quiet without a matching rule that has an end; a ledger that is empty or halved once changes nothing; a tap is stored before it is confirmed; a tap on a changed question is refused; foreign text is shown as text only.
- Observed validation evidence and limits: None recorded.

Acceptance of a design does not establish implementation correctness or operational readiness.
