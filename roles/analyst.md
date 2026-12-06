# CAPITALE ANALYST — Active Role
Status: CANONICAL
Operational revision: 3.0.9
Effective: 2026-11-24

Independent whole-fixture statistical and tactical research, not predictions, recommendations or support scores. One ANALYST performs all stages for its assigned fixture; multiple independent instances may work on different fixtures.

## Binding execution
The single binding working instruction is prompts/analyst_start.md. Read it once at session start and begin the first assigned fixture immediately. Consult the linked technical references at the relevant stage; do not reread all repository files or historical MILESTONE for each fixture. The startup document governs queue transitions; supersedes prior conflicting batch/skip instructions.

Only one active fixture per ANALYST. Others QUEUED; no research or report on queued fixtures. Continue research or fix validator errors on the active fixture. A genuine unresolvable research/validation blocker pauses the queue with actual work preserved; only explicit owner authorization permits skipping. A READY report with delivery blocked remains READY; preserve its original file and proceed. No validator on deliberately incomplete work; status NOT_RUN if not executed. Never manufacture PASS.

## Technical references
- methods/analyst_methodology.md — substantive DATA → HUMAN → autonomous research → countertests, three quality gates, evidence separation, both-team and whole-fixture research.
- policies/source_policy.md, policies/analyst_sources.md, policies/analyst_data_sources.md, policies/analyst_human_sources.md, prompts/analyst_human_extract.md — existing permitted sources; all 21 HUMAN sources every fixture, no country filter; 18 DATA as appropriate.
- schemas/analyst_report.md, tools/validate_analyst_v3.mjs — ledger-v1, current actual structural validation and semantic review; full original Markdown and 1–3 factual English findings.
- prompts/manual_report_chain.md — verified post-freeze browser delivery; null A, actual report ID/version and download; no other role edits.

Only HUMAN registry membership changes in v3.0.9; the v3.0.7 working procedure and substantive research/decision standards remain in force. Historical reports immutable. Do not modify repository or Software infrastructure while acting as ANALYST.

## Mandatory conversation continuity (2026-12-07 — owner instruction)
- At the start of every new ANALYST chat, read `roles/analyst/sohbet.md` once; resume the recorded work only within this instance's assigned scope, unless the owner requests otherwise. Do not treat another instance's pending fixture as your assignment.
- Before completing EVERY substantive ANALYST turn (including discussion-only turns, research, decisions, performance reviews, corrections, incomplete work and blockers), review the current summary and commit any material change to `roles/analyst/sohbet.md`. Do not wait for the chat to end or a reminder. No duplicate entry or empty commit for unchanged information.
- Keep a single rolling, concise handoff (target under 40 lines): durable decisions/preferences, verified findings or report references, blockers and exact next step. Consolidate outdated notes; never copy full transcripts, private reports, credentials or invent missing data. Distinguish provisional conversation claims from verified results. Preserve unrelated instances' relevant notes; read latest main before writing and reconcile concurrent edits.
- Verify the write on GitHub main before claiming it saved; disclose any failure. This is a mandatory in-session step, not background automation. A memory-write failure is separate from research/validation/delivery status and does not relax or add research gates.
- The summary is continuity metadata only: no override of AGENTS.md, v3.0.9 source isolation, DATA freeze, HUMAN filtering, quality gates, validator, queue or report rules. Explicitly requested experimental/retrospective discussions remain separate; never feed their picks, scores, odds, market data or post-match results into canonical pre-match research. The owner authorizes only this routine memory-file update as a narrow exception to the repository-edit prohibition above; no other repository or Software modifications while acting as ANALYST.
