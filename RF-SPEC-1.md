# RF-SPEC-1: the specification keeps a simulated post apart from a confirmed one

Repository: seldomsilent/animated-octo-couscous (ReceiptFlash; a specification only, no application code). Base branch: `integration/bugs-16dec` (= the default branch `main` at 2835203). Working branch: `swarm/rf-spec-1`. Open a DRAFT pull request against `integration/bugs-16dec` after your first commit, titled "RF-SPEC-1: a simulated post is its own state; posted means confirmed by QuickBooks".

## Why
A review of every repository on 16 December 2026 left one note here (N2). An early build step in the specification tells the placeholder sync endpoint to mark transactions "posted"; later steps add the real QuickBooks sync, which also ends in "posted". Whoever builds from this specification would end up with records that say "posted" and were never sent to QuickBooks, and no way to tell them from real ones. There is nothing running; this is a correction to the document so the fault is never built. The report's text is at the end, verbatim.

## The Brain's rulings (these are decided)
1. DOCUMENTS ONLY. No code, no package file, no new files other than what the repository's own rules require.
2. A new state, `simulated`, in every place the specification lists a transaction's or a receipt's states (the data model about lines 473 and 1105-1106, and anywhere else you find the list): it means "the demo sync ran; nothing was sent to QuickBooks".
3. The placeholder endpoint (`POST /api/sync`, about line 1122) marks transactions `simulated`. It never writes `posted`, never sets a QuickBooks transaction id and never sets the posted time.
4. `posted` is reserved: a record is `posted` ONLY when it carries the transaction id QuickBooks returned, and the posted time is set at that moment. State this as a rule of the data model, in one plain sentence beside the state list, so it binds every later step.
5. The real sync step (Prompt 4.3, about lines 1227-1235) picks up records that are `classified` OR `simulated`, so nothing that only went through the demo is ever skipped, and it sets `posted` only after QuickBooks has confirmed the entry and the id is stored.
6. Words on screen in the specification: a simulated record reads "Simulated (not sent to QuickBooks)"; the word "Posted" appears only for a confirmed record. Check every example dialogue and screen description that says "posted" (for example about lines 117, 208 and 1475) and make each true: it either describes the real sync, or it says simulated.
7. `README.md` lines 5 to 9 and anything else there that describes the sync: make it agree.
8. Change nothing else in the specification: no restructuring, no rewording of unrelated parts, no new features.
9. `docs/MANUAL.md` and `docs/RELEASES.md` as this repository's `AGENTS.md` requires (this is a change to planned requirements, not to implemented behaviour: say so, in the manual's own terms, and update the Last updated line).

## What to build
- The edits above, with every place you changed listed in the handoff by file and line, and every place that says "posted" that you checked and left alone, with one phrase on why it is already true.
- There are no tests to run here. Say so plainly in the handoff; a skipped check is never a pass.

## Not in this package
- Any application code, package manifest, or change to the proposed stack or features.

## Rules
- Read the repository's `AGENTS.md` / `CLAUDE.md` first and follow every rule there (the Next.js version notes where they apply, audiences on routes, literal refusals, additive migrations, the SSHL Manual Standard: affected chapters, Appendices A and B, the Last updated line, a dated plain-English entry in `docs/RELEASES.md` naming who it is for and the pull request, What's new where the repository has it, `npm run manual`, `npm test`).
- The line numbers below are at the commit named; re-read the code before you change it. If the code, the manual and this brief disagree, stop that point and tell the Brain.
- Every fix comes with a test that fails on today's code for the reason given and passes after. Never skip, weaken or delete a test to get green; when an existing test pins the wrong behaviour, change it and say so in the handoff.
- No secret, key, token, real host name, real person's name, employee id, phone number or email anywhere; tests use plainly invented values (never a string shaped like a real key).
- No new dependency, no change to who can see or do something, no deleting or rewriting of stored records, and no change to anything outside this repository, unless this brief says so. If you think one is needed, stop that point and ask.
- Checks before every handoff: the type check, lint, the whole test suite, the manual build with a clean tree afterwards, and the production build. Give the counts. A skipped check is never a pass.
- Small commits; never rebase, amend a pushed commit or force-push. Open a DRAFT pull request against the base branch after your first coherent commit. ONE handoff comment beginning `<!-- codex-review-loop:HEAD_SHA -->`, then message the Brain with the SHA. Every GitHub comment ends with the attribution footer. No model names anywhere. `gh api` REST only (GraphQL and `gh pr` are refused here).
- If a secret scanner, a safety check or a waiver list stops you, stop and tell the Brain; never work around it.

Your Brain session id is session_01X9rdPV6KJqjzJ2fb6GyZSU.

---

# The report's text (line numbers at 2835203)

### 14 · ReceiptFlash

[animated-octo-couscous · 28352031](https://github.com/seldomsilent/animated-octo-couscous/tree/283520315399764018e928ebe1ffd87f385584ec) · main

The repository contains a product specification, examples and documentation. No package manifest or application source is present.

**N2 · Note · Keep simulated and confirmed posting distinct**  
*Traced.* An early implementation step tells the placeholder endpoint to mark transactions posted. Later steps introduce the real QuickBooks sync. This is a design risk, with no running implementation.  
**Next step** — Use a separate demo state. Reserve “posted” for a confirmed external transaction ID.  
[`README.md:5–9`](https://github.com/seldomsilent/animated-octo-couscous/blob/283520315399764018e928ebe1ffd87f385584ec/README.md#L5-L9) · [`docs/SPECIFICATION.md:1122`](https://github.com/seldomsilent/animated-octo-couscous/blob/283520315399764018e928ebe1ffd87f385584ec/docs/SPECIFICATION.md#L1122) · [`docs/SPECIFICATION.md:1227–1235`](https://github.com/seldomsilent/animated-octo-couscous/blob/283520315399764018e928ebe1ffd87f385584ec/docs/SPECIFICATION.md#L1227-L1235)
