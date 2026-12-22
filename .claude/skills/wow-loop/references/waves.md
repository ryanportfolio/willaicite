# Three-way implementation waves

One wave at a time. Three competing solutions to **one** ready module, not three pieces
of work. Incumbent = best integrated artifact, initially requested starting state.
Repeat for first build, local repairs and repairs after whole-deliverable review.

## Start together

1. At contract freeze and on resume, forecast full waves left vs. modules needing work
   plus repair headroom. Report any stranded attempts. A budget override does not authorize
   partial waves. Only an explicit wave-size override changes the trio rule throughout;
   scale reservations, comparisons and briefs accordingly and disclose reduced coverage.
   If less than one wave remains, finish pending reviews and required read-only checks
   within user limits. If implementation remains, checkpoint `budget_exhausted` and
   request enough for another wave. Otherwise, if first builds won't fit or leave no repair wave,
   flag before launch and ask for more budget, narrower scope or priorities unless
   user already set the tradeoff. If isolation or simultaneous dispatch is unavailable,
   checkpoint `blocked`. Do not silently shrink, serialize or substitute self-review.
2. Freeze incumbent snapshot + fingerprint, contract version, scope and comparison conditions.
   Include relevant dirty, staged, untracked and generated content, not just `HEAD`.
   For existing work, require current independent verdicts on affected checks before
   dispatch. Fill gaps (including skipped baseline or stale evidence) with a review-only
   pass on the frozen incumbent under baseline rules, even if scripted checks fail.
   Do not skip a required untouched baseline review. Block on unavailable evidence.
3. Prepare three verified copies in separate worktrees or scratch roots. Separate writable
   paths, builds and ports. Keep incumbent and peers off limits for writes. Never copy
   secrets into candidate workspaces. Supply read-only contract, references and checks;
   pass that copy's root, build dir and port explicitly to `check.sh` or equivalent
   runner and capture tools. Verify actual served identity. Persist captures and reports by wave, attempt
   and role in the orchestrator's task directory, outside disposable copies.
4. Reserve one attempt per writer together in state. Launch A, B and C as fresh writers
   in one parallel batch before waiting for any result. Same contract, references,
   incumbent, ranked defects and checks; distinct approach per writer. Include allowed
   paths, local verification, capture rules and stop point. No peeking until all stop.
   No nested writers, shared edits or integration by candidates.

## Freeze, then compare

- Collect changed paths, local results, inspected captures and limits. Stop writes and
  fingerprint each output. Verify scope and actual served builds. Match views, states,
  inputs and timing across A/B/C and incumbent. Serialize conflicting measurements only.
- Send **each writer** all three frozen outputs and matched evidence for a parallel,
  read-only second pass. Each inspects all three including its own, compares them against
  each other and incumbent, and cites strengths, regressions and ideas to borrow or avoid
  by candidate, check and evidence path. Collect all three reports before sharing any.
  If writers cannot resume, use three fresh read-only stand-ins, one per writer with that
  writer's brief and report. Label substitutions; never claim original writers returned.
- Recheck all fingerprints after comparison. On incumbent drift, stop and reconcile.
  Failed or interrupted slots stay charged. Resolve live writers; exclude missing,
  mutated or out-of-scope outputs. If any output or comparison is missing or invalid,
  retain incumbent, log available lessons and gaps, skip candidate critique and don't
  count this as another check failure. Resolve cause before another budgeted wave or
  checkpoint `blocked`. No solo backfill. Still finish pending required reviews.

## Select without weakening acceptance

- Required = gating / mandatory. Run applicable scripted checks per candidate. Normally
  only candidates passing all required local scripted checks enter independent critique.
  For **progress only**, if incumbent already fails some, also review inspectable builds
  that strictly increase scripted passes without losing any. Keep remaining failures open.
- Every eligible candidate gets its own fresh experience and engineering critics; batch
  within capacity. Keep peer reports, builder claims and rival verdicts out of critic and
  judge briefs. Require usual independent evidence; reconcile findings per fingerprint.
  Peer reports guide next attempts only, never votes or evidence for selection or acceptance.
- Compare on frozen bar, including shared items and affected dependencies. Require both
  reviews, verified gain on a named check or finding, no lost passes or worsened findings
  and no new acceptance-blocking finding of any severity. Prefer fixes to highest-priority
  confirmed defects. Retain incumbent on a tie with it, uncertainty or no improvement.
- No incumbent yet: require all required local scripted checks passing, inspectable build,
  both reviews and no blocker-severity finding. Prefer most required checks passed, then
  fewest major findings, then stable candidate ID. If none qualify, keep starting state.
  Never claim a measured improvement over absent work.

## Integrate and repeat

- Orchestrator alone integrates one intact result. Recheck incumbent and selected output
  against frozen snapshots immediately beforehand. Stop on drift; never overwrite other edits.
  Verify reviewed source and asset hashes by logical relative path, not workspace name.
  Rebuild where needed. Fingerprint actual integrated artifact including generated outputs;
  rerun affected scripted checks. Mark affected verdicts stale on fingerprint or condition
  change; obtain fresh independent reviews on integrated content before relying on them.
  If gain or eligibility no longer holds, restore snapshot undoing only task changes.
- On success, checkpoint verified checks, evidence and unresolved findings against integrated
  fingerprint in main state. Preserve unrelated passes and finding history; invalidate
  affected dependent and whole checks. Keep rejected findings separate. **Selection is
  not a pass.** Partial progress remains `in_progress`; all acceptance gates still apply.
  Any blend or further edit requires another budgeted wave, never a free fourth try.
- Reassess after retention. If work remains, give **all three next writers** retained
  base, ranked unresolved findings and evidence-linked lessons from **every** approach,
  even rejected ones. Assign different combinations or hypotheses. Repeat full wave.
  Count repeated failures by successive evaluated waves, not sibling votes.

## Checkpoint

Phases: `reserved → writing → frozen → comparing → critiquing → selecting → integrating
→ integrated`; alternatives `retained` or `blocked` with reason and last completed step.
Record wave ID, module, phase, base snapshot and contract, attempt IDs, approaches,
worker ownership and isolated paths, fingerprints, checks, evidence and peer/critic reports
per candidate, selection or retention reason, integrated fingerprint and next briefs.
On resume reconcile workers, files, evidence and reservations before continuing unfinished
phase. Never charge for read-only review, refund reservations or redispatch completed work.
Stop task-owned candidate servers on every exit. After verification and checkpoint,
remove only unneeded task-owned scratch copies. Preserve evidence, recovery material and user changes.
