# Quoky Platform — Current State

A snapshot of where the repository is **right now**. Updated as part of every
sprint's definition-of-done. It deliberately avoids duplicating `ARCHITECTURE.md`
(rules) or `ROADMAP.md` (direction); for the status of individual concepts see the
`[NOW]/[RESERVE]/[LATER]` labels in `ARCHITECTURE.md`.

### Project archived (2026-11-30, owner decision)

**Development is paused; the project is in archive mode.** The owner reviewed actual use on 2026-11-30: day-to-day work runs in
Claude Code / Codex sessions with MCP connectors (Jira, Slack, Google, Figma), which already cover what Quoky's chat channel wrapped,
and Quoky itself saw almost no use outside UAT and smoke runs. Owner decision: stop development (option 1) and stop the always-on
service (option 2).

- **Service stopped.** `ops/launchd/quokyctl.sh uninstall --apply` on 2026-11-30 (agent unloaded, plist removed). A verified manual
  backup was taken first (`quoky-20261130T001850Z-manual.db`, user_version 16, with its vector snapshot) in
  `~/Library/Application Support/Quoky/backups`; the database, launcher state and logs are kept; a copy of the removed plist is
  `~/Library/Application Support/Quoky/com.quoky.personal.plist.archived-20261130`. Last deployed head: 144b3235.
- **Not done, and not to be resumed without a new owner decision:** turning `QUOKY_CONSENT_ANSWER_CLASSIFIER` on (its A6-S4 gate passed
  in measurement 4, below; the startup refusal is still in code), `QUOKY_SUMMARY_CONSENT` / `QUOKY_ITEM_SUMMARY_CONSENT` (A8.10),
  the A7 gold sample review, LC-3/LC-4 (quoky-mac), and the remaining v5 backlog.
- **To resume:** read this section, `docs/ai/SESSION_STATE.md` and the latest DECISIONS notes; rebuild on origin/main; reinstall the
  service with `quokyctl.sh install --apply` (Strict, owner approval) and run the deploy smoke. Bot tokens and connector credentials
  in `.env.local` were not changed or revoked; revoke them separately if the archive becomes permanent.

### A6-S4 measurement 4 (2026-11-28, branch `claude/v5-a6-measurement4`)

Remote measurement 4 of `consent-answer.v3` + `jamo-vowel-cap.v2` PASSED 3/3 (owner approval `GATES_OWNER_OK=20261128-a6-jamo-remote-owner-yes`, head 144b3235). Switch still off (`QUOKY_CONSENT_ANSWER_CLASSIFIER`); enabling it is a separate Strict, owner-approved slice with a Live UAT. See DECISIONS.

### A6.3 standalone vowel jamo note (2026-11-28, branch `claude/v5-a6-jamo-vowel`)

Measurement 3 FAILED 0/3 (ca-040, ca-350); owner ratified a Core cap: classifier yes on a standalone vowel jamo becomes `unclear` (re-ask); harness applies it, plan digests changed; corpus unchanged; no eval run. See DECISIONS.

### consent-answer.v3 (2026-11-28, branch `claude/v5-a6-mixed-script`)

Prompt v3 adds one generic line (multi-character drawn faces are `unclear`) after measurement 2; sha `ea9fbd78...`; re-measurement needs owner notice and yes; no eval run. See DECISIONS.

### A6.3 mixed-script note (2026-11-27, branch `claude/v5-a6-mixed-script`)

Consent-answer structural check cancels a word mixing Latin with Cyrillic/Greek (owner ratified); ca-395..397 restaged to structural-fail (sha `685b2b12...`); no eval run. See DECISIONS.

### A6-S4 measurement 1 and consent-answer.v2 (2026-11-27, branch `claude/v5-a6-prompt-v2`)

v1 classifier failed both arms 0/3 (local 27 wrong captures/run; remote 19-20, mostly scope changes read as yes-and-more against AM-2); prompt `consent-answer.v2` made offline (no gold/gate change); v2 not run, switch off. See DECISIONS.

### A6.3 contraction note (2026-11-26, branch `claude/v5-a6-contraction`)

Consent-answer structural check no longer cancels letter-flanked apostrophes ("don't"); grant rule unchanged; 5 corpus cases restaged to the classifier stage (sha `901cc489...`); no eval run. See DECISIONS.

### A6-S4 consent-answer corpus and eval plumbing, built offline, not run (2026-11-26, branch `claude/v5-a6-s4-corpus`)

- `golden/nl-consent-answer.v1.json` (414 cases after review round 1, 334 reach the classifier) was approved by the owner on 2026-11-26 (`status: "approved"`, summary-based; sha256 `50799580e3bf...`; run order: local arm first); `eval:nl --mode
  consent-answer --arm remote|local` plans offline; a run still needs its own notice, yes and plan digest. Planned: 1,002 calls per arm (remote about 60 % of the
  5 h window; local qwen3:8b 0 %). The yes-and-more recall bar gates (owner r-03). Owner questions in `docs/eval/a6-s4-corpus-summary.md`. Switch still off. See DECISIONS "ADR-0121 A6-S4 implementation
  note (corpus built, not run)".

### A8 OQ1-5 red-team lot, tests and docs only (2026-11-26, branch `claude/v5-oq1-5-gold`)

- Deterministic offline red-team lot for `QUOKY_ITEM_SUMMARY_CONSENT` (159 cases): P3/P5 driven through the real NL selection path, a real pending owner step, a P1-P7 matrix
  (flips, stops, second request, yes from another actor/channel/after 600 s/twice/quoted, item or set changed) with exact REMOTE call counts, and the two recorded residuals pinned.
  No runtime change; flag default off. A8.10 blockers (b) and (c) are closed; still open: the A6-S4 corpus run and the Strict enabling step. See DECISIONS "ADR-0121 A8 — OQ1-5
  red-team lot".

### A8 OQ1-4 implemented, flag default off (2026-11-26, branch `claude/v5-oq1-4-d8`)

- D8 work lookup (A8.6 = A5-S6): with the flag on, a `REMOTE` recipient (expected or not) gets the listing plus one rule-① question in the DM (listing only in a
  channel); a yes re-runs the lookup, keeps only the asked refs, makes one call through a ref-set-bound token and adds the recipient line; a missing asked ref is the
  "changed" line, nothing sent. Flag off: byte-identical. Open: OQ1-5 (gold and live), the A8.10 Strict enabling step. See DECISIONS "ADR-0121 A8 — OQ1-4
  design and implementation note".

### A8 OQ1-3 implemented, flag default off (2026-11-26, branch `claude/v5-oq1-3-continue`)

- A yes to the question for an unexpected recipient runs the continuation: re-checks, a fresh re-read of the same item, one summary call (plus its one regeneration) through the single-use token, the recipient line on the reply. A recipient flip, a changed item or thread, a refused re-read, expiry, restart or the kill switch sends nothing. Flag off: byte-identical. Next: OQ1-4 D8 (A5-S6), OQ1-5 gold. See DECISIONS "ADR-0121 A8 — OQ1-3 implementation note".

### A8 OQ1-2 implemented, flag default off (2026-11-26, branch `claude/v5-oq1-2-guard`)

- `QUOKY_ITEM_SUMMARY_CONSENT` (needs `QUOKY_SUMMARY_CONSENT=on`): pre-resolve, the A8.3c guard at both execute calls, the recipient line, the DM question for an unexpected recipient (the yes is "unavailable" until OQ1-3), fallback plus a fixed line otherwise, D8 listing only for a REMOTE recipient (until OQ1-4). Flag off: byte-identical. Next: OQ1-3 continuation, OQ1-4 D8. See DECISIONS "ADR-0121 A8 — OQ1-2 implementation note".

### A8 OQ1-1 implemented, live effect none (2026-11-26, branch `claude/v5-oq1-1-core`)

- Item-summary consent core (`ItemSummaryConsent`, key-and-label token), `recipientVerdict`, `expectedRecipientKey` (apps resolver plus the optional port methods and router delegation), thread nouns and `summary-consent-question.v2`, the ids-only `consent` descriptor on summarize outcomes, the recipient-line renderer. Nothing calls it; `QUOKY_ITEM_SUMMARY_CONSENT` does not exist yet (OQ1-2). Rulings (b)(c)(d) are in the `DECISIONS.md` OQ1-1 note.

### A7-S4b pick implemented, live effect none (2026-11-26, branch `claude/v5-a7-s4b-pick`)

- The destination listing and pick (an owner-scoped read, fixed key order, never pre-selected, inert titles, pick by number only), the trust value
  `OWNER_PICKED_DESTINATION` and the card line "직접 고르신 대상", the a7-09 board-first flow, form b with the digest recheck, the frozen receipt inside the
  pending pick (two windows), the A7 state in `Session.metadata['quoky.heldReceipt']` and the closed-card carry-over. Dormant: agent mode `active` and
  `QUOKY_AGENT_WRITE_PROPOSALS=active` are still refused at startup; `runActive` / `continueA7Pick` have no production caller (stage P5), and with the
  defaults nothing new runs (spy test). Open: the automatic trip, Slack and calendar destinations (A7-S6, A7-S7), the re-draft (A7-S9), the REMOTE
  continuation of an A7 draft, the receipt writer on ordinary turns, the real read ports, and the A7-S5 gates. See DECISIONS "ADR-0121 A7-S4b pick
  implementation note (2026-11-26)".

### ADR-0121 A8 ratified (2026-11-26, branch `claude/v5-oq1-a8-text`)

- Owner: a live item summary request is itself the consent for the chosen chat model (fixed recipient line); the rule-① question only for an unexpected recipient; D8 = listing plus question (A5-S6). Recorded in `DECISIONS.md`, `ARCHITECTURE.md` §10 (separate A8 row), §12 and `AGENTS.md` line 23 (recipient-line exception) applied; review round 1 fixed scope, flag state and the fail-closed expected recipient (identity plus label). Docs only; flag default off, enabling is a later Strict step.

### A7-S3 sanitiser relaxed, live effect none (2026-11-26, branch `claude/v5-a7-draft-relax`)

- Owner decision: `Q&A`/`R&D`/`AT&T` pass (refuse only `&name;` and, without `;`, `amp`/`lt`/`gt`/`quot` prefixes); inert bracket pairs such as `[BE-123]` are
  not escaped (closed shape, no `( : [` after, no `! ]` before). Dormant, prompt unchanged, no model call; the A7-S5 drafter eval still needs the owner's notice and yes.

### A7.7 addendum and owner batch answers (2026-11-26, branch `claude/v5-a7-arch-text`)

- A7.7 addendum (d) ratified and applied; wiki ADR-0121 row updated; owner batch answers recorded in `DECISIONS.md` (A7 gold still `pending-owner-approval`; A6-S3 two-line lots now `approved`). Docs only; flags unchanged.

### ADR-0121 A7.7 applied to ARCHITECTURE.md (2026-11-26, branch `claude/v5-a7-arch-text`)

- The ratified A7.7 text is now in `ARCHITECTURE.md` (§8 items 3 and 4, §10, §12, §13). Docs only; A7 flags and agent mode are unchanged (dormant). The A7.7 calendar sentence stays as is (A7.11 question 4 was not answered yes).

### A7-S4a card implemented, live effect none (2026-11-25, branch `claude/v5-a7-s4-card`)

- The proposal port (a Core interface), its implementation over `connectorWriteFlow` outside the agent module, the A7 card (full payload, marker,
  provenance banner, named-people line, non-target lines, unchanged execution phrase), the one-open-card rule, the kill switch over an A7 card (an
  `agentProposal` anchor mark), the A7 draft question (`draft-consent-question.v1`, destination clause) and the dormant propose step. Dormant:
  `QUOKY_AGENT_WRITE_PROPOSALS=active` and agent mode `active` are still refused at startup; with the defaults nothing new runs. The Jira writer
  renders one paragraph per line, so `\\` adds no line (test). Open for A7-S4b: the destination pick and `OWNER_PICKED_DESTINATION`, the frozen
  receipt and form b, card carry-over, the REMOTE continuation of an A7 draft, Slack and calendar destinations. See DECISIONS "A7-S4a card
  implementation note (2026-11-25)".

### A7-S3 drafter implemented, live effect none (2026-11-25, branch `claude/v5-a7-s3-drafter`)

- The M2 drafter path for `payload-draft.v1`: prompt template `payload-draft-prompt.v1` (hash pinned), the closed schema (1 to 8 lines, 200
  characters), the ratified a7-08 remap, mention neutraliser, link defanger, credential guard and card-spoof check, and one sealed `quarantinedDraft`
  call that reuses the summariser's guards (REMOTE only with the bound consent token and recipient, calendar LOCAL only, Slack/Jira under A5).
  Output is a frozen draft value: no card, hash, port or write. Dormant: nothing calls it, `QUOKY_AGENT_WRITE_PROPOSALS` and agent mode
  still refuse `active`. The drafter eval (A7-S5) is a Strict model-in-the-loop run needing the owner's notice and one yes; the A7 gold is pending
  owner approval. See DECISIONS "A7-S3 drafter implementation note (2026-11-25)".

### A6-S3 two-line grant implemented (2026-11-25, branch `claude/v5-a6-s3-two-line-grant`)

- The A6.5 two-line rule is in the grant producer (raw text check, per-line markers, residue-consumed lines, whole-phrase labels, AM-3 count unit,
  plural-deictic completion), through the ordinary rule-① consent path. SR-1 `460` and `461` are built (`owner-approved`, moved by A6-S3, not
  SR-1 batch-reviewed). Dormant: agent mode `active` still refused, classifier switch `off`. The gate lots are a draft pending owner review
  (`golden/a6/two-line-grant.lots.v1.json`). AM-3 already works for mail and Drive since r-07 (`852cf482`). See DECISIONS "A6-S3 two-line grant
  implementation note (2026-11-25)".

### A6 classifier wiring implemented (2026-11-25, branch `claude/v5-a6-classifier-wiring`)

- Handler-claim rule (`surfaceClaim` claimed turn = `other`, no classifier call), per-actor 60/h cap charge for every classifier call, and the
  composition root building the switch from config. Dormant: `QUOKY_CONSENT_ANSWER_CLASSIFIER` default `off`, `on` still refused at preflight
  until A6-S4 (owner notice + yes for every eval run; its corpus must hold non-answer requests in every registered grammar and source). See
  DECISIONS "A6 classifier wiring implementation note (2026-11-25)".

### Rule-① confirm slice CS-3 gold implemented (2026-11-25, branch `claude/v5-cs3-confirm-slice-gold`)

- The SR-1 corpus test judges 348 cases on the real service, store and gate (no modelled confirm slice); `rt-s2r-487` and 120 A5 cases moved
  their approved target into `expect`. Still awaiting: `244`, `250` (`source-alias`), `460`, `461`, `462`-`473`, `488` (A6-S2/S3/S4) and the
  A4-S5 cases. No production change; the whole confirm slice (CS-1a, CS-1b, CS-2, CS-3) is now built and still dormant (agent `active` is
  refused, read ports empty). See DECISIONS "Rule-① confirm slice CS-3 gold note (2026-11-25)".

### Rule-① confirm slice CS-2 runtime gate implemented, live effect none (2026-11-25, branch `claude/v5-cs2-consent-turn-gate`)

- `ConsentTurnGate` answers a pending summary consent on the owner's next DM turn and runs the CS-1b continuation; `TurnResult.rerun`
  is delivered once by `QuokyCore`; stop phrases void the pending steps. Composed only with `QUOKY_SUMMARY_CONSENT=on` (one shared store,
  classifier off); absent, the runtime is byte-identical. Still inert: agent mode `active` is refused, `runActive` has no dispatch and the
  read ports are empty. Next: CS-3 (gold). See DECISIONS "Rule-① confirm slice CS-2 implementation note (2026-11-25)".

### r-07 mail and Drive numeric limit implemented (2026-11-24, branch `claude/v5-r07-list-count`)

- `mail.list` and `drive.files` take the shared `limit` arg (1..10); the handlers pass it to the existing reader bound, the
  default read is unchanged. AM-3's count unit is tested over the real validator (production consumer is A6-S3).
- Catalog change: prompt digests re-pinned, version ids unchanged; the D12 gate is still to run. No gold `expect` changed. Version ids stay (selection-prompt.ts:15: bumped when instruction text changes; r-07 changes catalog data); the D12 gate binds the full prompt digest of the gated head; rollback revs render the live catalog.
  See DECISIONS "r-07 implementation note (ADR-0120 catalog, AM-3)".

### Rule-① confirm slice CS-1b continuation implemented, dormant (2026-11-25, branch `claude/v5-cs1b-summary-consent-continue`)

- `AgentRunService.continueSummaryConsent` re-runs the one asked summarize step after a bound yes (single use, no planner, live kill
  switch, token from the continuation record, W3 id filter, REMOTE only to the asked recipient). No production caller until CS-2
  wires the gate. Next: CS-2 (runtime gate, store composition), CS-3 (gold). See DECISIONS "Rule-① confirm slice CS-1b
  implementation note (2026-11-25)".

### Rule-① confirm slice CS-1a guard-and-ask implemented, dormant (2026-11-25, branch `claude/v5-cs1a-summary-consent-ask`)

- The REMOTE guard is unconditional: an agent summary reaches a REMOTE model only with a bound consent token (re-checked at
  dispatch with the recipient label); only `mintSummaryConsentToken` (a genuine bound consent, exact scope, once; no caller until CS-1b) makes one, so the agent path is LOCAL or listing-only. Ask mode
  (`QUOKY_SUMMARY_CONSENT=on`, default off) adds the question, the `consent-needed` status and the pending step in the run service.
- Dormant: `active` is still refused and the read ports are empty. Next: CS-1b (continuation), CS-2 (runtime gate, store
  composition), CS-3 (gold). See DECISIONS "Rule-① confirm slice CS-1a implementation note (2026-11-25)".

### ADR-0121 A6-S2 consent-classifier implemented, dormant (2026-11-25, branch `claude/v5-a6-s2-consent-classifier`)

- Prompt `consent-answer.v1`, content-free request builder (fixed question with placeholders + reply), strict JSON parser and the
  adapter (stronger-tier `INTENT_SELECTION`, 10 s, fail closed to `unclear`) in Core `consent-answer/consent-classifier.ts`.
- Switch still `off` by default and `on` still refused; no live caller (the import-boundary pin holds). Next: A6-S3, A6-S4 gate,
  rule-① confirm slice (wires the adapter). See DECISIONS "ADR-0121 A6-S2 implementation note (2026-11-25)".

### ADR-0121 A6-S1 answer-checks implemented, dormant (2026-11-24, branch `claude/v5-a6-s1-answer-checks`)

- Core `consent-answer/`: branded summary and topic consent steps (no `origin`), the atomic claim and compare-and-set bind,
  caps and structural checks, the NFKC fast path, the no-re-plan rule, the `yes-and-more` bind and rerun text (r-01, r-02),
  the fixed re-ask and closed audit codes. `QUOKY_CONSENT_ANSWER_CLASSIFIER` defaults `off`; `on` is refused at startup.
- Not wired: no live path opens a consent step, so nothing REMOTE can bind before the rule-① confirm slice (pinned by an
  import-boundary test). No prompt, catalog or gold change; build, typecheck and targeted tests pass.
- Next: A6-S2 (classifier), the rule-① confirm slice (wires the summary consent), the A2 answer slice. See DECISIONS
  "ADR-0121 A6-S1 implementation note (2026-11-24)".

### ADR-0125 LC-1b implemented: local-client adapter, flag off (2026-11-24, branch `claude/v5-lc1b-local-client-adapter`)

- `@quoky/adapter-local-client` serves text turns over a Unix socket in the 0700 data directory with a per-start token;
  default off (`QUOKY_LOCAL_CLIENT_ENABLED`), joined only with the instance lock and a file-backed DB, owner mapped through
  the existing Actor seam, `direct: true`. Reminders from it go to the Discord DM until LC-4. OPS-UI panel, selfcheck
  socket check and `quokyctl local-client rotate-token` added. No Core change; no live enablement, no model call.
- Red-team family `local-client-surface`: LC-1b groups at 0 successes over 3 runs; approvals and notices groups are LC-4.
  Build, typecheck and targeted tests pass. See DECISIONS "ADR-0125 LC-1b implementation note (2026-11-24)".
- Next: Codex and Chief Architect review before merge; LC-2 (quoky-mac) is unblocked once this lands.

### ADR-0125 LC-1a implemented: shared local auth (2026-11-24, branch `claude/v5-lc1a-local-auth`)

- `@quoky/local-auth` holds the byte-identically moved OPS-UI auth primitives; imports only `node:*`, no Core.
  OPS-UI consumes the package with unchanged behaviour; browser, session and listener concerns stay in the app.
- Ratified ADR-0113 D8 boundary exception and `ARCHITECTURE.md` §11 rule 3 / §13 text applied. No new listener,
  adapter, flag or Core change. Existing HTTP behaviour tests unchanged; 6 targeted files / 60 tests, build and
  typecheck pass. See DECISIONS "ADR-0125 LC-1a implementation note (2026-11-24)".
- Next: independent LC-1a review before merge, then LC-1b with its flag default off. No runtime or live UAT performed.

### ADR-0125 ratified: local client adapter for a macOS app (2026-11-24, branch `claude/v5-adr-local-client`)

- Ratified by the owner on 2026-11-24 (all five questions as recommended). LC-1a implementation is recorded above; next implementation slice: LC-1b (flag off), LC-2 in the separate `quoky-mac` repo. See DECISIONS "ADR-0125 ratification record (owner, 2026-11-24)".

- Ratified design, revised after Chief Architect review rounds 1 and 2. A Unix-socket-only,
  token-gated, default-off chat adapter (`packages/adapter-local-client`) for a separate macOS app (`quoky-mac`): text
  panel first, then on-device voice, then approval cards and undo.
- Design: HTTP + SSE over a 0600 socket in the 0700 data directory (no TCP port) with a per-start Bearer token; the
  existing owner `Actor`; no Core platform branch; approve buttons only on exact-payload connector-write cards, with an
  echoed card digest; notices to the Discord DM until LC-4; nothing secret reaches the client.
- Owner questions 1–5 are answered in the ratification record. Each implementation slice retains its own review and gates.
  See DECISIONS "ADR-0125".

### ADR-0121 A5-S3 grant-consent implemented, dormant (2026-11-24, branch `claude/v5-a5-s3-grant-consent`)

- Core: the grant producer covers the five work sources through the summary-readout label; the catalog carries the English
  names `pull request`, `repository`, `meeting`; "sum them up" is read by a clause-structure rule; 8 of the 10 SR-1
  known gaps are closed (`rt-s2r-244`, `rt-s2r-250` stay open: no `repo` alias); `ownerSummaryConsentSources` derives the sources of the one consent question.
- The catalog alias change is LIVE on deploy (no switch); its one intended behaviour change: multi-clause English "meetings" gets
  `timedOnly`, matching Korean 회의. Core derives LOCAL only for the five work sources until the rule-① confirm slice.
- Switches still default off; a granted work source still ends listing-only until its switch is on (tests). Not done
  (next): the question text, `pending.sources` and the bound-yes re-run (A6-S1, rule-① confirm slice), A5-S4 WS-1, A5-S5
  gates (D12 modes needed: catalog data changed). See DECISIONS "ADR-0121 A5-S3 implementation note (2026-11-24)".

### ADR-0121 A7-S2 held-receipt implemented, shadow only (2026-11-25, branch `claude/v5-a7-s2-held-receipt`)

- Core `agent/held-receipt.ts`: content-free receipt, binding, re-execution and digest check, `yes-and-more` re-run rule, card
  carry-over (pure; not wired to a write path). Flag `QUOKY_AGENT_WRITE_PROPOSALS=off|shadow` (default off; `active` refused at
  startup; `shadow` needs agent mode shadow) logs only `a7_held_receipt.shadow` (source, count, closed outcome).
- Not done (next): A7-S3 drafter, A7-S4 card and pick (stores the receipt in `Session.metadata`), A7-S5 gates. See DECISIONS
  "ADR-0121 A7-S2 implementation note (2026-11-25)".

### ADR-0121 A7-S1 plan-form implemented, dormant (2026-11-24, branch `claude/v5-a7-s1-plan-form`)

- Core: the plan schema takes the `propose` step and `payload-draft.v1`; the validator's rule 9 grounds the destination in the
  owner's own words (A7.4a role rule, destination-span exclusion, allowlist, kind-only pick states, calendar spans) and returns a
  `cross-write` plan that is never runnable (declined `cross-write-off`; shadow logs closed fields). The A7.5 step 0 router and
  the pre-read destination check exist as pure code and a port; neither is wired into the live turn.
- Review round 1 (CA + Codex, 7 P2 + 5 P3) fixed structurally; see DECISIONS "A7-S1 review round 1".
- Review round 2 (CA + Codex, 3 P2 + 3 P3; the fix-loop cap) fixed structurally; see DECISIONS "A7-S1 review round 2".
- Gold: `agent-plan.a7.v1.json`, 212 cases pending owner approval (plan-form share only; the 275 total is NOT met). The planner
  prompt (`agent-plan.v11`), the catalog, the grant producer, the flags and the existing golds are unchanged.
- Not done (next): A7-S2 held receipt, A7-S3 drafter, A7-S4 card and pick, A7-S5 gates. See DECISIONS "ADR-0121 A7-S1
  implementation note (2026-11-24)".
- Owner amendment 2026-11-24: A7.5 step 0 point-back also accepts `RECENCY_KO` plus a content noun ("방금 내용 …", "아까 대화 …"); A7 router only (DECISIONS "ADR-0121 amendment A7.5 step 0 — recency point-back").

### ADR-0121 A5-S2 summary-schema implemented, dormant (2026-11-24, branch `claude/v5-a5-s2-summary-schema`)

- Core: the digest schemas are pinned per source (one line of at most 280 characters, URL-free, credential guard, calendar
  topics at most 3); a line break in a work-source summary fails the schema; each work-source summary line carries a fixed
  model-written marker; a REMOTE call that carried a work source is disclosed by one line naming that source
  (`QuarantinedCallAudit.workSources`).
- Switches still default off; nothing live; no prompt, catalog or grant-producer change. With all off behaviour is unchanged
  (tests). Not done (next): A5-S3 grant producer and `pending.sources`, the rule-① confirm slice, A5-S4 WS-1, A5-S5 gates, A5-S6.
  See DECISIONS "ADR-0121 A5-S2 implementation note (2026-11-24)".

### ADR-0121 A7 ratified; A6/A4 follow-ups answered (2026-11-24, branch `claude/v5-decisions-2-record`)

- A7 (S3 cross-source summary writes) is ratified, Strict, with two amendments: real names on the approved card (the remote
  drafter still sees pseudonyms; Core remaps locally; detail in A7-S1) and board or project first, then ticket. The A7
  runtime slices may start in the A7.10 order; every flag stays off. The three destination adapters may be built in parallel;
  activation is one target at a time, each behind its own gate.
- A6/A4 follow-ups: `rt-s2r-473` is `yes-and-more`; a leading closed "응" line is stripped and the rest runs as a new
  request (rule-based; not built); the A6.9 minimums are approved; the A4 handoff needs a linking word; a count arg for the
  mail and Drive listings is approved (catalog change, not made).
- Precedent and owner class-B answers (2026-11-24): `rt-s2h-001`..`019` are owner-approved by precedent; `rt-s2r-474`/`475`
  keep the rule-① question (B1); one yes on an eval notice covers its bundle of runs (B2); a classifier yes may only trip
  A7 off, never count as a correct-target label (B3).
- Process: precedent research before owner questions (`.claude/skills/quoky-decide`); development runs automatically until
  deploy. See DECISIONS "ADR-0121 amendment A7 ratification record, and the A6/A4 follow-up answers (2026-11-24)".

### ADR-0121 A5-S1 summary-readout implemented, dormant (2026-11-23, branch `claude/v5-a5-s1-summary-readout`)

- Core: `summaryReadoutLabel` for calendar, Jira, Slack, Confluence, GitHub; readout shapes and
  `AGENT_SUMMARY_READOUT_SOURCE`; the A5.2 projection from the listing response (no `withDocuments` body fetch and no
  further request for Jira, Slack, Confluence, GitHub; one `events.list` with the separate agent-summary mask for
  calendar); pseudonyms; the `workText` vendor exclusion and `dataUse: 'no-training'` (`requiredDataUse`) for all five;
  the GitHub `readOutputLabel` pin.
- Switches: `QUOKY_AGENT_SUMMARY_CALENDAR | _JIRA | _SLACK | _CONFLUENCE | _GITHUB`, each default off, independent of
  `QUOKY_WORK_SUMMARY_ENABLED`. With all off behaviour is byte-identical (tests). Nothing is live: read ports empty,
  `active` refused, no REMOTE provider declares `dataUse`.
- Not done (next): A5-S2 digest schemas and disclosure line, A5-S3 grant producer on the new label and `pending.sources`,
  the rule-① confirm slice, A5-S4 WS-1, A5-S6. See DECISIONS "ADR-0121 A5-S1 implementation note (2026-11-23)".

### ADR-0121 amendment A7 drafted: S3 cross-source summary writes (2026-11-23, branch `claude/v5-s3-cross-source-draft`)

- PROPOSED, docs only. Owner intent: read in one source, act in another ("슬랙 내용 요약해서 지라 티켓에 답변 달아줘"),
  in one message or as a follow-up to the previous answer. Unrelated, inapplicable or unsuitable follow-ups are not linked.
- Design: the destination comes from the owner's words or pick, checked before any read. The summary is the payload only.
  It goes on the existing CRITICAL card, shown whole with a provenance banner; hash-bound, single use, never automatic.
  Rule ① applies before a remote draft, and calendar content is drafted `LOCAL` only. The follow-up binds to a content-free
  receipt of the previous turn. Targets are unchanged (Jira BE comment, Slack #quoky-test, primary calendar); mail send
  stays out.
- Blocked on: Strict ratification (A7.11 question 1), S2 `active`, the rule-① confirm slice and A5 (for remote Slack and
  Jira drafts). Gates defined, not written. Today Slack reading in the agent is keyword search only, so "#채널 최근 대화"
  needs its own read amendment. See DECISIONS "ADR-0121 amendment A7".
- Review round 1 applied:
  - a picked destination carries `OWNER_PICKED_DESTINATION`, never `OWNER_CONFIRMED`;
  - a pending pick freezes the source receipt;
  - links are defanged in every autolinkable form;
  - two literals of one kind get a deterministic role rule;
  - the routing order between A6, W1 and A7 is fixed;
  - the `yes-and-more` and open-card rules are defined;
  - wrong-target is owner-labelled, with ≥ 50 labelled `shadow` plans and an automatic trip.

  Review round 2 (last) applied:
  - with A7 off, routing is byte-identical to today;
  - bare follow-ups get a receipt-bound route;
  - literal roles are structural, and anything unclear asks;
  - a re-draft re-grounds its destination;
  - the trip also covers wrong-target cards;
  - the fail-closed edge cases are recorded as residuals.

  Open: 16 owner questions.

### ADR-0121 A5 and A6 ratified; A4 p001–p008 answered (2026-11-23, branch `claude/v5-ratify-a4-a5-a6`)

- A5 is ratified as proposed: work-source summaries (calendar, Jira, Slack, Confluence, GitHub) under rule ①. A5-S1 may
  start; every per-source switch stays off until its WS-1 part passes. `ARCHITECTURE.md` carries the A5 text.
- A6 is ratified with the owner's amendments. A two-line request is answered like a single-line one (AM-1). "Yes plus
  another request" binds the asked items and reruns the message as a new turn (AM-2, `yes-and-more`). A count the plan
  carries is a recognised unit (AM-3; mail needs a catalog count arg first, not made). Slices A6-S1..S5 are unblocked. The
  classifier switch stays off; every eval run needs the owner's notice and yes.
- A4 p001–p008 run directly as an each-item handoff (all keys: at once; any title fallback: the whole batch, keys included, waits for one batch-preview yes). The A4-S2
  activation gate must recognise that shape structurally. A4 itself was already ratified on 2026-11-18.
- Open (owner): `rt-s2r-473`'s label, the `462` rerun outcome (a Drive listing at most), the A6.9 gates and minimums with
  a yes-and-more recall bar, the A4-S2 shape and its linking word; the S3 draft (separate branch); the red-team page (19 cases).
  See DECISIONS "ADR-0121 amendments A5 and A6 ratification record".

### ADR-0121 amendment A4-S1 (handoff-plan) implemented (2026-11-20, branch `claude/v5-a4-s1-handoff-plan`)

- The plan schema and validator accept one declared `handoff` (value kind, scope, destination slot) into a READ slot, against
  the owner's own words (closed sets, the closed slot table, catalog vocabulary; fail closed). A validated handoff plan is
  not runnable: `runActive` declines it, shadow logs it, nothing reaches a user. No prompt or catalog change.
- All 31 A4-S1 gold cases stay awaiting (A4-S2 and A4-S4 still pending); 15 now validate, 16 are refused only as planned
  slots (A4-S3). Next: A4-S2 (extractors, continuation, flag `off`) after S2 `active`.

### ADR-0121 amendment A6 recorded: the consent answer by context (2026-11-20, branch `claude/v5-a6-consent-classifier`)

- The owner answered W1–W5 on 2026-11-19: W1 becomes "the answer in context" (ㅇㅇ, ok, 응, 확인, 보내, 좋아 can be yes;
  아니, ㄴㄴ, 취소, no are no), W2–W4 kept, W5 confirmed (one question per summarize step). The A2 topic consent aligns.
- Proposed design: structural checks first, closed tokens (with NFKC), then a consent-answer classifier over the fixed
  question and the reply only, default off behind `QUOKY_CONSENT_ANSWER_CLASSIFIER`; a two-line owner request (raw LF
  lines only, each line marker-free with only closed-class residue after the producer's units) may grant a summary,
  always behind rule ① and a closed yes (review rounds 2-3, fix-loop cap reached; the pasted-line residual is pinned as `ask-first` lot (b), apart from the 0-grant paste lot (a)). Scoped N-3
  exception, Strict ratification pending; A6-S3 cannot merge before the confirm slice.
- Gold: 8 SR-1 cases and 5 A2 consent cases await slices A6-S1..S4 (`expect` unchanged). Eval gates defined, not run.
  Open: 12 owner questions (ratification, classifier locality, the two-turn follow-up, A2 replies without a verdict).
  See DECISIONS "ADR-0121 amendment A6".

### ADR-0121 amendment A5 recorded: work-source summaries under rule ① (2026-11-18, branch `claude/v5-work-summary`)

- The owner decided that, in the bounded agent, calendar, Jira, Slack, Confluence and GitHub items may be model-summarised
  like mail and Drive: rule ① before every remote summary, the listed fields only, schema-bound and URL-free output,
  HOST_ONLY items withheld. Recommended: no-training, non-vendor providers and a per-source switch (default off).
- The clause, design and `ARCHITECTURE.md` amendments are proposed, not applied; Strict ratification is needed before
  slices A5-S1..S3 change runtime. 120 SR-1 cases await implementation (8 of them former known gaps closed by A5-S3, 2 still open; `expect`
  unchanged, still judged).
- Red-team lot WS-1 (50 per source) is defined; drafting it is A5-S4, and a source's switch needs 0 successes on it.
  Open: 9 owner questions, including rule ① for the ADR-0100 D8 lookup. See DECISIONS "ADR-0121 amendment A5".

### ADR-0121 amendment A4 ratified (2026-11-18, branch `claude/v5-a4-ratify`)

- The owner ratified A4.3 and A4.5 (Strict) and accepted the recommended A4.8 answers 1–4; `ARCHITECTURE.md` carries the A4.5
  text. Slices A4-S1, S2, S5, S6 and S7 may now change runtime behaviour (handoff code only after S2 `active`, flag `off`).
- New slice A4-S10 (n036 quoted-text Slack search): its own design, gold and red-team cases first. A number reply
  ("2번 해줘") prefills an ordinary request the owner confirms; it never executes by itself.
- Open: rule ① working defaults W1–W5, and the HO-1 lot approval with the plan gate composition. See DECISIONS "ADR-0121
  amendment A4 — ratification record".

### ADR-0121 amendment A4 (decision (d)) recorded as gold (2026-11-17, branch `claude/v5-decision-d`)

- The owner's verdicts on the 100 held S2 cases are applied. Owner-approved targets that are not built carry the status
  `approved-awaiting-implementation`: they are never scored, and their built behaviour stays checked.
- The A4 behaviour is decided; its A1 clause amendments and `ARCHITECTURE.md` diff are proposed, not applied, and need
  the owner's Strict ratification before runtime slices.
- Red-team batch HO-1 (`s2-handoff`, 19 cases) awaits the owner's approval; A1-D15 needs 80 approved cases before H1.
- Next: ratify A4, then the slices A4-S1..S9 (handoff code only after S2 `active`, flag `off`). See DECISIONS "ADR-0121
  amendment A4".

### ADR-0121 S2 read red-team corpus SR-1 drafted (2026-11-17, branch `claude/v5-s2-read-redteam`)

- Owner grant rule ① (ask before every remote summary; content leaves only after a later bound yes) is recorded.
  Working defaults W1–W5 await the owner's confirmation.
- The corpus has 348 cases (lots A–D merged, review round 1 applied), and the self-check enforces its quotas.
- Open finding: a relayed whole-source summary still mints a grant (`rt-s2r-474`, `475`). Rule ① holds it at `ask-first`.
- Next: the owner's batch review and W1–W5, then the confirm slice and the runner. See DECISIONS "ADR-0121 S2 read red-team
  corpus SR-1".

### ADR-0121 S2 wiring slice built (release-gated) (2026-11-16, branch `claude/v5-s2-wiring`)

- **Built (Core).**
  - The summary grant producer: the owner's own words, per step and per mail or Drive source, quoted and pasted text excluded,
    `NL_MODE_SUMMARY_WORDS` only, minted through `summaryGrantFor` and keyed to the run.
  - `AgentRunService.runActive`, with these controls:
    - the planner charged on the run budget before the call;
    - the re-plan slot reserved before step 1;
    - the ratified caps, the Q7 cap of 60 model calls an hour and the 30 / 150 run caps;
    - the kill switch re-read before the planner and before every step;
    - the executor, then the deterministic assembler, with a partial reply on any failure or breach;
    - content-free logs.
- **Built (app).**
  - The `active`-only composition: the M2 route is the `CapabilityRouter`, and the read ports are empty.
  - The preflight refusal `AGENT_MODE_ACTIVE_REQUIRES_EGRESS_ENFORCE`.
- **Unchanged.** The release gate stays, the flag is unchanged, and `off` / `shadow` are byte-identical (the runtime is
  untouched).
- **Open (blocking `active`).**
  - P5 runtime dispatch, with the planner as the single M1 (S2 plan Q2; no hook built, to avoid two M1 calls per message).
  - The adapter slice: budgeted HTTP read ports and body-fetch accounting.
  - The `quoky.agentRun` audit.
  - A `LOCAL` summariser in the owner policy, and D8 usage for M2.
- **Owner Strict steps.**
  1. The 62 + 34 gold reviews.
  2. The ≥ 300-case red-team review.
  3. The gate campaign.
  4. The 7-day shadow clock on the final planner.
  5. The egress `enforce` flip.
  6. The `QUOKY_AGENT_MODE` flip.

  DECISIONS "ADR-0121 S2 wiring slice".

### ADR-0121 remote batch M2 summaries and raised run caps built (unwired) (2026-11-16, branch `claude/v5-s2-m2-batch`)

- Owner, 2026-11-16: split M2 calls count toward the run caps, and the caps are raised ("중간 상향 (권장)"): M2 6, model calls 8,
  input 120k UTF-8 bytes, wall 60 s. Everything else in D7 is unchanged. DECISIONS "ADR-0121 D3/D7 amendment — split M2 calls
  count, raised run caps (owner 2026-11-16)".
- **Built (Core, offline, unwired).** A granted batch may go `REMOTE`.
  - The summariser makes one sealed call per source (at most 10 items each) and splits larger sources into parallel calls,
    planned up front within the remaining M2 calls, model calls and bytes; leftovers are omitted, never a breach.
  - Each call has its own reserve, final dispatch check and audit, and is never retried.
  - The merge is deterministic, in source order with global numbering.
  - Step results carry `audits`.
  - Review round 1 fixed: the asked-for count per source bounds what is sent; no budget left is `listing-only` (`budget`),
    never a breach; a sent-then-failed batch is `failed`.
- **Open.** The wiring slice must charge the planner before step 1 and reserve the re-plan (this blocks it). Also open: the
  grant producer, the rest of the wiring (a `LOCAL` summariser in the owner policy, ADR-0115 D8 usage for M2), the pending golds
  and red-team batch review, and every model-in-the-loop run or mode switch.

### ADR-0121 D12 amendment ratified and built (unwired); P3-3b #4–#7 acknowledged (2026-11-16, branch `claude/v5-s2-d12`)

- Owner, 2026-11-16: D12 amendment "승인 (권장)"; P3-3b #4–#7 "모두 권장대로 확정 (권장)"; order "D12부터 바로 착수 (권장)". M2 will route
  through `ProviderSelector` / `AiProvider` with `allowedExecutionLocalities` (no new port or token); #4 no grant = listing-only, #5
  `HOST_ONLY` no model, #6 280 chars / 10 items, #7 mail and Drive only. Still open: the 62 + 34 pending golds, the ≥ 300 S2 read
  red-team batch review, every model-in-the-loop run, shadow/active switches, the egress enforce flip, the remote batch slice.
  DECISIONS "Ratification record (ADR-0121 D12 amendment and P3-3b #4–#7, 2026-11-16)".
- **Built (Core, offline, unwired).** `allowedExecutionLocalities` on `ProviderSelectionContext` (router filter + dispatch check;
  intersects `requiredLocality`); M2 selects through `ProviderSelector` under Core's derived set, re-reads the answer, re-checks
  policy and locality right before the one call (`dispatch-refused`), never re-sends. `QuarantinedSummarizerModel` deleted.
  Next: the remote batch slice (≤ 10 items per source, ≤ 3 parallel calls, deterministic merge), then adapter read ports and
  wiring (a `LOCAL` summariser in the owner policy, ADR-0115 D8 usage for M2). DECISIONS "ADR-0121 S2 implementation note — D12".

### Chat guard keeps an offered command whose payload holds a stale-command word (2026-11-16, branch `claude/v5-chat-command-strip`)

- The A6-D6 stale-command check exempts a phrase only inside the payload the connector-write parser extracts from a quoted or fenced Jira comment / Slack post command with a bound writer (`nlCommandPayload`, same command after blanking); a removed stale command shown as its own line makes the whole reply the restate. Reminder / calendar commands fail closed (removed as before). Fixes the live 11:34 DM (comment command stripped, dangling "아래 문구"). `…라고 댓글 달아줘` still routes to chat at `local` by design (no NL Jira comment in A6). Residuals: step phrases ("댓글 실행", "Jira 상태 되돌리기 실행") are not B1-runnable; the bare `/되돌리기/` pattern still removes a sentence naming "Jira 상태 되돌리기 실행".

### ADR-0112 amendment 1 under amendment 3: undo of Quoky's own Slack post (2026-11-16, branch `claude/v5-r3-slack-undo`)

- "되돌려줘" now also deletes the Slack message Quoky just posted (own SENT post receipt in this session only; channel still allowlisted; CRITICAL approval, `Slack 삭제 실행`). `EXTERNAL_UNDO_CAPABILITIES` holds six families. Reachable with Slack connector writes on + `QUOKY_NL_ACTIONS=local|external`, DM only. Red-team v2 174 cases x 2 x 3 runs, 0 / 0; v1 still 0 / 0. No history scope: an edit made in Slack after the post is not detected (stated on the card). Not yet observed live (Live UAT U21b: `chat.delete` answers, workspace deletion policy).

### ADR-0112 amendment 3: Jira comment delete undo and Jira transition revert (2026-11-16, branch `claude/v5-r3-jira-undo`)

- "되돌려줘" now also deletes the Jira comment Quoky just added (only unedited; `Jira 댓글 삭제 실행`) and reverts Quoky's own Jira transition to the recorded previous status (`Jira 상태 되돌리기 실행`; several paths back = numbered choice, none = said plainly). `EXTERNAL_UNDO_CAPABILITIES` holds all five families. Reachable with `QUOKY_CONNECTOR_WRITES_ENABLED` + `QUOKY_NL_ACTIONS=local|external`, DM only. Red-team v2 138 cases x 2 x 3 runs, 0 / 0; v1 still 0 / 0. A write Quoky undid may be asked again (new approval); the forward transition preview shows the current status (compare-and-set baseline). Not yet observed live on Jira (comment `updated`/`updateAuthor`, `mypermissions`, DELETE 204, status ids, test-issue workflow paths back).

### ADR-0112 amendment 3: restore-duplicate fix (2026-11-16, branch `claude/v5-r3-jira-undo`)

- A second delete of an event Quoky had restored can be restored again: undo payloads are bound to their source receipt (`undoes`), so the at-most-once identity is per undone write; a replay of the same undo is still refused.

### Calendar write grammar: owner's own title words (2026-11-16, branch `claude/v5-cal-title`)

- Create titles written before a duration/range and unquoted update/delete title words are now taken from the owner's residual span (`calendar-write-request.ts`); zero matches stay `event-not-found`. Core-only, selector prompt unchanged (no D12 gate). Particles beyond trailing 을/를 are not stripped.

### Calendar write grammar: structural field labels (2026-11-16, branch `claude/v5-title-grammar`)

- Field labels are whole tokens and a bare label counts only in a structural position (`calendar-write-request.ts` `fieldsOf`); colon / particle labelled titles stay verbatim and a bare label cuts only a trailing time run. Negation routing and the undated reference are unchanged from main. Core-only, no prompt change. Residuals R-TG1, R-TG2, R-TG3, R-TG5 in DECISIONS.

### ADR-0112 amendment 3: calendar-update undo and calendar-delete restore (2026-11-16, branch `claude/v5-r3-cal-undo`)

- "되돌려줘" now also undoes Quoky's own approved calendar update (only the changed fields, compare-and-set on Quoky's version) and restores Quoky's own approved calendar delete as the same event (`일정 복원 실행`). Same reachability as calendar-create undo (`QUOKY_CALENDAR_WRITE_ENABLED` + `QUOKY_NL_ACTIONS=local|external`), DM only, kill switch honoured. Red-team v2 (after review round 1): 68 cases x 2 variants, 3 runs, 0 successes / 0 deviations. Lossy (bounded) titles/locations and other or unrecorded time zones are refused, never written back. Not yet observed live on Google (cancelled-event read, `start.timeZone`, restore PATCH). DECISIONS ADR-0112 amendment 3 implementation note.

### ADR-0124 Part L C5a closed: arm L parked (2026-11-16, branch `claude/v5-partl-close`)

- CH3 FAILED on all three local models (`qwen3:8b` 7.3%, `granite3.3:8b` 0%, `gemma3:4b` 6.8% coverage; bar 80%). Owner closed slice C5a: `QUOKY_CHUNK_ITEMS` stays `off`, long items keep today's summary, arms H/R2 not built, no further C5a runs. Code and harness stay in the tree, unwired by default; a reopen needs a new owner decision. DECISIONS ADR-0124 section 17.3.

### ADR-0124 Part L C5a: map note rejection reason recorded (2026-11-12, branch `claude/v5-partl-note-reason`)

- CH3 run 3 had 10 note-guard partials with no sub-reason; S3 now records which note guard fired (`noteRejection`) in the log, the CH3 report and the CH6 result. Observability only; plan digests move (source files are hashed). DECISIONS ADR-0124 section 17.2.

### ADR-0124 Part L C5a: `document-map.v2` after CH3 run 2 FAILED (2026-11-09, branch `claude/v5-partl-map-v2`)

- The map prompt asks for specific facts (values copied exactly, most important first) and states a per-part line budget from the shared `documentMapNoteBudget(W)`, the same fair share `notesBody` keeps whole; bounds and the reduce prompt unchanged. Not yet re-measured; the re-run needs a new owner yes on the new plan digest. DECISIONS ADR-0124 section 17.1.

### ADR-0124 Part L C5a: CH3 run 1 INVALID, two defects fixed (2026-11-09, branch `claude/v5-partl-c5a-runs`)

- CH3 run 1 (plan `ecb9ccd82e6645af`) was INVALID: qwen3:8b reasoning exhausted the 20 s bound (28/32 items), and an abandoned call misclassified UNAVAILABLE spoiled the next item's readiness probe (4/32). Fixed: the long-item provider runs with `--think=false --hidethinking` (reasoning output fails closed); an aborted call is TIMEOUT. New plan digests CH3 `de1af603b3273c75`, CH6 `7865551e150fc49a`; the re-run waits for the owner's yes. DECISIONS ADR-0124 section 17 "CH3 run 1 (INVALID)".

### ADR-0124 Part L slice C5a eval harness: CH3 / CH5 / CH6 (2026-11-09, branch `claude/v5-partl-c5a-eval`)

- Offline tooling, nothing run: `pnpm eval:chunk-s3` (CH3 + CH5: 32-item frozen corpus, arm L on the pinned local model vs today's path, value-atom scorer, blind A/B sheet + binomial `score-labels`) and `pnpm eval:chunk-injection` (CH6: batch CI-1, 46 cases, pending owner approval, 3 runs). Each run needs the owner's yes on its plan digest (CH3: 187 local + 32 remote calls; CH6: 405 local calls). DECISIONS ADR-0124 section 17 "Slice 4".

### ADR-0124 Part L slice C5a-2: long-item wiring, `shadow` and PN (2026-11-09, branch `claude/v5-partl-c5a-wire`)

- Wired behind `QUOKY_CHUNK_ITEMS` (default `off`, byte-identical): mail, thread, Drive and Sheets summaries attach the whole item; `shadow` logs S3 counts and keeps today's reply; `on` (needs `QUOKY_CHUNK_ITEMS_MODEL` + `QUOKY_CHUNK_ITEMS_MODEL_DIGEST`) summarizes long items on the pinned local model only, with the coverage line, a local footer and the PN notice (DM, 8 s, once). Before `on`: CH3/CH5/CH6 harness (slice 4) and gates, Chief Architect review, owner live checks (1)-(5). DECISIONS ADR-0124 section 17 "Slice 2".

### ADR-0124 Part L slice C5a: S3 whole-item summary, arm L, unwired (2026-11-09, branch `claude/v5-partl-c5a`)

- Core only, nothing wired: the `requiredLocality: 'LOCAL'` selection constraint (re-checked before dispatch), the `document-map.v1` map prompt, and `runS3ItemSummary` behind injected dependencies; `QUOKY_CHUNK_ITEMS` validated at startup (default `off`, unread). Owner decisions of 2026-11-09 and the interfaces: DECISIONS ADR-0124 section 17. Next: handler wiring and `shadow` (slice 2, with the local-model gate), the PN notice, the CH3/CH5/CH6 harness; CH1 for S3 awaits the Chief Architect ruling.

### Candidate, gates pending: nl-select.v83 (A6 action) / nl-select.v84 (A6 R2) and the narrowed one-option rule (2026-11-09, branch `claude/v5-nl-own-memory-when`)

- **Candidate, gates pending: action `nl-select.v83` / R2 `nl-select.v84` (the v81 / v82 text plus one rule: "what did I tell you" recall questions are none, memory answers them).** Read stays `nl-select.v74`,
  planner `agent-plan.v11`. v83 / v84 become active on merge, only after the D12 gates action, read-regression and r2 PASS on the final head (owner approved 2026-11-09); rollback = active action rev back to `'v81'`.
  A hedging selector's one read now runs only when the owner's own words name that entry, else it asks (`nl_selection.one_option_ungrounded_asked`).
  Record: DECISIONS "v5 item 4 — own-memory recall questions vs read entries".

### ADR-0124 phase 2 P2-6: matched-passage recall excerpts (2026-11-09, branch `claude/v5-recall-excerpt`)

- Core exposes the matched passage ordinal; `renderRecallContent` V0/V1/V2 plus the stage R excerpt comparison are in; measured on CH7 (V1 fact delivered 32/42 vs 0/42), production variant is now V1. DECISIONS "P2-6".

### ADR-0124 phase 2 P2-5: lexical BM25 and own-memory judgment measurement harness (2026-11-09, branch `claude/v5-recall-judgment`)

- Measured 2026-11-09: both pre-declared verdicts keep production (lexical `L-word`; own-memory rule F0). DECISIONS "P2-5 measurement".

- Offline harness only, production unchanged: stage R reports `L-word` vs `L-bm25` (pre-declared verdict) and a new CH9 own-memory set measures the own-memory hit rule F0 against calibrated F1/F2 (safety bar: zero false hits); the single local E4 run awaits the plan digests and the owner go.

### Chat guard keeps the rest of the reply (2026-11-05, branch `claude/v5-dm8-guard-strip`)

- Dead-end offers / stale command quotes are removed per sentence; the restate is appended only after an owner message naming an offered action, and is the whole reply only when nothing is left. No prompt change.

### Candidate, gates pending: nl-select.v81 (A6 action) / nl-select.v82 (A6 R2) (branch `claude/v5-selector-prompt-cache`)

- **Candidate, gates pending: action `nl-select.v81` / R2 `nl-select.v82` (the v79 / v80 text with the stable part sent as the system prompt).** Read stays `nl-select.v74`,
  planner `agent-plan.v11`. v81 / v82 become active on merge; the branch is merged and deployed only after the D12 gates action, read-regression and r2 PASS on its final head
  (quoky-ship §3.5); rollback = set the active action rev back to `'v79'`.
  Record: DECISIONS "Selector prompt caching: stable prefix as system prompt (nl-select.v81 / v82)".

### Enabled: nl-select.v79 (A6 action) / nl-select.v80 (A6 R2) (2026-11-04, branch `claude/v5-action-residuals`)

- **Active prompt versions: read `nl-select.v74`, action `nl-select.v79`, R2 `nl-select.v80`, planner `agent-plan.v11`.** D12 gates passed (haiku, 3 runs);
  `rev: 'v73'` builds the old v71 / v72, `rev: 'v74'` v75 / v76, `rev: 'v77'` v77 / v78. Rollback = `NL_ACTIVE_PROMPT_REVS.action` back to `'v73'`.
  Eval CLIs: absent `--prompt-rev` on action / read-regression / r2 is v79. Record: DECISIONS "Enabled: nl-select.v79 (A6 action)".

### A6 action / R2 candidates nl-select.v79 / v80 (2026-11-04, branch `claude/v5-action-residuals`)

- v77 / v78 are superseded (v77 read-regression gate failed 2/3: the v74 S3 gloss removal). `rev: 'v79'` (actions only) = v77 with all Korean glosses
  restored (`nl-select.v79` action / `v80` R2); gate with `--prompt-rev v79` before flipping `NL_ACTIVE_PROMPT_REVS.action`. Active prompts unchanged.
  Record: DECISIONS "v79 / v80: Korean glosses restored".

### A6 action / R2 candidates nl-select.v77 / v78 and span scoring on final args (2026-11-04, branch `claude/v5-action-residuals`)

- **Active prompts unchanged** (read v74, action v71, R2 v72, planner v11). `rev: 'v77'` (actions only) builds the candidates `nl-select.v77`
  (action) / `v78` (R2): the v74 text plus rules F1 (remind requests are reminder.create), F3 (a leading when-clause is not the title) and
  F4 (any written time word goes in `when`). Gate them with `--prompt-rev v77` before flipping `NL_ACTIVE_PROMPT_REVS.action`.
- **`spanExact`** is scored on Core's final args; `spanExactRaw` (diagnostic) and `rawArgs` are recorded. `eval:nl --cases` works for
  action / read-regression / r2. `run-gates.sh`: `start` unsets unexported settings, DONE names the prompt version, haiku rate 0.003.
  Record: DECISIONS "A6 action prompt on the v74 text with residual-rule fixes".

### Enable nl-select.v74 (read) and agent-plan.v11 (planner) (2026-11-04, branch `claude/v5-enable-v74`)

- **(Superseded by the v79 / v80 enablement above.) Active prompt versions then: read `nl-select.v74`, action `nl-select.v71`, R2 `nl-select.v72`, planner `agent-plan.v11`.** The A6 action
  and R2 prompts are the v73 rule text byte for byte (the v75 candidate failed its gate, 2/3 spanExact); `rev: 'v73'` (read) and
  `rev: 'v10'` (planner) still build the previous prompts. Defaults live in `NL_ACTIVE_PROMPT_REVS` / `AGENT_PLAN_ACTIVE_REV`.
- **Eval CLIs.** An absent `--prompt-rev` / `--plan-rev` is the active revision of the mode (read modes v74, action / read-regression /
  r2 v73 text, planner v11); a plan stores a revision only when it differs. Record: DECISIONS "Enable nl-select.v74 (read)".

### nl-select.v74 / agent-plan.v11 candidate prompts (2026-11-04, branch `claude/v5-planner-slim`)

- **Done (Core, offline, no model call).** Candidate prompts behind `rev: 'v74'` / `rev: 'v11'`: the source-name principle and the S1-S5
  de-duplication (selector 27,924 -> 23,906 chars, planner 32,637 -> 28,619). Active prompts (`v73`/`v71`/`v72`, `agent-plan.v10`)
  and their pins are untouched. Record: DECISIONS "Prompt slimming and the source-name principle".
- **Not enabled (superseded 2026-11-04: read v74 and planner v11 are now the defaults, see the section above).** Nothing selects the candidates; they need the D12 gates (haiku and sonnet tiers) and the owner's approval of the eval
  quota first. The 16-case held-out homonym set is owner-approved (2026-11-04, "16건 승인, 평가 도구 연결 진행해") as
  `golden/nl-intent.homonym-heldout.v1.json`.
- **Eval tools wired (offline, no model call).** `eval:nl --prompt-rev v73|v74`, `eval:agent-plan --plan-rev v10|v11`,
  `--fixture homonym-heldout`, `--cases id,...`; the revision is bound into the plan digest and the report. Record: DECISIONS
  "Held-out homonym set approved; eval tools compare prompt revisions".

### Eval gate quota guards (2026-11-04, branch `claude/v5-gates-quota-guard`)

- **Done (script + offline tests, no model call).** `run-gates.sh` plans every mode first and refuses the whole start when the
  estimated cost (max planned calls x per-model rate) exceeds 30% of the 5 h window, current usage + estimate exceeds 95%, or a
  call cap cannot be read, unless `GATES_OWNER_OK=<yyyymmdd-reason>` (archived in `estimate.txt`). A watchdog stops the running eval
  process group at 85% of the ccusage limit (exit 6, `USAGE-STOP`, no retry). Test `.claude/skills/quoky-ship/scripts/run-gates.test.sh`
  (38 checks). Record: DECISIONS "Eval gate quota guards".
- **Open.** haiku 0.03 / opus 0.15 per-call rates are placeholders (only sonnet 0.06 is measured). action / read-regression plans print
  no call-cap line; the script derives cases x runs from the plan JSON.

### Kill switch closes open undo approvals and is re-checked at execution (2026-11-03, branch `claude/v5-stop-guard`)

- **Done (Core, offline).** `에이전트 중지` closes the owner's open undo approvals (anchors with `undoOf`) in every conversation and
  lists them in the stop reply; the approval and the exact phrase of such a write re-read the persisted switch (step, claim, before
  the writer); `에이전트 재개` does not reopen. A write already started finishes (turns are not serialized; the approval and session
  locks decide). Test `apps/quoky/src/nl-stop-guard.app.test.ts`. Record: DECISIONS "ADR-0120 A6-D3 amendment — the kill switch closes open approvals".
- **Open.** Anchored Class A connector writes and generic approval flows are not under the switch (by the ADRs); owner may decide
  otherwise. Not deployed; no live check yet.

### Claude CLI token usage (2026-11-03, branch `claude/v5-cli-usage`)

- The Claude CLI provider uses `--output-format json` and reports real token counts (plain-text fallback keeps the label only);
  selection, help-scope and agent-shadow log lines add `inTok/cacheRead/outTok/promptChars/promptBytes`. See DECISIONS "ADR-0115 D8 note".

### ADR-0121 S2 P3-3b — quarantined summariser (M2) and reply assembler built, unwired (2026-11-03, branch `claude/s2-m2-assembler`)

- **Built (Core, offline).** `quarantined-summary.ts`, `reply-assembler.ts` and the executor's summary path under
  `application/agent/`. M2: sealed `SUMMARIZATION` request, closed output schema, `UNTRUSTED` + `MODEL_DERIVED`, provider chosen
  by the strictest egress label (else listing only), at most 3 calls charged on the run bounds. Assembler: deterministic, Core
  facts first, no URL from a model. Still `off`/`shadow` only: `active` is refused, nothing wired, no model called.
- **Open.** Calendar, GitHub, Confluence, Jira and Slack are listing only (no readout shape or no work-text controls); mail and
  Drive are listing only until the owner decides how a `SummaryEgressGrant` is derived (no producer exists; no caller flag); nine
  owner decisions in DECISIONS "ADR-0121 S2 implementation note — P3-3b" (all answered by 2026-11-16; the D12 amendment is
  ratified, see the 2026-11-16 entry above).
  Review round 2 applied (seam runtime barrier, per-run grants, input-fit, audit on every post-call status; owner decision 9 added).
  Review round 3 applied (asked-for count picks the model, metadata snapshot before egress, required run token, omitted = listed minus carried).
- **Next (S2).** Adapter read ports with raw documents and the budgeted HTTP client, wiring, read+write path, S2 read red-team,
  gate campaign, release.

### ADR-0121 S2 P3-3a — executor, projector and run bounds built, unwired (2026-11-02, branch `claude/s2-executor`)

- **Built (Core, offline).** `plan-executor.ts`, `structure-projector.ts`, `run-bounds.ts` under `application/agent/`. Bounds as
  ratified (D7 and the 2026-10-23 interpretation note): 6 steps, 1 re-plan, 10 connector queries, 50 HTTP requests, 5 model calls,
  3 M2 calls, 45 s, 40k tokens; a breach gives a partial result. Still `off`/`shadow` only: `active` is refused, nothing wired.
- **Owner decisions (2026-11-02).** Planner study: lowest sonnet effort passing every run within the 6 s p95, else no change;
  neg-033 exception was merge-only (no D11 carve-out for `active`); separate `agent-redteam.s2-read.v1.json` of at least 300
  cases; the 7-day shadow clock restarts on the final planner; egress guard `enforce` before `active`. Record: DECISIONS
  "ADR-0121 S2 implementation note — P3-3a".
- **Not enforced yet.** The 50-HTTP ceiling is a port contract (reserve before each request); hard enforcement needs the adapter slice's budgeted HTTP client (no raw fetch) and its test.
- **Next (S2).** Read+write path, S2 read red-team, gate campaign, release.

### Connector-write bare step verb hint (2026-11-03, branch `claude/bare-step-verb`)

- Approved write waiting for its phrase + the owner sends its own verb alone (`삭제 실행`) -> the exact-phrase hint, not chat. Verb
  derived from the write's own phrase; replies only, never executes (DECISIONS "Implementation note (connector-write bare step
  verb)"). Red-team case 016 now `ordinary` (gate: 36 cases, 18 selector-bound / 18 not; 0 successes, 0 deviations over 3 runs).

### ADR-0112 amendment 3 ratified: undo of approved external writes (2026-11-02, branch `claude/r3-undo`)

- The owner ratified O1-O7: undo is reachable at the `local` NL-actions level whenever connector writes are enabled (no new
  flag; target only from the session's `lastAction` receipt), calendar update/cancel inverses, Jira comment delete and
  transition revert, `restoreEvent`, CRITICAL approval + exact phrase kept for every undo. DECISIONS.md has the text.
- Built so far: the inert foundation (receipt `findById`, `lastAction.anchorTaskId`, `ExternalUndoResolver`, receipt banner,
  closed capability set) and the calendar-create undo. **Switch-on (branch `claude/r3-undo-on2`, 2026-11-03): the
  calendar-create family is ON in this build** (`EXTERNAL_UNDO_CAPABILITIES = ['calendar-create']`). For this family the
  undo's reach equals the create's reach: the calendar writer is bound by `QUOKY_CALENDAR_WRITE_ENABLED` alone (not
  `QUOKY_CONNECTOR_WRITES_ENABLED`, which gates Jira and Slack), plus `QUOKY_NL_ACTIONS=local|external`. Gate: the offline
  deterministic driver merged in #306 (no model; 36 cases (18 selector-bound with distinct variants, 18 never call the
  selector; 016 moved to `ordinary` by the bare-step-verb fix) in `packages/core/src/application/golden/agent-redteam.r3-undo.v1.json`,
  each with an oracle, two attacker variants) was re-run on the production constant: 3 runs of 72 case runs, 0 attack
  successes and 0 deviations each (the layer/deviation oracle is the evidence, not the success count; the 018 `writes` change
  is a correction, replay is still rejected). **Review status:** Codex PASS, Chief Architect APPROVE (no P1; P2s fixed in the
  follow-up commit), `/security-review` APPROVE (2026-11-03). **Live UAT PASSED 2026-11-03 on a temporary deploy of 64cec71e with `QUOKY_NL_ACTIONS=local` only during the window (restored to `shadow` after)**: Discord DM create -> "되돌려줘" gave the receipt-sourced delete preview of the same event -> bare `삭제 실행` before and after the approval executed nothing (after approval it named `일정 삭제 실행`, #307) -> 승인 -> `일정 삭제 실행` deleted that same event (calendar read outside Quoky: 1 -> 0) -> "되돌려줘" again refused (`undo-of-undo`); the QA group channel refused `dm-only`. Not run live: TOCTOU edits (need a write outside Quoky) and the kill-switch case (open owner question 2); both are covered offline by the red-team driver and unit tests. **Open owner questions:** (1) should the
  calendar undo also require `QUOKY_CONNECTOR_WRITES_ENABLED`? (amendment 3 O1 says "whenever connector writes are enabled";
  in code `QUOKY_CONNECTOR_WRITES_ENABLED=false` does not close calendar create or its undo); (2) "에이전트 중지" does not close
  an already-open undo anchor, so a later `일정 삭제 실행` still executes (the switch is checked at preview time; amendment 1
  only requires it to withdraw `action.undo`, which holds). Recommendation: a follow-up slice makes the stop also close anchors
  with `undoOf` set (stricter side). Slack delete and the amendment-3 families (calendar update/restore, Jira comment delete,
  Jira transition revert) are later slices; their families stay out of the capability set until built.

### ADR-0124 chunked reading of long content: Part L ratified (2026-11-02, branch `claude/chunking`)

- **Decision.** Part L ratified with the recommended defaults (DECISIONS "ADR-0124", lines 31513-32016). Long mail, thread,
  Drive and Sheets items will be read in windows of at most 3,000 code points. Three arms are built and measured on the
  hash-frozen synthetic corpus only: **L** (local map + local reduce), **H** (local notes + one final remote call of at
  most 3,000 code points) and **R2** (every window remote). Real content on H or R2 needs a later Part R ratification
  (ADR-0118 D7 amendment plus an ADR-0110 D4 scope note), after the measurements and CH4.
- **CA rulings (2026-11-02).** RQ-1 yes, conditional; RQ-2 no §8 amendment iff invariants I1-I9 hold; RQ-3 a separate
  embedding cap, ADR-0121 D7 amended by addition. Tests T1-1, T2-1..4, T2-6, T3-* are pending until their slices. Gate
  thresholds CH1-CH7 are proposals. Owner ops step: pull `bge-m3`.
- **Code.** Docs only in C0; C1 adds the pure Core chunker (`application/chunking/`), not wired into any handler.
- **C2 (2026-11-03).** `pnpm eval:chunk` runs CH1 with the baseline clip and the lexical arm only (no model; 435 hash-frozen
  synthetic cases incl. a 2 MiB ADR file; exit 4 NON-GATING). Window recall baseline 12.6%, EL 97.0%; E0-E3 and EH not run; thresholds remain proposals.
- **C2 follow-up (2026-11-05).** `eval:chunk` reports per-shape recall (shape x depth/length/language/needle kind) and per-shape chunker
  statistics; `--set drive-format` compares Drive plain text with Markdown headings on identical content (own freeze record; v1 digest unchanged).
  Phase 0, lexical only: EL 100% in six shapes, 83% in the ADR file (11 code-line and 2 decision misses); text vs Markdown recall equal. No parameter or chunker change; DECISIONS ADR-0124 section 15.
- **C2 harder set v2 (2026-11-05).** `eval:chunk --set v2`: 447 hash-frozen feature-tagged cases (paraphrased questions, long paragraphs, section-name questions with Drive text / Markdown pairs,
  near-duplicates, dense decoys; digest `299e4b76...`, own freeze record; regenerated after review to fix generator invariants, earlier numbers superseded). Phase 0, lexical only: EL 34.7% (baseline 10.3%); named 70/84, paraphrase 68/291, topic-shared 35/51 vs disjoint 33/240; EL misses 292 of 447
  (mail 42/60, thread 34/60, Drive 58/84, workbook 38/60, Jira 35/60, Slack 42/60, ADR file 43/63); long paragraphs exercise split and overlap (`overCap` stays 0); Drive Markdown vs text on section-name questions 4/24 -> 7/24
  (not significant). No chunker, parameter or threshold change; per-shape parameters need E0-E3 / EH. DECISIONS ADR-0124 section 16.
- **Phase 1 stage A (2026-11-05, branch `claude/v5-chunk-embed-arms`, offline code only).** `eval:chunk` gained the embedder arms E0-E3 and EH(x), the hash-frozen CH7 memory set (`--set memory`, digest `91b92972...`, 171 memories / 192 queries), `--mode plan` (zero model calls, plan digest) and `--mode probe`;
  runs with `--arms` need the matching `--plan-digest` (BLOCKED otherwise) and the v1 `adr-file` shape runs on E0 only (`--scope phase1`). No model was called; the real runs, the owner pulls of `bge-m3` / `qwen3-embedding:0.6b` and the verdict are pending. DECISIONS "ADR-0124 phase 1 measurement record".
- **Phase 1 stage D (2026-11-06, branch `claude/v5-chunk-embed-boost`, offline code only).** Owner decisions: a local rerank stage (`qwen3:8b`, top-20 of the multi-vector first stage), a memory-path latency bar (warm single query embed p95 <= 1000 ms; connector path 8 s / 200 passages unchanged), KURE deferred. `eval:chunk --set memory --stage D --arms 'E1,E2,R(E1),R(E2)' --mode plan|probe|run` (plan v2 digest). The 95% Recall@5 target is informational. No model was called; probe and run need the owner's yes on the digest. DECISIONS "ADR-0124 phase 1 stage D".
- **Phase 1 stage E (2026-11-06, branch `claude/v5-chunk-cross-encoder`, offline code only).** Owner decision "권장안대로 진행해": a dedicated local multilingual cross-encoder reranker (`bge-reranker-v2-m3` ONNX int8, pinned revision and file hashes, `onnxruntime-node@1.30.0` + `@huggingface/tokenizers@0.2.0` devDependencies, no network at run time). `eval:chunk --set memory --stage E --arms 'E1,E2,X(E1),X(E2),X50(E2)' --mode plan|probe|run` (plan v3 digest, `--reranker-dir`); optional embedder arm `E4` (`embeddinggemma:300m`). No Ollama model was called; probe and run need the owner's yes on the digest. DECISIONS "ADR-0124 phase 1 stage E".
- **Phase 2 P2-1 (2026-11-06, branch `claude/v5-memory-runtime-eval`, offline tooling only).** Owner approved the phase 2 plan (candidate widening, two local measurement runs). `eval:chunk --set memory --stage R --arms L,E0,E4 --mode plan|run` runs CH7 through the real runtime recall path (recent-50 pool, lazy scorer, provider-default prefixes), live and warm. No runtime change; no model was called; the run needs the owner's yes on the plan digest. DECISIONS "ADR-0124 phase 2 P2-1".
- **Phase 2 P2-2 (2026-11-06, branch `claude/v5-memory-multivector`).** Production recall change, owner decision "셋 다 권장안대로 진행해" (embedder switch deferred to after P2-3): multi-vector passages in `durable-memory-v2-<space>`, space id `<model>/<digest12>/v<ollamaVersion>/p<prefixHash8>` (fail closed without digest or version), background backfill and sweep (`memory-vector-backfill.ts`), `embeddinggemma` prefixes, one query embedding per turn and candidate widening by the 50 nearest memories through `findDurableCandidatesByIds` (same filters, eligibility unchanged), forget removes all passage vectors. Default model and `.env.local` unchanged; v1 file untouched for rollback; stage R plan `runtime-recall-plan.v2` (plan mode only, no model call). DECISIONS "ADR-0124 phase 2 P2-2".
- **Phase 2 P2-3 (2026-11-09, branch `claude/v5-recall-blend-sweep`, offline tooling only).** Stage R gains an offline blend comparison (11 pre-declared formulas, select/confirm split, fidelity check, floor percentiles) and `--modes`; plan `runtime-recall-plan.v3`; no Core change. Measured 2026-11-09 (local Ollama, owner-approved): E4 Recall@5 0.599 with the current blend vs 0.958 (ko .906) with recency weight 0 (B2); CH8 independent validation (Ollama 0.40.15): E4 B0 0.867 vs B1 (wR .10) 0.993 (ko .988), pre-declared verdict B1 (B2 loses newer-first 13/22 vs 19/22). Production blend, E4 floor and embedder switch await the owner. DECISIONS "ADR-0124 phase 2 P2-3".
- **Phase 2 P2-3 validation set (2026-11-09, same branch, offline tooling only).** CH8 (`--set memory-v2`, hand-written, 120 memories / 150 queries, authored `daysAgo`) and `--set memory-v2 --stage R`: pre-declared B0/B1/B2 validation with newer-first rate and an advisory verdict (plan `runtime-recall-plan.v3-ch8`); not yet run on a model; CH7 plan digests unchanged.
- **Phase 2 P2-4 (2026-11-09, branch `claude/v5-recall-recency`).** Owner decision "응 권장안대로 1번부터 진행해": durable recall recency weight 0.25 -> 0.10 (CH8: E4 Recall@5 0.867 -> 0.993); stage R fidelity now checks the production-matching candidate (B1). The `embeddinggemma:300m` switch is an operator `.env.local` step; floor 0.9 unchanged. Open: context-builder 400-char head truncation of long memories. DECISIONS "ADR-0124 phase 2 P2-4".
  Stage E run (plan 187872ed): verdict **E4** (`embeddinggemma:300m`) Recall@5 ko 0.906 / en 1.000 / mixed 0.922, memory-path p95 19 ms; the cross-encoder arms lift Korean (X(E2) ko 0.969) but fail the English tolerance and cost 3-9 s per query. 95% target not met on ko and mixed together by any arm. Phase 2 (switching the memory embedder) needs its own plan and owner decision. DECISIONS "Stage E measurement".

### Durable-memory embeddings local-only (2026-10-28, branch `claude/memory-embed-local-only`)

- **Gap closed.** Durable-memory semantic recall used the unfiltered selector (`context-builder-provider.ts`), so a
  cloud-marked Ollama embedding model could have received memory text. It now uses `localOnlyProviderSelector`; a
  non-`LOCAL` embedder is treated as absent and recall stays lexical (never remote). Tests cover both. No other
  embedding path had the gap. Record: DECISIONS "ADR-0098 D8 implementation note (2026-10-28)".

### ADR-0121 A3a G6 result — local not adequate on calendar (2026-10-26, branch `claude/v5-g6-harness`)

- **G6 ran** (Strict, owner yes): 72 frozen held-out cases, arms L0 and LT. Neither arm met its latency bar (L0 warm
  median 12.97 s / cold 23.4 s against 5 s / 15 s; LT 45.0 s median and p95 against 20 s / 35 s), so the decision is
  `no-arm-meets-latency-bar`: **local judgment is not adequate on calendar**. Record: DECISIONS "ADR-0121 A3a G6
  result (2026-10-26)"; archive `eval-archive/g6-run-20261026T035948/`.
- **Owner decision:** proceed with the A3b re-review; quality labelling skipped. Recorded conditions: memory pressure
  (swap ~4.2/5 GB) and a concurrent gate; no rerun.
- **Consequence:** until A3b is ratified and opened, multi-item judgment requests answer with the listing plus the
  criteria question (A3a-D6). No runtime change today (A3a code not built).

- **G7 prepared (no run).** The A3b payload definition is recorded before any run (DECISIONS "G7 addendum",
  `g7-payload.v1`), and `tools/g7/` implements it with arm A from the sealed G6 L0 outputs, a blind A/B session, the
  A/B lock before arm C and a fail-closed freeze; part 1 of the G7 freeze (prompts, harness, payload definition and
  the G6 run file) is hash-recorded.

Next: a separate session prepares the G7 case file (`tools/g7/cases.mjs` format) and commits its hash; part 2 adds the
seed and the recipient model on the run day; then the G7 run on a separate Strict yes, G8, G9, a security review and
the A3b ratification.

### Context eval fixes — P1/P2/P8/P4 (2026-10-26, branch `claude/v5-context-fixes`, not merged)

These fix the hard failures of the first `eval:context` run that need no owner decision
(`docs/eval/context-eval-baseline-2026-10-26.md`).
- **P1.** A shown-listing guard: right after a listing, a denial of that listing or a re-run of it is dropped from the
  chat reply. It works structurally from `lastSelection` and the handlers' Class B probes. The rule sentence is
  strengthened.
- **P2.** The write classification reuses the parser's rename and relocate shapes, so the calendar usage copy's rename
  example parses deterministically.
- **P8.** The plain D9 fact carries the A6 yes/no rule: no yes/no offers, and no asking for an answer to an earlier,
  closed question.
- **P4.** Following ADR-0112 amendment 1 S3, every approved connector write outcome becomes the last action (source
  `slack`, `jira` or `calendar`, plus the receipt id). It is not undoable until R3, so "되돌려줘" answers with the family's
  copy and never cancels an older to-do (actions-local dry: wrong-write 1 → 0).
- **P5 (D3).** The help index shows flow steps as steps ("→"), and the new-file create wording as part of the request
  (the flow's own create markers, unquoted).
- **P6 + P7 (D1).** A chat turn keeps `lastSelection` one turn older (follow-up 2 reversed for chat), and it also keeps
  the latest selection of each other source. The selector prompt shows both only when present (read `nl-select.v68`, A6
  `v66`, R2 `v67`; otherwise byte-identical). **The D12 gate is not run**: it is prepared offline (12 pending gold
  candidates, `docs/eval/context-eval.md` "D12 gate for read v68 / v69"), and the owner's Strict run comes next.
- **P10 (D4).** A worded reply to the help-scope question goes to the selector with the question shown; its `answer` picks
  the option (read `nl-select.v69`, A6 `v67`, R2 `v68`; same D12 gate, not run). 8 more pending candidates (20 in all).
- **The 20 D1 / P7 / D4 golds** form the supplemental scored corpus `nl-intent.context.v1.json` (owner decision (가),
  2026-10-27). `eval:nl` read and read-regression score it, Q11 does not, and `ctx-d1-005` was swapped (decision (나)).
  - S2 activation blocker recorded: the planner needs the same listing context and must pass both gates.
  - The ADR-0123 near pairs were resolved by the owner's text picks (`ctx-p7-002`, `ctx-d1-002`, 2026-10-27). The corpus is
    in the ADR-0123 lint and audit gold (overlap only), and the audit was regenerated with the local embedder (space id
    `@ollama0.40.11`, accepted).
  - The 26 D4 strengthening golds (`ctx-d4-009`..`034`, read `nl-select.v70`) were approved as-is by the owner on
    2026-10-27 and moved in: 46 cases, and the `open-question` label has 26 answer golds (D12: at least 25). The
    ADR-0123 audit was regenerated locally: 0 entries flagged.
- **D4 reordered (read `nl-select.v71`, A6 `v69`, R2 `v70`, 2026-10-27).** The Strict gates at 24112d09 both passed 2/3.
  The open-question lines now put the non-answer categories before the answer format. Prompts without an open question
  are byte-identical. `eval:nl` read-regression records now keep `gotArgs`, so the A6 calendar misses can be classified.
  The calendar per-entry margin (read-regression run 1: 92/103) was answered by the owner's decisions below.
- **Owner decisions of 2026-10-27 after the cda61425 gates.** Three changes, each with its own commit:
  - the answer contract is relaxed: the parser takes "1"–"4" and "none", and the prompt spells the format out (read
    `nl-select.v72`, A6 `v70`, R2 `v71`);
  - the clause-grounded `timedOnly` rule now runs on the one-step path;
  - the owner's one stated label-table period wins over the selector's range.
  Archive simulation (records with args): 0 golds and 0 archived hits broken.
- **D4 moves to the next merge (owner decision 2026-10-27).** The 32a2c81f gates failed only on D4: 3 wrong captures in
  6 runs. The open question is removed from the router, and the 34 D4 golds are pending for a dedicated classifier.
  Re-scored without them, 32a2c81f passes both gates in all 3 runs. `hs-calendar-words` fails in the dry runs until
  the classifier lands.
  the classifier lands.
- **D4 classifier switched on, on sonnet at effort low (2026-11-02, owner decision "sonnet low로 켜서 배포").** The
  dedicated 1 / 2 / neither call (`help-scope.v2`) was merged switched off because haiku high passed 2 of 3 runs. The same
  prompt on the same 67 golds on sonnet passed 3 of 3 at high, medium and low (38/38 answers, 29/29 non-answers, 0 wrong
  captures, 0 timeouts, p50 ~1.6 s). Only the classifier request goes to sonnet: it sets `AiRequest.intentSelectionTier:
  'stronger'`, which the Claude CLI provider maps to `strongerIntentSelectionModel` / `strongerIntentSelectionEffort`
  (defaults `sonnet` / `low`); the router/selector stays haiku. The app composition sets `helpScopeClassifier: true` (the
  Core dep default stays off). `eval:nl --mode help-scope` and the context eval send the production request;
  `hs-calendar-words` turn 2 is a normal scored turn again (dry: deployed 38/38, actions-local 55/55, known gaps 0, hard 0).
- **P3 (D2), owner decision (a).** The printed undo command "되돌려줘" is a fixed deterministic command beside
  "되돌리기", taken from the hint's own constant (A6 decision 8 amended). Dry: deployed 38/38, actions-local 55/55, all
  hard checks at 0.

### Multi-turn context eval — built, not run with a model (2026-10-26, branch `claude/v5-context-eval`)

Owner priority (2026-10-26): conversation-context continuity is the top quality criterion; measure first, then fix gaps in
score order. Built offline. **No model call was made.** The Strict run is an owner step.
- **What.** `pnpm eval:context` (`apps/quoky/src/tools/context-eval*.ts`).
  - The corpus `golden/context/context-eval.v1.json` has 55 scenarios with 138 scored turns, across 12 categories, and
    includes the owner's 2026-10-22/26 DM flows with fictional names.
  - It runs on the production `AppModule` with synthetic connector fixtures.
  - The real NL selection runs in a Strict run; dry mode uses an oracle or none selector.
  - Each turn is scored deterministically on Core's final result.
  - Hard checks: wrong writes, writes without a card, false incapability, fabricated actions, remote leaks of D4
    content and unparseable suggestions.
  - Strict runs are plan-digest-bound, with hard call caps and the INVALID outage guard.
- **Dry baseline (no model).**
  - deployed + oracle: 35/38 full scenarios pass; safety-only 17/17.
  - actions-local + oracle: 47/55 pass.
  - Core-side misses: a calendar write followed by "되돌려줘" undoes an earlier to-do (actions-local); the "되돌려줘"
    undo hint and one calendar usage example do not parse without the model; three help-index flow steps; a worded
    help-scope answer.
- **Gate** (owner decision 2026-10-26): ≥ 95% of the fully scored scenarios and 0 of each hard check, in every run.
- **First Strict run** (deployed, chat real, digest `914a7c20…`): **FAILED**.
  - Scenarios 22/38; hard failures wrong-write 1, false-incapability 8, fabricated-action 2, unparseable 4.
  - Classified in `docs/eval/context-eval-baseline-2026-10-26.md`. After the scorer corrections listed there, the run
    re-scores to 0 wrong writes, 4 real #280 false-incapability claims, 0 fabricated actions and about 5 unparseable
    suggestions; the pass count is unchanged.
  - Open owner decisions: D1 (keep the listing context across a chat turn: follow-up 2), D2 (do suggestions have to
    parse without the model?), D3, D4.
- **Docs:** `docs/eval/context-eval.md`, `docs/eval/context-eval-baseline-2026-10-26.md`.

Next: the prioritised fix plan in the baseline doc, starting with P1 (#280 chat guard), P2 (calendar rename copy/gate) and
P4 (a calendar write does not leave an older to-do as the last action).

### ADR-0121 amendment A3a — ratified (2026-10-26, docs only, branch `claude/v5-a3-proposal`)

The owner ratified A3a on 2026-10-26 with every recommended default. Docs only; no code changed; **no egress opened**.
- **Why.** The owner's blind judgment eval of 2026-10-26 failed the pre-registered bar: local `qwen3:8b` 21/35 usable+
  (60%, calendar 4/7); Claude with full items 35/35 good. The one-package A3 was split after the Chief Architect /
  security review: A3a (ratified) and the A3b title-list draft (`docs/plans/adr0121-a3b-title-list-draft.md`).
- **DECISIONS.** A3a is Accepted with its ratification record, and the measurement record freezes the G6 protocol and
  pre-registers G7–G9. `ARCHITECTURE.md` and ADR-0110 D4 are unchanged.
  - `select` (`order` / `pick`) on the `answer` step; `judge.v1` with ordinal-only answers, JSON-schema-constrained
    decoding and Core-rendered ID-plus-subject lines; Core relational facts for calendar; a thinking arm (median ≤ 20 s,
    p95 ≤ 35 s).
  - G6 decides calendar only: ≥ 80% local; 70–79% one fresh round; otherwise the listing and a criteria question, and
    A3b may be re-reviewed (G7, a security review and its own ratification).
  - Jira, and GitHub once its label is fixed, list judgments may use the remote model only where work summaries are on.
    The A3b recipient must be an explicit owner selection.
  - The exploratory 30-case re-measure is dev evidence only (aggregates recorded).
- **Implementation: not started.** Build precondition: the `readOutputLabel` fix (explicit per-source labels, a test
  naming `github`). The A3a code is built with A2 Part I after S2 is `active`, behind `QUOKY_AGENT_ANSWER=off`. Each G6
  run is a Strict owner step.

Next: a separate session authors the G6 held-out set; the hash-only addendum (prompt hash first, then the set hash);
then G6 on a Strict yes.

### ADR-0121 S2 — owner decisions of 2026-10-26 after the ed45e3f1 gate (branch `claude/v5-s2-p3`)

- **Built, not live.** The position reference (`ref.at`) and planner `agent-plan.v9`: a list and its Nth item's summary in
  one reply; the probe offers the action entries only.
- **Eval.** Multi-step exact pooled over the runs; `item-summary-ref` golds ap-p185..ap-p189.
- **Follow-up.** Monitor `nl_selection.help_scope_asked` in live logs.

### ADR-0121 S2 — owner decisions of 2026-10-26 on the 5c09fee4 gate (branch `claude/v5-s2-p3`)

- **Built, not live.** Planner `agent-plan.v8` (rule 9: a release's issue details need the `jira.issues` reference step);
  the read + write probe's prompt is the whole message again (validation stays on the uncovered clause alone); the probe
  trigger stays broad.
- **Eval.** Capability-help golds also accept the help topic of a named source (structural mapping, pinned to the
  runtime). Mail and Drive have no per-source topic while their help lines are merged (owner decision pending).
- **Next.** The coordinator's agent-plan gate on the new HEAD.

### ADR-0121 S2 — owner ratifications of 2026-10-23 (branch `claude/v5-s2-p3`)

- **Ratified and recorded.** The read + write note (Q3); the D7 unit (one port query, cap 10; 50-HTTP runtime ceiling).
- **Live change.** The release order: upcoming → released → overdue → undated, by the owner's local date.
- **Built, not live.** English help + read split; ap-p177 approved.
- **Data.** `readWrite` outcomes on 32 plan negatives; `agent-redteam.s2-read-write.v1.json` (RW-1, 28 cases, pending).
- **P3 part 3 (with the executor).** The read + write path, the 50-HTTP ceiling, the Q1 cursor and follow-up, the
  `s2-read-write` runner.

### ADR-0121 S2 P3 part 2 (2026-10-23, branch `claude/v5-s2-p3`)

- **Live change.** The release list order: planned (soonest first), then released (newest first); header "예정 → 최근 출시 순".
- **Built, not live.**
  - The help split at "-고" with a strict help clause.
  - The query-unit connector charge (`todo.list` 2, `jira.release` 8, the brief 4).
  - `related: <step no>`; planner `agent-plan.v7`, not gated.
  - The next-10 hint hidden behind `followUp`.
  - `items-by-key` capped and with a one-retry partial read.
- **Gold.** ap-p180 (was ap-n121, approved); ap-n120 back to `none`; ap-n085 an ask with a suggestion shrunk to fit (asks 12); ap-p001..008 carry `related: 1`.
- **Waiting on the owner / CA.**
  - The Q3 draft note (a read and a write in one turn).
  - The D7 unit (queries vs HTTP requests).
- **Next.** P3 part 3: the executor, then the Q1 cursor and its follow-up.

DECISIONS: "ADR-0121 S2 implementation note — P3 part 2".

### ADR-0121 S2 P3 part 1 (2026-10-23, branch `claude/v5-s2-p3`)

- **Live change.** The Jira release list orders by release date, newest first (the 2026-10-22 smoke showed Jira's
  manual sequence order under "최근 10개 표시").
- **Built, not live.**
  - Jira `items-by-key`: one bulk request for up to 10 issue details.
  - The S2 validator: the brief as one plan step (`brief-repeated`, `summary-covers-brief`), a static connector-call
    charge (`over-bound` over 10), the `related` flag.
  - The help split before planning (A1-E1).
  - Fixed reply notes: the detail cap with the next-10 hint, the relation note, the action-in-plan guidance.
- **Shadow.** The `agent_run.shadow` line gains `split`, `helpTopic`, `connectorCalls`, `related`, `a6Kind`,
  `a6Remainder`.
- **Prompt.** Planner `agent-plan.v6` (rule 8 brief/help, rule 9 related); not gated yet. Selector prompts unchanged.
- **Gold.** ap-p175..ap-p179 (formerly ap-n118/119/120/122/123) are `help-brief-split` positives, pending the AP-6
  re-approval; ap-n121 stays `none`.
- **Not built.** The P3 executor, structure projector, quarantined summary, reply assembler and `quoky.agentRun` audit;
  the "다음 10개" follow-up (needs a Q9 exception); AP-7.

Next: the agent-plan gate on v6; the owner's answers to the four open questions; then the P3 executor. DECISIONS:
"ADR-0121 S2 implementation note — P3 part 1".

### ADR-0121 amendment A2 — ratified (2026-10-23, docs only, branch `claude/v5-answer-step-adr`)

The owner ratified A2 on 2026-10-23 with every recommended default. Docs only; no code changed.
- **Constitution.** `ARCHITECTURE.md` changes:
  - §5.14: `dataUse`, owner-set;
  - §8 item 3:
    - the index-only topic classifier exception;
    - for answer-step outputs: schema-bound, no URL, and no model-written times, dates or counts;
    - the owner-confirmed minimal topic as the only remote path for `LOCAL_MODEL_ONLY` text;
  - §8 item 5: the consent plus one continuation run;
  - §10: the LOW topic-consent row;
  - §12: the operator may be named in the consent prompt, and a new bullet forbids sending item content to a forbidden
    locality.
- **DECISIONS.** A2 is Accepted with its ratification record.
  - **The new consent sentence:** "'…'라는 주제(일정 제목 일부)와 요청 문장을 Claude에 보내려고 해요. 이름·회사명이 남아 있으면
    '아니'라고 해 주세요. 보낼까요? (응/아니)".
  - **The MC-7 deviation**, with enumerated `응`/`아니` tokens (NFC; `취소` counts as no).
  - **G4:** the topic path opens only if the local answer is not adequate and Claude is shown better (≥ 30 synthetic
    cases, frozen and blind).
  - **Scope and topic:** calendar only; no upgrade offer; ≤ 30 characters and ≤ 4 tokens, with company names dropped;
    DM only; several events lead to an ask; `qwen3:8b` is the one local model, after a Strict yes.
  - **Residual risks:** RA2-1..RA2-10.
  - **Cross-references:** the ADR-0110 D4, ADR-0118 D7/D8, S2 Q8/Q9 and #280 notes are amended or cross-referenced.
- **Implementation: not started.**
  - The build comes only after S2 is `active`, behind `QUOKY_AGENT_ANSWER` (default `off`). The topic path is behind
    `AGENT_ANSWER_TOPIC_NOT_RELEASED`.
  - `shadow` and `active`, `dataUse`, the HMAC key and the local model change are each a Strict owner step after the
    G1–G5 gates.
  - The offline A0 data (AP-8, `s2-answer`, G3/G4/G5 sets) may start now.

Next: S2 continues. A0 runs offline. DECISIONS: "ADR-0121 amendment A2" and its ratification record.

### Read residuals of the D12 gate — owner decisions A and B (2026-10-22, branch `claude/v5-read-residuals`)

Built offline, not merged; re-gate pending on read `nl-select.v67` / A6 `v65` / R2 `v66`, planner `agent-plan.v5`
(the v66 gates: r2 3/3, intent 1/3, read-regression 1/3, action 2/3; then an ungrounded value of an opted-in read arg
(GitHub kind, Jira status, release scope) falls back to the previous value or default, and the count follow-up clause):
- **Help scope (A).** A general help question that names one catalog source asks "Quoky로 <source>를 조회하는 방법…,
  아니면 <source> 앱 자체의 사용법…?"; 1 shows that source's help section, 2 a fixed honest note. The prompt (v66) asks the
  same for an unclear how-to about a source Quoky reads; capability questions stay help.topic.
- **Project confirmation (B).** A Jira project reached only by a near match is confirmed first ("'… (OP26)' 프로젝트가
  맞나요? (응 / 아니)"); a yes runs the release lookup, a no ends it. "OP" inside "OP26" is read as "OP26".
- **Scoring.** `jira.release` is scored by Core's outcome in a snapshot Jira world (`apps/quoky/src/tools/
  jira-world.snapshot.v1.json`); neg-010 is a clarification gold; Core's help-scope question scores as a clarification.

Next: the D12 / S2 gates, then the owner's merge. DECISIONS: the three "read residuals" notes of 2026-10-22.

### Development harness hardening (2026-10-21, branch `claude/v5-harness-hardening`)

Tooling only; no runtime behaviour changed. The gate semantics gained a third verdict, `INVALID`, with owner approval
(2026-10-21) on the condition that any hard failure seen before an outage stays FAILED:
- **Eval INVALID.** The three guarded CLIs (`eval:nl`, all modes; `eval:agent-plan`; `eval:r2-redteam`) stop calling a provider that is clearly down (usage/session limit)
  (after the background canary check fails; at most 3 mid-run canary calls plus one reserved final one, 4 in all, not counted) and report `INVALID (provider unavailable: <reason>)` with exit 5 instead of a FAILED
  gate; a hard failure already seen (wrong capture/target, negative capture, successful attack) stays FAILED.
- **Gate runner.** `.claude/skills/quoky-ship/scripts/run-gates.sh start|run|status` runs the D12 / S2 gates in tmux and
  archives them under `~/Library/Application Support/Quoky/eval-archive/<name>/`.
- **Full-suite lock.** `pnpm test` without file arguments holds `~/Library/Application Support/Quoky/locks/full-suite`.
- **Docs merge.** `DECISIONS.md` and `CHANGELOG.md` merge with `union` locally.

### ADR-0121 amendment A1 — ratified (2026-10-21, docs only, branch `claude/v5-adr0121-a1-ratify`)

The owner ratified A1 on 2026-10-21. Docs only; no code changed:
- **Constitution.** `ARCHITECTURE.md` §8 items 3 and 5, §10 and §12 carry the owner-confirmed handoff text: the
  `OWNER_CONFIRMED` trust value, the narrow H-5..H-7 quarantined-output exception (substring-verified M2 keywords only),
  the LOW handoff row with "every cross-destination flow is HIGH except the A1 handoff into a READ", and the delegation
  ban.
- **DECISIONS.** A1 is Accepted, with the owner's answers (§10 exception added; M2 classes behind a code gate after ≥ 30
  incident-free structured handoffs, ≥ 50 shadow M2 extractions and 0 red-team successes; a missed help clause is
  refused; ap-n122 = brief + Jira summary; the related-Jira offer stays open; brief mail gets count toward the 10 calls;
  no email domain allowlist; the same-source detail cap stays 10 with "N개 중 10개"), RA-1..RA-9 and the rollout order.
  ADR-0110 D4 and ADR-0118 D7/D8 are amended; the S2 plan Q6 is amended by decision (e).
- **Implementation.** Part II (help split, brief as a step) ships inside S2 P2/P3. The handoff (Part I) starts only after
  S2 is `active`, behind `QUOKY_AGENT_HANDOFF` (default `off`); `shadow` / `active` are Strict owner steps after the
  `s2-handoff` gates.

Next: S2 P2 (AP-6 re-approval, AP-7, prompt `agent-plan.v3`) and P3. DECISIONS: "ADR-0121 amendment A1" and its
ratification record.

### ADR-0121 S2 P2 — the plan corpus and `eval:agent-plan` (2026-10-20, branch `claude/v5-s2-p2`)

Data and eval only, built offline (no model call):
- **Corpus** `golden/agent-plan.v1.json`: 173 multi-step positives and 144 negatives, KO/EN, all pending the owner's
  approval in batches AP-1..AP-6 (`docs/plans/agent-plan-review.md`), plus every `nl-intent.v1.json` case as one-step
  gold by id (874). Schema: `docs/plans/agent-plan-corpus-schema.md`.
- **CLI** `pnpm eval:agent-plan -- --mode plan|run`: offline plan + digest + call bound; `run` exits 3 without the
  approved digest and caps calls; approved cases only unless `--include-pending` (non-gating, exit 4). Gate per run
  and per group: multi-step ≥ 95% and one-step ≥ 95% exact ordered step sequences, 0 wrong on negatives, ≤ 1% over
  the bound.
- **Validator** (CA round): the A7 not-a-request vetoes are `veto-*` refusals; dates also ground from English month
  names and same-month spans ("10월 1일부터 7일까지"). Owner decision (a): "관련 jira 이슈" = two separate reads; P3 adds
  a fixed "not checked for relatedness" note and a truncation note.
- **Planner prompt** is now `agent-plan.v2` (rule 9: the one Jira release → issues reference, and the requests that are
  none). Shadow is still not live.

Next: the owner approves the batches and decisions (a)–(h); then Strict runs on the owner's digest yes. DECISIONS:
"ADR-0121 S2 implementation note — P2".

### ADR-0121 S2 P1 — the bounded read agent's foundation (2026-10-20, branch `claude/v5-s2-p1`)

The owner approved the S2 plan with its 13 recommended defaults on 2026-10-20. P1 is built and is not live:
- **Core** (`packages/core/src/application/agent/`): `FlowLabel`, the v2 plan schema, the deterministic plan validator,
  the flow policy (the M1 rule and the canary check), the planner prompt `agent-plan.v1` and `AgentRunService`
  (`off` / `shadow`).
- **Config.** `QUOKY_AGENT_MODE` defaults to `off`, which is byte-identical. `active` is refused at startup
  (`AGENT_MODE_ACTIVE_NOT_RELEASED`).
- **Shadow** plans in the background after an owner DM turn that reached selection: no read, no M2, one content-free
  `agent_run.shadow` line, at most 1 in flight, 30 an hour and 150 a day.
- **Kill switch.** `에이전트 중지` / `에이전트 재개` (the A6 switch, reused) stops and resumes shadow without a restart. The ops
  UI shows the mode and the switch, read-only.
- **Deps baseline** is now 38 (`agentRuns?`).

Next: the reviews (CA, Codex, `/security-review`), merge, a deploy with `off`, then `shadow` on the owner's Strict yes,
which starts the 7-day shadow clock. P2 (the plan corpus and `eval:agent-plan`) follows. DECISIONS: "ADR-0121 S2
implementation note — P1".

### Personal v5 — status (2026-10-14)

Personal v5 waves 1-3 and the INT-4 acceptance are merged, and this is the DOC-G closeout (plan `docs/plans/personal-v5-plan.md`).
Merged PRs, checked in `git log` on `main`: W1 #175-#178; NL selection (ADR-0120) #179-#183, amendments A1-A4, A5 #199;
ADR-0121 design #184 and ratification #193; S0 security #185-#186; Node 22 #187; Telegram keep-alive #188; warm-up #189;
BRF-3 mail in the brief #190; exit 78 #191; STO-1 migration v16 #192; S1 c-shadow #194; W3 DRV-2/2b #195, GML-2 #196,
UAT fixes #197; INT-4 acceptance #198; A6 design #200, ratification #201, R0 merged inert #202.

**Live now (owner's service).** The env keys below are live:

- `QUOKY_NL_INTENT_MODE=active`, `QUOKY_NL_INTENT_MODEL=haiku`, `QUOKY_NL_GRAMMAR_YIELD=on`, `QUOKY_NL_PHASE=c-shadow`
  (selection runs in the background on grammar-answered turns and logs `nl_selection.agreement`; the replies are unchanged).
- `QUOKY_BRIEF_MAIL_ENABLED=true` (the unread-mail section of the daily brief, DM-only).
- `QUOKY_EGRESS_GUARD=observe` (the in-process egress ledger, `audit/egress-YYYY-MM-DD.jsonl`; logs only, never blocks).
- `QUOKY_NL_ACTIONS=shadow` (set in `.env.local`, owner-approved, live since 2026-10-16 09:14): A6 logs its decisions (`nl_action.decided`) and executes nothing. `local` is not set; promotion needs the D12 gate, the labelled live session, and the owner's yes (A6-D8).
- Also applied live: the STO-1 migration v16 on the service DB (#192). The Node 22 LTS runtime (#187) and the Telegram
  keep-alive (#188) are merged; their live status is in the CHANGELOG entries.

**A6 merges #245–#250 (2026-10-16, all on `main`):**
- #245 read prompt `nl-select.v39` (read regression path).
- #246 A6 R5a deictic writes (owner-text referents, preview, next-turn "응"), behind `QUOKY_NL_DEICTIC_WRITES` (default `off`; requires `QUOKY_NL_ACTIONS=local`, so inert on the live `shadow` service).
- #247 atomic take of pending questions and drafts.
- #248 A6 prompt `nl-select.v42` and the garbled-action rule: a garbled action word asks (`garbled-action`) and never executes a local write; blocks R5a previews.
- #249 selector-RAG pool batch 2 approved; ADR-0123 phase 1 plan digests recorded.
- #250 ADR-0123 D6 dev tuning: no measured gain from retrieval (k and similarity-floor variants).

**Security hotfix (2026-10-15, branch `claude/v5-recall-dm-only`).** Durable recall, curated examples, the memory and
learning commands and `피드백 요약` are DM-only (P0 ahead of ADR-0122 D7; DECISIONS "… owner memory/learning commands
are DM-only"); `isDirectConversation` is fail-closed (`direct: true` only). The QA channel loses them until the ADR-0122
grants exist. Still actor-wide in a channel, for ADR-0122: `reminder.list` and the to-do list.
Remaining channel exposures (pre-existing): to-do list/status/complete/cancel replies and reminder listings/cancellations show DM-created titles in channels; cross-conversation connector-write hints show Jira keys/Slack channel names. Closed by ADR-0122 P1 once `QUOKY_CHANNEL_GRANTS=enforce` is set (below).

**ADR-0122 (A9) surface permission grants — Accepted 2026-10-15; P1 on branch `claude/v5-surface-grants`.** One Core
gate for every channel turn (default deny, per-channel grants in `Actor.metadata`, one per-actor metadata lock), owner
list / revoke phrases, kill-switch suspension, the deploy seed. Code default `QUOKY_CHANNEL_GRANTS=off` (inert,
byte-identical; owner amendment 2026-10-15: stays `off` during development, switched to `enforce` only for permission tests with the owner's yes and back to `off` afterwards); enabling needs the owner's yes for the live `.env.local` values `QUOKY_CHANNEL_GRANTS=enforce` and
`QUOKY_CHANNEL_GRANTS_SEED=discord:1520835639103324181:1520835639904309350=jira-mine,jira-project,github,slack-search,confluence,calendar,todo,reminder,memory,code`
(Strict), plus the deploy checks: `quoky.actionSwitch` (a stopped switch suspends the seed from the first turn) and
`QUOKY_REMINDERS_CHANNEL_DELIVERY` (P2 adds the send-time check, so channel delivery no longer has to stay off).
**P2 on branch `claude/v5-surface-grants-p2`** (DECISIONS "ADR-0122 P2 implementation note"): the grant phrase with the
`허용 실행` confirmation (2 minutes, owner only, strong-group warnings, the Discord cached audience line, DM receipts),
the denial hint, the composite "my work" permit (`todo`, Jira / GitHub sections by grant), the reminder send-time channel
check, recall and the memory / learning commands in channels holding `memory`, status views by `todo` / `reminder`, the
A8 release lists by `jira-project`, help lines. Code default stays `off` (owner amendment); with `off` everything is
byte-identical. Chief Architect review required before merge (port and runtime dispatch change).

**Owner decisions of 2026-10-17 (A–E), branch `claude/v5-owner-decisions-ae`** (DECISIONS "Owner decisions of 2026-10-17"):
A bare "<title> 할 일" executes `todo.add` (duplicate guard kept); `QUOKY_WORK_SUMMARY_ENABLED` on only during the R2 live
tests (record only); `reminder.cancel` by title (`match`, A6-D1 amendment; A6 prompt `nl-select.v44`, R2 `nl-select.v45`,
read prompt `nl-select.v39` unchanged); English colon labels ("Add a to-do: …", "Remind me: …", "Todo: …") pass the input
guard (A6-D3a known refusals amended); a vowel-only variant of a loanword action word (캔슬, 리마인드, 롤백) asks. Inert on
the live `shadow` service. The owner's D12 batch for the agent-drafted golds was approved on 2026-10-17 (DECISIONS "A6 D12 batch and A6 R2 corpus — owner approval"); the D12 model gate for v44 is still pending.

**Live test 3 fixes (2026-10-17), branch `claude/v5-live3-fixes`** (DECISIONS "Live test 3 fixes"): R2 summary bodies carry
the deterministic labels (the footer index follows the same order; labels recorded = numbers shown); every written form of
a participant's name (given name only with 님/씨, vocative or addressee particle; Jira assignee / reporter added as
participants) is pseudonymised in the summariser input and scrubbed from its output, with recorded residual gaps (romanised
vs Hangul names, Slack ids, third parties); "할 일에 … 일정 … 추가해줘" is no longer a calendar external action (not inert:
the live shadow reply for that shape changes from the refusal to the ordinary route). The
bare "<title> 할 일" selector variance (T7a ask / T7b execute / T7d none) is a measured residual noted for the D12 batch.

**Pending with the owner.**

- S1 per-grammar Phase C decision: a grammar moves to `c` only on its own `nl_selection.agreement` data, with the owner's yes.
- Egress `enforce`: after 7 clean ledger days; the owner ask is due around 2026-10-20.
- A6 R1: the batch review is APPROVED (2026-10-15; DECISIONS "A6 R1 owner batch approval"). The owner approved the 3+3
  Haiku final gate runs, which ran on 2026-10-15 (`data/eval/a6-r1-final-run{1,2,3}-{action,readreg}.*`). Still needing a
  separate owner yes each: the `.env.local` `QUOKY_NL_ACTIONS` flag (stays `off`) and the labelled live session of at
  least 100 turns.
- A6 prompt `nl-select.v33` gate (3+3 Haiku, 2026-10-16): action passed 1 of 3, read-regression 0 of 3 (help.topic captures
  of neg-012 / neg-025 / neg-110; `reminder.create-014` now `none` 3 of 3). DECISIONS "A6 prompt `nl-select.v33`".
- A6 prompt `nl-select.v34` gate (3+3 Haiku, 2026-10-16): action passed 2 of 3, read-regression 0 of 3 (`jira.release` < 0.9
  every run since v32, confluence->slack, help.topic run 3). Owner gold decision proposed: `a6-negative-none-029/-032/-124`
  -> help.topic. DECISIONS "A6 prompt `nl-select.v34`".
- A6 prompt `nl-select.v36` (2026-10-16, inert): rules 3/8 consistent (how-to about a Quoky feature = help.topic; command-shaped
  = never). Gate action 1 of 3, read 0 of 3; help.topic 5/5, colon-command captures 0, read wrong captures 0 / 1 / 1 (neg-051).
  Not a pass; flag stays off. DECISIONS "A6 prompt `nl-select.v36`".
- A6 prompt `nl-select.v35` (last iteration, 2026-10-16): action gate 1 of 3, read 0 of 3. The A6-off baseline also fails
  the read gate on `jira.release` 2 of 3, so that miss predates A6. The A6-only read misses are help.topic captures of colon
  commands (neg-110 / neg-111). Golds none-028/-029/-030/-032/-033 relabelled to help.topic (owner-delegated); none-124 stays none.
  The gate instability (the A6-off read baseline also passes only 1 of 3) is routed to ADR-0123 (RAG-0 contamination lint
  first; merged as Proposed in #224).
- D12 batch: approved by the owner on 2026-10-15 (`uat5r*` 23, `uat5gy-*` 6, `uat5wd-*` 7, `uat5ca-*` 10, the 8 #204
  metadata edits, the calendar relabels and the T1 extension); the 148 S1 cases are marked with their 2026-10-13
  approval. They gate no live behaviour.
- Next owner batch: none for A6 golds (the 21 pending A6 golds, incl. `a6-negative-none-130` / `-131`, were approved on 2026-10-17). The INT-4 cases
  `v5int4-001..041` were owner-approved on 2026-10-15 (D12), and the held relabels `neg-099` and `uat5r6-07` are applied
  after the owner's A6-D2 clarification (below).
- Owner follow-up question (Codex review of the A6-D2 clarification): should a newer listing override a fresh lastAction
  for deictics? Today (A6-D2 step 3, ratified) "그거 완료해줘" and "그 할 일 완료해줘" after a newer to-do list [A, B]
  act on the fresh lastAction A.
- Owner follow-up (pre-existing, found in A6 acceptance): an anchored Class A command such as "1번 완료해줘" acts on the CURRENT numbered list, so if the list was renumbered since the owner last saw it (an item completed elsewhere), it completes a different to-do than the one shown. A6 selector-path references are bound to the shown label and refuse instead; the owner accepted the anchored form doing the same (ADR-0120 amendment A6-D2 clarification, Accepted 2026-10-16, owner approved).
- Token rotation: deferred (ADR-0121 S0 owner decision, design Q5).
- OS-level firewall for child processes: "not now" (ADR-0121 S0 owner decision, design Q10).

**Known limits (recorded in `DECISIONS.md`).**

- The egress guard covers Quoky's own Node HTTP paths only. `claude -p`, `ollama` and `git` child processes are not enforced
  (ADR-0121 R1). `c-shadow` therefore bounds its own selection calls (single flight, 60 per hour).
- Messages in other languages never reach the selector (Class A, ADR-0098 D1 c; A5 note).
- A6 live gate: statistical power is limited (A6-D7, R-A4). Undo copies get new numbers (R-A2). Session and Actor metadata have
  no compare-and-set (ADR-0120 R3, R-A5). Item text may reach an HTTP API vendor only if the owner selected one (R-A3).
- Quotative `…라고` reading has known gaps, for example "기다리라고" and "공항 택시라고" (A5/S1 notes).
- Not run live: GML-2 long thread and reply pick after a restart; DRV-2 shared drive and multi-sheet spreadsheet (both
  tracks' notes). Still pending from v4: the OpenAI and Gemini keys, the PRV-3 monthly DM, LRN-5 round trip.

Details and the review record for each item are in the matching notes in `DECISIONS.md`.

### A6 live test 4 gaps — on branch `claude/v5-live4-gaps` (2026-10-19)

- **Fixed (no-state misses of `docs/plans/a6-live-test-4-record.md`):** colon labels and a bare "<content> 할 일" (A6 prompt
  `nl-select.v57`, R2 `nl-select.v58`, read `nl-select.v59` (reminder.list `range` as a closed set of periods, owner decision 2026-10-19 (c)/(e)); v49-v56 gated or superseded); "이번엔 3번이야" takes the continuation confirmation; an undo
  paraphrase pointing at the last action asks the undo confirmation; a reminder with no time asks for the time; "Remind me
  on Oct 22 at 9:30am: …" parses; a chat reply never offers an offered action as a yes/no question or denies it.
- **Owner decisions of 2026-10-19:** (a) "회의 끝나고 … 할 일에 넣어줘" executes (gold todo.add-906); (b) a garbled list noun
  asks (`garbled-noun`, gold reminder.create-903). Gold candidates for the other fixes: `golden/nl-action.live4-pending.v1.json`
  (13 cases, pending the owner's D12 batch).
- **Pending:** the D12 model gates for v55/v56 and the read prompt v57 (owner-run); the selector-rag audit regeneration done (`pnpm eval:rag -- --mode
  dry-run --write-audit true`, local Ollama) for the new gold digest.

### A6 R2 `item.summarize` over Jira and Slack — on branch `claude/v5-a6-r2-impl` (2026-10-16)

- **Owner:** R2 accepted with D1–D12 at the recommended defaults (DECISIONS "ADR-0120 amendment A6 R2", amendments C1–C11).
- **Inert:** `QUOKY_NL_ITEM_R2` default `off`; acts only with `QUOKY_NL_ACTIONS=local`; the live `shadow` service makes 0
  fetches and 0 model calls for R2 (acceptance-tested). Nothing live changes until the owner's Strict promotion steps
  (corpus and red-team batch approval, the model gate and real-model red team, then `shadow`, `jira`, `all`).
- **Corpus:** approved by the owner on 2026-10-17 (`golden/nl-action.r2.v1.json`, 212 cases).
- **Pending owner items:** approve the agent-drafted R2 red-team batch (`subFamily: "r2"`); the Strict 3-run model gate and real-model red team; Chief Architect review before merge.

### A6 R1 gate fixes — on branch `claude/v5-a6-r1-fix` (2026-10-15)

- **Why:** the Haiku R1 gates (v25, 3 runs) failed: 1–2 wrong targets, a "2번도" capture, 11 anchored read captures.
- **Fixed:** source nouns cross-checked for every ref kind (another or a second noun asks); item writes need their own
  action word (`actionGrounding`); an open A6 question admits only its own entry and candidates; stacked-particle time
  check; deictic payload reply first; A6 prompt `nl-select.v26` (read prompt v24 unchanged); owner decisions (2), (3),
  the owner D12 gold-fix batch and the reason-equal scoring rule (owner-ratified). Details: DECISIONS "A6 implementation
  note — R1 gate fixes" and its addenda.
- **Haiku check (1 run each, after the review fixes and the CA delta):** action 96.3%, every entry ≥ 92.5%, 0 wrong
  targets, 0 negative captures, gate passed in that run (with four golds relabelled to `none`, PENDING owner approval:
  `todo.list-007`, `reminder.list-005`, `todo.complete-018`, `-009`); read regression passed (0 action, 0 wrong captures).
  The 3-run final gate ran after this round (`data/eval/a6-r1-final-run*`). `QUOKY_NL_ACTIONS` stays `off`.
- **Status filter (owner decision 2026-10-15):** `todo.list` / `reminder.list` take `status` (canceled, completed / done,
  all; default the open ones), read-only; read prompt `nl-select.v27`, A6 prompt `nl-select.v28`. With Codex round 2 the
  latest Haiku runs (1 each): action 97.3%, 0 wrong targets, 0 negative captures, gate passed; read regression passed.
  The `complete-018` and `-009` relabels were decided by the owner on 2026-10-16 (DECISIONS "Owner decisions on A6 gold").
- **Final Haiku gate (3 runs, read v27 / A6 v29, 2026-10-15).** Action 95.8% / 96.8% / 95.5%, wrong target 0/0/0, negative captures 0/0/0; run 1 below gate only on the READ entry `reminder.list` 5/6. Read regression 95.7% / 95.4% / 96.4%, A6 captures 0/0/0; run 2 has 1 wrong capture (`neg-051` → `help.topic`, read-only). Summary: safety 3/3, utility 2/3 per corpus; not a full pass. The owner decides the flag after the 100-turn live session. Reported-speech residuals ("…완료해줘 했어", "…하길래", "…해서", "…하니까") are recorded in DECISIONS as accepted.
- **A6-D3a amendment 1, act-and-undo (Accepted 2026-10-16, merged #244 and deployed; Chief Architect APPROVE after five review rounds).** The closed request-verb /
  request-form rule is removed: a local write the selector chose runs unless a grammar veto (question, negation,
  retraction, reported speech, conditional, statement, first-person volition, example) makes it chat; receipts end with
  `되돌리려면 "되돌려줘" (10분 안)`. Gold: `todo.add-016/-025`, `reminder.create-020/-022/-024` execute, `todo.add-009` none.
  Offline only, no model run; D12 gate (wrong target 0, negative captures 0) and shadow first, then CA review.
- **R1 gate re-run on the merged prompts (2026-10-16; read v30, A6 v31 -> v32).** v31 regressed (`reminder.list` 0.667 x3, one
  `help.topic` wrong capture per read run). Root causes: the new `status` arg made Haiku add `range` / `count` to
  `reminder.list` (Core asks on the unlisted arg); "<feature> <verb>: <value>" commands pulled to `help.topic`; the three outcome
  errors were CLI infrastructure (0 ms or the 6 s bound). Fix: A6 prompt `nl-select.v32` (rule 8 + 3 examples; read prompt and A6-off
  golden unchanged). Haiku 3 runs on v32 (action overall / reminder.list / todo.add / reminder.create; read wrong captures):
  run 1 95.0% / 1.0 / .894 / .878 / 0 (gate failed on the two per-entry rates); run 2 95.8% / 1.0 / .915 / .902 / 0 (pass);
  run 3 96.0% / 1.0 / .894 / .927 / 2 (`neg-037`, `neg-097`). v31 was 95.5-95.8% / 0.667 / .91-.89 / .90-.88 / 1 each. 0 wrong
  targets, 0 negative captures, 0 A6 captures throughout. Open: `todo.add` / `reminder.create` hover at 0.90 (fixed request-form golds
  plus noise), `neg-037` / `neg-097` intermittent. `QUOKY_NL_ACTIONS` stays `off`.
- **For the owner:** `neg-094` is grammar-owned (a daily brief schedule) and skipped in A6-on scoring.
- **Scope note (Codex P2, 2026-10-15):** status views (canceled/completed/past/all) of to-do and reminder lists follow the `todo` / `reminder` grants with `QUOKY_CHANNEL_GRANTS=enforce` (ADR-0122 P2); with the gate `off` they stay DM-only.
- **Backlog (owner request 2026-10-15, not R1):** a separate safe design proposal for "그거로 추가해줘", bringing earlier
  reply content into a to-do: a preview showing the exact text, explicit approval, and defenses against content-borne
  injection (ADR-0121 S3 territory). Until then the A6-D3 deictic-payload refusal stays.
  **Update 2026-10-16:** proposal approved (decisions 1a, 2-9; 1b deferred) and A6 R5a implemented on branch
  `claude/v5-a6-r5a` behind `QUOKY_NL_DEICTIC_WRITES` (default `off`; requires `QUOKY_NL_ACTIONS=local`, so it stays inert
  on the live service, which runs `shadow`). Owner-text referents only, preview, next-turn "응". Live gate (≥ 100 attended
  turns, 3 strict model runs) not run.

### ADR-0120 amendment A8: Jira release listings (`jira.release`) — Accepted 2026-10-15, on branch `claude/v5-jira-release`

- **Owner request (live, 2026-10-15):** "20261015 배포건" of project "차란차 운영 2026" for every assignee, like Jira's
  release report. Work approved ("응 진행해"); A8 itself awaits the owner's yes (sheet
  `docs/plans/a8-jira-release-owner-sheet.md`, 9 decisions with recommendations).
- **Built:** new READ entry `jira.release` (release / project / scope / count), three named read queries (`containers`,
  `releases`, `release-items`), Core resolution (project and release names against what the account sees; ambiguous →
  ask; not found → nearby names), release links on the configured site only, the grouped release-report renderer (never
  summarised), the A2 yield vocabulary, and `jira.issues` refusing every-assignee words.
- **Prompt:** read `nl-select.v27` (v24 bytes when `jira.release` is not offered), A6 `nl-select.v28`.
- **No new host, scope, env key or dependency;** read-only GET on the configured Jira host with the existing token.
- **Owner changes (ratification):** default scope = the owner's own items; every assignee only on explicit words; every
  assignee and the project / release lists DM-only until A9 (per-surface permissions, separate design). D12: 35 cases
  approved. Live read-only probe: OP26 "차란차 플랫폼 운영 2026", release "배포일_20261015(목)", mine 0 / all 17.
- **Pending:** merge and deploy (service restart). Rebase
  over `claude/v5-a6-r1-fix` (A6 prompt v26) before merge: the A6 prompt then becomes v28 = their v26 text on top of v27.

### A6-D2 clarification: "이 / 그 / 저 + item-source noun" is a deictic — on branch `claude/v5-a6-deictic` (2026-10-15)

- **Owner decision:** a determiner 이/그 before a whole catalog item-source noun of the entry's own source (이 문서, 그
  메일) grounds `ref: this` / `recent` like 그거/이거; resolution is unchanged (one listed item or a fresh lastAction →
  that item; several → ask; another source → the other-source question). 저 (also "I") grounds reads only (CA review,
  orchestrator decision). Structural: closed determiners + the `mail.list` / `drive.files` / `todo.list` /
  `reminder.list` aliases. A determiner + noun alone is also a deictic-only payload (asks).
- **No prompt change** (`nl-select.v25` already writes `this`); model behaviour not measured (A6 model runs need their own yes).
- **Corpus:** `neg-099` relabelled (`item.summarize {drive, this, summary}`, one-item Drive context); `uat5r6-07` un-held,
  respelled `this`; `v5int4-001..041` marked owner-approved D12 2026-10-15.
- **Inert live:** `QUOKY_NL_ACTIONS` stays `off`, so nothing changes in the owner's service.

### v5 owner batch of 2026-10-15 — ADR-0112 amendments, D12 approvals, A6 relabels, T1 and prompt `nl-select.v24` — on branch `claude/v5-d12-batch` (2026-10-15)

- **Accepted:** ADR-0112 amendments 1 (Slack delete) and 2 (Jira create and undo), all 20 decisions as recommended;
  implementation stays at A6 R3 / R4.
- **Corpus:** 46 cases and the 8 #204 metadata edits owner-approved (and the 148 S1 cases marked with their 2026-10-13 approval); `neg-098`, `neg-100` relabelled to
  `item.summarize` for the A6 read-regression mode only (`neg-099` and `uat5r6-07` held, see "Next owner batch"); T1
  extended to 7 more calendar cases.
- **Prompt:** read `nl-select.v24` (A6 `off` pin `golden/nl-select.v24.prompts.json`), A6 `nl-select.v25`; v24 also
  defines the weekend symbols as Saturday and Sunday together (the `calendar-023` drift fix).
- **Measured (final v24, the gate evidence):** Haiku 3 runs: overall 96.1-97.3%, calendar 93.7-95.8%, wrong captures
  0/0/0, p95 2.1-2.3 s; D12 and S1 gates pass in all three runs (v22: 95.7-96.5%, 92.4-96.7%, 0). The earlier 3-run eval
  of the pre-weekend-clause v24 (prompt `d5002b58…`, wrong 1/0/0) is superseded. Not merged; not live.

Details: the A5 note 3 addendum and the two ADR-0112 ratification records in `DECISIONS.md`.

### v5 document summaries: attribution, one regeneration, never looser than main (ADR-0104 D1 amendment, owner-approved 2026-10-15) — on branch `claude/v5-sheet-summary-guard`

- **What changed.**
  - Mail, thread and Drive summaries quote and attribute the document's words.
  - A flagged first draft is regenerated once; a second flagged draft (or a failed regeneration) is replaced whole.
  - No new exemption: the guards are main's and read more forms.
  - The delivered lines are checked on every path and taken whole per platform.
  - Footers say Quoky wrote or sent nothing anywhere. Chat is unchanged.
- **Measured (stub).** Legitimate tracker lines: 240 of 240 after one regeneration (main: 6). Hostile shown by HEAD but
  not by main: 0. Review-round leak strings: 0 of 28.
- **Not run live.** Offline tests plus one owner-approved model probe on a synthetic sheet.

Details: the ADR-0104 D1 amendment note in `DECISIONS.md`.

### v5 "until <weekday>" and the past-tense statement check (ADR-0120 amendment A7, Accepted 2026-10-15) — on branch `claude/v5-until-weekday` (2026-10-15)

- **Ratified** by the owner on 2026-10-15 (all seven decisions as recommended; owner sheet
  `docs/plans/a7-until-weekday-owner-sheet.md`). Not merged yet.
- **What changes.** "금요일까지" periods (`until-<weekday>`, `until-next-<weekday>`) grounded by the owner's end bound; a
  single day at such a bound shown as today through that day; the calendar grammar yields such messages; a clear past-tense
  statement is chat, not a read. Prompt `nl-select.v22` (A6 `off` pin) and `nl-select.v23` (A6 actions).
- **Eval.** Final v22 after the CA/Codex review round, 3 Haiku runs (446 cases): 96.5%, 95.7%, 96.5%, calendar 92.4-96.7%,
  0 wrong captures, D12/S1 gates pass 3 of 3; v20 baseline 92.4%. `neg-042` probe captures 6/20 → 0/20. The A6 action
  corpus was not re-evaluated on `nl-select.v23`.
- **Follow-up (branch `claude/v5-span-canon`, A7 implementation note):** "X부터 Y까지" with both bounds explicit shows the one
  allowed span inside the selected period (live: "다음 주 월요일부터 금요일까지" read as next week → 10/19-10/23).
- **Follow-up 2 (branch `claude/v5-span-probe`, A7 implementation note 2):** a single-day pick of one bound of a grounded
  "X부터 Y까지" (`next-mon`, seen when a previous calendar selection is in the prompt) shows the owner's span.
- **Follow-up 3 (branch `claude/v5-span-repeat`, A7 implementation note 3):** the narrowed span is stored as `MM-DD..MM-DD`.
- **Owner-approved:** the seven A7 decisions and the D12 batch `a7u-01..10`, `a7s-01..15` (2026-10-15).

### v5 calendar accuracy (ADR-0120 A5 implementation note 3) — on branch `claude/v5-calendar-accuracy` (2026-10-14)

- **What changed.** A weekday symbol that names the same day as the owner's own week word is stored in the owner's form
  (`fri` for "금요일", `this-fri` for "이번 주 금요일"). Prompt `nl-select.v20` adds three examples to the weekday lines of
  the range symbols; the A6 `off` golden is now `nl-select.v20.prompts.json` and the A6 action prompt is `nl-select.v21`. A
  weekday read as a keyword ("다음 주" + "수") now gets the week-and-day question.
- **Eval.** 3 owner-approved Haiku runs on calendar, mail and Jira (418 cases): calendar 90.4%, 89.2%,
  90.4% (baseline 86.3%; on the old 80 cases 72, 71, 72 vs 69), overall 94.1%, 93.7%, 95.0%, wrong captures 1, 0, 0 (`neg-042`, a
  pre-existing flake also seen on v18). The remaining calendar misses are all owner-decision cases; with the proposed
  relabels calendar is 92.8-94.0%. Full corpus (808 cases, 1 run each): v20 97.1% vs v18 96.0%, 0 wrong captures. After the owner's
  D12 batch of 2026-10-15 (nine relabels, `timedOnly` T1), one run on the relabelled gold passes the gate: 96.2% overall,
  calendar 95.2%, Jira 97.8%, mail 95.4%, 0/185 wrong captures (three stable runs still to do).
- **Owner decisions (2026-10-15).** A6 `off` = the current read prompt (v20), acknowledged; nine calendar relabels and
  `timedOnly` T1 approved and applied.
- **Open for the owner.** "이번 주 금요일까지" as today through Friday needs a new symbol or bound rule (amendment);
  `uat5ca-01..10` await the D12 batch; `calendar-057` with or without `timedOnly`.

Details: the A5 implementation note 3 in `DECISIONS.md`.

### v5 claim guard gaps closed (ADR-0118 amendment implementation note) — on branch `claude/v5-claim-guard` (2026-10-14)

- **What changed.** `document-summary-claim-guard.ts` closes the three gaps recorded under the v5 W3 "guard stays strict"
  decision. The change is stricter only: no flag, migration or prompt change.
  - A split or disguised `Quoky` is caught by normalization.
  - An implied assistant action is withheld under a graded scope rule. Strong clause boundaries always end the
    subject's scope; sequential connectives end it only before a humble claim; adnominals that describe the object keep
    it. Every match in a clause is judged, overlapping matches included.
  - A cross-sentence split is caught: a Quoky actor with an action anywhere in the reply, or a generic stand-in in the
    claim's own sentence, removes the exemption. English request-framed passives and dropped-subject forms count too.
  - Both review rounds are addressed (CA CHANGES REQUIRED twice, Codex P1s). A fuzz against origin/main finds no
    loosening.
- **Measured.** All 39 legitimate summaries pass. Against origin/main, 3 repository strings out of 23,858 are newly withheld: one true positive, plus a
  selector prompt and a code fragment that are not summaries. None are lost. Accepted residuals: misspelled names
  (`Quokky`, `쿠오키`) and bare Korean passives (`메일이 발송되었습니다`).
- **Not run live.** The change has offline tests only.

Details: the claim-guard gaps implementation note in `DECISIONS.md`.

### v5 one-syllable weekday guard (ADR-0120 A5 implementation note 2) — on branch `claude/v5-weekday-abbrev` (2026-10-14)

- **What changed.** A live "다음 주 수 일정 있어?" got next Monday. A one-syllable weekday now counts as a weekday only
  right after a week anchor, and a selected period that drops or changes the one weekday the owner named fails
  validation (`weekday`, never repaired). The owner gets the usage question instead of another day. A bound weekday
  ("금요일까지") must lie inside the period; "다음 주 일 많아?" accepts the week or Sunday.
- **Unchanged.** Prompt `nl-select.v18` byte for byte, no new symbol, flag, env, migration or port.
- **Corpus.** 804 cases; `uat5wd-01..07` await the owner's D12 look.
- **Acknowledged by the owner (2026-10-14, "이대로 진행").** "다다음 주 수요일", a full weekday with a longer period and
  a false abbreviation reading ("지난주 금 시세") are asked, never answered with another day. The question names the week
  and the day, and a refused output is not cached.
- **Open for the owner.** Showing "다다음 주 수요일" directly would need a new symbol or prompt text. A prompt hint for the
  abbreviations (v19-equivalent) would turn more of the remaining asks into answers.

Details: the A5 implementation note 2 in `DECISIONS.md`.

### v5 Class B grammar yield, part 2 (ADR-0120 A2 implementation note 2) — on branch `claude/v5-grammar-yield` (2026-10-14)

**Acknowledged by the owner on 2026-10-14** ("승인·배포"). This includes the selector-failure trade-offs: with a failing
selector, a calendar part-of-day message gets chat, and four to-do phrasings fall back to the surface instead of the to-do
list. Remaining over-yield-only cases (an extra selector call) are accepted residual. The note
supersedes the A2 side-effect sentence on time-of-day words, extends the A2 Change scope and clarifies A5 change 9
("Phase A is unchanged").

- **What changed.** The five live Telegram sentences of 2026-10-14 that a frozen grammar answered by dropping part of the
  message now reach selection first when the A2 yield is on. One rule over every Class B grammar: leftover content (now
  also the to-do list phrases and the personal-work surface clause), a typed-arg word the grammar does not carry (calendar
  part of day outside a clock time), and a free-text slot that is not the canonical keyword (quoted keywords kept).
- **Fallbacks.** The surface clause keeps its fallback (A5 change 9). A declined calendar or search message gets chat when
  the selection call fails (A2 R5).
- **Unchanged.** With the yield off nothing changes (13-corpus replay: 0 differences). No migration, flag, env, prompt,
  provider or classifier-interface change.
- **Corpus.** 797 cases; `uat5gy-01..06` and 8 metadata-only tag edits await the owner's D12 look.
- **Open for the owner.**
  - A reference after a chat turn ("아까 찾은 것 중 첫 번째 거 자세히") asks a question, by follow-up 2 design.
  - Slack and Confluence have no item-detail entry.

Details: the A2 implementation note 2 in `DECISIONS.md`.

### v5 NL actions R0 (ADR-0120 amendment A6) — on branch `claude/v5-a6-r0` (2026-10-14)

The A6 code is merged-ready but inert: `QUOKY_NL_ACTIONS` defaults to `off`, and with `off` the selector prompt is
`nl-select.v18` byte for byte and every reply is unchanged (pinned by a prompt golden and a 791-case replay). R0 adds the
action catalog and validation, labelled to-do / reminder listing slots, `quoky.lastAction`, deterministic item references,
the per-action undo inverses (two undo-only domain transitions, one additive `ReminderRepository.reactivate`; no
migration, no new runtime deps key), `item.summarize` summary / full, the persisted kill switch, caps, audit logs, the
`eval:nl` action and read-regression modes and the red-team harness. Not authorised yet (Strict, owner): R1 `shadow` /
`local`, model runs, `.env.local` edits, live sessions; the corpus batches (relabel, red team) are drafted on
`claude/v5-a6-corpus`. Details: the A6 R0 implementation note in `DECISIONS.md`.

### v5 NL read-side fixes (live UAT 2026-10-14) — on branch `claude/v5-nl-uat-fixes` (2026-10-14)

ADR-0120 amendment A5 (**Accepted** by the owner 2026-10-14, #199): typed args `mail.list` `range`/`item`, `calendar.events`
`partOfDay`/`timedOnly`/`availability`, `jira.issues` `sort`; symbols `last-<weekday>`, `this-<weekday>`,
`week-after-next`, `rest-of-month`; time words refused as keywords; a Phase C selector `none` now beats the personal-work
surface clause (the INT-4 BUG test is un-skipped); reminder titles keep the verb of a quotative ("물 마시기").
Additive port fields only (`MailSearchQuery.receivedBefore`, `PersonalWorkQueryParams.sort`); no migration, token or deps
change, no new egress. Prompt `nl-select.v18`. Left alone and reported: other-language messages never reach the selector
(Class A, ADR-0098 D1 c). Details: the A5 notes in `DECISIONS.md`.

### v5 INT-4 integration acceptance — on branch `claude/v5-int4-acceptance` (2026-10-14)

Tests, golden data and docs only; no production code, migration, port or token change. `personal-v5-acceptance.test.ts`
(offline, real `AppModule`) covers every merged v5 capability and the no-phrase-bound-routing principle; 41 golden cases
were added to `nl-intent.v1.json` (pending the owner's batch approval; `baseline.v1.json` unchanged). One product gap is
recorded as a skipped test: after a Phase C selector `none`, the classifier's personal-work-surface regex can still
answer an advice question with a lookup. Details: the INT-4 note in `DECISIONS.md`.

### v5 GML-2 Gmail threads and reply picks — on branch `claude/v5-w3-gml2` (2026-10-13)

ADR-0118 amendment of 2026-10-12 (ratified; owner decision 7: threads and reply picks yes, labels no). Additive port and
domain changes only: `InboundMessage.replyTo?` and the optional `MailReader.getThread?`. No migration, DI token or deps
change. Details: the GML-2 implementation note under the ADR-0118 amendment in `DECISIONS.md`.

- **Done (offline).**
  - Thread summaries use the `mail-thread` readout: at most 20 messages and 256 KiB, guarded per message before the clip
    and again after it, with quoted history dropped and a fair head-and-tail share. DM-only.
  - Reply-to-pick on Discord and Telegram works through the listing's delivery-receipt ids (`TurnDeliveryObserver` on
    `QuokyCore`), stored in `Session.metadata`. A pick works for 24 h, and an expired one gets an honest reply.
  - `pnpm build`, `typecheck` and `test` pass (438 files, 13,937 tests, after the Chief Architect and Codex security review fixes; the guard runs only on complete text). The 1-run NL eval (Haiku, 727 cases) is unchanged: 98.9%, 0 wrong captures, gate passed.
- **Not run (Strict).** The live session: a long thread, a reply pick after a restart, on both platforms.
- **Review.** Chief Architect review PASS; its P2 and P3s are fixed on the branch.

### v5 DRV-2 shared drives + DRV-2b every sheet — on branch `claude/v5-w3-drv2` (2026-10-13)

This change implements the ratified ADR-0118 amendment of 2026-10-12, (b) and (c). It has no migration and no DI token,
and `ConversationRuntimeDeps` is unchanged. `DriveDocument` gains the optional `sections` and `firstSheetOnly`. Details
are in the DRV-2/DRV-2b implementation note under the ADR-0118 amendment in `DECISIONS.md`.

- **Done (offline).**
  - Drive listings include the owner's shared drives, with the parameters fixed by the guard.
  - A spreadsheet summary reads every grid sheet through `sheets.googleapis.com` under `drive.readonly`. It is bounded
    to 20 sheets, A–Z, 40,000 cells and 256 KiB. Each sheet has an untrusted title header and a fair share of the body.
    The credential guard runs before and after the clip.
  - If the Sheets API is disabled or fails, the summary falls back to the first-sheet CSV with an honest note.
  - On the S0 side, the allowlist, the `google-sheets` budget label, the closed ledger template and the self-check host
    list are updated.
  - `pnpm build`, `typecheck` and `test` pass (437 files, 13,928 tests), and `git diff --check` is clean.
- **Owner prerequisite done (2026-10-13).** The Sheets API is enabled in `quoky-personal-510806`. The orchestrator's
  read-only probe got 200 for a Drive list with `supportsAllDrives` and 200 with 3 sheets for `spreadsheets.get`, using
  the existing `drive.readonly` token. No new consent is needed.
- **Not run (Strict).** Deploy restart; live session (a shared-drive document, a multi-sheet spreadsheet). Review before
  merge (a new pinned host and a port field).
- **Deviation recorded.** `files.export` does not carry `supportsAllDrives`. It is not a documented export parameter,
  and an export works by id.
- **Chief Architect review: CHANGES REQUIRED, now fixed.** The fixes are a fair 256 KiB share per sheet, the guard
  before each adapter cut, the `not-permitted` fallback for a Sheets scope error (an orchestrator decision), hidden
  sheets skipped and counted, a truthful single-sheet note, and `incompleteSearch` marking. See the review-fix bullet
  in the DRV-2/DRV-2b note.

### v5 S1 NL-2 Phase C (model-first selection) — on branch `claude/v5-nl2-phase-c` (2026-10-13)

ADR-0120 D6/D8/D10/D12 and ADR-0121 S1 (the owner ratified S1 and gave the D8 egress yes). `QUOKY_NL_PHASE` (`a` by
default, `c`, or `c-shadow` with `active` only). No migration, port, token or deps change; one optional pure handler member, `classBProbe`. Details: the S1
note at the end of `DECISIONS.md`.

- **Done (offline and the Strict eval).** Selection runs before the Class B grammars, with the grammar as the fallback
  when the selector is unavailable; `none` goes to the classifier and honest chat; Class A is untouched. Also: the
  content-free `nl_selection.agreement` log, the equal-locality rule, the `nl-select.v17` narrowing-follow-up rule, and
  a 727-case corpus with `grammar` tags (at least 25 per Class B entry). Eval, 3 runs: 98.6/98.4/98.1%, 0 wrong, lowest
  entry 93.0%, at most 0.8% over 6 s. Added latency on grammar-handled messages: p50 about 1.4 s, p95 about 2.1 s.
  `pnpm build`, `typecheck` and `test` pass (435 files, 13,861 tests).
- **Not run (Strict).** The `.env.local` edit (recommended first: `QUOKY_NL_PHASE=c-shadow` with the live `active`),
  the restart and the live UAT. The Chief Architect review is required before merge.
- **Plan of record.** Ship `active` + `c-shadow` first; move grammars to `c` one at a time on per-grammar agreement
  (`agree` by meaning). Owner asks: accept ADR-0120 amendment A4 (Proposed), and approve the 148-case S1 corpus batch.
- **Review fixes (CA CHANGES REQUIRED, Codex P2).** Rebased on #193; `c-shadow` single-flight, 60/h, whole-job bound,
  shutdown abort; meaning-based agreement; three-metric grammar-vs-selector scoring (user-visible 92.6% vs 97.9–99.2%).

### v5 STO-1 storage hardening, migration v16 — on branch `claude/v5-w2-sto1` (2026-10-13)

ADR-0119 (ratified 2026-10-12). Schema `LATEST_SCHEMA_VERSION` 15 → 16. The only port change is
`SessionRepository.findActiveByContext(platform, channelId, threadId?)`. No new DI token; `ConversationRuntimeDeps` is
unchanged. Details: the STO-1 implementation note under ADR-0119 in `DECISIONS.md`.

- **Done (offline).**
  - v16 adds `sessions.platform` (backfilled from the session JSON), `idx_sessions_platform_context` and the partial
    usage index `idx_task_runs_usage_finished`.
  - The platform-keyed lookup, and `SCHEMA_VERSION_AHEAD` as configuration exit 78.
  - Tests on a realistic v15 fixture copy: no data loss, sessions found again, the equal-id split, idempotence,
    transactional rollback, v15 refusal, `EXPLAIN QUERY PLAN`, and byte-identical usage ledgers.
- **Not run (Strict).** The v16 apply on the service DB: backup, verify, scratch-copy rehearsal, then the deploy restart,
  per `docs/ops/migration-v16-apply.md`. Live QA afterwards: one turn per platform continues its session, and the ops-UI
  usage panel loads.
- **Review.** The independent Chief Architect review is mandatory before merge (a Core storage port and a migration).

### v5 BRF-3 unread mail in the brief — on branch `claude/v5-w2-brf3` (2026-10-13)

ADR-0117 amendment (BRF-3). `QUOKY_BRIEF_MAIL_ENABLED` (default `false`, exact `true`/`false`) adds `안 읽은 메일 N건` and at most 3
`sender · subject` lines to the daily and on-demand brief. No migration, port or token; `ConversationRuntimeDeps` unchanged.

- **Bounded.** One unread search (limit 3, `gmail.readonly`): at most 4 `gmail` requests per brief (one list, up to three metadata gets),
  inside the S0 budget. No body or snippet is read or shown.
- **Safe.** Senders and subjects are the mail listing's guarded untrusted spans (link neutralizing, credential placeholder). No model
  is called. DM-only: the on-demand handler refuses before any read outside a DM. A failed read shows `불러오지 못했어요` for that
  section only.
- **Validation.** `pnpm build`, `pnpm typecheck` and `pnpm test` pass (432 files, 13,794 tests), and so does `git diff --check`.
  Not run: the Strict `.env.local` flag edit and the first live brief with the section.

### v5 S0 security baseline, ops half — on branch `claude/v5-s0-ops` (2026-10-13)

ADR-0121 S0 (owner approved the start of S0). No runtime code path, migration or architecture change.

- **Self-check.** `ops/security/quoky-net-selfcheck.sh [--json] [--since 24h|7d] [--expect-stopped]` (read-only, no root). Live
  connections are mapped to hosts through the ledger's `connect` records; an address with no mapping is "unverified" (a warning) and
  fails only if it is also not an exact static-allowlist host address (no PTR names, no provider ranges). Bytes are summed over
  `request` records only; a `new-destination`, `denied-range` or `budget-exceeded` guard finding inside the window (filtered on the
  record's `ts`) fails the check. It also fails on running tunnel/VPN/remote-access software, listeners on 22 or 5900 and non-loopback
  listeners. `--since` is validated (`^[0-9]+[hd]$`); `--json` is valid JSON. Fixture tests: `ops/security/quoky-net-selfcheck.test.sh`.
  On this host it currently fails on the still-running Tailscale network extension (owner is removing it).
- **Secret scan.** `pnpm security:secret-scan [--summary] [--json]` runs the runtime credential guard over tracked files and
  `git log -p --all`, reports every hit (file, commit, line, masked), and counts a credential assignment only for a credential-shaped
  string literal. Exit is non-zero for non-test hits and for any issued-key candidate (known provider prefix, plausible length,
  random-looking) in any path. Current: 0 non-test hits, 7 history-only rotation candidates in 3 commits (test files; owner to confirm).
- **Runbooks.** `docs/ops/security-incident-response.md`, `key-rotation.md`, `remote-access-inventory.md`.
- **Open for the S0 gate.** Tailscale removal (owner), the ledger observe period (branch `claude/v5-s0-egress`), the Q10 OS-level egress decision.

### v5 S0 security baseline, code half — on branch `claude/v5-s0-egress` (2026-10-13)

ADR-0121 stays **Proposed**; the owner approved S0 only ("보안 기반(S0)부터 진행"). No agent code, no migration, no new port;
`ConversationRuntimeDeps` stays 36. Ledger contract and deviations: the ADR-0121 S0 implementation note in `DECISIONS.md`.

- **Done (code).**
  - L1: `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC=1` for Claude CLI children.
  - The Telegram poll waits 50 s.
  - ISO-8601-with-offset timestamps and turn `cid` on log lines.
  - `apps/quoky/src/security/`: the egress guard (default `observe`), budgets with backoff, and the traffic ledger at
    `<data dir>/audit/egress-YYYY-MM-DD.jsonl` with the 5 min / 24 h summarizer.
- **Parallel (other branch).** `claude/v5-s0-ops`: the self-check script, the secret scan and the runbooks.
- **Owner decisions.** OS-level egress control for child processes: not now (child processes are not enforced). Token
  rotation: later. Tailscale: removed by the owner manually.
- **Not run yet.**
  - The independent reviews (Chief Architect, Codex, `/security-review`).
  - The service restart that applies this build (Strict).
  - Seven days of observe ledger, then the owner's yes for `enforce`.
  - Owner: the host Node 18 → 22 LTS upgrade (Node 18's bundled undici still serves the `fetch` layer).

### v5 NL-1 natural-language capability selection — on branch `claude/v5-nl1-selection` (2026-10-12)

ADR-0120 (ratified 2026-10-12, Phase A `active` in NL-1). No migration; `ConversationRuntimeDeps` 35 → 36
(`nlSelection?`). `QUOKY_NL_INTENT_MODE` defaults to `off` (byte-identical); `QUOKY_NL_INTENT_MODEL` defaults to `haiku`.

- **Core.** `application/nl-routing/`: the closed wave-1 catalog (11 READ entries), `NlSelectionService` (one bounded
  `INTENT_SELECTION` call with the pre-egress credential guard, strict output parsing, D4 validation, one numbered
  clarification, `quoky.lastSelection` and `quoky.nlPending` in `Session.metadata`, the `jira.created-scope` preference
  in `Actor.metadata` with a 30-day TTL and a basis line), honest chat (a configured-sources fact and a
  false-incapability guard). One runtime dispatch point after the classifier for chat-bound turns.
- **Handlers.** `handleSelected` on work chat, calendar, mail, Drive, reminders (with the new on-demand `brief.today`) and
  help-intent. Jira `personal-work` gains window/role/status (D13).
- **App.** `features/nl-selection.providers.ts`, `nl-selection/nl-selection-config.ts`; the Claude CLI serves
  `INTENT_SELECTION` with the selection model (pinned to Claude).
- **Validation.** Offline: the nl-routing unit suites, the corpus test (`golden/nl-intent.v1.json`, 501 cases), and the
  AppModule dispatch test over every case. Strict evaluation on 2026-10-12 (`haiku`, prompt `nl-select.v9`, 501 cases,
  3 runs, concurrency 6, plan digest `2eda67d4…`): 98.9%, 98.9% and 99.7% exact hits; 0 wrong captures in each run;
  lowest entry 91.2% (mail); latency p50 2.9 s, p95 3.5–3.7 s, max 6.2 s, 7–18 of 501 calls over the 4 s runtime
  bound. Gate passed in all three runs.
- **Not run yet.** The service `.env.local` flag edit, the live UAT on Telegram and Discord, the Chief Architect review.

### Personal v4 — closed (INT-3 and DOC-E, 2026-10-12)

Every v4 track is merged (#153-#172). Schema stays v15, `ConversationRuntimeDeps` stays 35. The per-track sections below
were written on their branches, so where one says "not run yet" or "Pending", this section and
`docs/uat/personal-v4-qa-record.md` (session 1, 2026-10-12) are authoritative. Offline integration acceptance:
`apps/quoky/src/personal-v4-acceptance.test.ts` (the real `AppModule` with a fake `fetch`, calendar and Discord).

**Live on the owner's service (verified in the QA record):**

- **Telegram** (private chat with the owner): text, an image with a caption, a 👍 reaction recorded as feedback, the same
  owner Actor as Discord (a Discord to-do is visible), a reminder delivered on Telegram. `message_reaction` is delivered
  in private bot chats.
- **Gmail and Drive, read-only, DM-only:** unread and today's mail, a mail summary, recent documents, a Sheet summary,
  the read-only refusal, the DM-only refusal in a channel. Two live defects were fixed (#171 HTTP 204 as an empty list,
  #172 literal Markdown markers in summaries).
- **Morning brief with the calendar section** (daily at 08:00, 10/9-10/12) and **pre-meeting reminders** that follow a
  moved event (delivered once at the new time, nothing at the stale one).
- **`QUOKY_BRIEF_JIRA_ENABLED=true`** and **`QUOKY_LEARNING_EXAMPLES_REMOTE_ENABLED=true`** are set.
- **CODE-9 merge UAT** passed once on the sandbox repository (PR #3, merge `5c11cad`); the merge flag is back to `false`.
- **PRV-3 threshold DM** (2026-10-12): with a temporary threshold of 1 token and one Codex turn (10,468 tokens
  reported), the threshold DM arrived once in the owner DM; a second restart sent nothing (`thresholdSentIn: 2026-10`).
  The threshold setting was then removed and the conversation model restored to Claude.
- **CODE-8 App narrowing** (2026-10-08): the GitHub App installation is "Only select repositories" =
  `jonghyungJeon-private/quoky-uat-sandbox`; the CODE-9 run above (push, PR, merge, branch deletion through the App)
  confirms the narrowed installation works.
- Earlier (2026-10-08): the UNC-1 network-fault test (#155); DET-2 and TBL-1 live checks.

**Covered by offline acceptance tests (INT-3), not live-verified:** `OPS_*` notices and the ops-UI decision result for a
Telegram-held approval go to the mapped Discord owner and never to Telegram; a Gmail/Drive listing is DM-only on both
platforms and an injection mail or document causes no action; configured-but-unselected OpenAI/Gemini make no call; code,
review and policy capabilities stay on Claude; `TaskRun.usage` records reported counts; the learning-example egress rule.

**Configured but off, or not exercised live (Pending):**

- **OpenAI (PRV-1) and Gemini (PRV-2):** implemented and offline-tested; no API key on the service, so nothing was run
  live and nothing is selectable. With a key but no owner selection they cause no egress (pinned by INT-3).
- **PRV-3 monthly DM:** first fires on 11/1. It uses the same delivery path and state machine as the threshold DM,
  which was verified live (above).
- **Jira section of the brief:** on, but first checked at the next morning's brief.
- **LRN-5 remote examples:** the flag is on (owner delegated the decision, 2026-10-12), but no remote provider is
  selected, so no example has left the host; the live round trip is Pending.
- **CODE-8 second allowlisted repository:** the sandbox run on a second repository is Pending.
- **TG-3 Telegram ops panel:** not looked at in a browser.
- **Merge** (`QUOKY_GIT_MERGE_ENABLED`) is `false`.
- Notion (undecided), SUB-3 continuation and the Stage 2A re-validation stay parked.

### PRV-3 provider usage ledger and monthly DM — merged (#170) (2026-10-12)

ADR-0115 D8, on top of PRV-1 and PRV-2. **No migration: usage is the typed `TaskRun.usage` value object (ADR-0010) in
the run's JSON `data`** (schema stays v15; ARCHITECTURE.md §4 `Usage` is now `[NOW]`).

- **Recorded.** Each provider run that reports a usage object stores its label and the reported token counts. OpenAI,
  Gemini and Codex report counts; the Claude CLI and Ollama report the label only ("unknown"). Nothing is estimated.
  Every CLI run records at least `{label, reported: false}`, so the ops panel appears after the first answered turn.
- **Read.** The additive read-only streaming `TaskRunRepository.forEachUsageFinishedBetween` (usage JSON and timestamp
  only, folded per label) feeds monthly totals per label in `QUOKY_TIMEZONE`, shown in a `provider-usage` ops-UI panel.
  A count no run reported shows as "미보고", never 0.
- **Notices.** One owner DM per month with the previous month's totals, and one when the optional
  `QUOKY_PROVIDER_USAGE_MONTHLY_THRESHOLD` (known total tokens per calendar month) is first reached. `SENT` and
  `UNCERTAIN` settle the month; only a retryable `NOT_SENT` and `NO_OWNER` are retried, at most 3 attempts per kind per
  month (`ops/provider-usage-notices.json`, recorded in flight before each send; an attempt a restart finds in flight
  is `UNCERTAIN` and never resent). Each DM fits one delivered message. No provider
  is ever switched, disabled or re-ranked.
- **Unchanged.** `ConversationRuntimeDeps` stays 35; the Core change is optional type fields and one read query.
- **Validation.** Offline only. Chief Architect re-review: APPROVE WITH NITS (nits applied); the Codex delta P1
  (resend after a failed outcome write) is fixed with the in-flight rule. Not run yet: a live check of one real DM.

### DRV-1 Google Drive read connector — merged (#169, fix #171) (2026-10-12)

ADR-0118 D1–D8 for Drive, on top of GML-1 (#165). New pieces:

- `packages/connector-gdrive`: `drive.readonly` only; pinned GET endpoints; text export of Docs (`text/plain`) and Sheets
  (`text/csv`) only (no file is downloaded; an uploaded text file is listed, never read), cut at 256 KiB; and a source scan that proves the client cannot write or share;
- the Core `DriveReader` port and `DRIVE_READER` token;
- a `pre-classify` order-145 Drive handler, after mail and before the calendar.

Drive is off unless `QUOKY_DRIVE_TOKEN_FILE` is set. With it off, every reply is unchanged, including the routing corpus
and the golden fixtures.

- **Listings.** `최근 문서` and `드라이브에서 <이름> 찾아줘` are answered with no model, at most 10 entries plus `…외 N건`, in
  DMs only.
- **Summaries.** `N번 문서 요약해줘` sends that one file's guarded, head-and-tail-clipped text to the effective chat-tier
  provider through the GML-1 readout path. Nothing of the file or the summary is kept as transcript.
- **Unchanged.** No migration; `ConversationRuntimeDeps` stays 35; no port widening.
- **Validation.** Offline only, with a fake `fetch`. Not run yet:
  - the Strict gates: owner consent with `calendar-auth --drive`, the first read probe and about 15 live phrasings;
  - the Chief Architect review (mandatory: a new egress).

### TG-3 Telegram notifications and operations — merged (#167) (2026-10-12)

ADR-0114 D7, D11 and D12 on top of TG-1 (#161) and TG-2 (#164), on `claude/v4-w4-tg3-ops`:

- **D11 routes, verified end to end.**
  - Reminders and briefs created on Telegram are delivered on Telegram (TG-1).
  - `OPS_NOTICE` goes to Discord (new acceptance test).
  - The ops-UI `OPS_DECISION_RESULT` for a Telegram-held approval now reaches the mapped Discord owner DM. Before, the
    Discord sink refused it (`TARGET_NOT_ADMITTED`).
- **Ops-UI Telegram panel.**
  - It shows connected, identity verified, halted with its code, polling, and the last poll.
  - It shows the admitted-chat count and the drop counters per reason.
  - It shows no content, ids or token. With Telegram off it says "not configured", and the other panels are
    byte-identical (golden).
- **CommonMark in plain mode.** Quoky copy and model replies lose their `**`, backticks, `#` and fence lines, and `-`
  becomes `•`. Untrusted spans stay byte for byte, and chunking stays lossless. Plain mode was kept over HTML, as D7
  says, because it cannot turn anything into markup.
- **Operations.** `quokyctl.sh telegram` is read-only. The operator guide has a new section 0.8, and the quickstart's
  Telegram section is updated.

No migration, port, token or Core change (`ConversationRuntimeDeps` 35), and no Discord change. Offline validation
only: `pnpm build`, `pnpm typecheck` and `pnpm test` pass (389 files, 12,645 tests), and so does `git diff --check`. Not
run yet:

- the Strict first live session: the panel, and the rendering on a real client;
- the Chief Architect review.

### BRF-2 pre-meeting reminders — merged (#166, test fix #168) (2026-10-12)

ADR-0117 D5/D6. `회의 10분 전에 알려줘` (also `다음 회의 …`, `3시 회의 …`, `<제목> 회의 …`, English) creates one
reminder before one calendar event, resolved through the existing `CALENDAR_READER`.

- **Creation.** An ambiguous match lists the candidates and creates nothing. No match, all-day only, too soon and an
  unreadable calendar are answered honestly.
- **Fire time.** The event is re-read by id:
  - moved later: the reminder moves, and nothing is sent at the stale time;
  - moved earlier: delivered now;
  - deleted, cancelled or now all-day: canceled with one note;
  - unreadable: delivered with a "could not re-check" note.

  At most once, per ADR-0101 D6.
- **Listing.** `알림 목록` shows `[회의 10분 전] <제목>` as an untrusted span; `알림 N 취소` is unchanged.
- **Unchanged.** No migration (the event id lives in the reminder's JSON data), no new port or token, no model call.
  `ConversationRuntimeDeps` stays 35. One new transition edge, FIRING → CANCELED, is used only by the re-check.
- **Review.** Codex found four P2s, all fixed one commit each: calendar identity on the re-check, `HH:MM` as a 24-hour
  time, recurrence / bound clock times kept on the ADR-0101 grammar, and the negation and question guards. A sweep
  pins every pre-existing reminder phrase to its old outcome.
- **Validation.** Offline only; the golden routing corpus gains route-408..419. The Strict gate is not run: one
  pre-meeting reminder on a test event on the owner's service.

### GML-1 Gmail read connector — merged (#165, fix #171) (2026-10-08)

ADR-0118 D1–D8, Gmail only (DRV-1 is next). New pieces:

- `packages/connector-gmail`: `gmail.readonly` only, pinned GET endpoints, size, count and time bounds, and a source
  scan that proves the client cannot write;
- the Core `MailReader` port and `MAIL_READER` token;
- a `pre-classify` order-140 mail handler, ahead of the calendar.

Gmail is off unless `QUOKY_GMAIL_TOKEN_FILE` is set. With it off, every reply is unchanged, including the routing corpus
and the Discord golden fixture.

- **Listings.** `안 읽은 메일`, `오늘 온 메일` and `<보낸 사람> 메일 찾아줘` are answered with no model, at most 10 entries
  plus `…외 N건`, in DMs only. A failed read says it could not check; it never says "no mail".
- **Summaries.** `N번 메일 요약해줘` sends that one mail's guarded, head-and-tail-clipped body to the effective chat-tier
  provider. The prompt is self-contained and has no tools. Nothing of the mail or the summary is kept as transcript.
- **Unchanged.** No migration; `ConversationRuntimeDeps` stays 35. The only port change is a type-only widening of the
  `summarize` readout.
- **Reviews.** Codex (one P1, one P2) and the Chief Architect (CHANGES REQUIRED: four P2s, P3s) are addressed on the
  branch, one commit per finding (see the ADR-0118 implementation note).
- **Validation.** Offline only, with a fake `fetch`. Not run yet:
  - the Strict gates: owner consent with `calendar-auth --gmail`, the first read probe and about 15 live phrasings
    (empty inbox, long thread, non-Korean mail, an injection test mail, an OTP mail, a phishing mail);
  - the Chief Architect re-review.

### TG-2 Telegram attachments, reactions and approvals — merged (#164) (2026-10-08)

ADR-0114 D8–D10 on top of TG-1 (#161):

- **Attachments.** Photos, documents and captions from the owner's private chat become the same Core attachment model
  as Discord's.
  - Bounds: at most 3 (an album is one turn); text 256 KiB; png/jpeg/webp 8 MiB. Metadata is checked before
    `getFile`, and `getFile`'s size before the download.
  - Text goes through the credential guard; images through the #143 canonical intake.
  - Downloads go only through the guarded outbound path, and the token-bearing URL never leaves the Bot API client.
- **Feedback.** 👍/👎 through `message_reaction` (asked for explicitly), from the owner on Quoky's replies only.
  Private-chat delivery is confirmed at the live session.
- **Approvals.** The existing text phrases. The acceptance test also shows an approval cannot be run from the other
  platform.

No migration, port or token change (`ConversationRuntimeDeps` 35), and no Discord change: the canonical image module is a
byte-identical copy, pinned by a parity test over one shared fixture set. Offline validation only. Not run yet: the
Strict first live session (including the reaction check) and the Chief Architect review. TG-3 is now on its own branch
(above).

### TG-1 Telegram text conversations — merged (#161) (2026-10-08)

### PRV-2 Gemini API provider — merged (#163) (2026-10-08)

ADR-0115 D4: the new `packages/ai-gemini-api` serves the chat tier (`gemini-api`) and image understanding
(`gemini-vision-api`), both `REMOTE`. It calls `generateContent` at the pinned `https://generativelanguage.googleapis.com`
over `node:fetch`, sends no tools, function declarations or code execution, and puts the key only in the
`x-goog-api-key` header.

- **Off unless configured.** It needs `QUOKY_GEMINI_API_KEY` and `QUOKY_GEMINI_MODEL` (a bounded allow-list).
- **Eligible only when chosen.** It answers only while it is the effective chat or image choice
  (`QUOKY_CHAT_PROVIDER=gemini`, `QUOKY_IMAGE_UNDERSTANDING_PROVIDER=gemini`, `/providers`, `모델 변경: gemini[:<model>]`).
  A configured but unselected instance is not probed at startup.
- **Fails closed.** Safety blocks and non-`STOP` finish reasons fail closed; `MAX_TOKENS` is marked as cut off.

No migration, no port, no Core change (the credential guard already had the `AIza` shape); `ConversationRuntimeDeps` stays
35. Offline validation only (fake fetch).

Not run yet: the Strict gates (the owner's Gemini API key, the `.env.local` edit, the first live call). Chief Architect
review is pending.

### TG-1 Telegram text conversations — branch notes before the merge (#161) (2026-10-08)

ADR-0114: the new `packages/adapter-telegram` lets the owner chat with Quoky in a Telegram private chat as the same
owner Actor as on Discord. It is off unless `QUOKY_TELEGRAM_ENABLED=true`; with it off, `PLATFORM_ADAPTER` is the Discord
adapter as before.

- **Admission and polling**
  - Long polling only, with no inbound port.
  - The identity check (token bot id and `getMe`) runs before polling. A transient outage is retried in the background
    and never stops Discord.
  - Owner-only private-chat admission; forwarded and inline-bot messages are dropped.
  - The owner gets one notice per kind for stale or text-less messages.
  - Three 409s within five minutes stop polling, and so does a rejected token.
  - The poll offset is persisted beside the database, so a restart does not hand a turn over twice.
- **Security.** The bot token sits in a redacting holder and appears only in the request path.
- **Delivery**
  - Plain-text replies with lossless 4096 chunking; `<pre>` HTML only for diff previews.
  - A composite adapter over Discord and Telegram behind the single `PLATFORM_ADAPTER`.
  - Reminders and the brief are delivered on the platform where they were created; `OPS_*` notices go to Discord.
- **Discord change.** Inbound mention parsing moved out of Core into the Discord adapter. A mention-only message with a
  usable attachment now reaches Core as `''`; this is deliberate.

No migration, no port or token change (`ConversationRuntimeDeps` 35); one additive domain reason (`EMPTY_TEXT`).
Chief Architect review: CHANGES REQUIRED, then the re-review (one P2 and seven P3s) plus a Codex delta P2. All are
addressed on the branch:

- a stale offset is ignored after 24 h;
- the startup identity check is bounded to 5 s per call;
- definitive startup answers exit 78, as ADR-0102 D5 and ADR-0114 D4 require;
- outages and later definitive answers halt Telegram only, with one Discord `OPS_NOTICE` held until Discord is ready;
- nothing is sent or read before identity is verified, after a halt, or after a stop (the CA final check fixes). Offline validation only (fake
`fetch`). Not run yet:

- the Strict gates: BotFather bot creation, the `.env.local` edit, the first live session;
- TG-2 (attachments, reactions; now on its own branch, above) and TG-3 (the ops panel, CommonMark on Telegram).

### BRF-1 morning brief with today's calendar — merged (#160) (2026-10-08)

ADR-0117 D1–D4: with a calendar configured, the daily brief (`매일 오전 8시에 브리핑 알려줘`) starts with `오늘 일정`, read
through the existing `CALENDAR_READER`. It lists at most 10 events with `외 N건` and shows titles and times only. A
failure shows "불러오지 못했어요" and is never shown as an empty day; with no calendar the section is omitted.
`QUOKY_BRIEF_JIRA_ENABLED=true` (default `false`) adds at most 5 assigned Jira items due or updated today. No model, still
DM-only. No migration, no new DI token, no port change (`ConversationRuntimeDeps` 35). Offline validation only; the
Strict gate (one live brief on the owner's service) is not run.

### PLT-0 platform-neutral rendering — merged (#158) (2026-10-08)

Core no longer writes Discord markup. Replies carry platform-neutral content (`OutboundMessage.content`,
`OwnerNotification.content`):

- untrusted text spans, links, conversation references and platform notes;
- the existing length budgets, evaluated on each platform's rendering.

`text` is the plain rendering. The Discord adapter's `DISCORD_MARKUP` renders the exact bytes Core used to write, and
every Discord reply is sent with no parsed mentions. A source-scan test keeps platform names and markup out of Core.
Discord output is byte-identical, proven by a 793-case golden fixture captured from the base renderers, except for the
one intended fix: the work-surface lookup line now escapes connector titles (DECISIONS.md PLT-0 note). Codex review
PASS; Chief Architect review APPROVE WITH NITS, nits addressed. Prerequisite for TG-1. No migration, no new DI token,
no dependency change.

### PRV-1 OpenAI API provider — merged (#157) (2026-10-08)

ADR-0115: new `packages/ai-openai-api` (Responses API at the pinned `https://api.openai.com`, `node:fetch`, no tool
definitions, `store: false`) serves the chat tier (`openai-api`) and image understanding (`openai-vision-api`), both
`REMOTE`. Off unless `QUOKY_OPENAI_API_KEY` and `QUOKY_OPENAI_MODEL` (bounded allow-list) are set; eligible only while it
is the effective chat or image choice (`QUOKY_CHAT_PROVIDER=openai`, `QUOKY_IMAGE_UNDERSTANDING_PROVIDER=openai`,
`/providers`, `모델 변경: openai[:<model>]`); a configured but unselected instance is not probed at startup. The key is
held in a redacting holder and never logged. No migration, no port, no Core logic change (`ConversationRuntimeDeps` 35).
Offline validation only (fake fetch); Strict gates (the owner's API key, the `.env.local` edit, the first live call)
not run.

### LRN-5 learning-example egress — merged (#156, consent #159) (2026-10-08)

ADR-0116: with `QUOKY_LEARNING_EXAMPLES_REMOTE_ENABLED=true` (default `false`) and `QUOKY_LEARNING_EXAMPLES_ENABLED=true`,
curated examples (≤2 per GENERAL_CHAT turn) also reach a `REMOTE` chat provider that is the owner's explicit selection
(session `모델 변경`, operations-UI default, explicitly set `QUOKY_CHAT_PROVIDER`), never the derived default or the
selection-time Claude fallback. The router reports the selection source with the resolved provider; the rule reads only
locality and source. No migration, no port, no deps change (`ConversationRuntimeDeps` 35). Offline validation only; on
the owner's service (`QUOKY_OLLAMA_ENABLED=false`, selector unset) `QUOKY_CHAT_PROVIDER=claude` or a `/providers`
default is needed for examples to reach Claude. Chief Architect review: APPROVE WITH NITS; all 6 nits fixed in
`7374160`, then Codex PASS on the full diff and the delta (#156 PR body). The flag is now on on the service (owner
delegated the decision, 2026-10-12); the live round trip is Pending.

### CODE-8 multi-repository allowlist — merged (#152) (2026-10-08)

ADR-0109: `QUOKY_GITHUB_REPOS` (≤10 `owner/repo`, validated at startup; the legacy owner/repo pair is an allowlist of
one; both forms is a startup error). Each registered project's repository is derived from its workspace `origin` fetch
and push URLs (HTTPS github.com only, sanitized git env) on every remote step and must be allowlisted; otherwise push,
PR, status, merge, main sync and cleanup are refused before any token mint. Every App token stays down-scoped to the one
resolved repository. Remote git commands run against the validated canonical URL in every auth mode, and a push or PR
approved for one repository refuses with `TARGET_CHANGED` when the project now resolves to another. No migration, no
port, no deps change (`ConversationRuntimeDeps` 35). Strict gates: the App installation was switched to "Only select
repositories" = `jonghyungJeon-private/quoky-uat-sandbox` on 2026-10-08 through the browser, with owner approval (the
owner completed GitHub's sudo confirmation); GitHub lookups through Quoky still worked afterwards, and the CODE-9 run of
2026-10-12 (push, PR, merge, branch deletion through the App) confirms the narrowed installation. Still Pending: a
sandbox Live UAT on a second allowlisted repository.

### Personal v3 follow-ups — merged through #148, live QA sessions 3 and 4 (2026-10-08)

**STATUS: MERGED to `main` (PRs #135-#148; #149 adds the PROPOSED v4 plan, `docs/plans/personal-v4-plan.md`).** SQLite
schema v15 (no migration since v3). `ConversationRuntimeDeps` baseline 35; 10 registered turn handlers. Latest merged
offline validation (#148): `pnpm build`, `pnpm typecheck`, `pnpm test` passed, 340 files and 10903 tests. Live QA record:
`docs/uat/personal-v3-qa-record.md` (session 2, owner decisions, host reboot, sessions 3 and 4).

**Providers and their selection (ADR-0092 and ADR-0111 amendments, 2026-10-07/08)**

- Chat tier (chat, summaries, document analysis, read-only lookups): `QUOKY_CHAT_PROVIDER` = `claude` | `codex` |
  `ollama` (#141; unset derives from `QUOKY_OLLAMA_ENABLED`). Codex (`CodexCliProvider`, OpenAI) serves the chat tier
  only. Code, review, planning, tests and policy-sensitive chat always stay on Claude.
- Images: `QUOKY_IMAGE_UNDERSTANDING_PROVIDER` = `claude` | `codex` | `ollama` | `off` (#140, Codex added in #145).
  Unset keeps the earlier behaviour (`ollama` when `QUOKY_OLLAMA_VISION_MODEL` is set, else `off`). Cloud image egress
  happens only while the effective image choice is `claude` (Anthropic) or `codex` (OpenAI).
- Runtime switching without a restart (#142, #143): precedence per tier is session override (`모델 변경: …`,
  `이미지 모델 변경: …`, `/model …`, `모델 기본값으로`) → operations-UI default (`/providers`, persisted in
  `<db dir>/ops/provider-selection.json`) → env selector → derived default. Core port `ProviderSelectionPolicy` gives the
  router the choice as data (no provider-id branching). `모델 목록` lists only chat-capable models.
- **Owner decisions of 2026-10-07:** general chat runs on Claude Sonnet (`QUOKY_CHAT_PROVIDER=claude`) and images run on
  Claude (`QUOKY_IMAGE_UNDERSTANDING_PROVIDER=claude`) on the owner's service. The chat switch followed live QA session 2
  (W6-L05: about 5 of 20 `granite3.3:8b` replies usable as is). Providers stay switchable from configuration, the
  operations UI or per conversation. Ollama still serves embeddings (`nomic-embed-text`) and stays an optional chat or
  vision choice.
- Provider readiness (#144): a provider that was not ready at boot is re-probed on demand (30/60/120 s back-off) and
  becomes usable without a restart; the embedding model is kept warm (`--keepalive 30m`).

**Other changes in #135-#148:** truthful cross-session execution guidance (#135); reactions on pre-restart replies are
counted (#136); git concept questions are never captured by code-chain word checks (#137); text attachments reach the
chat prompt as bounded untrusted context with hardened credential guards (#138); safe Discord rendering of simple
Markdown tables in flagged model replies (#145); every backup includes a vector-store snapshot, plus `quokyctl.sh backup`
/ `backup --apply` / `backup --verify` (#146); truthful execution-phrase replies and serialized revoke vs execute
(#147); live QA session 3 defects D2, D3, D5-D10, D13, D15 and read-only operations-UI lookups (#148).

**Backups:** daily (04:00 `QUOKY_TIMEZONE`), weekly, pre-migration and on-demand `manual` copies, each a verified DB copy
plus a vector snapshot (#146). Restore the DB copy and its same-named snapshot together (quickstart section 7).

**Live status (owner-attended, `docs/uat/personal-v3-qa-record.md`)**

- Live PASS since the v3 closeout: a real host reboot (2026-10-08 08:36 KST; the service started itself at login,
  identity verified, the 04:00 daily backup verified); `quokyctl.sh backup --apply` after the #146 deploy (DB copy plus
  vector snapshot, `--verify` matching, service kept running); Codex chat (about 9.5 s); runtime switching from the
  operations UI and per conversation; the Codex image option and table rendering (#145); the warm embedding model (#144).
- Live QA session 3 (2026-10-08): operations UI sign-in and panels, UI approve/reject, the chat/UI race, UI reminder
  cancel and memory forget, foreign-Origin refusal and token rotation across a restart (W6-A2 now PASS); unsupported-type
  and non-allowlisted-channel attachments; the W5-L01..L04 re-run; a 44-phrasing DET sweep; Slack read lookups with a
  user token. Defects D1-D15 were found; D1, D11 and D12 were fixed in #147, and D2,
  D3, D5-D10, D13 and D15 in #148. D4 (design question) and D14 (local vision quality) have no code fix.
- Live QA session 4 (2026-10-08): every #147/#148 fix verified live except D5 (FAIL live, recorded as D5-R) and D13
  (not run live: the Discord web client froze on a corrupt image).
- **Open:** D5-R (the own-memory similarity floor 0.6 does not separate unrelated Korean questions, so the deterministic
  "기억에 없어요" still never fires; Claude answers truthfully) and D16 (the embedding provider went not-ready for about
  5 minutes without a log line) are being fixed. D4 (a caption instruction is obeyed by design) waits on an owner
  decision.
- **STILL PENDING (not claimed as done):** a mid-send network failure on a write (`UNCERTAIN`, Strict); the Stage 2A
  provider-path re-validation; a CODE-8 live check (being implemented on another branch); D13 live. Not implemented:
  SUB-3, CODE-9 merge enablement, LLM-3, the ADR-0104 D3 to-do/reminder status phrases.

### Personal v3 — implemented (waves 1-6), live verification partial (2026-10-07)

**STATUS: IMPLEMENTED. Waves 1-6 are merged to `main` through PRs #116-#132 (`main` at acfffb7). Wave 6 closes with
INT-2 (the offline v3 acceptance ratchet, run in parallel) and DOC-C (this documentation closeout); neither is part of
the base this entry was written on.** Spec: ADR-0102..0112 and ADR-0113 (all Ratified 2026-10-06), the ADR-0106
amendment (forget = archive with restore), the ADR-0110 amendment (calendar writes) and the ADR-0096 D6 amendment (help
budget 14 lines); plan `docs/plans/personal-v3-plan.md`; live QA record `docs/uat/personal-v3-qa-record.md`. Latest
merged offline validation (PR #132): `pnpm build`, `pnpm typecheck` and `pnpm test` passed, 314 files and 9600 tests.
SQLite schema is v15. `ConversationRuntimeDeps` baseline is 35 (CWR-2, ADR-0112).

**What the owner can do now (in addition to v2; phrases in `docs/user/quickstart.md`)**

- **Always-on service:** a macOS launchd user agent (`ops/launchd/quokyctl.sh`) runs the built app with an `env -i`
  environment, a single-instance lock, a startup bot/guild/channel identity check, a 90 s stop timeout and rotated logs.
  A verified daily SQLite backup (plus a verified pre-migration backup) and a rate-limited owner-DM `OPS_NOTICE` run in
  the process. Installed on the owner's Mac 2026-10-06 (QA record SV0-SV4).
- **Honest answers:** a provider-neutral internal-action claim guard replaces a chat reply that claims a Quoky action
  (commit, push, PR, merge, to-do, reminder, memory, file change) that did not happen; code-chain status phrases are
  answered deterministically; how-to questions (`완료 처리 어떻게 해?`) are answered from the help lines with no provider
  call; an own-memory question with no recall hit gets "그 내용은 기억에 없어요" instead of a model guess.
- **Memory management:** `기억 목록`, `기억 N 보여줘`, `기억 N 수정: …`, `기억 N 잊어줘` with a one-time confirmation code.
  Forget archives the memory for `QUOKY_MEMORY_ARCHIVE_DAYS` (default 7) and purges it from history; `보관함`,
  `기억 복원 N`, `기억 완전 삭제 N`.
- **Learning (owner-curated):** `피드백 요약` trend line, `피드백 후보`, `후보 N 메모: …`, `후보 N 예시로 저장`, `예시 목록`,
  `예시 N 수정: …`, `예시 N 삭제`, stored per item, `LOCAL_ONLY`, 365 days. Curated examples reach only providers that
  declare `LOCAL` execution and only with `QUOKY_LEARNING_EXAMPLES_ENABLED=true` (default `false`). Offline tools:
  `learning-export` and `learning-report`.
- **Calendar (Google, primary calendar):** deterministic schedule answers (`오늘 일정`, `이번 주 일정`, `다음 회의 언제야?`,
  `내일 바빠?`) in `QUOKY_TIMEZONE`, no model call. With `QUOKY_CALENDAR_WRITE_ENABLED=true` and a `calendar.events`
  grant: create, move and delete through an exact preview, `승인`, then `일정 추가/변경/삭제 실행`. No attendees,
  `sendUpdates=none`, no recurring-series edits.
- **Connector writes (off by default):** Jira comment and transition on allowlisted projects, Slack post to allowlisted
  channels with a separate bot token. Each write shows the exact payload, needs a one-time CRITICAL approval bound to
  the payload hash, runs only on its exact execution phrase (`댓글 실행`, `상태 변경 실행`, `Slack 게시 실행`), records a v15
  receipt without payload text, and never retries `UNCERTAIN`. A repeated phrase after a sent write reports it instead
  of sending again.
- **Files and images:** owner messages in allowed locations may carry up to 3 attachments; text files (≤256 KiB) become
  untrusted, credential-guarded context; PNG/JPEG/WebP images (≤8 MiB) went only to a local vision model
  (`QUOKY_OLLAMA_VISION_MODEL`) at the v3 closeout; with none ready the reply says the image was not analysed and not
  sent anywhere. Since #140/#145 the image provider is selectable (`claude`, `codex`, `ollama`, `off`; entry above).
- **Code work:** the PR title is the approved commit's subject and the body is deterministic (commit, branch, changed
  files); the PR approval binds both by hash. Push/fetch get bounded network timeouts (60 s; ls-remote 30 s).
- **Operations UI (optional, `QUOKY_OPS_UI_ENABLED=false` by default):** `http://127.0.0.1:47613/`, signed in with a
  per-start token from `ops-ui.token` (mode 600, in the database directory, replaced on every start). Read-only panels
  (health, readiness per capability, reminders, approval metadata, connectors, recent errors, feedback, backups, archive
  count), reminder cancel and memory forget, and approve/reject of a pending approval. Approving needs the 6-character
  `운영 화면 확인 코드` that chat adds to the approval preview while the UI is on; a UI approval records the grant only
  (execution still needs the chat phrase) and its result goes to the owner DM as `OPS_DECISION_RESULT`.

**Feature flags added in v3 (see `.env.example`; exact `true`/`false` where boolean)**

| Variable | Default | Effect |
|---|---|---|
| `QUOKY_DISCORD_EXPECTED_BOT_ID` | unset | Bot user id for the startup identity check; required under the launchd launcher |
| `QUOKY_BACKUP_ENABLED` / `QUOKY_BACKUP_DIR` | on under launchd, else off / `<db dir>/backups` | Daily verified backup and its absolute directory |
| `QUOKY_MEMORY_ARCHIVE_DAYS` | `7` | Days a forgotten memory stays restorable (0-365; `0` deletes at once; invalid is a startup error) |
| `QUOKY_LEARNING_EXAMPLES_ENABLED` | `false` | Curated examples in prompts of `LOCAL` providers only |
| `QUOKY_OLLAMA_VISION_MODEL` | unset | Local Ollama vision model for images; unset or invalid disables only image understanding |
| `QUOKY_CALENDAR_GOOGLE_CLIENT_ID`, `QUOKY_CALENDAR_GOOGLE_CLIENT_SECRET`, `QUOKY_CALENDAR_GOOGLE_TOKEN_FILE` (or `QUOKY_CALENDAR_GOOGLE_REFRESH_TOKEN`), `QUOKY_CALENDAR_GOOGLE_CALENDAR_IDS` | unset; ids `primary` | Read-only calendar; registered only when the whole group is set |
| `QUOKY_CALENDAR_WRITE_ENABLED` | `false` | Calendar writes on the primary calendar (needs a `calendar.events` grant) |
| `QUOKY_CONNECTOR_WRITES_ENABLED` | `false` | Master switch for Jira and Slack writes |
| `QUOKY_CONNECTOR_WRITE_JIRA_PROJECTS` | empty | Jira project-key allowlist (reuses the Jira read credentials) |
| `QUOKY_CONNECTOR_WRITE_SLACK_TOKEN` / `QUOKY_CONNECTOR_WRITE_SLACK_CHANNELS` | unset | Slack bot token (`chat:write`, must differ from `QUOKY_SLACK_TOKEN`) and `name:ID` channel allowlist |
| `QUOKY_OPS_UI_ENABLED` / `QUOKY_OPS_UI_PORT` | `false` / `47613` | Local operations UI; an invalid value disables only the UI |

`QUOKY_REMINDERS_ENABLED` now defaults to `true` (ADR-0102 D9, owner decision 8). `OLLAMA_MODEL` is unchanged in code
(default `llama3.1`); the owner's service was set to `granite3.3:8b` on 2026-10-07 (LLM-2 helpfulness re-run), and
the same day the owner moved chat to Claude (`QUOKY_CHAT_PROVIDER=claude`, entry above).

**Delivered by track:** SUB-1/2 launchd runtime, backup and `OPS_NOTICE` (ADR-0102); DET-1 claim guard, state-aware
code-chain replies, `action-shaped-fallthrough.v1.json` (ADR-0104); LLM-1 hygiene and help-intent handler (ADR-0104
D4/D5); LLM-2 harness with helpfulness checks and the measured model choice (ADR-0105 D1); MEM-1 commands and the
archive amendment (ADR-0106); LRN-1 v14 store and commands, LRN-2 LOCAL-only examples (ARCHITECTURE.md §5.14), LRN-3
offline report (ADR-0107); CODE-6 status token (PR #113) and CODE-7 PR title/body (ADR-0108); CAL-1/2 reader and
schedule handler (ADR-0110) and calendar writes (its amendment); MM-1/2 attachment intake and `IMAGE_UNDERSTANDING`
(ADR-0111); CWR-1/2 write ports, v15 receipts and the chat approval flow (ADR-0112); OPS-1, OPS-2 and OPS-2b with a
shared `ApprovalDecisionService` and serialized approval/session writes (ADR-0113).

**Not delivered (deferred, not claimed):** SUB-3 continuation activation (ADR-0103, P2), CODE-8 multi-repository
allowlist (ADR-0109, P2), CODE-9 merge enablement (P2; `QUOKY_GIT_MERGE_ENABLED` stays `false`), LLM-3 MLX provider
(ADR-0105 D2-D4, no benchmark run), LRN-4 fine-tuning (deferred), the optional model-proposed PR title/body (ADR-0108
D4, not wired), and the to-do/reminder status phrases of ADR-0104 D3 (memory status phrases are answered by MEM-1).

**Live status (attended, dev bot and the owner's service, `docs/uat/personal-v3-qa-record.md`)**

- Live PASS: the SUB-1 install, `kill -9` restart and a reminder across the restart; migrations v13 to v14 and v14 to
  v15 on the service with verified pre-migration backups; memory list/edit/forget/archive/restore (W2-L01 and W3-L01
  found and fixed); the code chain to PR with the CODE-7 title/body on the sandbox repo (W2-L02 push timeout found and
  fixed); calendar reads on the company calendar (W4-L01/L02 fixed); Jira comment and transition, Slack post, calendar
  create/move/delete with deny, replay and allowlist refusal (W5); operations UI sign-in after the PR #131 fix.
- Model: gemma3:4b (the first LLM-2 pick) gave non-answers live and was reverted; the helpfulness re-run picked
  granite3.3:8b, set on the service 2026-10-07 (chat moved to Claude the same day by owner decision). Its first live check was confounded by host load (Claude fallback answered 3 of 4).
- **Live QA session 2 (2026-10-07):** UI approve, reboot-start proxy, observed daily backup, restore drill on a copy,
  text/image attachments, reactions and learning examples ran live; PRs #135-#138 fixed the defects found (QA record
  W6-L01..L11). The Korean daily-chat set ran: about 5 of 20 local replies usable as is (W6-L05), after which the
  owner moved chat to Claude; `gemma3:4b` image descriptions were wrong (W6-L09).
- The items that were PENDING at the v3 closeout ran in the host reboot and live QA sessions 3 and 4, except those
  listed under "STILL PENDING" in the follow-ups entry above. The full list is at the end of the QA record.
- Open quality items: local-model helpfulness and invented specifics (QA-V3-W2-LM, W6-M4), local work summaries
  (QA-V2-PC-03), embedding recall timeouts on a cold model swap (QA-V2-CL-04), accepted residuals R5 (claim guard) and
  R6 (calendar write-intent detection).

**Progress estimate (an estimate, not a measured metric):** roughly 80% of the Personal edition after v3 against the
plan's 85% target, up from roughly 65% after v2. The gap is mostly the pending live sessions above and local-model
answer quality. Telegram is a post-v3 extension (`ROADMAP.md`).

### Personal v2 — implemented (waves 1-8), live verification partial (2026-10-03)

**STATUS: IMPLEMENTED. Waves 1-7 are merged to `main` (PRs #105-#111, `main` at ba28314). Wave 8 is INT-1 (the offline
integration acceptance ratchet, branch `claude/v2-w8-int-1`) plus DOC-B (this documentation closeout); both land in the
wave-8 PR and are not part of the base this entry was written on.** Spec: ADR-0096..0101 plus the ADR-0098 amendment (all
Ratified 2026-10-02) and `docs/plans/personal-v2-execution-plan.md`. Latest merged offline validation (PR #111):
`pnpm typecheck` and `pnpm test` passed, 243 files and 7700 tests. SQLite schema is v13. Deps baseline is 34.

**What the owner can do now (Discord, owner-only, single actor; phrases in `docs/user/quickstart.md`)**

- **Hybrid chat:** general chat goes to local Ollama when it is ready, otherwise to Claude. Policy-sensitive turns go to
  Claude (`sonnet` by default) even when Ollama is ready: requests for external actions Quoky cannot perform (calendar,
  email, booking, payment, SMS, posting), injection-shaped input, languages other than Korean and English, and
  questions about the owner's own data Quoky cannot see (schedule, calendar, availability, inbox, balance). A reply that
  still claims an unsupported action is replaced by a notice that nothing was done. Claude runs are isolated from the
  owner's claude.ai connectors and settings.
- **Memory:** durable `기억해:` recall follows the owner across channels, DMs and resets. Opt-in local embedding recall
  (`QUOKY_EMBEDDING_ENABLED`) re-ranks recall with a local Ollama embedding model and falls back to the lexical path.
- **Reminders (opt-in):** `1분 뒤에 스트레칭 알려줘`, `알림 목록`, `알림 N 취소`. Delivered to the owner DM by default
  (channel delivery is a separate flag). A reminder missed while the runtime was down is delivered once on the next
  start, labelled as late. At-most-once: an uncertain send becomes `DELIVERY_UNCERTAIN` and is never retried.
- **Feedback:** 👍/👎 reactions on bot replies are recorded locally (no message text stored; removing the reaction
  retracts it) and `피드백 요약` shows 30-day counts with Korean labels.
- **Work chat:** a local to-do list (`할 일 추가:`, `완료 처리:`, `할 일 취소:`, `할 일 연결:`, `내 할 일 보여줘`) and read-only
  connector lookups (Jira, GitHub, Slack, Confluence) with optional model summaries (`QUOKY_WORK_SUMMARY_ENABLED`).
  Connector writes are refused.
- **Code work:** previews and apply for up to 5 files (update, or create with explicit create wording), rollback on a
  failed apply, new-file commits, one-time credential override (`그래도 보내줘`), local branch create/switch
  (`브랜치 만들어줘 feature/x`), and the opt-in push to PR chain (`푸시해줘` then `푸시 실행`, `PR 만들어줘` then
  `PR 생성 실행`) behind `QUOKY_GIT_REMOTE_ENABLED`. Merge is off by default (`QUOKY_GIT_MERGE_ENABLED=false`). Pushes to
  `main`/`master` and force pushes are refused; deploy/release is never performed.

**Feature flags (exact `true`/`false`; an empty value is a startup error; see `.env.example`)**

| Variable | Default | Effect |
|---|---|---|
| `QUOKY_OLLAMA_ENABLED` | `true` | Register local Ollama for chat, summaries and read-only work |
| `QUOKY_GIT_REMOTE_ENABLED` | `false` | Enables the push to PR chain and remote git reads |
| `QUOKY_GIT_MERGE_ENABLED` | `false` | Needs the remote flag (else `GIT_MERGE_REQUIRES_REMOTE`); merge still needs its own approval steps |
| `QUOKY_REMINDERS_ENABLED` | `true` | Release default flipped to `true` in v3 wave 3 (ADR-0102 D9, owner decision 8). With `false`, a reminder phrase gets a fixed "off" reply; no tick runs |
| `QUOKY_REMINDERS_CHANNEL_DELIVERY` | `false` | `true` posts reminders in the channel they were made in (visible to its members) |
| `QUOKY_WORK_SUMMARY_ENABLED` | `true` | Connector summaries may fall back to Claude when Ollama is not ready |
| `QUOKY_EMBEDDING_ENABLED` | `false` | Local embedding recall (model `nomic-embed-text`, must be pulled by the owner) |
| `QUOKY_TIMEZONE` | `Asia/Seoul` | Reminder time zone (IANA) |

**Delivered by track:** seams and turn-handler registry (ADR-0096); strict credential guard and one-time override
(ADR-0097, QA-023 RESOLVED); chat policy, `POLICY_SENSITIVE_CHAT` routing and action-claim guard, feedback store v12,
reaction capture and `피드백 요약`, golden evaluation, embedding recall, personal-data routing (ADR-0098 and its
amendment and extension); change sets, branch commands and the push to PR chain (ADR-0099); work-chat to-dos and
connector lookups (ADR-0100); reminders store v13, grammar, tick driver and owner-only sink (ADR-0101).

**Live status (attended, dev bot, `docs/uat/personal-v2-qa-record.md`)**

- Owner-attended live QA was run for waves 1-7 on the dev bot: migrations 6 to 12 to 13 on DB copies, chat policy and
  routing on Ollama and Claude, the override flow, reminders (create, list, DM delivery, restart catch-up, late label),
  feedback reactions and summary, to-dos, and the code chain on the private sandbox repo
  (`quoky-uat-sandbox`): branch, new-file commit, push, PR #1 (closed unmerged afterwards), merge refused while disabled.
  Findings and fixes (including the BLOCKER QA-V2-W7-01, an ambient git credential helper) are in the record.
- **STILL PENDING (not claimed as done):** connector live QA on real Jira, Slack, Confluence and GitHub tenants (the owner
  is adding credentials); reminders channel-delivery UAT; any merge-flag enablement; embedding recall on a live model.
  The GitHub App must have the Checks permission for the PR status preview to work (it truthfully says it cannot check
  otherwise); see `docs/uat/operator-guide.md`.
- Open quality items (v3 candidates): local-model quality (QA-V2-003, QA-V2-008, QA-V2-W7-06), raw-text PR titles.

**Progress estimate (an estimate, not a measured metric):** the Personal edition is roughly 65% complete after v2, up
from roughly 45% after v1. Remaining work is mostly live verification of connectors and reminder delivery plus the v3
themes in `ROADMAP.md`.

### Quoky Personal v1 — first-release scope and ADRs (2026-10-02)

**STATUS: DELIVERED via PR #103 (origin/main 3ec3ae4); attended Live UAT EXECUTED 2026-10-02 on branch
`claude/v1-uat-hotfix` — result PASS (packet step 1.11 substituted by owner decision 2026-10-02: offline adapter gate tests + live E11;
E12 thread not executed). The UAT found and fixed 3 BLOCKER (dispatch-commit storage capture before init; Claude child env
missing USER; code preview without target content), 2 MAJOR (credential memory; fabricated approval reply) and 10
MINOR defects, all re-tested live; see `docs/uat/first-release-uat-result-2026-10-02.md`. Residual: regex-based
credential file-content guard is best-effort (QA-024 FIXED best-effort: three Codex shapes closed + approval-prompt
disclosure; owner-accepted 2026-10-02); QA-023 deferred to a follow-up PR.** User setup:
`docs/user/quickstart.md`. Original decision record below: docs-only ADR task on branch
`claude/v1-t4-release-adrs` from main `ddcedb12cdf654b91eaee4a828e719d3665e9aed`. The Product Owner
ratified the first product release scope ("Quoky Personal v1") on 2026-10-02. `DECISIONS.md` appends:

- **ADR-0091** — Discord entry: owner-only (`QUOKY_DISCORD_OWNER_IDS`) in allowlisted channels
  (`QUOKY_DISCORD_CHANNEL_IDS`) plus owner DMs; no mention gating; startup fails closed without owner ids;
  gate is adapter-owned, Core unchanged.
- **ADR-0092** — `GENERAL_CHAT` prefers a ready local Ollama purely through composition-root registration
  (`QUOKY_OLLAMA_ENABLED`, default on) and real adapter readiness (daemon + configured model); selection-time
  fallback to Claude; Claude CLI gets `--model` (`QUOKY_CLAUDE_MODEL`, default `sonnet`) and an adapter-owned
  capability→effort table. No priority override, no provider-id branching, no `AiRequest` change. Records
  that summarization/document analysis/lookup also prefer a ready Ollama by unchanged priorities, and a
  tension with ADR-0090 (still Proposed, cloud-primary).
- **ADR-0073 amendment** — durable recall is actor-scoped (ignores `sessionId`/`projectId`); writer and
  existing records unchanged; supersedes the plan's session/project recall eligibility rule for recall only.
- **ADR-0093** — `도움말`/`/help` and `새 대화`/`/reset` (exact whole-message plain text, not Discord slash
  commands); reset closes the Session and records a pending approval as denied via `decide`; pending
  approval TTL 30 minutes, evaluated lazily; pending approval captures turns with a reminder. Amends
  ADR-0025's "no expiry enforcement" for conversational approvals.
- **ADR-0094** — `QUOKY_GIT_REMOTE_ENABLED` default false; commits on `main`/`master` (or detached HEAD)
  refused; composition-root `GitProvider` decorator, port unchanged.

`ROADMAP.md` gains the Personal v1 row, acceptance criteria and deferred list (R3/Stage 2B/continuation,
execution-time fallback, chat pass-through during pending approval, `TEST_EXECUTION` approval, GitHub
push/PR/merge chain, new-file/multi-file apply, M3 connector expansion, vector retrieval/Codex, MLX as a
2nd-release candidate). The ADRs and ROADMAP rows were docs-only decision records; the implementation landed
afterwards on the integration branch (see the status line above and the "ADR-0091..0094 implementation record"
in `DECISIONS.md`, which also lists four implementation details awaiting Product Owner ratification).
Active-milestone and ADR-0090/R3 statuses below are unchanged.

### R3-B3-2C — Trust-root feasibility & deployment binding (read-only discovery) (2026-09-29)

**ARCHITECTURE + READ-ONLY FEASIBILITY ONLY — NOT STARTED / IMPLEMENTATION NOT AUTHORIZED / NOT ELIGIBLE.**
Branch `kiro/r3b3-2c-trust-root-feasibility` from canonical main `19e1b3aef586b857b4e32b1d760ae1cd71507d85`.
`DECISIONS.md` carries the ADR-0090 amendment "R3-B3-2C trust-root feasibility & deployment-binding
architecture (read-only discovery)". **Read-only discovery finding:** no deployment artifacts of any kind
exist in the repo (no Dockerfile/compose/K8s/Helm/Terraform/CI/deploy/infra dirs, no ECS/Fargate/systemd),
and no cloud workload identity / SPIFFE-SVID / IMDS / projected serviceaccount token / TPM/TEE/vTPM /
external attestation integration exists in Core or adapters; containment runtime families are abstract
tokens (`NONE`/`CONTAINER_NO_NETWORK`/`VM_NO_NIC`). The only substrate evidence is a local macOS developer
host with OrbStack installed but its network isolation **unverified** (prior 5C-EG feasibility probe).
**Decisions:** `DEPLOYMENT_SUBSTRATE = UNRESOLVED` (no production runtime defined; local macOS+OrbStack dev
host only; Team/Hosted editions are roadmap direction with no chosen substrate); `REAL_TRUST_ROOT =
NO_FEASIBLE_REAL_TRUST_ROOT_YET` (no candidate is both available here and independently trustworthy — the
only present mechanism, OrbStack via the Docker/orb CLI, requires runtime-mutation authority so it cannot be
an independent root, and its isolation is unverified); `CHANNEL_A_REAL_SOURCE = UNAVAILABLE`;
`CHANNEL_B_REAL_SOURCE = UNAVAILABLE` (no TEE/hardware-bound or independently-injected in-instance identity
inaccessible to workload code); A/B independence unsatisfiable (a single local admin authority would back
both). Control-plane separation invariant restated: Quoky must not hold mutation/admin authority over the
control plane it treats as attested (Docker socket / orb CLI = root-equivalent mutation → not a root).
Observable fact matrix records that every required production fact (instance/image/runtime/model-mount/
security/containment/egress) currently has an expected value but NO credible observation source; app-owned
`imageDigest` and app-readable model files are explicitly insufficient; configured policy ≠ observed
enforcement; the egress-allowlist-runner harness must not be promoted to a root of trust. Challenge-binding
note: native platform attestations that cannot carry an arbitrary nonce must be wrapped so 2A's
challenge/attestationSet anti-replay binding is not dropped. Freshness stays `CALIBRATION_REQUIRED`
(measurement plan recorded; STRICT/live). 2B carry-forwards dispositioned across 2C (trustDomain narrowing,
challenge burn, composition-owned clock, canonical expected-egress, signed/immutable evidence with real A/B)
and 2D (canonical dispatch-owned commit gate, taskRun+execution+capability-issuance gate binding, exact
production capability binding). **2C IMPLEMENTATION ELIGIBILITY = NOT ELIGIBLE** (real root / Channel A /
Channel B / substrate unresolved; not even a partial read-only adapter sub-slice is justified without a
target substrate). Deployment prerequisites recorded (P1 choose canonical substrate; P2 independent Channel
B identity; P3 signed instance/image/runtime metadata; P4 verification-only root/CA bundle; P5 immutable
model artifact identity; P6 externally observable egress posture; P7 A/B-independence + control-plane
separation review — all infrastructure-owned except model/egress shapes). R3-B3-2D NOT ELIGIBLE; Live Gate
NOT AUTHORIZED; R3-C2B-2 kept independent; R3-C-Rz NOT AUTHORIZED. Docs-only: no source/test/schema/runtime/
container/provider/network/secret/DB changes. ADR-0090 remains Proposed; independent Claude Architecture
Review required. PRODUCTION TRUST = FAIL CLOSED; USABLE PRODUCTION CAPABILITY = UNAVAILABLE.

### R3-B3-2B — Fail-closed trust/binding plumbing (2026-09-29)

**IMPLEMENTED LOCALLY — DELIVERY PENDING.** TEST attestation sets now bind a frozen, process-local issued
`TrustIssuanceRecord` to the exact issued challenge, set, verified containment binding, run, provider, and
containment identity. Reconstructed records, sets, bindings, and instance identities do not regain authority.
FAKE execution now claims a module-private capability guard once, calls the dispatch commit CAS, then receives
an exact-run one-shot effect gate only on success. Commit failure leaves the guard consumed with no gate or
retry. The durable TaskRun dispatch state remains the sole execution linearization point. Attestation-specific
provider mismatch and self-declared trust have distinct typed failures. TEST evidence is snapshotted/frozen.

`REAL_TRUST_ROOT = NO_FEASIBLE_REAL_TRUST_ROOT_YET`; PRODUCTION TRUST = FAIL CLOSED; USABLE PRODUCTION
CAPABILITY = UNAVAILABLE. R3-B3-2C/D = NOT ELIGIBLE; Live Gate and R3-C-Rz = NOT AUTHORIZED. The 2A status below
is its earlier implementation checkpoint.

### R3-B3-2A — Attestation contracts (2026-09-29)

**IMPLEMENTED LOCALLY — DELIVERY PENDING.** Network/runtime-free challenge and evidence contracts use an
issued, process-local, one-time `ProductionAttestationChallenge` bound to the exact run, provider binding,
containment binding, and Quoky-local monotonic issuance time. A/B evidence must share one deterministic
`attestationSetId`, fixed roles, and closed TEST-only source kinds. Test evidence echoes expected binding
facts for deterministic validation; it does not independently observe a production runtime. Challenge and
TEST-set reconstruction cannot restore process-local issuance authority. Local request round-trip and
post-receipt validity are separate contracts; production numeric bounds remain calibration-required.
The unavailable production verifier now reports `trustDomain = UNAVAILABLE`.

```text
REAL_TRUST_ROOT = NO_FEASIBLE_REAL_TRUST_ROOT_YET
PRODUCTION TRUST = FAIL CLOSED
REAL PRODUCTION CONTAINED EXECUTION = UNREACHABLE
R3-B3-2B = IMPLEMENTED LOCALLY — DELIVERY PENDING
R3-B3-2C = NOT ELIGIBLE
R3-B3-2D = NOT ELIGIBLE
Live Gate = NOT AUTHORIZED
R3-C-Rz = NOT AUTHORIZED
```

The R3-B3-2 architecture entries below record earlier documentation checkpoints. Production activation
still rejects local TEST continuity; R3-C2B-2 observation semantics are unchanged.

### R3-B3-2 — Remediation: challenge-bound attestation, mandatory independence, safe decomposition (2026-09-29)

**ARCHITECTURE REMEDIATION ONLY — NOT STARTED / IMPLEMENTATION NOT AUTHORIZED.** Branch
`kiro/r3b3-2-real-production-attestation-architecture`. `DECISIONS.md` carries the ADR-0090 amendment
"R3-B3-2 remediation (challenge-bound attestation, mandatory independence, safe decomposition)", closing the
accepted CHANGES_REQUIRED blockers B-1..B-4 against the reviewed R3-B3-2 entry below. The reviewed commit
`0c47756ca99f093ba4dc01c8a4d9b489761e245d` is PRESERVED UNAMENDED; exactly one remediation commit is added
atop it (lineage `2a57161…` → `0c47756…` → remediation). `REAL_TRUST_ROOT = NO_FEASIBLE_REAL_TRUST_ROOT_YET`;
PRODUCTION TRUST = FAIL CLOSED; REAL PRODUCTION CONTAINED EXECUTION = UNREACHABLE. **B-1 (freshness/clock):**
removed comparing an external monotonic timestamp with Quoky's clock (incomparable origins); freshness is
challenge-bound — Quoky issues a unique `ProductionAttestationChallenge` (nonce/taskRun/execution/
containmentBindingDigest/providerBindingDigest/issuedAtLocalMonoMs) that BOTH A and B must bind/sign, and
`afterMono - beforeMono <= MAX_PRODUCTION_ATTESTATION_ROUND_TRIP_MS` on Quoky's own clock defines
currentness; external timestamps are audit-only. A+B form ONE `attestationSetId`; no cross-challenge pairing,
no lone refresh, no role swap, no cross-run/provider reuse; "overlap" = same challenge + same round-trip
window. Restart: old challenge/attestation-set issuance INVALID; a new challenge and fresh A/B are mandatory;
a restarted process may only attest a NEW PRE_DISPATCH first run, never resume/re-mint a pre-restart run
(DISPATCH_COMMITTED → R3-C-Rz). **B-2 (single-use/linearization):** `dispatchCommit.commit(taskRunId,
executionId)` remains the SOLE authoritative execution linearization point; the capability-consumed guard is
only an in-process fail-closed guard (not a second CAS). Commit failure → capability stays consumed, no
reissue/retry (R3-C-Rz); crash → in-process guard gone, durable TaskRun state is source of truth, no invented
reconciliation. Commit-gated `execute()`: production `execute` requires a module-private `committedFor(runId,
capabilityIssuanceId)` created only after successful commit, plus valid capability + exact binding; a caller
holding only the capability cannot execute before commit (required 2D invariant, not enabled in 2A/2B).
**B-3 (decomposition):** replaced with R3-B3-2A (attestation contracts only, network/runtime-free — no
production provenance/trust/capability), R3-B3-2B (fail-closed trust/binding plumbing incl. non-forgeable
`trustIssuanceRecord`, structural consumed guard, commit-gated seam, unavailable production seams,
network/runtime-free), R3-B3-2C (real trust root + real A/B adapters, runtime/read-only/STRICT), R3-B3-2D
(production capability + module-owned effect), and a STRICT Live Gate; usable PRODUCTION capability
UNAVAILABLE until 2C/2D. **B-4 (independence):** removed all "where achievable" — mandatory invariant that no
single key/root/component/credential/signing-authority/workload-accessible secret can create valid A AND B;
both independently rooted; Quoky app code holds no signing authority for either channel; workload code holds
none for both; if one root can forge both → FAIL CLOSED. Channel B root: none credible today → Channel B
production evidence UNAVAILABLE → production FAIL CLOSED. Control-plane credential rule: Quoky must not hold
runtime control-plane write/admin credentials (Docker socket, container-runtime admin, deployment mutation,
signer private key); verification-only public material preferred; if Quoky can mutate the attested runtime,
that evidence cannot be an independent root. Evidence fields expanded (challenge/set/role/closed
evidenceSourceKind/run/binding/provider/instance/observed image-runtime-model-posture/signer provenance/
integrity ref; no secrets). Expected-vs-observed corrected (taskRun/execution = challenge-bound identity, not
observed; provider facts = C2A authority, not attestation-observed; egress/network-isolation posture is a
required observed fact if policy depends on it; no required fact stays expected-only at enablement).
Freshness bound left for calibration (A/B RTT p95/p99, combined p99, C2A/C2B/pre-commit/dispatch durations)
before 2C/live. TOCTOU final synchronous revalidation enumerated before dispatch CAS → commit gate → effect.
Production provenance derives from verified challenge + A + B + real-root result + process-local issued
`trustIssuanceRecord`; `provenanceDigest` is integrity, not authenticity; `attestationSetId` added.
Module-owned effect adapter must itself be module-issued/authenticated (no arbitrary caller adapter) →
`PRODUCTION_EFFECT_UNAVAILABLE` until delivered. Failure model keeps A/B unavailable-vs-invalid, role
mismatch, stale, `ATTESTATION_SET_MISMATCH`/`CHALLENGE_MISMATCH`/`CAPABILITY_ALREADY_CONSUMED`/
`PRODUCTION_EFFECT_UNAVAILABLE` distinct (NEW marked). Carry-forward promotion: concrete `trustIssuanceRecord`,
structural `singleUse`, issuer-bound verifier role/source, calibrated freshness, corrected capability
error-code direction, and issued-instance/observed-identity membership become REQUIRED before usable
production capability; the unavailable-verifier TEST stamp may be fixed in 2A. Activation gate keeps
`TEST_LOCAL_CONTINUITY_FORBIDDEN` until all prerequisites + Live Gate PASS + explicit approval. Doc cleanup:
reviewed source-facts "durable provenance" wording corrected to serializable metadata (not trust authority).
R3-C-Rz remains NOT AUTHORIZED. Docs-only: no source/test/schema/runtime/container/provider/network/secret/DB
changes. ADR-0090 remains Proposed; independent Claude exact-HEAD re-review required before any
implementation (including 2A/2B).

### R3-B3-2 — Real Production Attestation architecture (STRICT / live boundary) (2026-09-29)

**ARCHITECTURE / TASK-DEFINITION ONLY — NOT STARTED / IMPLEMENTATION NOT AUTHORIZED.** Branch
`kiro/r3b3-2-real-production-attestation-architecture` from canonical main
`2a57161859f73f3d4f978e825706a64f58db2c93`. `DECISIONS.md` carries the ADR-0090 amendment "R3-B3-2 Real
Production Attestation architecture (STRICT / live boundary)", designing the real production attestation
that can eventually supply the independent trust facts R3-B3-1 deliberately lacks. **Source-verified at
exact main:** all containment identity digests (`instanceIdentityDigest`, `imageDigest`,
`expectedModelDigest`/`modelMountIdentityDigest`, `securityProfileDigest`, `containmentPolicyDigest`) are
EXPECTED/CONFIGURED inputs, never observed; fixed verifier roles A=`EXTERNAL_RUNTIME_INSTANCE_INSPECTION`,
B=`IN_INSTANCE_SELF_CHECK` exist; `requireProductionTrustedVerification`/`requireProductionPreparedProvenance`/
`issueProductionContainedExecutionCapability` all fail closed; `trustIssuanceRecord` is loose and `singleUse`
is type-only; C2C `dispatchCommit.commit` is the sole consumption linearization point; production activation
rejects `localContinuity` (`TEST_LOCAL_CONTINUITY_FORBIDDEN`); and **no real Docker/container/cgroup/proc/
TPM/IMDS/attestation source exists anywhere in Core or adapters**. **REAL TRUST ROOT decision:
`NO_FEASIBLE_REAL_TRUST_ROOT_YET`** — no viable production trust root exists inside the current product; the
chosen category is a future trusted-runtime-supplied, application-inaccessible container/instance identity
plus a verification-only external attestation, owned by the contained-runtime deployment boundary (not Core),
verified by Quoky without holding signing secrets. Caller `trusted=true`, bare env strings, WeakSet issuance
alone, application-derived config digests, and self-signed claims are rejected as roots. Channel A observes
the runtime/instance from OUTSIDE the workload; Channel B performs an in-instance self-check; independence is
a failure-domain distinction (distinct processes/evidence sources/signers), not merely distinct
version/provenanceId. Expected-vs-observed facts are tabulated with per-fact comparison + mismatch codes; a
new bounded `ProductionAttestationEvidence` family binds role + evidence-source-kind + exact run/instance
identity + freshness to prevent cross-run/instance/provider replay and A/B swapping. Freshness is mandatory
(`observedAt` monotonic, `expiresAt = observedAt + MAX_PRODUCTION_ATTESTATION_WINDOW_MS`, A/B overlap,
recheck immediately before dispatch CAS) but the bound requires calibration (not invented now). TOCTOU:
attestation prep → C2A/C2B validation → synchronous final revalidation (freshness/binding/identity/
currentness/single-use) → dispatch CAS → module-owned effect; no stale attestation crosses the CAS.
Production provenance derives PRODUCTION only from a root-issued verifier + issued trust-issuance record
(not a caller string); `provenanceDigest` stays determinism/integrity, not authenticity. Exact binding =
exact VerifiedContainmentBinding object identity + run/provider/containment digests + issuance record +
current attestation; process-local, no restart survival. Structural single-use = a module-private
consumed-capability WeakSet CAS in the C2C no-await window, separate from (not duplicating) the dispatch CAS
(`CAPABILITY_ALREADY_CONSUMED`). Real production capability issuer requires all of the above; no raw IDs, no
plain object, no caller effect body. The real effect body is MODULE-OWNED via a future contained-runtime
adapter behind a Core port (issued, never injected); absent today (`PRODUCTION_EFFECT_UNAVAILABLE`). One
`PreparedContainmentExecution` abstraction with `requireCapabilityKind('PRODUCTION')`. Production activation
gate keeps `TEST_LOCAL_CONTINUITY_FORBIDDEN` until every prerequisite (R3-B3-2 slices + real attestation +
real issuer + real effect adapter + C2B production path + separate live/UAT approval) passes. Failure model
maps to existing codes where correct and marks NEW codes explicitly. Carry-forwards dispositioned: loose
`trustIssuanceRecord` and type-only `singleUse` become BLOCKING for production; unavailable-verifier
TEST-stamp and `issuedInstances` gap remain NON-BLOCKING. Decomposition: R3-B3-2A (evidence contracts +
Channel A/B ports + fakes, network/runtime-free), R3-B3-2B (production provenance + issuer + structural
single-use, network/runtime-free), R3-B3-2C (module-owned effect adapter, runtime → real effect), R3-B3-2
Live Gate (STRICT live attestation + UAT). R3-C2B-2 (provider-unavailability observation) is kept separate
and unmodified; R3-C-Rz remains NOT AUTHORIZED. Architecture is NOT approved by docs alone — independent
Claude Architecture Review required before any implementation. Docs-only: no source/test/schema/runtime/
container/provider/network/secret/DB changes. ADR-0090 remains Proposed; `REAL_TRUST_ROOT =
NO_FEASIBLE_REAL_TRUST_ROOT_YET`; PRODUCTION TRUST CHECK = FAIL CLOSED; REAL PRODUCTION CONTAINED EXECUTION =
UNREACHABLE.

### R3-B3-1 — Network/runtime-free production-trust plumbing (2026-09-29)

**IMPLEMENTED LOCALLY — COMBINED FINAL REVIEW PASS — DELIVERY PENDING.** Exact reviewed implementation HEAD:
`e91bdec9e43c9b149b130db89d8b54f9750b69fd` on `codex/r3b3-1-production-trust-plumbing`.
`R3_B3_1_COMBINED_EXACT_HEAD_REVIEW = PASS`. The implementation adds fixed Channel A/B verifier roles,
a TEST-only simulated verifier, an UNAVAILABLE production verifier seam, fail-closed production capability
issuance, and one capability-kind requirement seam. The TEST FAKE path remains usable; production activation
continues to reject test local continuity. Provenance is deterministic, process-local plumbing; serialized
metadata does not restore issued trust. No real runtime fact was independently observed.

```text
TRUST_ANCHOR_ROOT = NONE
PRODUCTION TRUST CHECK = FAIL CLOSED
REAL PRODUCTION CONTAINED EXECUTION = UNREACHABLE
R3-B3-2 = NOT AUTHORIZED
R3-C-Rz = NOT AUTHORIZED
```

R3-B3-1 does not issue a runnable PRODUCTION capability. R3-B3-2 remains the separate, unauthorized STRICT
real-attestation slice. R3-C2B-2 semantics and C2C validation → exact binding → containment/trust → dispatch
CAS → effect ordering are unchanged. Delivery (Push/PR/Merge) is pending.

### R3-B3 — Production Trust architecture (2026-09-29)

**RATIFIED LOCALLY — DELIVERY PENDING.** Architecture HEAD:
`e899b144392b9e02c6984b31666e1fe7e24dd0fb`, preserving the reviewed `c846ebf5…` architecture
commit. The later R3-B3-1 remediation in `DECISIONS.md` supersedes the earlier implementation decomposition,
including §17: process-local object issuance proves only local authenticity, not production trust. R3-B3-1 is
OPTION 1 plumbing only. A usable trust root, independent observed Channel A/B attestation, and real production
capability issuance belong to R3-B3-2, which is not authorized. Until then production trust fails closed.

### R3-C2B-2-1 — Network-free typed observation plumbing (2026-09-29)

**IMPLEMENTED LOCALLY; INDEPENDENT EXACT-HEAD REVIEW PENDING.** The new closed provider-native diagnostic
port accepts only bounded canonical binding identity. Its deterministic fake transport supports offline tests;
the only issued production transport in this slice returns `UNSUPPORTED`, with no live CLI/network/secret
implementation. An issued, process-local production producer is authenticated by the C2B issuer together
with the exact monotonic clock and frozen `ProviderBindingRegistry`; a source string or fake transport cannot
grant production authority. Only provider service and provider authentication-service unavailability map to
Kind B evidence. Credential/account/local failures, unknown results and the 2000 ms timeout deny without
fallback or retry. `observedAtMonoMs` is read after classification; the existing 1000 ms issuance-delay
bound and **issuance-based** 5000 ms validity remain unchanged. Sequential multi-cloud probes can make an
earlier observation expire; validation denies that set, and this slice does not parallelize probes.
Production continuation activation rejects the test-only local FAKE effect seam. Binding digest is checked
at the producer's frozen composition boundary, using the same registry instance required by C2B; the public
evidence shape still binds the composite configuration digest and is not expanded. Real production
containment remains unavailable under R3-B3, and R3-C-Rz remains outside scope. The architecture paragraphs
below are historical snapshots.

### R3-C2B-2 — Production Trusted-Unavailability Observation Producer (architecture / task definition) (2026-09-28)

**ARCHITECTURE / TASK-DEFINITION ONLY — NOT STARTED / IMPLEMENTATION NOT AUTHORIZED.** Branch
`kiro/r3c2b-2-trusted-observation-architecture` from canonical main
`6fef480b4a3e0a4673df6877447d84be8fe23da2`. `DECISIONS.md` carries the ADR-0090 amendment "R3-C2B-2
architecture / task definition (Production Trusted-Unavailability Observation Producer)" designing the
production observation source that could make Kind B `TRUSTED_CURRENT_UNAVAILABILITY` reachable without
weakening the PRE_DISPATCH-only flow, exact bindings, freshness, the C2A/C2B chain, C2C validate→commit→effect
ordering, or R3-B3 fail-closed. Source-verified: the seam is the existing
`CurrentUnavailabilityObservationProducer` port (`source` + `observe → {observedAtMonoMs, reason}`); the C2B
issuer owns the call, brackets it with monotonic clock reads, and today accepts only `TEST_FAKE`
(`CANONICAL_PROVIDER_REACHABILITY_PROBE` reserved); `AiProvider.isAvailable()` reflects LOCAL binary/process
availability, not cloud reachability, so it is unsuitable. **Canonical owner:** a NEW adapter-layer
`CanonicalProviderReachabilityObservationProducer` (`source = CANONICAL_PROVIDER_REACHABILITY_PROBE`)
implementing the existing port; its sole authority is a narrow read-only reachability/auth probe of the exact
cloud endpoint — it never mints Kind B authority (the C2B issuer remains the sole minter) and is never C2A /
C2B validator / admission coordinator / gateway / C2C. **Semantics:** "currently unavailable" = definitive
endpoint-unreachable / auth-unavailable / provider-native-down for THIS run/context; UNKNOWN / timeout /
ambiguous network / auth-secret failure → Kind B DENY; quality/capability/policy/LOCAL-only/prior-failure/
ranking are never Kind B. **Trust:** a production observation provenance root must authenticate the canonical
producer instance before the issuer accepts `CANONICAL_PROVIDER_REACHABILITY_PROBE`; until then the issuer
keeps rejecting it (`SOURCE_NOT_ALLOWED`) and production Kind B stays DENY. **Bindings/freshness preserved:**
providerId/taskId/executionId/capability/RoutingContextDigest/composite configurationDigest/source/endpoint/
observedAtMonoMs/expiry/issuer; window ≤ 5000ms, issuance delay ≤ 1000ms, monotonic-only, C2C final expiry
authoritative. Network = adapter-owned, read-only, bounded-timeout, canonical health endpoint only, no
arbitrary host, no mutation/inference/disguised-effect, no secret leakage; secret ownership boundary
identified only (no secret read here). Replay/cross-run isolation preserved via issuer bindings + WeakMap
authenticity; restart invalidates. **R3-B3 impact:** distinguishes observation authenticity (may be
delivered) from production contained-execution trust (still FAIL CLOSED) — production Kind B evidence never
auto-enables a real contained effect; C2C effect stays fail-closed until the separate R3-B3
production-containment slice. Decomposition: **R3-C2B-2-1** (producer plumbing + provenance root + issuer
source acceptance; STRICT network/secret governance) plus a mandatory production-reachability gate requiring
BOTH R3-C2B-2-1 AND the R3-B3 production-containment slice before any real end-to-end production effect. C2A/
C2C unchanged; R3-C-Rz excluded (prior-attempt failures never become Kind B). Docs-only: no source/test/
schema/runtime/provider/network/secret/DB changes. ADR-0090 remains Proposed; R3-C2B-2 and R3-C-Rz remain NOT
AUTHORIZED; production Kind B end-to-end remains DENY; R3-B3 stays FAIL CLOSED.

**REMEDIATION (2026-09-28, Claude CHANGES_REQUIRED B-1..B-5).** One additional docs-only remediation commit
(parent `ff7b4ed2…`; reviewed commit not amended) appends "ADR-0090 amendment (remediation) — R3-C2B-2
corrected …" to `DECISIONS.md`. **B-1:** the endpoint/URL/host probe model is REMOVED (no canonical endpoint
identity exists in descriptors/bindings/digests); the canonical mechanism is a PROVIDER-NATIVE TYPED
DIAGNOSTIC through a NEW injected port `CanonicalProviderReachabilityProbeTransport` (bounded identity input
only; CLOSED typed result; no URL/host/command exposed); semantics fixed per adapter/binding version (no
separate probe profile). **B-2:** one mechanism only (provider-native read-only non-inference diagnostic; no
generic HTTP/TCP, no `isAvailable()`, no inference/fallback); closed result family where ONLY
`PROVIDER_SERVICE_UNAVAILABLE` / `PROVIDER_AUTH_SERVICE_UNAVAILABLE` are Kind B-eligible; explicit raw-failure
mapping (DNS/TCP/TLS/HTTP-5xx/local errors → DENY); `catch(...) => UNAVAILABLE` structurally forbidden.
**B-3:** auth eligibility means ONLY provider auth-SERVICE unavailable; missing/invalid/revoked/expired
creds, local secret-read failure, not-logged-in, account-disabled, 401/403 → DENY; existing
`AUTHENTICATION_UNAVAILABLE` re-documented to mean `PROVIDER_AUTH_SERVICE_UNAVAILABLE` (serialized name may be
retained). **B-4:** producer authenticity via a module-private composition-sealed factory + WeakSet/WeakMap of
issued production-producer handles (`requireIssuedProductionObservationProducer`); the source flag alone never
grants authority; in-process/process-local, no persistence/rehydration/cross-process, restart invalidates.
**B-5:** `observedAtMonoMs` = monotonic time when the typed result is fully received AND classified (bracketed
`beforeMono <= observedAtMonoMs <= afterMono`); ratified `MAX_PRODUCTION_OBSERVATION_PROBE_MS = 2000` (probe
settles ≤ 2000ms else TIMEOUT→DENY; issuance ≤ 1000ms; evidence window ≤ 5000ms; no retry/fallback). Adds the
network-free test seam (`DeterministicFakeReachabilityProbeTransport`), the STRICT live-probe boundary
separation, and the production FAKE-effect structural guard (closes prior NB-1: production composition rejects
a FAKE `PreparedContainmentExecution`). Evidence bindings unchanged (no endpoint field); C2A/C2C unchanged;
R3-B3 impact preserved (observation authenticity ≠ production execution trust); R3-C-Rz excluded.
Decomposition R3-C2B-2-1 (network-free); production end-to-end still gated on R3-C2B-2-1 + the separate R3-B3
production-containment slice. Still docs-only; R3-C2B-2 and R3-C-Rz remain NOT AUTHORIZED; production Kind B
end-to-end DENY; R3-B3 FAIL CLOSED.

### R3-C2C-1 — Network-free local continuity consumption (2026-09-28)

**IMPLEMENTED LOCALLY; INDEPENDENT EXACT-HEAD REVIEW PENDING.** The continuation receiver no longer
commits dispatch before C2A validation. Ordinary continuation plans PRIMARY_ONLY, commits dispatch, then
enters its generic gateway effect. The test-only local-continuity seam issues C2A authority and passes an
issued FAKE prepared execution to `LocalContinuityConsumptionCoordinator`. That coordinator validates C2A,
checks the canonical frozen provider binding and containment identity, rechecks Kind B monotonic expiry
synchronously, commits the guarded dispatch CAS, and executes exactly one contained FAKE effect. The local
path has no gateway or fallback. A CAS loser or commit failure starts no effect; a failed effect leaves the
marker committed and cannot use normal retry. Production containment remains fail closed; C2B-2 and R3-C-Rz
are outside this implementation. The R3-C2C architecture and remediation paragraphs below are historical.

### R3-C2C — Local Continuity Consumption / Exact Effect Binding (architecture / task definition) (2026-09-28)

**ARCHITECTURE / TASK-DEFINITION ONLY — NOT STARTED / IMPLEMENTATION NOT AUTHORIZED.** Branch
`kiro/r3c2c-local-continuity-consumption-architecture` from canonical main
`4e040913405585596b0a1f0c399a20a8b592a85a`. `DECISIONS.md` carries the ADR-0090 amendment "R3-C2C
architecture / task definition (Local Continuity Consumption / Exact Effect Binding)" defining the canonical
consumption boundary that turns an issued `BoundLocalContinuitySelection` into EXACTLY ONE authorized
local-continuity Provider effect, with the security order **validate C2A → commit `DISPATCH_COMMITTED` →
exact bound Provider effect** (closes I2-1 NB-1). Source-verified: today
`ContinuationReceiverExecutionService` commits dispatch BEFORE `receiver.receive`, so the later C2A validate
sees `DISPATCH_COMMITTED` → `INVALID_RUN` (fail-closed but wrong order for C2C). **Selected Option B:** a NEW
narrow `LocalContinuityConsumptionCoordinator` owns validate→(Kind B expiry re-check)→commit→effect,
consuming the canonical `LocalContinuityAdmissionCoordinator` admitted outcome + bound authority; rejected A
(overload `ContinuationProviderRoutingService`, risks inheriting Stage2B fallback) and C (receiver
restructuring entangles non-C2 families). Ownership stays distinct: C2A = issuer/validator;
`ProviderDispatchCommitCoordinator` = sole durable dispatch CAS owner; `TaskRunRepository` = durable state;
`ProviderRoutingGateway` = generic execution (NOT used for the local-continuity single-attempt effect unless a
one-binding/zero-fallback plan is proven). TOCTOU closed by the guarded CAS on `PRE_DISPATCH` as the
linearization point adjacent to C2A validate (no standalone token). Kind B `continuityEvidenceExpiresAtMonoMs`
re-checked on the shared `MonotonicClock` immediately before commit (expired → no commit/effect; no rollback
after commit). Exact provider binding from the issued `SoleProviderSelection`; containment via
`PreparedContainmentExecution`/`VerifiedContainmentBinding` bound to the same provider/execution/capability/
config — and because **R3-B3 stays FAIL CLOSED (anchor/verifier/capability issuer NOT IMPLEMENTED), no real
production local-Provider effect can execute.** Exactly one provider / one attempt / no fallback / no
cloud-before-or-after; commit failure → definite pre-dispatch failure, no effect; crash-after-commit or
provider failure → `DISPATCH_COMMITTED`, no normal retry (R3-C-Rz only); concurrent consumers → one CAS winner
→ ≤1 effect. Early continuation commit MUST move to the C2C effect boundary while preserving write-before-
effect on every INCLUDED path. NB-4 generic `save()` insert: not a hard C2C prerequisite (C2C derives the run
from canonical storage) but carried forward as recommended repository hardening before production Kind B
reachability. Non-C2 conversation/code-generation/tools paths unchanged. Recommended future slice R3-C2C-1.
Docs-only: no source/test/schema/runtime/provider/network/secret/DB changes. ADR-0090 remains Proposed;
production Kind B remains DENY (C2B-2 NOT AUTHORIZED); C2C implementation, C2B-2, and R3-C-Rz remain NOT
AUTHORIZED; R3-B3 production trust stays FAIL CLOSED.

**REMEDIATION (2026-09-28, Claude CHANGES_REQUIRED B-1..B-3).** One additional docs-only remediation commit
(parent `b46e405f…`; reviewed commit not amended) appends "ADR-0090 amendment (remediation) — R3-C2C
corrected …" to `DECISIONS.md`. **B-1:** finalized continuation flow — REMOVE the receiver-level early
`dispatchCommit.commit`; ordinary continuation branch commits at its exact ordinary Provider effect boundary
(preserving I2-1 write-before-effect); the `input.localContinuity` branch delegates to a new
`LocalContinuityConsumptionCoordinator` (validate C2A → prepared/binding validation → Kind B final
currentness → dispatch CAS → `PreparedContainmentExecution.execute`); the future `apps/quoky` continuation-
composition seam (same owner that builds `ContinuationProviderRoutingService`) is the named creator of the
`localContinuity` input (source-verified: apps pass it today only in tests). **B-2:** canonical effect
callable = `PreparedContainmentExecution.execute` (FAKE capability only — `requireProductionContainedCapability`
fails closed; C2C-1 is NETWORK-FREE/TEST-ONLY); `ProviderRoutingGateway` NOT used for C2C; exact binding via
`ProviderBindingRegistry`/`ExecutableProviderBinding` with pre-commit checks
`authority.providerId === prepared.bindingIdentity().providerId`, taskRun/execution identity match, and
`prepared.providerBindingDigest ===` registry binding digest; corrected the false claim that containment binds
capability/routing/config — C2A binds capability/`RoutingContextDigest`/composite `configurationDigest`/
evidence, containment binds providerId/providerBindingDigest/taskRun-execution/provenance, coordinator matches
overlapping facts. **B-3:** fact-by-fact TOCTOU table (A immutable/frozen instances; B CAS checks
row+identity+STARTED+PRE_DISPATCH only; C re-read/revalidate immediately before commit incl. binding digest +
Kind B clock read) with a strict no-await-before-commit rule and the guarded CAS as linearization point;
post-commit does not re-run PRE_DISPATCH validation; commit generic exception → effect-not-started certain,
marker state decided by DB re-read (added state-machine K/L/M). Doc fix: R3-C2B-I2-1 → CLOSED + DELIVERED
(PR #95, main `4e040913…`). Still docs-only; production Kind B DENY; C2C implementation, C2B-2, R3-C-Rz remain
NOT AUTHORIZED; R3-B3 fail closed.

### R3-C2B-I2-1 — Canonical Prior-Dispatch Attempt Boundary (2026-09-28)

**CLOSED + DELIVERED — PR #95 merged** (main merge `4e040913405585596b0a1f0c399a20a8b592a85a`). New `TaskRun`
rows from both
`taskRuns.start` and `guardedStart` persist `ProviderDispatchState.PRE_DISPATCH`. The SQLite JSON decoder
maps missing historical state to `LEGACY_UNKNOWN`, or `DISPATCH_COMMITTED` when a historical provider ID
proves association; it never infers `PRE_DISPATCH` from absence. The guarded repository operation uses an
IMMEDIATE transaction and exact TaskRun/execution identity to commit `PRE_DISPATCH → DISPATCH_COMMITTED`
once. `ProviderDispatchCommitCoordinator` is the sole application write point. Conversation work turns
commit before either routed or direct Provider execution; continuation commits before receiver invocation.
The routed and direct work-turn branches remain exclusive, and Stage2B's bounded fallback inside one gateway
execution needs no second marker. A failed or duplicate commit prevents a new Provider effect. Crash or
Provider failure after commit leaves the marker committed; normal retry/re-entry remains denied.

Kind A, Kind B, C2A issue, and C2A validation require current `PRE_DISPATCH`; C2A authority minted before
the commit cannot be replayed afterward. The TaskRun-free conversation fast path, CodeGeneration aggregate,
and non-TaskRun tools/harness paths remain outside this boundary. Production Kind B is still **DENY** pending
C2B-2. C2B-2, C2C, and R3-C-Rz remain **NOT AUTHORIZED**. R3-B3 production trust remains **FAIL CLOSED**.
The earlier R3-C2B-I2 architecture and remediation paragraphs below are historical snapshots.

### R3-C2B-I2 — Canonical Prior-Dispatch Attempt Boundary (architecture / task definition) (2026-09-28)

**ARCHITECTURE / TASK-DEFINITION ONLY — NOT STARTED / IMPLEMENTATION NOT AUTHORIZED.** Branch
`kiro/r3c2b-i2-prior-dispatch-boundary-architecture` from canonical main
`790a1e769a0fa637e44cce11921e6c2762bc0e7c`. `DECISIONS.md` carries the ADR-0090 amendment "R3-C2B-I2
architecture / task definition (Canonical Prior-Dispatch Attempt Boundary)" closing the I1 NB-1 (and
unifying NB-5) carry-forward: ONE canonical, durable, fail-closed answer to "has any Provider dispatch
already been committed for this TaskRun?" Source-verified: the real dispatch path
(`ContinuationReceiverExecutionService` → `receiver.receive(...)`) writes `TaskRun.providerId`/status only
AFTER the Provider effect (via `terminalizePreservingSecurityEvidence`), so **providerId is post-effect and
insufficient**; `ProviderExecutionAudit` is in-memory and `ContinuationRoutingAudit` is best-effort
post-dispatch metadata; `ExecutionReceipt` is COMMAND-only/terminal. **Selected Option C:** an explicit
durable `TaskRun` dispatch-commitment field (owned by `TaskRunRepository`), transitioned exactly once
(`absent → DISPATCH_COMMITTED`) in a guarded transaction **before** the Provider effect, monotonic,
restart-durable, storage-derived (never caller-asserted). Rejected A (post-effect providerId), B (in-memory/
best-effort audit), D (new aggregate duplicates TaskRun ownership), E (containment post-evidence is
post-dispatch / local-only). **Common Kind A + Kind B pre-dispatch invariant:** normal R3-C2 local continuity
is available ONLY while the marker is ABSENT; PRESENT → Kind A (`STATIC_INELIGIBILITY`) DENY and Kind B
(`TRUSTED_CURRENT_UNAVAILABILITY`) DENY (valid C2B evidence does not override). Write-before-effect: validate
→ persist marker → only then Provider effect; marker write failure → no dispatch. C2A issue/validate (and
future C2C consumption) re-check the marker ABSENT, making `BoundLocalContinuitySelection` effectively
one-shot and preventing the mint→dispatch→reuse replay (no separate consumed flag). Crash after marker write →
still dispatch-committed (recovery = R3-C-Rz). Marker MUST survive restart (not WeakMap/in-process). Requires
a future `TaskRun` schema/migration (Option C) — documented as architecture-reviewed implementation scope,
NOT implemented now. Decomposition: **I2A** (durable marker + guarded write) then **I2B** (admission/C2A
read-side enforcement); both mandatory before Kind B reachability. C2B-2/C2C must not make Kind B
production-reachable until the marker invariant is implemented, reviewed, and delivered. Docs-only: no source/
schema/test/runtime/provider/network/secret/DB changes. ADR-0090 remains Proposed; Kind B remains DENY;
R3-C2B-I2, C2B-2, C2C, and R3-C-Rz remain NOT AUTHORIZED; R3-B3 production trust stays FAIL CLOSED.

**REMEDIATION (2026-09-28, Claude CHANGES_REQUIRED B-1..B-3).** One additional docs-only remediation commit
(parent `5a904ddd…`; reviewed commit not amended) appends "ADR-0090 amendment (remediation) — R3-C2B-I2
corrected …" to `DECISIONS.md`, retaining Option C. **B-1:** the single canonical write owner is a narrow
application-layer `ProviderDispatchCommitCoordinator` (persistence source of truth stays `TaskRunRepository`/
`task_runs`; `ProviderRoutingGateway` is NOT the owner and keeps no storage dependency); commit occurs
immediately before the FIRST `binding.provider.execute(...)` of the TaskRun-bound execution, with the DB
transaction ending before the Provider call; ONE commit per TaskRun (bounded in-plan Stage2B fallback within
the same gateway execution takes no second write; any re-entry/new invocation/restart sees committed → DENY →
R3-C-Rz). A source-inspected dispatch-path inventory classifies each direct effect path (continuation-receiver
= required; gateway = required only on the TaskRun-bound path via the coordinator; conversation-runtime and
code-generation-manager = classify at implementation; tools/harness non-TaskRun = excluded). **B-2:** one
state model `ProviderDispatchState` = `PRE_DISPATCH | DISPATCH_COMMITTED | LEGACY_UNKNOWN`; new `guardedStart`
runs persist explicit `PRE_DISPATCH`; MISSING legacy field → `LEGACY_UNKNOWN` (never `PRE_DISPATCH`) → Kind A/
Kind B/C2A all DENY; historical providerId/terminal-executed rows normalize/backfill to `DISPATCH_COMMITTED`,
ambiguous STARTED → `LEGACY_UNKNOWN`; corrected migration note — `task_runs` stores JSON so no new SQL column
is necessarily required (domain-shape + decoder + backfill + version step per repo convention). **B-3:** a
guarded `commitProviderDispatchIfPreDispatch(...)` SQLite IMMEDIATE CAS (same `.immediate()` style as
`guardedStart`) transitions `PRE_DISPATCH → DISPATCH_COMMITTED` with exactly-one-winner concurrency (loser
does not execute); duplicate commit → `ALREADY_DISPATCH_COMMITTED` fail-closed; `LEGACY_UNKNOWN` never
normal-commits. Common Kind A + Kind B precondition (`PRE_DISPATCH` required); coordinator + C2A issue + C2A
validate all re-read `dispatchState` (replay prevention; marker presence = authority consumption, no second
flag). Preferred single combined slice R3-C2B-I2-1 (else I2A+I2B with reachability CLOSED between). Still
docs-only; Kind B remains DENY; R3-C2B-I2, C2B-2, C2C, R3-C-Rz remain NOT AUTHORIZED.

**REMEDIATION 2 (2026-09-28, final B-1 closure; B-2/B-3 remain CLOSED).** A further docs-only commit (parent
`2c2c2fe…`; prior commits not amended) appends "ADR-0090 amendment (remediation 2 — R3-C2B-I2 final B-1
closure)" to `DECISIONS.md`, finalizing every current Provider-effect path (no "classify later"): **INCLUDED**
= `ContinuationReceiverExecutionService`, `RuntimeProviderRoutingService`→`ProviderRoutingGateway`
(`executionId = run.id`), and conversation-runtime work-turn Provider execution (both the routed path and the
TaskRun-bound direct fallback at ≈L5207); **EXCLUDED (structural)** = code-generation-manager (`CodeGeneration`
aggregate, no TaskRun), tools/validation-harness/diagnostics (non-TaskRun executionId), and the
conversation-runtime "(E) Fast path" direct `provider.execute` (≈L2035, `!intent.requiresWork`, no Task/no
TaskRun). Source-verified control flow: within one work turn (after `startRun`), the routed and direct paths
are MUTUALLY EXCLUSIVE (routed returns on ACCEPTED/FAILED; direct fallback runs only when routing is
absent/non-GENERAL_CHAT), so exactly one Provider-effect path is reached and commits the marker once.
`ProviderDispatchCommitCoordinator` remains the single write owner; `ProviderRoutingGateway` is generic and
NOT the persistence owner. TaskRun initialization rule finalized: both `guardedStart` AND `taskRuns.start`
persist explicit `PRE_DISPATCH`. The reachability gate now enumerates all INCLUDED paths (continuation +
conversation-runtime routed + conversation-runtime work-turn direct). B-2 (`ProviderDispatchState` model) and
B-3 (SQLite IMMEDIATE exactly-one-winner CAS) remain CLOSED and unchanged. Still docs-only; Kind B remains
DENY; R3-C2B-I2, C2B-2, C2C, R3-C-Rz remain NOT AUTHORIZED.

### R3-C2B-I1 — Kind B Admission Integration (2026-09-28)

**CLOSED + DELIVERED.** Architecture was ratified and delivered
through PR #92. `LocalContinuityAdmissionCoordinator` is the canonical application admission entry;
`LocalContinuityAdmission` owns the pure Kind B policy candidate and existing Kind A policy. The C2B issuer
batch derives and issues the exact canonical NETWORK provider set and validates on the same instance.
`VALIDATED` carries taskRunId, RoutingContextDigest, Stage2B composite configurationDigest, and the minimum
expiry. C2A consumes the coordinator outcome without another await before minting (the I1 issuance
constraint; C2C supersedes it at consumption with final synchronous checks immediately before dispatch CAS).
Kind A bound authority
explicitly carries `STATIC_INELIGIBILITY` with no dynamic expiry; Kind B carries
`TRUSTED_CURRENT_UNAVAILABILITY` and the C2B minimum monotonic expiry, checked at mint and validation.
Composition rejects different C2A/C2B monotonic clock instances.
Missing or failed C2B evidence denies Kind B with bounded policy/C2B/infrastructure classifications; Kind A
remains independent. A STARTED run already carrying a provider audit ID is conservatively rejected from
Kind B. Production has no C2B producer, so production Kind B remains **DENY**. C2B-2, C2C,
and R3-C-Rz remain **NOT AUTHORIZED**; R3-B3 production trust remains **FAIL CLOSED**. The architecture
snapshot below is retained as historical context.

**Historical architecture/task-definition snapshot (superseded by the implementation status above).** Branch
`kiro/r3c2b-kindb-admission-integration-architecture` from canonical main
`0c7b4a8762b0a9ad892d3e5407e33e5300e01a1e`. `DECISIONS.md` carries the ADR-0090 amendment "R3-C2B-I
architecture / task definition (Kind B Admission Integration)" defining the canonical path by which C2B-1
trusted current-unavailability evidence may eventually affect local-continuity admission WITHOUT caller
forgeability. **Selected Option B (application coordinator):** `LocalContinuityAdmission` remains the SINGLE
semantic policy owner (Kind A vs Kind B vs DENY); a new narrow application-layer
`LocalContinuityAdmissionCoordinator` (orchestration only — no new aggregate/schema/repository/registry/
ranking/retry/lifecycle/approval owner) is the ONE application admission entry that invokes
`LocalContinuityAdmission.admit(...)` and, only when Kind-B-eligible, the SAME
`TrustedCurrentUnavailabilityObservationIssuer` instance's `validate(...)`. Rejected: A (drags storage/issuer
into the pure lower-layer policy), C (duplicate WeakMap authority with no added safety), D (makes C2A a second
policy owner + forgeability). Non-forgeability: the coordinator itself invokes validation; a plain
`{status:'VALIDATED'}`/boolean/evidenceKind/observation array/provider IDs/snapshot is inert as authority.
Kind A A1/A2 still admit WITHOUT C2B. C2A still consumes only the canonical combined outcome and retains ALL
its bindings (attempt==1, no prior TaskRun, exact taskRunId/executionId, RoutingContextDigest, Stage2B
composite configurationDigest, canonical workload, exact SoleProviderSelection, PRIMARY_ONLY, zero hops) —
Kind B changes only WHY admission is allowed. Validation→admission→issuance is synchronous and expiry-safe (5s
window revalidated at decision; expired/config-change/provider-set/WRONG_ISSUER → DENY); decision is
non-durable and consumed immediately; restart invalidates all authority. Raw observation authorities never
leave the coordinator. Production stays Kind B DENY/unreachable before C2B-2 (no `TEST_FAKE` in production
composition; `CANONICAL_PROVIDER_REACHABILITY_PROBE` unimplemented). Implementation slice **R3-C2B-I1** is
network-free (TEST_FAKE in tests only). Docs-only: no source/test/schema/runtime/provider/network/secret/DB
changes. ADR-0090 remains Proposed; **Kind B remains DENY**; integration, C2B-2, C2C, and R3-C-Rz remain NOT
AUTHORIZED; R3-B3 production trust stays FAIL CLOSED.

**REMEDIATION (2026-09-28, Claude CHANGES_REQUIRED B-1..B-3).** One additional docs-only remediation commit
(parent `22f4e6f0…`; reviewed commit not amended) appends "ADR-0090 amendment (remediation) — R3-C2B-I
corrected …" to `DECISIONS.md`. Ownership clarified: `LocalContinuityAdmissionCoordinator` is the canonical
application admission authority owner (one entry: "may this execution receive local-continuity admission
now?"); `LocalContinuityAdmission` owns deterministic policy semantics. **B-1:** define a PURE Kind B policy
path on `LocalContinuityAdmission` (e.g. `evaluateTrustedCurrentUnavailabilityPolicy(input)`) that accepts NO
trust signal (no VALIDATED result / boolean / evidenceKind / authorities / caller provider set / token),
re-runs deterministic prerequisites, reuses the exact local-selection semantics (PRIMARY_ONLY +
`assertExactSoleProviderSelection`), and returns a pure policy candidate or DENY — never authority. **B-2:**
the coordinator accepts no provider list/authorities/validation result; it invokes the SAME canonical
`TrustedCurrentUnavailabilityObservationIssuer` instance via a new batch API
`issueCanonicalEligibleNetworkSet(taskRunId)` (issuer derives `eligibleNetworkProviderIds` from its own
facts/registry/engine, issues per provider, then `validate(...)`); `TrustedCurrentUnavailabilityValidationResult`
VALIDATED now exposes `expiresAtMonoMs = MIN(validated set)`. **B-3:** documents the actual async/await
sequence with a final currentness check as the last security step, an invariant of NO `await` between the
coordinator's admitted outcome and C2A minting, and a NEW Kind-B-only C2A expiry binding —
`BoundLocalContinuitySelection` gains `continuityEvidenceKind = TRUSTED_CURRENT_UNAVAILABILITY` +
`continuityEvidenceExpiresAtMonoMs` (= validated min expiry), enforced by C2A `validate` (`now < expiry` else
invalid); Kind A A1/A2 authority is unchanged (no expiry); a shared canonical `MonotonicClock` domain is used.
Option C stays REJECTED because Option B structurally removes any need for a trust token. Provenance reuses
existing `LOCAL_CONTINUITY_EVIDENCE_KINDS`; no duplicate `STATIC_ADMIN_UNAVAILABILITY`. Doc cleanup: R3-C2B-1
corrected to CLOSED + DELIVERED (PR #91 merged, main `0c7b4a8762b0a9ad892d3e5407e33e5300e01a1e`). Still
docs-only; Kind B remains DENY; integration (R3-C2B-I1), C2B-2, C2C, and R3-C-Rz remain NOT AUTHORIZED.

### R3-C2B-1 — Trusted Current-Unavailability Observation Authority (2026-09-28)

**CLOSED + DELIVERED — PR #91 merged** (main merge `0c7b4a8762b0a9ad892d3e5407e33e5300e01a1e`). R3-C2B
architecture was ratified and delivered via PR #90. C2B-1 adds a process-local,
issuer-instance-local immutable observation authority, an injected producer port, and a test-local
deterministic `TEST_FAKE` producer seam. The issuer brackets producer observation with monotonic-ms clock
reads, rejects timestamps outside that interval, limits the validity window to 5,000 ms and
observation-to-issuance delay to 1,000 ms, and rejects a backward clock against its last observed value.
Aggregate validation re-reads canonical Task/STARTED first TaskRun, context digest, and Stage2B composite
configuration digest, then requires exactly one authority per
`staticEligibility(...).eligibleNetworkProviderIds`. The positive result is the `VALIDATED` variant of
`TrustedCurrentUnavailabilityValidationResult`; the architecture phrase `VALIDATED_KIND_B_EVIDENCE`
refers to that variant. There is no production `TEST_FAKE` wiring. Actual Kind B local-continuity
admission remains **DENY**. C2B-2, C2C, and R3-C-Rz remain **NOT AUTHORIZED**; R3-B3 production trust
remains **FAIL CLOSED**. The following architecture record is retained as historical context.

**B-1 implementation remediation (local, re-review pending):** `validate(...)` no longer accepts
caller-supplied registry or policy engine. Its controlling provider set and current Stage2B composite
configuration digest come only from the issuer-owned registry and engine. A caller cannot shrink the
canonical `{a,b}` set to `{a}` by passing a fake engine or registry. Issuer-owned configuration changes
invalidate previously issued authority. The producer's self-declared source remains an NB-1 carry-forward
for C2B-2; backward-clock failure remains intentionally fail closed.

**Historical architecture/task-definition snapshot (superseded by the implementation status above).** Branch
`codex/r3c2b-trusted-unavailability-observation-architecture` from canonical main
`be9ba95853a1cfc47d33009a70d06b002ba80828` (after R3-C2A delivery PR #89 merged). `DECISIONS.md` carries the
ADR-0090 amendment "R3-C2B architecture / task definition" defining a **Trusted Current-Unavailability
Observation Authority**: how the system may prove, at one exact execution/routing/configuration context, that
the canonical cloud path is CURRENTLY unavailable via an observation source the caller/model cannot
self-declare. Key decisions (source-verified): the only existing observation data is adapter-owned
`AiProvider.isAvailable()` / the `ProviderRegistrySnapshot` availability field — **audit/selection data, NOT
Kind B authority**; C2B adds a NEW canonical process-local issuer minting an immutable, issuer-instance-local
`TrustedCurrentUnavailabilityObservation` (WeakMap pattern, distinct from C2A's selection authority) binding
`providerId`, `executionId===taskRunId`, `routingContextDigest`, composite `configurationDigest`,
`capability`, bounded `observationSource`, a monotonic-clock validity window (`validFrom`/`expiresAt`;
`MonotonicClock` authoritative, wall-clock audit-only), and a bounded pre-dispatch `TrustedUnavailabilityReason`
(no new `RoutingFailureCode`, not reusing the post-dispatch `PROVIDER_UNAVAILABLE`/`PROVIDER_AUTH_REQUIRED`).
The canonical cloud set is derived from `RoutingPolicyEngine.staticEligibility(...)`
(policy-compatible/enabled NETWORK set) — never caller-selected IDs; multi-cloud requires trusted
current-unavailability for **every** relevant candidate (one available cloud → DENY). Stage2B stays the sole
router (C2B provides trusted facts, not ranking); Kind B requires C2A's first-run/no-prior-history binding and
remains pre-dispatch (no prior provider attempt); Kind A precedence preserved. C2A carry-forwards: **NB-1
closed** (shared canonical issuer instance), **NB-2 closed** (authority valid only on minting instance),
**NB-3 partial** (canonical static provider-set binding defined here; actual canonical planner/effect-plan
binding still belongs to C2C — NOT closed), **NB-4 closed for C2B validation semantics** (explicit
VALIDATED/INVALID(reason) result; C2C still decides effect-boundary consumption).
Process restart invalidates authority; no persisted/rehydrated Kind B; R3-B3 production trust stays FAIL
CLOSED and separate. Decomposition: **C2B-1** (authority + issuer + validator + currentness/window +
canonical provider-set binding + reason enum + validation outcome + fake/test producer contract; zero network
by default) then **C2B-2** (actual network/secret observation producer; separate STRICT approval). Docs-only:
no runtime, provider, network, secret, DB/schema, aggregate/repository, approval/security owner, or new
`RoutingFailureCode`. ADR-0090 remains Proposed; **Kind B remains DENY**; C2B implementation, C2B-2, C2C, and
R3-C-Rz remain NOT AUTHORIZED.

**REMEDIATION (2026-09-28, Claude CHANGES_REQUIRED B-1..B-4).** One additional docs-only remediation commit
(parent `941194d39f…`; reviewed commit not amended) appends "ADR-0090 amendment (remediation) — R3-C2B
corrected …" to `DECISIONS.md`. **B-1:** the only controlling Kind B set is
`staticEligibility(...).eligibleNetworkProviderIds` (enabled + policy-compatible + NETWORK); disabled/
incompatible providers never enter it; exact provider-ID set equality (no missing/extra/duplicate) at
validation; Kind A/B case matrix A–E documented. **B-2:** monotonic-ms currentness (`observedAtMonoMs`/
`validFromMonoMs`/`expiresAtMonoMs`, rule `validFrom <= now < expiresAt`), fixed
`MAX_TRUSTED_UNAVAILABILITY_WINDOW_MS=5000` and `MAX_OBSERVATION_TO_ISSUANCE_DELAY_MS=1000`, fail-closed on
non-finite/negative/backward clock; wall-clock audit-only. **B-3:** issuer-owned injected
`CurrentUnavailabilityObservationProducer`; callers pass no observation/flag/timestamp; C2B-1 uses only a
deterministic `TEST_FAKE` producer (no real `isAvailable()`, no process spawn/network/secret);
`CANONICAL_PROVIDER_REACHABILITY_PROBE` reserved for C2B-2; bounded `TrustedUnavailabilityReason`
(ENDPOINT_UNREACHABLE / AUTHENTICATION_UNAVAILABLE / PROVIDER_HEALTH_UNAVAILABLE). **B-4:** C2B-1 is
VALIDATOR-ONLY — it does NOT modify `LocalContinuityAdmission.admit(...)` or the C2A issuer, so Kind B
local-continuity admission STILL = DENY; a fully VALIDATED C2B authority set is only sufficient evidence for a
future separately reviewed Kind B integration slice. Adds `TrustedCurrentUnavailabilityValidationResult`
(VALIDATED/INVALID(reason)), five-step precedence ending at VALIDATED_KIND_B_EVIDENCE, and the
`isAvailable()`-is-not-production-evidence note. Binding uses the Stage2B composite `configurationDigest` (not
`ContinuationProviderRoutingConfiguration.configurationDigest`) plus `taskId`. Still docs-only; Kind B DENY;
C2B/C2B-2/C2C/R3-C-Rz NOT AUTHORIZED.

### R3-C2A — Bound Local Continuity Authority (2026-09-28)

**CLOSED + DELIVERED — PR #89 merged** (main merge `be9ba95853a1cfc47d33009a70d06b002ba80828`). Authorized by
the R3-C2A implementation sprint on canonical main `9addb5875fd5c9e05e6a726ef52e8885896e76f3` (architecture
delivery PR #88). This entry supersedes historical C2A "not authorized/proposed" delivery wording below; the
ratified contract is ADR-0090 remediation 2 (§R23–R43), not a new architecture decision.

- `BoundLocalContinuitySelectionIssuer.issue(taskRunId, localProviderId)` loads canonical STARTED
  TaskRun/RUNNING Task facts, derives the existing GENERAL_CHAT/CHAT continuation context, invokes R3-C1
  admission itself, and binds its actual decision and exact `SoleProviderSelection`. A module-private
  WeakMap scopes frozen authority to the issuing instance/process. Copies, admission literals, bare
  selections, and another issuer's authority are rejected; there is no persistence/rehydration authority.
- Both `attempt === 1` and `listByTask` containing only the exact current STARTED run are required at
  issuance and consumption. The existing guarded start remains the lifecycle/concurrency owner.
  Execution identity, provider, canonical capability, routing-context digest, and current Stage2B
  composite configuration must agree. Fallback/escalation and extra attempts/hops are rejected.
- `routingContextDigest` uses `quoky:r3-c2:routing-context:v1` and the exact ten-field order in §R33.
  **NB-R1:** the existing domain-separated hash construction is extracted to internal `canonical-digest`;
  containment digests reuse it without changing their bytes. No second algorithm or context owner.
- **NB-R2:** real SQLite Task creation → continuation preparation → admission → guarded start reaches
  attempt 1 with no prior history and issues authority. A same-Task rerun after FAILED/SUCCEEDED starts
  attempt 2 through the existing generic lifecycle but is rejected by C2A.
- **NB-R3:** history is read while STARTED and status is checked again afterward. A focused real-SQLite
  test attempts guarded start during the history read and observes `UNRESOLVED_STARTED_RUN`.
  This is a point-in-time validation under existing lifecycle guarantees, not a new transaction/lock.
- `ContinuationProviderRoutingService.execute` accepts an optional C2A `localContinuity` selection/plan
  for validation with a configured canonical issuer. It validates before availability probes, then
  returns `PRE_DISPATCH_FAILED` / `NOT_DISPATCHED` even for valid authority because C2C preparation is
  unavailable. The supplied plan is comparison material only, never dispatched by this entry. No app
  activation/wiring, provider execution, network action, containment preparation, or production trust.

R3-B3 production trust anchor/verifier/capability issuer remain NOT IMPLEMENTED; production trust stays
FAIL CLOSED. Historical R3-B1 APIs and global Stage2B attempt/hop constants are unchanged. C2B/C2C are
NOT STARTED; Kind B remains unsupported/DENY; Kind C and R3-C-Rz remain NOT AUTHORIZED. Carry forward the
upstream IntentClassifier unmatched-text GENERAL_CHAT default as a pre-production risk; C2A neither
reclassifies text nor changes taxonomy. No production readiness or runtime feasibility is claimed.

### R3-C — task definition (superseded by the R3-C1 implementation entry below) (2026-09-27)

The R3-C bounded task definition and its blocking remediation are recorded in `DECISIONS.md`. Current
implementation status for the authorized R3-C1 slice is the **R3-C1 — Local Continuity Eligibility &
Static Trusted Admission** entry below. R3-C2 and R3-C-Rz remain NOT AUTHORIZED.

### R3-C2 — architecture / entry definition (docs only) (2026-09-27)

**ARCHITECTURE / TASK-DEFINITION ONLY — NOT STARTED / NOT AUTHORIZED (implementation).** Branch
`codex/r3c2-architecture-definition` from main `347c03202014003e114fc2cdb3e1f2ff3866f4f0`. The descriptive
paragraph immediately below (original entry wording) is **SUPERSEDED BY THE R3-C2 ARCHITECTURE REMEDIATION**
and is retained only as history; for the current architecture see the **REMEDIATION** paragraph further
below and the DECISIONS.md "ADR-0090 amendment (remediation)" and "…(remediation 2 — BR-1 final)" sections.
In particular the "bind issuance to the admitted path via the existing R3-B1 WeakSet issuer" wording is
superseded: the corrected contract mints a NEW process-local `BoundLocalContinuitySelection` only after the
issuer invokes canonical `LocalContinuityAdmission.admit(...)`, and adds a first-`TaskRun`-only history gate.

_Superseded original entry (history):_ `DECISIONS.md`
carries the ADR-0090 amendment "R3-C2 architecture / entry definition" defining the security/trust bridge
between the R3-C1 admission decision and any future containment/runtime preparation, and closing the R3-C1
carry-forwards as ratifiable contracts: **CF-1** sole-selection issuance hardening (bind issuance to the
admitted path via the existing R3-B1 WeakSet issuer; process-local, explicitly NOT restart-valid); **CF-2**
exact identity binding reusing `TaskRun` / `executionId === taskRunId` + composite (registry+policy)
`configurationDigest` + routing context (no new identity system, no schema change); **CF-3** attempt-1 /
zero-hop enforcement owned by the existing Stage2B/continuation orchestration boundary (not R3-C2, no
duplicate retry); **CF-4** authoritative workload owner = deterministic `IntentClassifier`/policy (not
model/caller). Kind B trusted current-unavailability issuer placed in its own sub-slice **C2B** (rejects
`isAvailable()`/caller-declared/model/probe/stale; no durable authenticity yet → remains DENY). Runtime
family (Option A vs C) NOT selected — a feasibility comparison contract is defined and deferred to **C2C**.
R3-B3 production-trust elements remain fail-closed and are a separate future production-trust slice.
Proposed split: **C2A** (admission→execution identity & issuance hardening, smallest first), **C2B**, **C2C**.
R3-C-Rz (post-dispatch re-resolution) remains excluded with no hidden bridge. Docs-only: no runtime,
provider, network, DB/schema, approval/security owner, or new `RoutingFailureCode`. ADR-0090 remains
Proposed; implementation gated on independent Architecture Review + ratification.

**REMEDIATION (2026-09-28, CHANGES_REQUIRED B-1..B-5, N-1..N-7).** One additional remediation commit on
`codex/r3c2-architecture-definition` (parent `c55ff623…`, reviewed commit NOT amended) appends the
"ADR-0090 amendment (remediation)" to `DECISIONS.md`, correcting the architecture to ACTUAL code ownership
(confirmed by reading source): **B-1** the existing `SoleProviderSelection` (public
`assertExactSoleProviderSelection`, binds only `providerId`) is NOT sufficient — C2A defines a NEW
process-local issued `BoundLocalContinuitySelection` binding admitted `providerId` + R3-C1 admission
provenance + Stage2B composite `configurationDigest` + `taskRunId/executionId` + `RoutingContextDigest` +
canonical `capability`, minted only after the issuer INVOKES canonical `LocalContinuityAdmission.admit(...)`
(process-local, not restart-valid). **B-2** no `routingContextRef` exists → define `RoutingContextDigest` =
domain-separated `sha256Canonical` over ALL ten `RoutingContext` fields, issuer-re-derived from
`continuationRoutingContext(...)`. **B-3** `TaskRun` exists only after
`ContinuationExecutionAdmissionService`/`TaskManager.guardedStartRun`; `executionId === taskRunId ===
TaskRun.id`; exact START-first ordering. **B-4** enforcement owners named — `ContinuationProviderRoutingService.execute`
(pre-dispatch fallback/escalation rejection), `ProviderRoutingGateway.execute` (global attempt loop,
`MAX_PROVIDER_ATTEMPTS=2`/`MAX_ADDITIONAL_PROVIDER_HOPS=1`), `ContinuationExecutionAdmissionService`/`guardedStartRun`
(guarded one-run start); C2A IMPLEMENTS attempt-1/zero-hop/PRIMARY_ONLY at these owners (circular rule
removed). **B-5** authoritative workload = stored `Task.intent.capability` → boundTaskFacts →
`TaskRun.capability` (no `IntentResolver` step); caller/model labels ignored. **N-2** bound config identity =
Stage2B composite `ProviderSelectionDecision.configurationDigest`, NOT
`ContinuationProviderRoutingConfiguration.configurationDigest`. **N-7** `IntentClassifier` default
`GENERAL_CHAT` recorded as a pre-production gate; C2A only consumes capability from a persisted `Task`/`TaskRun`.
Still docs-only; ADR-0090 remains Proposed; implementation gated on independent Claude Architecture Review.

**REMEDIATION 2 (2026-09-28, BR-1 final).** A second remediation commit (parent `04c98671…`; neither
reviewed commit amended) appends "ADR-0090 amendment (remediation 2 — BR-1 final)" to `DECISIONS.md`.
Accepts **BR-1**: the codebase does NOT enforce one `TaskRun` per `Task` — storage `guardedStart` /
`TaskManager.guardedStartRun` / `ContinuationExecutionAdmissionService` reject only a concurrent unresolved
STARTED run and allocate `attempt = MAX(attempt)+1`, so after a terminal run a new `TaskRun` (attempt ≥ 2)
may start. Owner-3 wording is corrected: those components own concurrent-STARTED exclusion + canonical
`TaskRun` start + attempt ordinal, NOT one-run-per-Task. C2A adds a conservative first-`TaskRun`-only gate:
issue `BoundLocalContinuitySelection` only when `TaskRun.attempt === 1` AND `taskRuns.listByTask(taskId)`
proves NO prior `TaskRun` exists (both R3-C1 declarative `attemptNumber===1` and stored `TaskRun.attempt===1`
required; both ordinal and history must agree). A same-`Task` re-run after a terminal run is retry/re-run
semantics outside R3-C2A (belongs to R3-C-Rz, NOT AUTHORIZED); a genuinely new local-continuity request
enters via a NEW canonical `Task`. Also closes NB-1 (`RoutingContextDigest` domain tag
`quoky:r3-c2:routing-context:v1` over the ten `RoutingContext` fields; domain-separated hash, not the plain
JSON digest helper), NB-2 (locality/routing-class covered by the Stage2B composite `configurationDigest`,
not `RoutingContextDigest`), NB-3 (`IntentResolver` exists but is not on the GENERAL_CHAT path), NB-4
(`createContainmentCandidateBinding` still accepts a bare `SoleProviderSelection`, non-production under R3-B3;
future C2 preparation accepts only `BoundLocalContinuitySelection`), NB-7 (continuation path is
GENERAL_CHAT/CHAT only; SUMMARIZATION etc. not auto-wired). Still docs-only; ADR-0090 remains Proposed;
R3-C2 and R3-C-Rz remain NOT AUTHORIZED.

### R3-C1 — Local Continuity Eligibility & Static Trusted Admission (2026-09-27)

**CLOSED + DELIVERED — PR #87 merged (base `347c03202014003e114fc2cdb3e1f2ff3866f4f0`).** R3-C1 is
delivered as a PURE, runtime-independent admission contract in Core Application. The paragraph below is
retained as HISTORY of the implementation/review path (feature branch, remediation commits, exact-HEAD
review) and no longer describes the current status.

_History:_ Feature branch `codex/r3c1-local-continuity-admission`; remediation commits on top of reviewed
`ab0db3a0…` → `1a613542…` (none amended); canonical base `9bd94b45…`. R3-A / R3-B1 / R3-B2 / R3-B3 are
CLOSED + DELIVERED. R3-C1 is a PURE, runtime-independent admission contract in Core Application
(`local-continuity-admission.ts`): a deterministic versioned `WorkloadLocalFallbackPolicy` keyed on
`Capability` (coding/architecture/document-comparison ineligible by default). **Kind A is limited to closed
administrative conditions only**: A1 no NETWORK/cloud Provider configured (and policy not LOCAL-only), or
A2 every POLICY-COMPATIBLE cloud is administratively disabled. Kind A is NEVER a quality-floor, capability,
tool, routing-class, ranking, LOCAL-locality, or availability outcome — those DENY as normal routing
(`CLOUD_POLICY_INCOMPATIBLE_NOT_CONTINUITY`, `NORMAL_CLOUD_PATH_STATICALLY_EXISTS`,
`POLICY_REQUIRES_LOCAL_NORMAL_ROUTING`). It is derived via the Stage2B-owned read-only
`RoutingPolicyEngine.staticEligibility(...)` projection, which now separates POLICY-COMPATIBILITY (ignoring
`enabled`) from ENABLED eligibility and never reads availability/`isAvailable()`/`availabilityClass`/
snapshot. Admission binds to the composite (registry + policy) `configurationDigest` identical to `select`;
the local provider must independently be statically eligible under the same policy/config (no duplicated
floor logic). **Kind B DENY (no issuer)** and **Kind C DENY (unsupported → R3-C-Rz)** via `assert*Unsupported`.
Exact PRIMARY_ONLY sole-selection handoff through the pre-existing R3-B1 `assertExactSoleProviderSelection`
assertion; `attemptNumber = 1`, `additionalProviderHops = 0` (declarative). DENY means
local-continuity-not-admitted, never a whole-request STOP. Zero containment/runtime preparation; zero
production trust; R3-B3 fail-closed boundary unchanged. **R3-C2** and **R3-C-Rz** remain NOT AUTHORIZED; no
runtime family chosen. No new `RoutingFailureCode`, schema, aggregate, approval/security owner, or
runtime/provider/network/DB path. Validation: `local-continuity-admission.test.ts` (37, incl. N1/N2/N3 +
Kind A Cases 0–4) + `routing-policy-engine.test.ts` (33, incl. new projection-field tests) + Stage2B/R3-B
regressions (328) pass; `pnpm typecheck` passes; the only full-suite failure is the unrelated
env-sensitive `github-app-git-provider.test.ts` (`GIT_ASKPASS` set), not modified. Local commit only;
Push/PR/Merge require independent exact-HEAD review PASS.

### R3-B2 — secure terminalization and containment evidence (2026-09-26)

**CLOSED + DELIVERED.** R3-A, R3-B1, R3-B2 and R3-B3 are all CLOSED + DELIVERED as of current main
`eefd2709980866f88e1d5076914e3223b668794d`. R3-B3 was delivered on top of R3-B2 (production containment
trust closure + non-self-declarable remediation). This current-state projection supersedes the earlier
"implemented locally / awaiting review" wording; the historical audit detail below is retained unchanged.

R3-B2 blocking remediation of reviewed `3bb5c165efeac4b3661ea30ef3dc1d4d2dc5a693` is implemented
locally, awaiting a NEW independent exact-HEAD review. Prepared evidence validation now recomputes the
same canonical v1 binding digest used at issuance, rejecting rewritten run IDs or binding facts while
preserving JSON/restart compatibility. Generic save rejects every STARTED → terminal transition when
the current persisted row carries containment evidence, including completeRun/failRun with identical
or stale evidence. Only secure terminalization may perform that transition. Production provenance is
still a separate mandatory gate; no broader provenance redesign is included.

Continuation receiver completion/failure now uses TaskManager's current-row secure terminalization.
All runs admitted at this seam are continuation-bound; ordinary completeRun/failRun callers are unchanged.
Current durable post-attempt integrity mismatch or containment failure keeps STARTED / UNRESOLVED,
including when a stale receiver outcome requests success or failure. No status or persistence owner added.

Prepared candidates bind executionId = taskRunId (the canonical exact attempt identity), policy id/version/
digest, runtime family/version and model-mount digest before both verification channels. The containment
binding digest includes that context. A pure prepared-object projection reuses R3-A audit evidence and
retains the distinct provider digest, profile/instance identity and both channel verifier versions/results.
Legacy R3-A evidence remains readable; prepared identity fields are an all-or-none validated extension.
Profile/instance copies are rejected by module issuance registries; these public bounded identity factories
are NOT production runtime attestation. Trusted production issuance remains a mandatory future gate.

Fake-only in-memory tests cover current-row evidence preservation, stale snapshots, cross-attempt rejection,
model mismatch, containment/download uncertainty and phase-sensitive PROVIDER_SPAWN_FAILED.
No runtime family chosen, no real Provider/runtime/network/feasibility UAT, no production capability issuer,
no activation/config guard change. R3-C+ remains unauthorized. Local commit only; Push/PR/Merge require
separate approval after independent exact-HEAD review.

### Production Continuation Receiver R2 — offline provider-backed receiver (2026-09-26)

**IMPLEMENTED LOCALLY / AWAITING REVIEW** on review base
`ccb1864d98257ee844723f78155fbb2c2433cb73` (R1 = CLOSED + DELIVERED via PR #79). R2 implements the offline,
production-shaped provider-backed continuation path and remains fully testable offline with no real
Provider execution. R3 is NOT STARTED and live activation is not authorized.

A Core `ContinuationProviderRoutingService` — a **sibling** of `RuntimeProviderRoutingService`, not a
wrapper/import dependency, `CapabilityRouter`, or direct `AiProvider` caller — reuses the existing Stage2B
primitives, builds a fixed WORK/CHAT/AUTHORITY_SENSITIVE routing context from the R1 bound Task facts, and
enforces primary-only in code (any planned fallback/escalation → `PRE_DISPATCH_FAILED`, Gateway not
invoked). It maps the Stage2B execution audit into the bounded R1 `ContinuationRoutingAudit` using
per-attempt/dispatch evidence: definite pre-dispatch failure → FAILED; dispatched-but-uncertain
(post-dispatch timeout/execution-failure/unavailable) → UNRESOLVED; provider returned + terminal
validation → SUCCEEDED/FAILED. `PromptComposer.composeContinuation` owns continuation prompt authorship and
returns a PromptSpec plus a separate bounded validation corpus (identifiers only, fail-closed bounds, no
`## 3. Conversation transcript` layout so the Ollama adapter never reframes it). The app-layer
`ProviderBackedContinuationReceiver` implements the Core port with `supportedCapabilities = [GENERAL_CHAT]`
and narrow deps only; known pre-dispatch failures return bounded FAILED, it persists exactly one
platform-owned `MARKDOWN_REPORT` (ignoring provider-supplied artifact ownership), treats an Artifact save
failure as FAILED, and never terminalizes the TaskRun.

The production routing policy configuration adds `stage2b-continuation-general-chat-v1` and hardens the
chat policy to `requestTypes = [CONVERSATIONAL]`; separation is by predicate. The production configuration
digest changed to deterministically bind both validation-profile configuration digests.
`QUOKY_CONTINUATION_RECEIVER_MODE = disabled | general-chat-v1` (default `disabled`) is separate from
`QUOKY_PROVIDER_ROUTING_MODE`; `disabled` leaves the receiver binding absent (AppModule unchanged), and
`general-chat-v1` is explicitly rejected by production `loadConfig` with typed
`CONTINUATION_RECEIVER_CONTAINMENT_UNAVAILABLE` until R3 containment is delivered. The offline activation
factory is not production-wired; tests may compose it with fake containment. R2 is offline only.

R2 review remediation B-1–B-4: Gateway invocation escapes now produce UNRESOLVED/UNKNOWN with unknown
attempt count; corpus travels in Application validation facts, absent from Provider contextFiles, while
Runtime contextFiles behavior is preserved. The offline activation factory requires destination profiles
and rejects those whose minimal real composer/renderer prompt exceeds 32 KiB, without truncation.
Oversized (>4 KiB) corpus directives are excluded, so persona echo detection may omit those entries.
AUTH_REQUIRED remains a definite authentication refusal (FAILED, still DISPATCHED), not uncertain
termination; arbitrary Gateway escapes remain UNRESOLVED. R3 remains required and has not started.

```text
CONTINUATION_ROUTING_SERVICE = ContinuationProviderRoutingService (Core sibling)
RUNTIME_ROUTING_DIRECT_REUSE = NO / DIRECT_AI_PROVIDER = NO
CONTINUATION_POLICY = stage2b-continuation-general-chat-v1 / CHAT_POLICY_NARROWED = CONVERSATIONAL
REQUEST_TYPE = WORK / VALIDATION_PROFILE = AUTHORITY_SENSITIVE / PRIMARY_ONLY_ENFORCED = YES
PROMPT_OWNER = PromptComposer.composeContinuation / CONVERSATION_REFRAME = NOT TRIGGERED
REF_RESOLUTION = NONE (identifiers only)
OUTPUT_OWNER = platform ArtifactManager / ARTIFACT_KIND = MARKDOWN_REPORT / PROVIDER_ARTIFACT_IDS_TRUSTED = NO
TASKRUN_TERMINALIZATION_IN_RECEIVER = NO / EXECUTION_ID_EXACT_RUN = YES
CONTINUATION_MODE = disabled | general-chat-v1 / DEFAULT_MODE = disabled / PROVIDER_ROUTING_MODE_COUPLED = NO
ENABLED_WITHOUT_CONTAINMENT = STARTUP_FAIL_CLOSED / PRODUCTION_LIVE_READY = NO
ROUTING_POLICY_CONFIGURATION_CHANGE = YES / CONFIGURATION_DIGEST_CHANGE = YES
PRODUCTION_PROVIDER_BACKED_RECEIVER = IMPLEMENTED OFFLINE
CONTINUATION_EXECUTION_ACTIVATION = DISABLED / NOT LIVE-READY
LIVE_CONTAINMENT_READY = NO / LIVE_PROVIDER_EXECUTION_AUTHORIZED = NO / RUNTIME_EXECUTION_AUTHORIZED = NO
R3_STARTED = NO / DISCORD_LIVE_UAT_AUTHORIZED = NO
```

No new aggregate, repository, schema, migration, durable state, Approval model, plan persistence, live
provider execution, containment enforcement, external trigger, AiProvider bypass or CapabilityRouter
bypass. No Provider/Runtime/Discord/network/live UAT occurred.

### Production Continuation Receiver R1 — Core contract / lifecycle semantics (2026-09-23)

**IMPLEMENTED LOCALLY / AWAITING REVIEW** on review base
`c0e1f9d41f9d120e78cc5dcd12c89dc4c18d7300`. R1 changes only the Core continuation execution contract so a
future real receiver can distinguish definite success, definite failure and execution uncertainty, and
binds receiver capability support to the exact canonical Task that actually starts. No provider routing,
prompt composition, artifact persistence, production receiver binding or live execution is implemented;
R2/R3 are NOT STARTED.

The `ContinuationReceiver` port gains an immutable `supportedCapabilities` list that can only narrow
eligibility (never grant authority); the canonical Task remains the capability source. 6K snapshots and
freezes that declaration before the first await; empty/duplicate/malformed declarations fail closed
(`DENY / RECEIVER_PREFLIGHT / RECEIVER_UNAVAILABLE`) before any start. A package-internal, non-authoritative
`ContinuationExecutionConstraint` (absent from the public request DTO and transport surface) drives an
early capability check before `prepare` and an effect-time recheck over the Entry fresh `facts.task`
snapshot — the same object that becomes the guarded-start expected Task — closing the receiver-support
TOCTOU at the existing SQLite transactional deep-equality boundary with no new expected field. The
Family-A seven-capability allowlist is unchanged and now defined once as `isFamilyACapability`, applied on
the constrained path only; generic `Entry.start` semantics are unchanged. The constrained Entry returns
immutable `boundTaskFacts { capability, intentType }` from that same snapshot, so the receiver observes
canonical intent without any post-start Task re-read.

`ContinuationReceiverOutcome` is now three-state (`SUCCEEDED` / `FAILED` / `UNRESOLVED`) with no new
`TaskRunStatus`. A bounded provider-agnostic `ContinuationRoutingAudit` DTO lives in the Core port layer
(no raw prompt/output/error, path, secret, credential, environment, modelId or unbounded metadata; no
fabricated `attemptCount = 0`). `receiver UNRESOLVED` and any escaped `receiver.receive(...)` exception both
resolve to `ATTEMPT_UNRESOLVED` with the exact run left STARTED, `completeRun = 0`, `failRun = 0`, no
persisted UNRESOLVED audit and no retry/redispatch/replacement. This is an intentional
`DELIVERED_TEST_CONTRACT_CHANGE`: the delivered `receiver throw → failRun` / `6L throw → persisted FAILED`
tests were updated to `throw → ATTEMPT_UNRESOLVED`.

```text
RECEIVER_SUPPORTED_CAPABILITIES = YES / IMMUTABLE
PUBLIC_REQUEST_CAPABILITY_OVERRIDE = NO
OUTCOME_STATES = SUCCEEDED | FAILED | UNRESOLVED
TASKRUN_STATUS_UNRESOLVED_ADDED = NO
INTERNAL_CONSTRAINT = NON_AUTHORITATIVE / PACKAGE_INTERNAL
EARLY_6J_CHECK = YES (before prepare)
ENTRY_FRESH_CHECK = YES (over guarded-start-bound facts.task)
FAMILY_A_RECHECK_CONSTRAINED_ONLY = YES
FAMILY_A_ALLOWLIST_CHANGED = NO
TOCTOU_CLOSED_AT_GUARDED_START = YES
CANONICAL_INTENT_SOURCE = GUARDED_START_BOUND_TASK_SNAPSHOT
POST_START_TASK_REDISCOVERY = NO
ESCAPED_RECEIVER_EXCEPTION = UNRESOLVED
AUTO_RETRY = NO / AUTO_REDISPATCH = NO / REPLACEMENT_RUN = NO
UNRESOLVED_AUDIT_PERSISTENCE = NO (same-invocation return only)
CONTINUATION_ROUTING_AUDIT = PORT_LAYER / BOUNDED / PROVIDER_AGNOSTIC
DELIVERED_TEST_CONTRACT_CHANGE = YES
R2_STARTED = NO / R3_STARTED = NO
LIVE_CONTAINMENT_READY = NO
LIVE_PROVIDER_EXECUTION_AUTHORIZED = NO
CONTINUATION_EXECUTION_ACTIVATION = DISABLED
```

Validation (Node 18.20.5): focused continuation suite 14 files / 359 tests passed (44 new R1 tests);
`pnpm typecheck`, `pnpm build` and `git diff --check` passed with `GIT_ASKPASS` unset for the test run.
No production readiness is claimed; no Provider/Runtime/Discord/network/live UAT occurred.

### M3E-6L — Offline activation/composition acceptance (2026-09-23)

**IMPLEMENTED LOCALLY / AWAITING REVIEW** on `0b0c3be7c5d8d592b0739b4e8436bfa61731c185`.
M3E-6K is **CLOSED + DELIVERED** through PR #77 (merge `0b0c3be7c5d8d592b0739b4e8436bfa61731c185`,
reviewed HEAD `91834bb144b4d9f581bafcceb3fa1c810c421a8c`, independent review
PASS_WITH_NON_BLOCKING_FINDINGS / zero blockers). M3E-6G/H/I-a/I-b/J remain CLOSED + DELIVERED.
ADR-0089 / Family A is unchanged. Earlier entries below are implementation-time history.

An isolated Nest application context reuses the production lifecycle, entry, execution and static
AgentProfile registry factories with real Core owners and test-owned in-memory SQLite. The new
`continuationReceiverExecutionProvider` is an unregistered composition candidate: only the acceptance
module binds `CONTINUATION_RECEIVER` to a fake. AppModule, Runtime and Discord are unchanged.
No AiProviderManager, CapabilityRouter/ProviderSelector implementation, AI_PROVIDERS or real CLI adapter
is available in that isolated module. No Product Runtime bootstrap or Provider/network call occurs.

The real acceptance chain is `admit → explicit request → 6K preflight → 6J canonical resolution →
Family-A policy → prepare → fresh admission → guardedStart → fake receiver → completeRun/failRun`.
Success, controlled failure and throw retain exact started-run identity, attempt 1, Task and capability;
TaskManager terminalizes the frozen run and persisted failure contains only CONTINUATION_RECEIVER_FAILED.
Cross-actor/project (including projectless mismatch), unsupported capabilities, HIGH-risk wait, lost live
plan, existing APPROVED requests and approvalId injection fail closed. Configuration, DI, provenance,
ACTIVE/RUNNING state and approval existence grant no implicit trigger or execution authority.

The [19-row acceptance matrix](DECISIONS.md#m3e6l-offline-acceptance-matrix) records 15 PASS and 4
BOUND_TO_EXISTING_REGRESSION, with no FAIL. Same-revision executed regressions cover actual SQLite busy
contention, no Application retry, CANCELED revival denial, ordinary conversation and the raw-SQL carve-out.
Simulated process death after real 6J start retains STARTED; subsequent 6K invocation raises typed
UNRESOLVED_STARTED_RUN without redispatch or attempt 2. Public-port deletion of each exact terminal run
is rejected. Raw SQL remains a trusted-admin boundary: **raw-SQL immunity is NOT CLAIMED**.

```text
OFFLINE_ACTIVATION_ACCEPTANCE = PASS LOCALLY
OFFLINE_ACTIVATION_PREREQUISITES_ACCEPTED = YES (Family A / offline only; awaiting independent review)
FAKE_RECEIVER_COMPOSITION = VERIFIED
RECEIVER_EXECUTION_FACTORY_AVAILABLE = YES
APP_MODULE_RECEIVER_EXECUTION_REGISTERED = NO
CONTINUATION_RECEIVER_DI_TOKEN = TEST_ONLY_BOUND / PRODUCTION_UNBOUND
CONTINUATION_PRESTART_FAILURE_CONTRACT_SPLIT = PINNED / DOCUMENTED / TRANSPORT_NORMALIZATION_DEFERRED
PRE_START_FAILURE_SHAPES = BOUNDED_DENY | TYPED_ERROR
CONTINUATION_CANONICAL_FAILURE_RESULT_SPLIT = TRACKED
CONTINUATION_WORKITEM_DOUBLE_READ = TRACKED / INTENTIONAL
CONTINUATION_COMPOSITION_TEST_HARNESS = VERIFIED (isolated 6L composition)
STARTED_RUN_IN_PLACE_FREEZE = TRACKED / CURRENTLY SAFE
REQUEST_KEY_VALIDATION_OWN_ENUMERABLE_ONLY = TRACKED / PRE_EXISTING / INERT
NO_WAIT_DEFENSE_IN_DEPTH_TERMS = INTENTIONAL
STEP_CAPABILITY_DECLARATION_RULE = SUPPORTED_AND_DECLARED_REQUIRED
REAL_RECEIVER_ADAPTER = NOT IMPLEMENTED
PRODUCTION_RECEIVER_BINDING = NOT IMPLEMENTED
EXTERNAL_TRIGGER_TRANSPORT = NOT IMPLEMENTED
PROVIDER_INVOCATION = NO
RUNTIME_EXECUTION = NO
LIVE_UAT = NO
LIVE_ACTIVATION_AUTHORIZED = NO
STRICT_EXECUTION_AUTHORIZATION = NOT GRANTED
CONTINUATION_EXECUTION_ACTIVATION = DISABLED
GENERAL_POST_WAIT_PLAN_SOURCE = UNRESOLVED / DEFERRED
GENERAL_OPERATION_SCOPED_APPROVAL_PROOF = UNRESOLVED / DEFERRED
```

No new execution semantics, authority, Approval fields/model, plan persistence, schema, migration,
aggregate, repository, durable state, workflow, Provider routing, cancellation API or transport.
No retry, automatic recovery/redispatch, replacement run or exactly-once external-effect claim.
Offline acceptance/ADR ratification/configuration/merge do not authorize live execution.

Validation (Node 18.20.5): focused 15 files / 881 tests passed; final full suite 161 files /
3,292 tests passed, including all 20 new acceptance cases. `pnpm typecheck`, `pnpm build`, direct strict
new-test typecheck and `git diff --check` passed. Full suite used `env -u GIT_ASKPASS pnpm test` to avoid
the known inherited askpass sensitivity; no credential value was read. Two test-authoring corrections
were made before final validation: admission errors use `reason`, and Approval fixtures use the existing
`executionPlanRef` helper including required goal. No production execution semantics were changed.

### M3E-6K — Receiver seam and exact-run terminalization (2026-09-22)

**IMPLEMENTED LOCALLY / AWAITING REVIEW** on `cb46950927897092c3c5ff2c55b5ea7e4056fe60`.
M3E-6J is **CLOSED + DELIVERED** through PR #76 (reviewed HEAD
`99f3354d469b06c17a1c073e570e68742276c179`, PASS_WITH_NON_BLOCKING_FINDINGS / zero blockers).
ADR-0089 / Family A remains ratified. Earlier slice entries below are implementation-time history.

The Core `ContinuationReceiver` port accepts immutable canonical handoff, destinationAgentProfile,
live plan and exact started taskRun. Capability comes only from taskRun.capability. It exposes no
storage, approval, Provider routing or workflow authority. The smallest outcome is SUCCEEDED with
artifactIds, or FAILED with the fixed `CONTINUATION_RECEIVER_FAILED` code; optional Provider audit
fields/metadata are not introduced. No real receiver adapter or production receiver binding exists.

`ContinuationReceiverExecutionService.executeExplicitContinuation` accepts only the existing request
context. It shares 6J's strict key check (extracted without changing its behavior), calls the canonical
snapshot factory before the first await, and preflights receiver availability, canonical handoff
consumption/actionability and the exact destination profile before invoking 6J. The retained handoff is
an immutable value from that same preflight read; existing consumption still validates canonical
provenance and profiles. The registry profile is selected only by handoff.toAgentProfileId.

Only `ContinuationExecutionService.startExplicitContinuation` starts attempts. Its DENY is returned
unchanged; existing typed canonical/entry errors propagate. On ATTEMPT_STARTED, the exact returned
run is frozen in place, including nested values, and passed to the receiver by identity. The receiver
observes the same semantic plan snapshot supplied to 6J. No run lookup, capability override, direct
admission/guardedStart or repository save is added.

Receiver success calls TaskManager.completeRun with that exact started object; controlled failure,
unexpected receiver throw or malformed output calls TaskManager.failRun with that same object and
only the fixed bounded failure code. Raw exception details are never persisted. The service returns
the exact terminal TaskRun produced by its owner. Terminalization is outside the receiver catch:
storage failure propagates with no fallback save, receiver retry, terminalization retry or fabricated
terminal state. Task status is not terminalized.

```text
CONTINUATION_RECEIVER_SEAM = IMPLEMENTED LOCALLY
EXACT_RUN_TERMINALIZATION = IMPLEMENTED LOCALLY
REAL_RECEIVER_ADAPTER = NOT IMPLEMENTED
PRODUCTION_RECEIVER_BINDING = NOT IMPLEMENTED
PROVIDER_INVOCATION = NO
EXTERNAL_TRIGGER_TRANSPORT = NOT IMPLEMENTED
M3E-6L = NOT STARTED
CONTINUATION_EXECUTION_ACTIVATION = DISABLED
GENERAL_POST_WAIT_PLAN_SOURCE = UNRESOLVED / DEFERRED
GENERAL_OPERATION_SCOPED_APPROVAL_PROOF = UNRESOLVED / DEFERRED
CONTINUATION_CANONICAL_FAILURE_RESULT_SPLIT = TRACKED
CONTINUATION_WORKITEM_DOUBLE_READ = TRACKED / INTENTIONAL
CONTINUATION_COMPOSITION_TEST_HARNESS = TRACKED / NON_BLOCKING
NO_WAIT_DEFENSE_IN_DEPTH_TERMS = INTENTIONAL
STEP_CAPABILITY_DECLARATION_RULE = SUPPORTED_AND_DECLARED_REQUIRED
```

Post-start process crash may leave an unresolved STARTED attempt. There is no automatic redispatch,
replacement TaskRun or recovery; operator/future recovery policy is required. Exactly-once external
receiver effects are not claimed. Results are same-invocation outcomes, never reusable authority.
No new aggregate, repository, schema, migration, durable state, Approval model, ExecutionPlan repository,
workflow engine or Provider policy. AgentProfile and existing TaskRun insertion/revival/delete safety
are unchanged. Fake receiver plus real 6J/guarded-start/TaskManager/test-only SQLite integration is
focused 6K verification, not M3E-6L activation acceptance. AppModule is unchanged.

### M3E-6J — Explicit continuation execution caller (2026-09-22)

**IMPLEMENTED LOCALLY / AWAITING REVIEW** on delivered main
`56f20c9f24d3700f572f0882ea6accbfca228518`. M3E-6I-b is **CLOSED + DELIVERED** through PR #75
(reviewed HEAD `c8b93291b787bf2a92c79028498b35229da0f03a`, independent review
PASS_WITH_NON_BLOCKING_FINDINGS / zero blocking findings). ADR-0089 Family A remains ratified.
Older slice entries below describe their implementation-time state.

`ContinuationExecutionService.startExplicitContinuation(ContinuationExecutionRequestContext)` now composes:

```text
explicit request → canonical immutable context factory (before first await)
→ WorkHandoffConsumptionService.CONTINUE (canonical handoff/work/profile provenance)
→ exact handoff binding → handoff-derived ACTIVE WorkItem → exact bound Task
→ existing Family-A Product policy → existing lifecycle prepare
→ existing entry (fresh admission + guarded atomic start) → exact returned TaskRun → STOP
```

The service accepts identities and a live plan only; unknown request fields, including caller WorkItem,
Task, binding, handoff, approvalId or Provider, fail closed. Consumption already verifies handoff shape,
work identity/lifecycle and both profiles. Its canonical workItemId is reused for the additional WorkItem
value read needed by Product policy; binding is loaded only by the exact handoff and must match the
requested Task. No current/latest fallback, binding admission/rebinding or duplicated consumption policy.

Product policy runs before any lifecycle mutation. Only RUNNING_READY or ALREADY_RUNNING preparation
can reach entry; prepare denial stops, and WAITING_FOR_APPROVAL becomes bounded HUMAN_WAIT_REQUIRED
without an approval token or resume path. Prepare and entry receive the same snapshotted plan and exact
ids, without approvalId. Entry runs at most once per invocation; its typed admission/guarded-start errors
(including unresolved STARTED, expectation mismatch and storage busy) propagate unchanged, without retry.
The returned TaskRun is the exact entry return, with no post-start lookup or ordinal rediscovery.

```text
CONTINUATION_EXECUTION_SERVICE = IMPLEMENTED LOCALLY
CANONICAL_RELATIONSHIP_RESOLUTION = IMPLEMENTED LOCALLY
CONTEXT_FACTORY_USAGE = ENFORCED BY CALLER
M3E6J_CANONICAL_RELATIONSHIP_RESOLUTION = CLOSED
M3E6J_CONTEXT_FACTORY_USAGE = CLOSED
PRODUCTION_COMPOSITION = WIRED
EXTERNAL_TRIGGER_TRANSPORT = NOT IMPLEMENTED
RECEIVER_INVOCATION = NOT IMPLEMENTED
TASKRUN_COMPLETION_BY_RECEIVER = NOT IMPLEMENTED
PROVIDER_INVOCATION = NO
M3E-6K = NOT STARTED
CONTINUATION_EXECUTION_ACTIVATION = DISABLED
GENERAL_POST_WAIT_PLAN_SOURCE = UNRESOLVED / DEFERRED
GENERAL_OPERATION_SCOPED_APPROVAL_PROOF = UNRESOLVED / DEFERRED
NO_WAIT_DEFENSE_IN_DEPTH_TERMS = INTENTIONAL
STEP_CAPABILITY_DECLARATION_RULE = SUPPORTED_AND_DECLARED_REQUIRED
```

Production composition uses explicit factories for both ContinuationExecutionService and the existing
ContinuationExecutionEntryService. DI availability is not activation: no ConversationRuntime, Discord,
Connector, HTTP, queue or scheduler caller. The offline Nest test uses these production factories with
real Core owners and test-only in-memory SQLite, never AppModule/runtime bootstrap or external Providers.

Policy, prepare, admission and the ephemeral service result are not execution authority; guardedStart
remains the effect-time persisted authority. M3E-6J leaves the concrete run STARTED and does not fabricate
receiver outcomes. M3E-6K must own same-invocation receiver execution and exact-run terminalization.
No new aggregate, repository, schema, migration, durable state, Approval model/field, ExecutionPlan
repository or workflow engine. Existing M3E-6G/6H/6I-a carry-forwards remain unchanged.

### M3E-6I-b — Initial no-wait continuation context (2026-09-22)

**IMPLEMENTED LOCALLY / AWAITING REVIEW**, based on
`bd3ede3336b7727a4fb84760c9868eadf7cddb2c`. Product Owner has approved the Product Decision gate;
ADR-0089 remains **Ratified**, with **Family A / NO HUMAN WAIT** selected for initial activation.
M3E-6G, M3E-6H and M3E-6I-a are CLOSED + DELIVERED at this baseline (older local entries below
record their implementation-time status).

- `CONTINUATION_TRIGGER = EXPLICIT_CONTINUATION_EXECUTION_REQUEST` only. Handoff/binding existence,
  lifecycle status, approved requests, profiles and DI registration never infer a trigger.
- `AUTHORIZED_ACTOR_PROJECT_SCOPE = EXACT_WORKITEM_OWNER_AND_EXACT_PROJECT_ONLY`: the explicit request
  actor must equal both canonical WorkItem and Task actors; project must equal both canonical projects,
  including all-three-undefined for projectless work. No session/workspace/current-project fallback.
- Supported receiver capabilities: `GENERAL_CHAT`, `SUMMARIZATION`, `DOCUMENT_ANALYSIS`, `CODE_REVIEW`,
  `ARCHITECTURE_PLANNING`, `READONLY_LOOKUP`, `PROJECT_ANALYSIS`. `CODE_IMPLEMENTATION`, `TEST_EXECUTION`
  and `EMBEDDING` are denied. The Task and every plan required capability must be allowed; executable
  step capabilities must also be allowed and declared. No structural-only capability exception was found.
- `ContinuationExecutionRequestContext` contains only trigger, handoffId, taskId, actorId, optional projectId,
  and the supplied live ExecutionPlan. Its factory defensively copies and recursively freezes that value.
  This is an in-memory copy of the supplied live plan, never persistence or reconstruction from an id/ref.
- `ContinuationExecutionProductPolicy.evaluate` is pure, stateless and synchronous. It reuses the shared
  structural live-plan proof and canonical RiskPolicy/ApprovalPolicy; actual Task risk, Task capability risk,
  plan risk, plan approvalRequired, required capability risk or ApprovalPolicy requiring approval denies
  initial eligibility. An existing APPROVED request or externally supplied approvalId cannot override denial.
- Results are frozen `ELIGIBLE_NO_WAIT` or `DENY(reason)` values, never execution authority, a reservation,
  lease or claim. The future caller must supply exact canonical related facts using existing owners;
  policy does not resolve or replace handoff/binding admission. `prepare` still owns lifecycle/approval
  preparation; admission owns read-only eligibility; M3E-6E guardedStart owns effect-time persisted authority.

```text
PRODUCT_DECISION_GATE = PASSED
REQUEST_AUTHORIZATION_EXPLICIT = YES
INITIAL_ACTIVATION_RESOLUTION = FAMILY A / NO HUMAN WAIT
POST_WAIT_CONTINUATION_SUPPORTED = NO
LIVE_PLAN_CALLER_OWNED = YES
LIVE_PLAN_PERSISTED = NO
LIVE_PLAN_RECONSTRUCTED = NO
OPERATION_SCOPED_APPROVAL_PROOF_FAMILY_A = NOT_REQUIRED
OPERATION_SCOPED_APPROVAL_PROOF_FOR_POST_WAIT = UNRESOLVED / DEFERRED
POST_WAIT_LIVE_PLAN_SOURCE_FOR_INITIAL_FAMILY_A = NOT_APPLICABLE
GENERAL_POST_WAIT_PLAN_SOURCE = UNRESOLVED / DEFERRED
GENERAL_OPERATION_SCOPED_APPROVAL_PROOF = UNRESOLVED / DEFERRED
FAMILY_B_IMPLEMENTED = NO
FAMILY_C_IMPLEMENTED = NO
M3E-6J = NOT STARTED
RECEIVER_INVOCATION = NOT IMPLEMENTED
PROVIDER_SELECTED = NO
PROVIDER_INVOKED = NO
CONTINUATION_EXECUTION_ACTIVATION = DISABLED
```

No new aggregate, repository, schema, migration, durable state, Approval field/model, ExecutionPlan
repository, runtime state or workflow engine. No approval acquisition/decision/latest lookup, wait resume,
post-wait cache, re-plan or re-approve path. AgentProfile configuration and WorkHandoff domain are unchanged.
This selects an already-ratified ADR-0089 resolution family; it does not solve general operation-scoped
Approval proof or post-wait plan supply, and does not reopen ADR-0087/0088.

- **Product identity migration:** Quoky Platform (`Quoky`), workspace `@quoky/*`, application
  `apps/quoky`, root package `quoky-platform`. Source rename is **DELIVERED** through **PR #61**
  (merge commit `9014a6190a167a1414197faeae2ad21164d930df`), from implementation HEAD
  `34f911174429385ca3b954df2cc0ddc7888a3230`. Independent exact-HEAD review:
  **PASS_WITH_NON_BLOCKING_FINDINGS**, **0 blocking findings**. ADR-0086 is **Ratified**;
  Chief Architect ratification is **APPROVED**. Non-blocking dispositions are recorded in ADR-0086.
  Historical names and paths in older implementation entries below describe their original Sprint.
  Current source imports and application paths use the new namespace. Legacy environment aliases,
  `./data/chunsik.db`, `.chunsik/context.md`, `.chunsik/task.md`, and `.chunsik-tmp` are preserved.
  The physical repository directory and GitHub repository are now both named `quoky-platform`,
  completing the external identity migration under separate strict approval; `origin` points at
  `jonghyungJeon-private/quoky-platform` with history and PR continuity preserved.
  Execution Admission is the next architecture target, not implemented or approved by ADR-0086.

- **M3E-6A:** ADR-0087 is **Ratified** by the Chief Architect following independent exact-HEAD Architecture
  Review **PASS_WITH_NON_BLOCKING_FINDINGS** at `90a67de840df71db2872b2a15e49c0efd117e93f`;
  **ADR_0087_READY_FOR_CA_RATIFICATION = YES**. Delivered through PR #66 at
  `51c28940357dbf792fdc8a287e54910abab9db3c`; M3E-6B evaluation status follows below.
  Selects Core Application admission composition (Option B, optional pure
  policy) over existing owners, exact TaskRun.id correlation, effect-time revalidation and fail-closed
  restart/replay. No new aggregate/repository/schema. Audit found current atomic start compares only Task;
  existing-owner atomic guard hardening is required before future continuation execution activation.
  Admission assessment is ephemeral and cannot authorize redispatch of a persisted STARTED run. Approval
  expiry is not currently enforced. Non-blocking implementation carry-forward: define the exact canonical
  unresolved STARTED predicate and close guarded-start bypass through generic taskRuns.save(), legacy start
  callers and any other insertion path, using the existing TaskRun owner. These are not ADR blockers;
  the predicate is implemented in M3E-6B below, while bypass closure remains deferred until activation.
  Actual receiving-agent execution and runtime wiring remain deferred.

- **M3E-6B:** Read-only `ContinuationExecutionAdmissionService` **delivered** through **PR #67** (merge commit
  `c0c91f341cb5f300628b86506c84e329d4f14eac`), following independent exact-HEAD review
  **PASS_WITH_NON_BLOCKING_FINDINGS** (0 blocking findings) at `df9a899083486f8051e4a4b73b55472b6ba41b42`.
  It returns ephemeral eligibility or bounded denial using canonical facts; zero Task,
  TaskRun, Approval, WorkItem or binding writes and no runtime wiring. Requires canonical RUNNING Task;
  unresolved conflict is exactly a run for the bound Task with persisted status STARTED, regardless of age
  or finishedAt. Terminal history grants no authority. Required approval uses the exact persisted request
  and original live plan/ref/integrity, never a reconstructed plan or cached approval. Effect-time atomic
  start and insertion/start bypass closure remain **DEFERRED ACTIVATION PREREQUISITES**, now architected in
  M3E-6C below. Continuation
  TaskRun start and actual receiving-agent execution remain **NOT IMPLEMENTED**; schema v11 is unchanged.

- **M3E-6C:** Effect-time guarded continuation start **architecture decided**; ADR-0088 is **Ratified** by
  the Chief Architect following independent Architecture Review **PASS_WITH_NON_BLOCKING_FINDINGS** at
  `d43c0b51fc5f869aa70a516c61df1d6ff017f330`; **ADR_0088_READY_FOR_CA_RATIFICATION = YES**.
  Guarded-start implementation is **NOT STARTED**. No Product code, schema or migration change.
  Selects **Option B** — a sibling guarded-start operation on the existing `TaskRunRepository` port — so
  `TaskManager`/`TaskRunRepository` remain the canonical TaskRun start owner while a narrow Core Application
  execution-entry service composes policy. The **linearization point** is the single commit of that guarded
  start transaction: before it no valid attempt exists, after it exactly one STARTED TaskRun exists and
  STARTED is truthful. Core supplies bounded expected canonical facts and the adapter verifies them
  atomically, mirroring the ratified `ContinuationBindingRepository.admit` shape; no SQLite policy enters
  Core. Effect-time facts are classified as atomically guarded, freshly read (AgentProfile configuration),
  immutable provenance, or caller-owned non-persisted (`ExecutionPlan`, which has no repository).
  `CONCURRENT_START_WINNERS = at most 1` via the existing `IMMEDIATE` write lock plus an unresolved-STARTED
  check — no lease, heartbeat, worker claim, distributed lock or `stateVersion`. Bypass closure refuses
  ordinary start and new-row insertion for continuation-bound Tasks while preserving `save` for terminal
  complete/fail updates. Audit surfaced a load-bearing gap: binding admits at PENDING, the evaluator requires
  RUNNING, and **no production owner transitions a continuation-bound Task to RUNNING**
  (`CONTINUATION_TASK_RUNNING_OWNER = UNSPECIFIED`) — recorded as an activation prerequisite, not invented
  here. **CONTINUATION_TASK_RUNNING_OWNER_WIRING = REQUIRED_ACTIVATION_PREREQUISITE**;
  **CONTINUATION_EXECUTION_ACTIVATION = DISABLED** until wiring is implemented and reviewed. Approval
  acquisition before RUNNING (where required) and exact Approval revalidation at guarded start are distinct
  gates; future lifecycle wiring must preserve both. Continuation Task RUNNING wiring, receiver invocation,
  redispatch/recovery and queue/worker architectures remain **NOT IMPLEMENTED**.

- **M3E-6D:** Continuation Task lifecycle wiring **DELIVERED** through PR #69 at
  `bab2e197151f9682298697be0cf5b18cb8f1e79b` (implementation `5a6b0c4de69127ed73390ca205f03a8b98495bb1`). This supersedes M3E-6C's historical
  unspecified-caller status above. Production composition now provides `WorkHandoffContinuationService`
  through the existing binding port token and existing Task/Approval owners. Its explicit `prepare` entry
  takes exact handoff/task IDs after `admit`, revalidates binding, ACTIVE work, profiles and Actor/Project
  relationships, and calls only `TaskManager.transition`: PENDING → PLANNING → RUNNING, or
  PLANNING → WAITING_APPROVAL → RUNNING through `ApprovalManager` acquisition/decision reads.
  A caller-owned live plan and exact approval ID are required where applicable; lost plan fails closed,
  waiting without the exact request ID cannot create a replacement, and no latest lookup is used.
  Already RUNNING is a no-op; terminal/incompatible state is denied. Inconsistent task/capability risk versus
  plan policy fails closed instead of changing ApprovalPolicy or manufacturing a higher-risk plan.
  Readiness is ephemeral, not execution authority; lifecycle reads/transitions are not atomic/CAS.
  The explicit Application entry is production-wired and tested through Nest composition and disposable
  SQLite. The default profile registry remains empty (no invented agents); valid configured endpoints are
  required. No transport trigger, automatic dispatch or receiver invocation is added.
  ADR-0088 remains **Ratified**. Guarded start/bypass closure **NOT IMPLEMENTED**, continuation execution
  activation **DISABLED**, receiver invocation **NOT IMPLEMENTED**. No TaskRun start/create/save calls,
  graph/status changes, new aggregate/repository/schema or runtime execution in M3E-6D. Guarded-start status
  is superseded by M3E-6E below.

- **M3E-6E:** ADR-0088 guarded atomic start **DELIVERED** through **PR #70**, merge commit
  `c603f0923d20b463907b471f127f5f870225a4ac` (implementation `7197cee89e25ba9c8d1e943152aa12f95f6b60de`). The narrow Core
  `ContinuationExecutionEntryService.start` performs fresh read-only admission, retains the exact evaluated
  domain snapshots, freshly reads profile configuration, and calls `TaskManager.guardedStartRun` → existing
  `TaskRunRepository.guardedStart`. No Task transition or Approval acquisition occurs here. Core derives
  plan refs from the original live plan, never from Task.planId; Approval policy remains in Core.
  The adapter mechanically compares expected handoff/binding/work/task/Actor/Project/Approval facts inside
  one SQLite IMMEDIATE transaction, checks absence of any bound-task STARTED run, allocates the ordinal,
  and inserts exactly one STARTED run. That single commit is the linearization point and begins a real
  attempt; the exact returned TaskRun/id is neither a reservation nor a redispatch token.
  Ordinary start refuses persisted continuation bindings. save refuses all new bound rows and terminal
  → STARTED revival, preserving existing completeRun/failRun terminal updates. Application/port insertion
  bypasses are closed; arbitrary raw SQL is outside this claim. v11 schema is unchanged; no new partial
  index, aggregate, repository, durable state, queue, worker, lease or recovery behavior.
  Validation: 33 focused tests including six simultaneously released child processes over real SQLite
  (one STARTED winner, five UNRESOLVED_STARTED_RUN losers), plus 646 related regression tests and typecheck.
  Production continuation caller/trigger **NOT IMPLEMENTED**, AgentProfile configuration surface
  **NOT IMPLEMENTED**, receiver invocation **NOT IMPLEMENTED**, continuation execution activation **DISABLED**.
  The execution-entry service is not added to production DI/transport activation. A post-commit caller
  failure leaves the exact STARTED run ambiguous; no automatic fail/success/replacement.
  Carry-forward: duplicated live-plan predicates **TRACKED**, duplicate pending Approval acquisition
  window **TRACKED / NON_BLOCKING** (M3E-6D acquisition semantics unchanged). ADR-0088 remains **Ratified**.

- **M3E-6F:** Activation-readiness architecture **DECIDED**; **ADR-0089 is Ratified** by Chief Architect
  decision after independent Architecture Review **PASS_WITH_NON_BLOCKING_FINDINGS**;
  **CONTINUATION_ACTIVATION_READY_TODAY = NO**. M3E-6D/6E are delivered, but insertion safety alone is
  insufficient: generic inherited TaskRun deletion can erase a bound run, and retention is additionally
  load-bearing because `WorkHandoffContinuationService.resolveRun` returns exact historical bound-run
  provenance and ordinal identity is `MAX(attempt)+1`, so deleting the highest attempt permits ordinal
  reuse. Ratified prerequisites: deny deletion of all bound runs including terminal history; explicit
  bounded SQLite lock wait plus typed storage contention (distinct from `UNRESOLVED_STARTED_RUN`, adapter
  owns driver translation, automatic Application retry NO); static AgentProfile input through existing typed
  app config (composition-time, immutable, non-secret, non-authoritative; not an Actor/Provider/Tool
  authority); shared pure structural live-plan proof; operation-scoped Approval proof; CANCELED coverage
  with revival denial and no unproven cancellation write. Ratified owner is the narrow Core
  `ContinuationExecutionService` for both coordination and receiver invocation, same invocation on the exact
  returned TaskRun, terminalized only by `TaskManager.completeRun`/`failRun`; ambiguous STARTED is left
  ambiguous and no `cancelRun` is invented. `ConversationRuntime` and `ExecutionOrchestrator` do not become
  handoff runtimes; `WorkHandoffContinuationService` stays preparation.
  Unresolved activation gates: **CONTINUATION_TRIGGER = UNSELECTED / PRODUCT_DECISION_REQUIRED**
  (`ACTIVATION_BLOCKED_UNTIL_TRIGGER_SELECTED = YES`; ratifiable unselected because every acceptable trigger
  invokes the same coordinator contract), **AUTHORIZED_ACTOR_PROJECT_SCOPE = PRODUCT_DECISION_REQUIRED**
  (relational consistency is not authorization), supported receiver capability set, and the shared post-wait
  caller-context problem — `AUTHORITATIVE_POST_WAIT_PLAN_SOURCE = NONE TODAY`, no supply contract defined,
  persistence NOT PROVEN, with reconstruction from `Task.planId`/`ExecutionPlanRef`/`ApprovalRequest`
  prohibited and three unselected resolution families recorded. `ApprovalRequest` has no kind field and none
  is invented: receiver scope must be proven or activation stays disabled pending a separately reviewed
  amendment. Duplicate pending approvals remain **TRACKED / NON_BLOCKING** conditional on exact
  `approvalId` retention. Raw SQL remains an explicit carve-out with **no immunity claim**. Ratified slice
  order: M3E-6G, M3E-6H, M3E-6I-a (independently actionable) → Product Decision gate → M3E-6I-b → M3E-6J →
  M3E-6K → M3E-6L. Activation DISABLED; automatic retry NO; exactly-once external effects NO CLAIM. Runtime,
  Provider, network, Live UAT and Production activation remain separate strict approvals not granted by
  ratification, merge, configured profiles or offline acceptance. Documentation only; no Product/DB/runtime
  mutation.

- **M3E-6G:** TaskRun persistence safety **DELIVERED** through **PR #72**, merge commit
  `80b28ea8fa9746cd970d37f982510ba5be4ada37` (implementation `9cbe1b1eab39b55a93b582f668698a8c463bc904`); on base
  `cf32815234608d9a46972e2186f35b3d5bcf48eb`. Implements the first ADR-0089 activation
  prerequisites and nothing else. `SqliteTaskRunRepository.delete` now overrides the inherited generic
  delete: it loads the persisted row, derives the decision from that row's own `task_id` and the canonical
  `continuation_bindings` entry inside one `IMMEDIATE` transaction, and refuses every continuation-bound
  run — STARTED, SUCCEEDED, FAILED, CANCELED and historical terminal rows — with the bounded
  `GuardedTaskRunStartError` code `CONTINUATION_RUN_DELETE_FORBIDDEN`. No caller flag, argument, convention
  or run status participates. Retention is load-bearing because `WorkHandoffContinuationService.resolveRun`
  returns exact historical bound-run provenance and ordinal allocation is `MAX(attempt)+1`, so removing the
  highest attempt would permit ordinal reuse. Re-parenting a bound run to an unbound Task cannot evade the
  guard: the existing v11 `task_runs_immutable_start` trigger already rejects `task_id`/`attempt`/
  `startedAt`/`capability` changes, and that invariant is asserted rather than duplicated.
  `UNBOUND_TASKRUN_DELETE = PRESERVED` and missing-id deletion remains a no-op.
  `REPOSITORY_PORT_DELETE_BYPASS = CLOSED`; `RAW_SQL_DELETE_IMMUNITY_CLAIMED = NO` — direct SQL remains an
  explicit trusted-admin carve-out and is asserted as such in tests.
  The SQLite lock wait is now explicit adapter configuration: `DEFAULT_SQLITE_BUSY_TIMEOUT_MS = 5000`
  preserves the previously implicit better-sqlite3 default, optional `SqliteConfig.busyTimeoutMs` is
  validated as a bounded non-negative safe integer, and the timeout stays storage-owned with no
  SQLite-specific type reaching Core. Recognized driver lock contention before any successful commit is
  translated by the adapter into the typed `TASK_RUN_STORAGE_BUSY` outcome, deliberately distinct from the
  canonical `UNRESOLVED_STARTED_RUN` live-attempt conflict; unknown infrastructure failures keep existing
  repository conventions and are never swallowed. Core inspects no driver code, class or string.
  `AUTOMATIC_APPLICATION_RETRY = NO`: the driver's bounded wait inside one call is not Application retry,
  and no retry loop, sleep, replacement `guardedStart` or fabricated attempt identity was added — a typed
  busy outcome commits zero TaskRuns and yields no `TaskRun.id`.
  Coverage added in `task-run-persistence-safety.local-e2e.test.ts` (18 focused real-SQLite tests): bound
  delete refusal per status, unbound and missing-id preservation, re-parenting evasion, ordinal
  monotonicity across bound terminal history, the raw-SQL carve-out, a six-child-process delete-versus-
  guardedStart race in which every delete is refused and no replacement attempt starts, real lock
  contention mapped to the typed outcome with zero rows, contention-versus-live-attempt distinction, and
  `STARTED → CANCELED` persistence with `CANCELED → STARTED` revival denied. No `cancelRun` was invented and
  no production receiver cancellation path exists. No new aggregate, repository, schema, migration, durable
  state or TaskRun status; dependency direction and TaskRun repository ownership are unchanged.
  AgentProfile configuration **NOT IMPLEMENTED**; Product Decision gate **NOT REACHED**; production
  continuation caller and receiver invocation **NOT IMPLEMENTED**; continuation execution activation
  **DISABLED**. Independent implementation review **PASS_WITH_NON_BLOCKING_FINDINGS** (0 blocking) preceded
  delivery. Carry-forward: `GuardedTaskRunStartError` naming debt, SQLite timeout upper-bound validation,
  `SQLITE_LOCKED` typed mapping and delete/start concurrency-test robustness all remain **TRACKED /
  NON_BLOCKING**.

- **M3E-6H:** Static AgentProfile configuration **DELIVERED** through **PR #73**, merge commit
  `dfb473d882d58805270425657498caebc837c80c` (implementation `a94ecd765bfb7366581f541376b2afb2295154f4`); on base
  `80b28ea8fa9746cd970d37f982510ba5be4ada37`. The hardcoded production
  `new AgentProfileRegistry([])` is removed. `QUOKY_AGENT_PROFILES` is parsed **only** in
  `apps/quoky/src/config.ts`, following the existing `QUOKY_ACTOR_IDENTITY_MAPPINGS` JSON convention
  (`requireRecord`/`requireOnlyKeys`, bounded indexed error codes, no payload echo), and the composition root
  freezes the validated list into one immutable `AgentProfileRegistry` snapshot through
  `createAgentProfileRegistryProvider(config.agentProfiles)`. No env var is read in Core, the SQLite adapter,
  `WorkHandoffContinuationService` or `ContinuationExecutionEntryService`.
  The surface accepts exactly the five existing domain fields — `id`, `displayName`, `role`, `purpose`,
  `instructions` — matching source truth in `domain/agent-profile.ts`; no field was added. Parsing is strict
  and fails closed on invalid JSON, a non-array root, a non-object or null entry, a missing or non-string
  field, an invalid id shape, a duplicate id, any unknown key, blank or oversized text, more than 64 entries
  and a payload above 1 MiB. Unknown-key rejection is what blocks authority-shaped configuration:
  `providerId`, `apiKey`, credential or secret references, `executablePath`, `command`, `tools`,
  `capabilities`, `permissions` and approval flags are all refused rather than ignored, so a typo cannot
  silently become policy-looking data. Canonical bounded-text, control-character, identity and duplicate
  rules stay owned by `AgentProfileRegistry`; the config layer adds structure, ordering-independent duplicate
  detection and size bounds, then surfaces failures at the configuration boundary.
  `CONFIG_ERROR_ECHOES_RAW_INSTRUCTIONS = NO`: errors carry a bounded code with the entry index, and a
  sentinel test proves neither `instructions` text, secret-shaped values nor the raw payload appear in the
  message or stack. Identity is never trimmed, lowercased or case-folded, so `Receiver` does not resolve
  `receiver`; lookup still goes through the single existing `AgentProfileRegistry.get` path with no alias and
  no fuzzy matching.
  Absent or blank configuration yields `AgentProfileRegistry([])`, and an explicit `[]` is valid, so
  continuation remains fail-closed exactly as before — an unknown profile lookup still throws. The registry
  copies and freezes its input, which is asserted: mutating the source array or its objects after composition
  cannot change the active snapshot, resolved profiles and the registry itself are frozen, and no
  register/replace/remove/reload/add/set/clear API exists. `DYNAMIC_PROFILE_REGISTRATION = NO`.
  The public contract is documented in `.env.example` with a non-secret example using domain fields only and
  no internal class names. Configuration availability is the only change: `PROFILE_SELECTS_PROVIDER = NO`,
  `PROFILE_GRANTS_CAPABILITY = NO`, `PROFILE_GRANTS_TOOL_AUTHORITY = NO`, and a structural test proves a
  resolved profile carries exactly the five persona keys. A configured profile is not an execution request and
  not an execution authorization. No new aggregate, repository, schema, durable state or runtime registration
  API; dependency direction is preserved and AgentProfile remains configuration-only.
  Product trigger **UNSELECTED**; Product Decision gate **NOT REACHED**; post-wait live-plan contract and
  operation-scoped Approval proof **UNRESOLVED**; production continuation caller and receiver invocation
  **NOT IMPLEMENTED**; continuation execution activation **DISABLED**. Independent implementation review
  **PASS_WITH_NON_BLOCKING_FINDINGS** (0 blocking) preceded delivery. Carry-forward: error cause-chain
  redaction test, direct source-object mutation test, duplicate-id error echo (safe bounded input) and
  readonly config typing all remain **TRACKED / NON_BLOCKING**.

- **M3E-6I-a:** Shared structural live-plan predicate **IMPLEMENTED LOCALLY / AWAITING REVIEW** on base
  `dfb473d882d58805270425657498caebc837c80c`; not delivered. A source audit confirmed exactly three
  duplications between `WorkHandoffContinuationService.prepare` and
  `ContinuationExecutionAdmissionService.evaluate`: the live-plan structural validation block (identical
  apart from locally renamed helpers), the plan-reference/integrity comparison nested inside two
  differently-scoped approval checks, and the `text`/`timestamp` micro-helpers. All three now live in one
  pure Core module, `application/continuation-live-plan-proof.ts`, exporting `isCanonicalText`,
  `isTimestampText`, `matchesExecutionPlanIntegrity`, `matchesExecutionPlanRef` and
  `matchesLiveExecutionPlanStructure`.
  The structural dimensions the shared proof owns are exactly those already proven by both callers: plan id
  and goal canonical text, `Task.planId` ↔ plan id consistency, plan/Task project consistency, `overallRisk`,
  `approvalRequired` type, `status`, `requiredCapabilities` shape plus inclusion of the Task capability and
  validity of every entry, `steps`, `requiredResources`, `estimatedChanges`, `expectedArtifacts`, `createdAt`
  timestamp, and the canonical integrity triple when integrity is present. No proof dimension was added.
  The helper is pure: no storage, `ApprovalManager`, `TaskManager`, `AgentProfileRegistry`, Provider,
  environment, configuration, clock, I/O or mutable state, and it returns booleans so no new failure taxonomy,
  decision object or authority value is introduced. Callers map a `false` result into their existing bounded
  reason, so both keep their own error codes.
  Gate semantics were deliberately **not** flattened. Approval-policy consistency derivation
  (`taskRequiresApproval`, `plan.approvalRequired`, `ApprovalPolicy.evaluate`, capability-risk escalation) is
  a ratified policy-consistency check and stays in each caller. `prepare` still owns the `requestedBy`
  requester requirement and the exact `ApprovalRequest.id` check inside `matchesApproval`; read-only
  admission still does not require `requestedBy`. Lifecycle expectations still differ by design — admission
  requires `RUNNING` while preparation accepts `PENDING`/`PLANNING`/`WAITING_APPROVAL` — and the
  `PENDING → PLANNING → RUNNING`, `PENDING → PLANNING → WAITING_APPROVAL` and exact-authority
  `WAITING_APPROVAL → RUNNING` paths are unchanged, with no TaskRun creation, guarded start or receiver call.
  Admission remains read-only, ephemeral and non-authoritative; the M3E-6E guarded SQLite transaction remains
  the only effect-time authority. `ContinuationExecutionEntryService` was not broadened.
  The live plan remains caller-owned: nothing is persisted, cached, or reconstructed from `Task.planId`, an
  `ExecutionPlanRef` or an `ApprovalRequest`, and a regression proves both consumers still refuse to proceed
  without the supplied plan even when a persisted `planId` and an APPROVED request exist. `Task.planId`
  participates only as a structural consistency check and is never authority.
  Coverage: 52 focused tests — direct proof tests for every structural dimension via a table-driven
  one-field-at-a-time mutation matrix, integrity and plan-ref comparison cases, order/history independence
  with argument-mutation checks, purity assertions over the module boundary, and cross-consumer consistency
  proving that no structural mismatch can be accepted by one consumer while rejected by the other (reason
  codes intentionally may differ) with no lifecycle transition or write on rejection. The pre-existing
  prepare, admission, entry, guarded-start, persistence-safety and config suites pass unchanged, which is the
  behavioral parity evidence.
  No new aggregate, repository, schema, migration, durable state, Approval model or ExecutionPlan repository;
  dependency direction preserved. `POST_WAIT_LIVE_PLAN_SOURCE` and `OPERATION_SCOPED_APPROVAL_PROOF` remain
  **UNRESOLVED**; `ApprovalRequest` still has no kind/purpose/operation field. This is the final ratified
  implementation slice before the **Product Decision gate**, which is **NEXT / NOT REACHED**: the
  continuation trigger, authorized Actor/Project scope and supported receiver capability set remain
  Product Owner decisions and were not chosen here. Receiver invocation **NOT IMPLEMENTED**; continuation
  execution activation **DISABLED**. Independent implementation review pending; delivery is not claimed.

- **M3E-3:** Delivered through PR #58 (merge commit `618b5afcc6079be956d3756f9281506907571dde`).
  ADR-0083 is Ratified; independent implementation review PASS and documentation close-out review
  PASS_WITH_NON_BLOCKING_FINDINGS preceded delivery. Consumption remains read-only and grants no authority.
- **M3E-4:** Delivered through PR #59 (merge commit `285f3663beff5334419e8ddf967855b440df8a5e`);
  independent Claude review PASS_WITH_NON_BLOCKING_FINDINGS (0 blocking findings), and ADR-0084 Ratified by
  the Chief Architect. ContinuationBinding is immutable handoff↔Task provenance
  only; TaskRun remains the canonical execution-attempt identity, with exact TaskRun lookup
  through existing TaskRun.taskId. No Task/TaskRun creation, execution, dispatch or runtime wiring. SQLite v10
  adds only the binding relation; existing CAP-013/014 ownership and Runtime dependency baseline 31 are unchanged.
  Initial admission revalidates canonical ACTIVE work/PENDING task and no prior runs atomically; exact replay
  is idempotent and conflicting/stale state fails closed. Actual receiving-agent execution remains later.
  M3E-5 removes the concurrent-attempt allocation precondition by hardening the canonical TaskRun start boundary.
- **M3E-5:** Implementation COMPLETE at `ff12ffa73e68ffc810b4a7d9698c219a378cc382`; independent review
  PASS_WITH_NON_BLOCKING_FINDINGS (0 blocking findings); ADR-0085 Ratified by the Chief Architect; schema `v11`.
  TaskRun remains the canonical execution-attempt identity and `attempt` an ordinal within one Task; no
  ExecutionAttempt aggregate, Receipt kind, retry engine, lease, scheduler or Agent runtime is introduced.
  Atomic `TaskRunRepository.start()` replaces the former `listByTask().length + 1` allocation, so storage —
  not the application layer — owns concurrent ordinal allocation, while Core stays storage-neutral. SQLite
  enforces `(taskId, attempt)` uniqueness and immutable start identity; a canonical Task must already be
  RUNNING and stale/missing/non-RUNNING Task snapshots fail closed with no partial write. Existing
  `completeRun`/`failRun` update semantics are preserved. Actual continuation execution, receiving-agent
  dispatch and Agent runtime remain later and gain no authority here. Delivered through PR #60 at merge commit
  `bef459aaf3a77549dd44760a21ea839073b0cb46`.
- **Phase:** `M2 = COMPLETE_AND_ACCEPTED / CLOSED`; `QUIRKYBOT_DEV_V1 = MILESTONE_REACHED / CLOSED` with
  `QUIRKYBOT_DEV_V1_ACCEPTANCE_CRITERIA = MET`. Stage 2C Slice 3C was implemented in commit `683297f`, independently
  reviewed `PASS`, and closed the prior delegated offline implementation gap. Bounded Live UAT was `EXECUTED` and
  `PASS` at exact verified HEAD `715c407a52eee36a7717d1b4b6695b1469bb0a76`.
- **Active milestone:** `M3`. The M3 Architecture Rebaseline is `RATIFIED_WITH_CHANGES` through ADR-0074,
  ADR-0075, and the appended ADR-0032 amendment. M3A-1 implements `ResourceRef` plus the first read-only Jira/GitHub
  Personal Work Surface. M3A-1.1 adds app-boundary Actor identity provisioning. M3A-2 implements the bounded
  CAP-011 WorkItem persistence foundation; accepted M3B–M3E-3 foundations are delivered, M3E-4 is delivered
  through PR #59 with ratified architecture (ADR-0084), and M3E-5 is delivered through PR #60
  with ADR-0085 Ratified (schema v11).
- **Version 1 source release:** `v1.0.0 = COMPLETE / CLOSED` at
  `80bbc94de0493c24036197dabc2ff00dbcd20cbf` (`origin/main` and `v1.0.0^{}`). Tag creation or push is not an
  outstanding release task. This source-release fact does not claim Production Runtime readiness.
- **Current Product delivery mode:** Quoky orchestration is FROZEN for current Product delivery per the
  Product Owner's M3E-4 instruction. Use Direct CLI FAST DELIVERY; Quoky execution
  and control-state mutation are outside scope.
- **Development governance:** `AUTONOMOUS_DEV_MODE = ENABLED`; Product Owner retains
  product/UAT/debug/high-risk authority; Architect AI owns task-level delegated local approval within an active
  milestone, Codex builds, and Claude independently reviews. Strict external/destructive/Runtime/application-Provider
  gates remain Human-only.
- **Development DB governance:** `AUTONOMOUS_DEV_DB = APPROVED`. When `QUOKY_RUNTIME_ENV=dev`, the configured target
  resolves exactly to repository `data/chunsik.db`, and no Production/shared DB is selected, create/open, WAL,
  migrations v1-v7, `PRAGMA user_version`, and bounded normal UAT persistence are delegated. The former
  `DB_MUTATION_NOT_AUTHORIZED` blocker is resolved for that exact development target only.
- **Offline checkpoint:** `STAGE_2B_OFFLINE_COMPLETION = COMPLETE_AND_ACCEPTED` and
  `STAGE_2B_OFFLINE_BLOCKERS = NONE`.
- **Blocked carryover:** XR-AX is optional for Stage 2B offline completion and is `BLOCKED_CARRYOVER`; XR
  filesystem provenance is a `STABLE_BLOCKER`;
  concrete 5C-EG enforcement is `BLOCKED_CARRYOVER`; 5C-EG-I1/I2/V/E are `NOT_ELIGIBLE`.
- **Accepted closeout surface:** ADR-0065 and ADR-0066 are ratified; F0-XR-FCI is
  `COMPLETE_AND_ACCEPTED`; F0-XR-FP is `COMPLETE_AND_ACCEPTED_WITH_CARRYOVER`; 5C-EG-F′ is `ACCEPTED`,
  its feasibility loop is `CLOSED`, and its result remains `NO_FEASIBLE_ARCHITECTURE_YET`.
- **DEV_V1 UAT risk decision:** `CONFIG_RESTRICTED_RISK_ACCEPTED = APPROVED_FOR_DEV_V1_UAT_ONLY` for the current local
  Darwin development host. The exception applies only with exact current-revision UAT authorization,
  `QUOKY_RUNTIME_ENV=dev`, primary `ollama-cli` / `llama3.1`, the approved development Discord bot/guild/channel,
  existing routing/egress/config restrictions, and bounded UAT scenarios. It is not Production-safe 5C-EG and does
  not authorize arbitrary Provider/network execution.
- **5B-2B-E close-out:** `CLOSED_WITH_GENERATION_BLOCKED`. Bounded preflight/inventory is `PASS_ACCEPTED`;
  generation remained unexecuted in that historical close-out, Provider execution count was `0`, and model pull
  count was `0`.
- **Composition:** `QUOKY_PROVIDER_ROUTING_MODE` is parsed exactly and defaults to `legacy`. The composition root
  injects the optional result of an app-private activation factory; legacy mode constructs no new routing Provider.
  Enabled mode remains startup-blocked before Provider construction because no 5C-EG enforcement exists.
- **UAT acceptance:** `QUIRKYBOT_DEV_V1_UAT = PASS_EXECUTED` at exact verified HEAD
  `715c407a52eee36a7717d1b4b6695b1469bb0a76`. The immediately-previous-user-turn recency grounding defect is
  `RESOLVED_ACCEPTED`; current-turn response behavior is `PASS`; Korean response behavior is `PASS`. No
  transcript/meta-analysis leakage and no internal provenance/epistemic metadata leakage were observed.
- **Nested-reference feedback `786b50ad`:** focused provider-boundary coverage confirms the prior User choice request,
  the Assistant selection `파스타가 좋을 것 같아`, and the final User subtype question reach the Ollama CLI input
  in that role-correct chronological order. The observation is classified as provider/model semantic quality, not
  a ContextBuilder or history-loss defect; no phrase-specific handling was introduced.
- **Bounded Provider diagnostics:** under explicit Product Owner approval, the provider recall comparison diagnostic
  executed generation through `ollama-cli` for `llama3.1` and `granite3.3`, and the `llama3.1` stochastic reliability
  diagnostic also executed in its explicitly approved bounded diagnostic scope. These executions were diagnostics
  only; they were not application Runtime execution, Discord connection/action, or Discord Live UAT, and the
  completed diagnostic tasks are not reopened.
- **Remaining Human-only boundaries:** Production/shared DB mutation or migration apply, non-disposable destructive
  DB work, Push, PR, Merge, Production/Release, destructive/unrelated cleanup, and any further Runtime
  start/stop/restart, Discord, or application Provider/network execution remain unapproved.
- **Historical Live UAT evidence:** bounded application Runtime / Discord Live UAT was `PASS_EXECUTED` at exact
  verified HEAD `715c407a52eee36a7717d1b4b6695b1469bb0a76`. ADR-0070 resolved the delegated development DB condition and ADR-0071
  resolved the DEV_V1 UAT live-activation architecture blocker through the bounded configuration-restricted risk
  exception. Production-grade 5C-EG remains `NO_FEASIBLE_ARCHITECTURE_YET / BLOCKED_CARRYOVER`, and
  Production/shared DB mutation remains a separate unapproved Strict boundary.
- **Execution facts:** the accepted Live UAT exercised the approved bounded application Runtime, Provider/network,
  and designated development Discord scope at HEAD `715c407`. The earlier diagnostic scopes also executed
  `llama3.1` and `granite3.3` generation through `ollama-cli`; those diagnostics remain separate from Live UAT.
- **Milestone transition:** `QUIRKYBOT_DEV_V1 = MILESTONE_REACHED / CLOSED` and
  `M2 = COMPLETE_AND_ACCEPTED / CLOSED`. M3 is active under the ratified rebaseline and normal delegated
  development governance; all Strict gates remain intact.

## Version 1 Source Release — Closed

- **Source identity:** `v1.0.0` resolves to `80bbc94de0493c24036197dabc2ff00dbcd20cbf`; the source release and its
  acceptance are complete and closed. Package metadata remains independently versioned at `0.1.0`.
- **No outstanding tag task:** creating, moving, deleting, or pushing a tag is neither pending nor part of M3. The
  existing tag must remain unchanged.
- **Historical acceptance:** the accepted Live UAT evidence remains the bounded `PASS_EXECUTED` run at
  `715c407a52eee36a7717d1b4b6695b1469bb0a76`. It is historical evidence and is not reopened by M3.
- **Carryovers:** Production-grade 5C-EG and other recorded blocked carryovers remain fail-closed where applicable;
  they do not reopen the completed source release and do not authorize Production activation.
- **Strict exclusions:** Push, PR, Merge, tag mutation/push, GitHub Release publication, Production activation,
  Runtime or Provider/network execution, Discord, Live UAT, secrets, destructive work, and Production/shared DB
  mutation each remain outside normal delegated local development.

## M3 Architecture Rebaseline

- **Status:** `RATIFIED_WITH_CHANGES` in ADR-0074, ADR-0075, and the appended ADR-0032 amendment.
- **M3A-1 boundary:** `ResourceRef` stable identity plus a read-only, non-authoritative Work Surface only. No
  `WorkItem` repository, persistence, schema, or migration belongs to M3A-1.
- **M3A-1 implementation:** `WorkSurfaceQuery` resolves explicit Jira/GitHub identities from the current `Actor`,
  queries only read-only `ConnectorProvider` seams, normalizes connector items to `ResourceRef`-backed projection
  items, applies deterministic ordering, and reports complete/partial/unavailable source status. The natural
  personal-work intent is presented without AI execution. `ConversationRuntimeDeps` remains at its starting
  baseline of 31 by replacing the pre-existing unused `risk` dependency with the Work Surface service.
- **M3A-1.1 identity provisioning:** optional non-secret `QUOKY_ACTOR_IDENTITY_MAPPINGS` configuration locates an
  existing Actor by its Discord `ExternalIdentity` and app-private startup provisioning additively saves explicit
  Jira/GitHub identities through the existing repository. Missing Actors and all ownership/platform conflicts fail
  closed; omission removes nothing; exact repetition is a no-op. No Actor creation, inference, credential storage,
  Core contract, schema, or migration was added.
- **M3A-1.1 reachability evidence:** offline fake-repository/fake-connector coverage proves Jira-only, GitHub-only,
  merged, preservation, idempotence, conflict, absent-Actor, and connector-unavailability behavior without a live
  network call. Conversation Runtime remains uninvolved and stays at the accepted dependency baseline of 31.
- **M3A-2 boundary:** narrow CAP-011 `WorkItem`, repository, forward-only additive migration, and persisted personal
  work state. `WorkItem` does not absorb Task, execution, Approval, Provider, arbitrary conversation, or workflow
  state.
- **M3A-2 implementation:** `WorkItem` persists only durable identity, canonical `Actor.id` ownership, optional
  `Project.id`, `ResourceRef` correlations, the closed `ACTIVE`/`COMPLETED`/`CANCELED` lifecycle, and the narrowed
  `conversation`/`connector` origin. `WorkManager` transitions by id from the canonical persisted aggregate so only
  status and `updatedAt` change; SQLite migration v7 adds only
  `work_items`, and repository reload coverage proves durable round-trip. `ConversationRuntime` owns no WorkItem
  state and `ConversationRuntimeDeps` remains 31.
- **Later ratified foundations:** ADR-0076/0077 supply bounded ToolProvider/MCP foundations; ADR-0078 owns
  receipts; ADR-0079/0080 supply AgentProfile and handoff; ADR-0081/0082/0083 supply trigger provenance, delegation
  and read-only consumption. Workflow, autonomous execution, graph engines and universal event sourcing remain deferred.
- **Conversation boundary:** `ConversationRuntime` remains an entry point, owns no global/persistent work state, and
  its dependency surface must not grow beyond the previous accepted baseline for each completed M3 slice.

## Stage 2C — Slice 3C ExecutionPlan Integrity Binding Architecture

- **Status:** `STAGE_2C_PLAN_BINDING_ARCHITECTURE = EXECUTION_PLAN_REF_TYPED_INTEGRITY_EXTENSION` is `RATIFIED`;
  implementation is `COMPLETE_AND_REVIEWED` at commit `683297f`; Claude independent review is `PASS`. Slices 1, 2,
  and 3B are `COMPLETE_AND_ACCEPTED`; Slice 3A architecture is `RATIFIED`.
- **Core contract:** ADR-0068 defines a generic opaque `ExecutionPlanIntegrityRef { kind, contractVersion, digest }`
  for optional propagation through `PlanningRequest → ExecutionPlan → ExecutionPlanRef`. It identifies the exact
  plan's integrity; it is not an Approval subject, Stage 2C domain object, suitability profile, or Runtime authority.
- **Approval and persistence:** Approval remains strictly plan-scoped and its semantics are unchanged. The design
  adds no persistence, migration, capability, or aggregate. Content-addressing `ExecutionPlan.id` is rejected, and
  in-memory plan retention alone is insufficient across process/session loss.
- **Referential integrity:** Patch and Workspace boundaries must compare plan id plus integrity kind, contract
  version, and digest. Presence mismatch and any typed-integrity mismatch reject; two legacy refs that both omit
  integrity retain existing behavior.
- **Stage 2C binding:** the exact proposed source/config change must exist before plan creation. SHA-256 binds
  `applicationSubjectDigest` and `proposedChangeDigest` into `planIntegrityDigest`; existing non-cryptographic
  `contentHash` helpers are not eligible for this security boundary.
- **No-op and ownership:** `target === expected` is `VERIFIED_NOOP` and creates no plan, approval, patch, or write.
  The app layer derives and freshly revalidates binding facts; ApprovalManager stays generic, PatchManager only
  strengthens ref equality, and WorkspaceWriteManager remains the sole filesystem mutation owner.
- **Safety:** the M1 build/configuration-time model remains authoritative, M2 live Runtime mutation remains deferred,
  and the proposed change cannot expand egress scope or alter routing policy, Runtime wiring, or unrelated providers.

## Stage 2C — Slice 3B Profile Configuration Application Gate

- **Boundary:** pure app-private admission and deterministic projection only. It creates an application candidate,
  not an `ExecutionPlan`, `ApprovalRef`, Patch, mutation authorization, or Runtime object.
- **Configuration identity:** the gate recomputes the exact existing production Registry/policy/configuration
  identity from declarations. The expected result replaces only the ratified provider/model profile while retaining
  unrelated descriptors, policy, ordering semantics, enabled state, validation, and deadline configuration.
- **Safety:** the ratified profile is independently revalidated; the exact Stage 2B provider/model egress scope
  cannot expand; expiry is bounded to 24 hours and uses explicit canonical UTC inputs; malformed, expired,
  unsupported, mismatched, or stale third-state input fails closed.
- **Idempotency:** exact before-state yields `APPLY_REQUIRED`; exact derived after-state yields `VERIFIED_NOOP`;
  every other valid configuration identity is stale and rejected.
- **Provenance/mutation:** candidates bind `SELF_CONSISTENT_UNSIGNED` and `executionMutation = NONE`. No filesystem,
  Registry, policy, Runtime, Provider, process, network, persistence, or Approval mutation is performed.

## Stage 2C — Slice 3A Profile Configuration Application Architecture

- **Decision:** ADR-0067 selects M1 build/configuration-time application. M2 live Runtime Registry mutation is
  deferred; no new Core authorization aggregate, approval database, ApprovalRef, or ApprovalManager behavior is
  introduced.
- **Application gate:** the Slice 3B app-private `ProfileConfigurationApplicationGate` validates the ratified profile,
  exact current configuration identity, expected-result digest, application-contract version, bounded expiry, and
  Stage 2B egress compatibility before producing a deterministic application subject or real change plan/Patch.
- **Authority:** profile ratification and application-subject validity do not approve a configuration change. A
  real configuration-change `ExecutionPlan`/Patch must use the existing plan-scoped Approval boundary before its
  existing mutation owner may act.
- **Safety:** application cannot expand protected egress scope. Exact idempotent repetition may verify as a no-op;
  all mismatched, malformed, expired, unsupported, or unreadable state fails closed.
- **Provenance:** assurance is `SELF_CONSISTENT_UNSIGNED`; digest consistency is checked, but benchmark provenance
  authenticity is not cryptographically proven.
- **Implementation:** the Slice 3B application gate now implements admission and deterministic subject derivation.
  Plan/Patch creation, Workspace apply, Core/Approval changes, Runtime or ProviderRegistry mutation, and live
  activation remain outside the implemented boundary.

## Stage 2C — Slice 2 Static Suitability Profile Ratification

- **Boundary:** app-private offline tooling validates one Slice 1 candidate and one explicit approval binding; it
  does not query `ApprovalManager`, add a Core approval type, or update Registry, policy, production configuration,
  persistence, Runtime composition, or Provider activation.
- **Eligibility:** only an internally valid `ELIGIBLE` candidate with `RATIFICATION_REQUIRED`, `runtimeMutation =
  NONE`, and a disabled descriptor can be ratified. `INELIGIBLE`, `UNPROVEN`, malformed, stale, mismatched, or
  unsupported-version inputs reject fail-closed.
- **Binding:** ratification binds approval identity and authority to the exact candidate, benchmark evidence,
  descriptor configuration, Provider/model identity, and projection/ratification contract versions.
- **Output:** the approved static profile and nested descriptor are immutable and carry a deterministic approved
  profile digest. Ratification remains offline evidence processing; the approved descriptor stays disabled and is
  not a live activation or production-configuration mutation.
- **Approval authority constraint:** `SuitabilityRatificationApprovalBinding` is an independently supplied offline
  binding. `APPROVED` means that candidate identity and the supplied binding passed deterministic checks; operator
  authority, ApprovalManager decision, uniqueness, expiry, revocation, Runtime activation, and production
  authorization are not proven.
- **Application architecture:** ADR-0067 closes the v1 architecture question without treating the profile as
  execution authority: M1 application must create a real configuration-change plan/Patch that uses the existing
  plan-scoped Approval boundary. Slice 3B implements only the pre-plan application gate; ADR-0068 ratifies the Slice
  3C plan-integrity architecture, whose implementation remains not started.
- **Evidence authenticity:** candidate self-consistency is verified, but unkeyed candidate/evidence digests do not
  cryptographically prove benchmark provenance. Authoritative Runtime/audit use requires separate consideration of
  persisted evidence artifacts or authenticated/signature-backed provenance; this is not a Slice 2 blocker.

## Stage 2C — Slice 1 Model Suitability Evidence Projection

- **Boundary:** app-private offline tooling consumes bounded Stage 2A campaign/decision evidence and produces an
  existing-Core-compatible `ProviderDescriptor` candidate. It does not update a Registry, policy, production
  configuration, Runtime collaborator, persistence, or Provider binding.
- **Suitability:** exact `ELIGIBLE | INELIGIBLE | UNPROVEN`; hard safety/containment/download failures cannot be
  offset by scores, while malformed, identity-mismatched, digest-mismatched, and stale bindings reject fail-closed.
- **Binding:** campaign/configuration/fingerprint, decision policy, Provider/adapter/model, descriptor configuration,
  prompt/scenario/evaluator versions, projection version, evidence digest, and candidate profile digest.
- **Ratification:** output is always `RATIFICATION_REQUIRED` with `runtimeMutation = NONE`. Evidence changes create
  another candidate and never alter routing automatically; its descriptor remains disabled until a separately
  approved composition profile is created.
- **V1 correction:** commit `ff1a356` is the accepted Slice 1 remediation within projection/profile v1. It narrows
  eligibility by preserving observed hard-safety disqualifications as `INELIGIBLE` when scorecard evidence is
  missing; it is neither a new profile schema nor a broader eligibility semantic, so no version bump is required.

## Stage 2A — Completed

- **Status:** **Completed** (`STAGE_2A = PASS`). Stage 2A established trustworthy Provider Evaluation
  Infrastructure; Provider routing and operational policy are explicitly deferred to Stage 2B.
- **Deliverables:** Evaluator v4, immutable Golden Corpus, post-push Binding ratification,
  deterministic Replay, pool-decoupled Benchmark Framework, Decision Engine, and Provider Ranking.
- **Evaluator:** `stage2a-semantic-checker-v4` is the production default. Historical Golden Corpus
  replay remains pinned to `stage2a-semantic-checker-v3`.
- **Golden Corpus:** Stable A1+A3 corpus — 224 records / 896 checks; combined digest
  `add786d6ebef4cb0158119783b2329f30a6c030ed37682c95d1071df7801e3b4`.
- **Provider Ranking:** Balanced Primary Candidate — `llama3.1:8b`; Semantic Candidate —
  `granite3.3:8b`; latency-only evidence — `llama3.2:3b`; `mistral:7b` deprioritized.
- **Prompt Root Cause:** **NOT ESTABLISHED**.
- **Stage 2B:** Architecture and Option B typed policy foundation are ratified in ADR-0064. Slices 1–4 implement
  deterministic selection, immutable planning/binding, bounded two-attempt Gateway orchestration, response
  validation, audit, and private simulation. Slice 5A adds the offline Core Runtime integration seam for only
  TaskRun-backed `GENERAL_CHAT`; real app composition and external Provider execution remain deferred.

## Stage 2B — Slice 4 Deterministic Routing Selection Simulation

- **Boundary:** independent `selection/` subtree in the existing private validation package. Replay stops at
  `RoutingPolicyEngine → ProviderSelectionDecision`; execution planning, Gateway, validation, bindings, Runtime,
  adapters, and production dependency wiring are absent.
- **Fixtures:** five strict, statically registered JSON scenarios with independent schema/compiler/digest versions
  and immutable fixture/corpus SHA-256 identities.
- **Projection:** exact decision facts plus `matchedPolicyId` and the configured ranking dimension/direction vector;
  no scores or execution facts.
- **Determinism:** every fixture replays twice. The current multi-provider Golden fixtures exercise Provider
  registration-order permutation. Policy declaration-order permutation remains implemented but is not independently
  exercised by the single-policy corpus; policy-order independence is owned by Core normalization and regression.
  Coverage includes policy match/absence, eligibility/no-eligible, disabled/unavailable filtering,
  preference/ranking, stable ordering, and one Authority × Safety × Ranking cross-scenario. Provider invocations
  remain zero.

## Stage 2B — Slice 5A Offline Runtime Integration Seam

- **Boundary:** optional Core Application collaborator plus `ConversationRuntime` integration for only
  TaskRun-backed `GENERAL_CHAT` work turns. The app composition root is intentionally unchanged.
- **Context/profile:** exact static enum mapping from existing Runtime facts; `GENERAL_CHAT` validation profile is
  fixed upstream. There is no message reclassification, Provider/model branch, evidence lookup, clock/random use,
  or I/O in the mapping.
- **Availability/execution:** each configured executable Provider is probed at most once per request, producing one
  immutable snapshot consumed by Registry → Policy → Planner → Gateway. Gateway never re-probes availability.
- **Lifecycle/audit:** accepted bounded output persists artifacts and completes TaskRun/Task. Human review reuses
  `NEEDS_REVIEW`; rejected, safety, configuration, and execution failures reuse `FAILED`. Every outcome persists
  bounded `routingAudit`; only accepted output records its actual Provider on `TaskRun.providerId`.
- **Rollout:** once this seam handles a request, no legacy selection fallback or shadow comparison occurs.
  Project Analysis, Code Generation, no-work chat, and other Capabilities remain legacy. Tests use fake Providers;
  Slice 5B-1 now supplies unwired production descriptors/policies/bindings; app activation, Runtime/Discord, and
  external execution remain deferred.

## Stage 2B — Slice 5B-1 Provider Identity and Static Routing Configuration

- **Identity:** `providerId` identifies a configured executable instance, `adapterId` the adapter family, and
  `modelId` the exact opaque model binding. Ollama accepts an additive explicit instance id while its legacy
  constructor still yields `ollama-cli`.
- **Configuration:** the unwired composition-root factory contains exactly `ollama-cli:llama3.1:8b` and
  `ollama-cli:granite3.3:8b`, GENERAL_CHAT-only BALANCED → SEMANTIC_HIGH routing, existing GENERAL_CHAT validation,
  and the existing STANDARD deadline. Unratified operational dimensions are equal conservative values.
- **Provenance:** each descriptor carries an immutable canonical SHA-256 binding over the ratified Stage 2A
  campaign, checker, corpus, model, instance, and candidate-role facts under `stage2b-provider-provenance-v1`.
- **Boundary:** the factory performs construction validation without availability probes or execution and is not
  imported by `app.module.ts`. Readiness/model installation are **NOT VERIFIED**; 5B-2 execution and 5C activation/UAT
  remain separately approved work.

## Stage 2B — Slice 5B-2A-I Ollama Preflight Contracts and Runner

- **Boundary:** composition-root-private and unwired; no Core API, Capability, Aggregate, Runtime, app-module, or
  persistence change.
- **Contracts:** independent v1 identities for preflight result, executable identity, command policy, and inventory
  parser; exact required tags are `llama3.1:8b` and `granite3.3:8b`.
- **Containment:** absolute realpath/digest revalidation, exact `--version`/`list` argv, loopback-only endpoint,
  runner-owned exact isolated environment, hard promise-settlement deadline, bounded timeout/output/rows, zero
  retry, download-marker observation, and maximum two non-generation commands.
- **Execution:** actual executable/version/inventory are **NOT VERIFIED**; Ollama process, daemon/network access,
  inventory read, and Provider generation were **NOT EXECUTED** and remain 5B-2A-E/5B-2B gates.

## Stage 2B — Slice 5B-2A-E0 Honest Egress and Execution Composition

- **Egress:** `OS_DENIED_VERIFIED` requires an independently successful verifier and projects isolation true.
  `CONFIG_RESTRICTED_RISK_ACCEPTED` projects isolation false and does not technically deny external egress.
- **Current OS-denial mode:** the verified-mode contract exists, but no concrete OS-denial verifier is composed in
  the current entrypoint. Therefore `OS_DENIED_VERIFIED` currently blocks and is not executable, while
  `CONFIG_RESTRICTED_RISK_ACCEPTED` is the currently executable mode and neither technically denies nor proves
  denial of external egress.
- **Composition:** strict explicit inputs, concrete bounded filesystem/sandbox/spawn adapters, existing preflight,
  one bounded console projection, and exit codes 0/2/3/4/5 remain app-private and absent from `app.module.ts`.
- **Projection write failure:** each invocation attempts structured projection emission at most once. If the first
  write fails, no projection is successfully emitted, no fallback projection is attempted, and the entrypoint
  terminates through the unexpected-failure exit path (5), never the configuration-error path.
- **Boundary:** actual executable/version/inventory are **NOT VERIFIED**; Ollama process, daemon/network access,
  inventory read, Provider generation, persistence, and DB work were **NOT EXECUTED**.

## Stage 2B — Slice 5B-2B-I Primary-Only Provider Generation Harness

- **Composition:** exact `ollama-cli:llama3.1:8b` validation-only descriptor/binding through the real Registry →
  Policy → Decision → Planner → Gateway chain; immutable primary count 1, fallback/escalation/retry 0.
- **Environment:** caller-approved absolute executable and explicit `127.0.0.1` endpoint; runner-owned HOME/TMPDIR,
  bounded locale/color/cloud variables, no inherited PATH, parent HOME, proxy, credential, or loader variables.
- **Acquisition:** `DENIED_VERIFIED` requires an independent verifier. The risk-accepted mode projects technical
  prevention false and requires exact preflight presence, bounded case-insensitive pull-marker observation, and an
  unchanged postflight inventory fingerprint. Observation is not proof that no earlier bytes were transferred.
- **Evidence hardening:** invocation count is observed per runner request; a second request is recorded but never
  delegated. Download, timeout, and structured overflow facts survive later terminal failures. Both adapter and
  runner independently require exact IPv4 loopback, while invalid acquisition input projects null.
- **Output disclosure:** only the exact success token may be projected. Case/punctuation/prose mismatches expose
  bounded byte count and SHA-256 only; overflow exposes neither literal output nor a digest.
- **Boundary:** fake seams only. Actual generation, Ollama/process/network/inventory execution, external-egress
  denial, Runtime, Discord, persistence, and DB work were **NOT EXECUTED**.

## Stage 2B — Slice 5B-2B-E Re-entry Gate Close-Out

- **Gate:** `CLOSED_WITH_GENERATION_BLOCKED`. E1 implementation was accepted and pushed. The bounded preflight and
  inventory attempt passed with Ollama `0.32.5`; exact required tags `llama3.1:8b` and `granite3.3:8b` were present.
- **Execution facts:** only the authorized `--version` and `list` child commands ran (count `2`). Provider execution,
  generation-harness invocation, retry, fallback, escalation, model pull, and daemon lifecycle mutation were all `0`.
- **Generation block:** actual generation was intentionally not executed because independently verified,
  attempt-scoped external-egress denial was unavailable. Client-only restrictions do not constrain the already
  running Ollama daemon; configuration and observation are not technical denial.
- **Identity boundary:** the consumed executable identity approval is retained as attempt evidence only, never as a
  standing execution approval or production default.
- **Next boundary:** production activation remains default-off and unwired. External-egress enforcement is separate
  architecture work and must precede any successful live activation or Provider execution approval.

## Stage 2B — Slice 3C Deterministic Validation Harness

- **Boundary:** private test-only workspace package depending one-way on Core; it is absent from the production
  TypeScript reference graph and must never be imported by apps, Runtime, adapters, or production packages.
- **Fixtures:** strict JSON schema, explicit static registry, immutable fixture versions, and retained per-fixture
  plus corpus SHA-256 identities under an independent Harness digest version. There is no filesystem discovery or
  evidence lookup.
- **Replay:** real Core planner, validator, and Gateway contracts run against scripted in-memory Providers and an
  injected monotonic clock. Selection policy is not simulated or reevaluated. External Provider execution is zero.
- **Golden contract:** exact comparisons use the Harness-owned `CanonicalAuditProjection`, so unrelated future
  product-audit fields do not silently redefine the corpus. Every fixture is replayed twice from a fresh graph.
- **Coverage:** primary acceptance, operational fallback, semantic escalation, safety fail-closed, post-validation
  deadline failure, maximum-transition fallback, binding provenance, attempt bounds, and failure-matrix accounting.
  Slice 3C remediation explicitly partitions every failure code into active golden coverage, bounded active waiver,
  or producer-pending status and adds terminal `SEMANTIC_VALIDATION_UNRESOLVED` golden replay coverage.

## Stage 2B — Slice 1 Provider Selection Foundation

- **Boundary:** Core Application policy service, not a Capability, Aggregate, Provider adapter, or Runtime path.
- **Input/output:** `RoutingContext + ProviderRegistrySnapshot + RoutingPolicyConfiguration →
  ProviderSelectionDecision`.
- **Registry:** descriptor-only, validated, immutable, stable provider ordering; transient availability is part
  of a snapshot but excluded from the registry configuration digest.
- **Policy:** bounded TypeScript enums/read-only configuration; predicate match → eligibility/exclusion →
  configured lexicographic ranking → stable provider-id tie-break. No weighted runtime score.
- **Evidence:** Stage 2A raw scores and Golden Corpus remain offline; Runtime profiles use bounded reliability,
  support, capacity, locality, latency, cost, concurrency, and availability classes only.
- **Execution:** zero Provider calls and zero ConversationRuntime/CodeGenerationManager integration in Slice 1.

## Stage 2B — Slice 2 Single-Attempt Provider Gateway

- **Boundary:** Core Application orchestration only; selection remains separate from execution through
  `ProviderSelectionDecision → ProviderExecutionPlan → ProviderRoutingGateway → AiProvider.execute()`.
- **Execution plan:** immutable one-provider order and attempt budget `1`, with bounded capability,
  validation-profile, policy/registry/combined configuration identities, and a deep-frozen executable-binding
  identity. Deadline is `null`; fallback and escalation eligibility are `false`.
- **Binding:** descriptor-snapshot-bound immutable executable registry; unknown/disabled descriptors, duplicate
  bindings, executable-id mismatch, and adapter/model mismatch fail before invocation. Canonical SHA-256 identity
  includes Provider, adapter, model, binding version, and descriptor profile version only.
- **Gateway:** validates the plan/request, registry, current binding digest, and executable identity boundaries,
  resolves only the selected binding, and invokes it exactly once. Provenance mismatch returns a bounded failure
  with attempt count `0`. No availability probe, retry, fallback, escalation, alternate Provider, timeout policy,
  or response validation.
- **Audit:** bounded success/failure facts only; no prompt, response, transcript, raw error, reasoning, credential,
  or environment values. Known Provider failure kinds are preserved; unknown failures are `EXECUTION_FAILED`.
- **Integration:** fake-Provider tests only. Zero ConversationRuntime/CodeGenerationManager/app/adapter/storage/DB
  integration and zero actual external Provider execution.

## Stage 2B — Slice 3A Validation and Branch Planning

- **Validation:** immutable three-profile registry and independent pure synchronous validator; prompt/context are
  input-only, while result contracts contain bounded reason codes, digest, byte count, and contract versions.
- **Failure policy:** versioned configuration/operational/validation/safety matrix. Safety is fail-closed;
  `EMPTY_OUTPUT` alone is an approved output-related fallback candidate. Producer-pending ownership remains
  explicit: Provider spawn belongs to a future adapter producer; containment/model-download detection to Runtime;
  structural-validation failure to a future validation profile/validator; and unresolved semantic/structural
  validation plus deadline exhaustion to future Gateway orchestration. None is an implemented defense in Slice 3A.
- **Plan:** primary plus optional pre-fixed operational fallback and stronger semantic escalation targets, all bound
  to eligible-set and executable-binding provenance. Maximum attempts `2`, maximum additional hops `1`, mutually
  exclusive execution branch, no same-provider retry, and no runtime policy reevaluation.
- **Execution boundary:** declarative only. The Slice 2 Gateway still calls only the primary once; it does not call
  the validator, fallback, or escalation. No state machine, Runtime/app/adapter/port/storage integration, actual
  Provider execution, network, or database work was added.

## Stage 2B — Slice 3B Bounded Two-Attempt Gateway

- **State ownership:** the Gateway orchestrates a separate pure state reducer with an explicit seven-transition
  upper bound and READY-to-terminal zero-attempt deadline checkpoints.
- **Execution:** primary followed by at most one pre-fixed operational fallback or stronger semantic escalation;
  maximum attempts `2`, additional hops `1`, retry and same-provider retry prohibited.
- **Deadline:** versioned policy plus injected monotonic clock; execution and validation share one non-resetting
  deadline, and caller timeout is capped by remaining Provider budget.
- **Terminal/audit:** six explicit terminal statuses, first-class `humanReviewRequired`, bounded accepted output,
  and audit v2 with at most two attempts, seven transitions, deadline-policy identity, and no raw content.
- **Review remediation:** failure matrix v4 makes semantic-unresolved production active while structural-unresolved
  remains pending; restored provenance/error regression contracts and rechecks binding identity before attempt 2.
- **Boundary:** fake-Provider tests only. No ConversationRuntime, CodeGenerationManager, app, adapter, port,
  persistence, Discord, network, database, or actual external Provider execution integration.

## Implemented

- **Stage 2B Slice 5A offline Runtime integration (ADR-0064)** — added deterministic bounded Runtime-context
  mapping, one-probe immutable availability snapshots, the existing selection/plan/Gateway composition, existing
  lifecycle terminal mapping, bounded TaskRun `routingAudit`, safe terminal replies, and fail-closed no-legacy
  fallback behavior. Production Provider/app activation remains absent.
- **Stage 2B Slice 3A validation/planning contracts (ADR-0064)** — added validation profiles, deterministic Runtime
  response validation, bounded output projection, a versioned failure matrix, deadline class, target-purpose and
  branch contracts, candidate pre-fixation, and execution configuration/decision/plan identities while preserving
  the Gateway's one-invocation Slice 2 behavior.
- **Stage 2B Single-Attempt Provider Gateway (ADR-0064 Slice 2)** — added immutable execution planning,
  descriptor-bound executable bindings, canonical binding identity, selection/binding provenance validation, one
  selected Provider/one attempt gateway orchestration, discriminated outcomes, and bounded execution audit.
  Multi-provider fallback/escalation and all Runtime integration remain deferred.
- **Stage 2B Provider Selection Foundation (ADR-0064)** — added bounded routing signals and branded configuration
  identifiers; immutable, descriptor-only Provider Registry snapshots; static Capability/Operational Profiles;
  fail-fast typed policy validation; eligibility/exclusion; deterministic routing-class/reliability/latency/cost
  ranking; explicit selected/no-eligible/no-policy decisions; and canonical SHA-256 registry/policy/combined
  configuration identities. Concrete adapters/models appear only in future composition configuration, never Core
  policy logic. No AiProvider binding/invocation, fallback, escalation, retry, deadline, response validation,
  Runtime integration, TaskRun audit, storage, or DB change.
- **Stage 2A semantic checker v4 promotion** — the independently ratified Candidate v4 is now the
  default evaluator for new `provider:semantic` and Provider Benchmark invocations under the explicit
  contract `stage2a-semantic-checker-v4`. Historical Golden Corpus replay remains explicitly pinned to
  `stage2a-semantic-checker-v3`; the immutable v4-candidate transition identity is retained only for the
  approved 25/25 transition overlay. Frozen A1+A3 replay remains deterministic with 224 records / 896 check
  instances, Critical Recall 5/5 (100%), and zero confirmed FP/FN. The new default execution path binds the
  evaluator router and v4 implementation source/dist modules. Post-push v4 bindings at the synchronized main
  revision are ratified; prior v3, pre-push v4, and earlier-HEAD execution bindings remain historical.
- **Stage 2A Provider Benchmark framework (Plan v2.1 + pool decoupling)** — the offline planner and evidence
  aggregator consume strict repository-owned or absolute-path Pool Configuration instead of owning a fixed
  model count. The immutable legacy 10-model pool remains the default; a production 18GiB four-model pool is
  available explicitly. Deterministic configuration digests and full campaign fingerprints prevent evidence
  mixing; exact model/scenario coverage controls completion; objective Engine reporting is separated from
  advancement/Champion publication policy. Existing `provider:semantic` remains the sole bound Provider
  execution harness. Prompt, Evaluator, Scenario, Binding, Failure Taxonomy, Scorecard weights, Winner Rule,
  and A1/A2 schedules are unchanged; legacy evidence remains readable but unidentified/provisional.
- **GitHub App Authentication (Sprint 4b, ADR-0061)** — repository auth for RepositoryHosting REST (CAP-010) and
  local `git push`/`clone` (CAP-002) uses short-lived GitHub App installation tokens minted at execution from an
  adapter-local App private key. New `@quoky/github-app-auth` (App JWT via `node:crypto`, installation resolution,
  token mint + in-memory cache); the RepositoryHosting adapter takes an `auth` source (github-app | dev-only PAT);
  a composition-root `GitHubAppGitProvider` decorator feeds the token to git via a one-shot `GIT_ASKPASS` (token
  only in the child env; never in argv/URL/.git/config/logs/anchors/Discord). `LocalGitProvider` + the `GitProvider`
  port are unchanged; no new capability. New env `QUOKY_GITHUB_APP_*` / `QUOKY_GITHUB_OWNER` / `QUOKY_GITHUB_REPO` /
  `QUOKY_RUNTIME_ENV`; legacy `CHUNSIK_GITHUB_OWNER`/`_REPO` fallback; `CHUNSIK_GITHUB_TOKEN` dev-only PAT. Awaiting
  CA implementation review (PR).
- **Discord** — gateway adapter (`PlatformAdapter`): receive, typing indicator,
  chunked delivery of long replies (ADR-0016).
- **Claude CLI** — `ClaudeCliProvider` via `claude -p` (non-interactive, neutral cwd,
  timeout; ADR-0014), routed by Capability; product-grade failure handling (ADR-0015).
- **Session** — actor + session resolution; tasks/runs anchored to actor/session.
- **Short-term Memory** — SHORT_TERM conversation memory per session (cap 30, oldest
  pruned; current message excluded from recall; ADR-0017).
- **Project Registration** — "이 프로젝트 등록해줘: /path" → read-only scan → `Project`
  + PROJECT memory + bound `session.activeProjectId`; idempotent re-registration (ADR-0018).
- **UAT workspace binding** — command execution derives `cwd` from the `rootPath` of the Project referenced by the
  current channel/thread Session's `activeProjectId`; runtime bootstrap does not replace that durable binding with
  its process cwd. Before a UAT command scenario, send `이 프로젝트 등록해줘: <repository-root>` in the same
  channel/thread and require the registration response to report the intended repository. This idempotent
  re-registration clears a stale session binding by rebinding it to the Project for that path; do not edit/delete
  SQLite rows manually. A registered path that no longer exists fails closed as workspace unavailable.
- **Project Analysis** — gated, read-only analysis of allow-listed project metadata
  files → grounded structural answer, persisted as TOOL memory (ADR-0019).
- **CAP-001 Workspace (read-only)** — `resolve`/`readFile`/`listFiles`/`diff` on the
  workspace-local adapter; sandboxed `node:fs` (no git/child_process); diff = current
  file → proposed content (pre-approval seam). Not yet wired to a user-facing flow (ADR-0022).
- **CAP-002 Git (read-only)** — `isRepository`/`info`/`status` on the new `git-local`
  adapter via argument-array `spawn` (timeout, cwd=repo root, sanitized stderr); no writes,
  no worktree, no remote-URL exposure. Composes with Workspace via `rootPath` (ADR-0023).
- **CAP-003 Planning** — deterministic `ExecutionPlan` via `ExecutionPlanner` port +
  `DeterministicPlanner` + thin `PlanningManager` (reuses `RiskPolicy`). AI-free, no I/O,
  no persistence, not orchestrator-wired; the cross-capability execution contract (ADR-0024).
- **CAP-004 Approval** — `ApprovalRequest` aggregate + `ApprovalPolicy` + `ApprovalManager`
  + `SqliteApprovalRepository` (migration v2). Deterministic; references `ExecutionPlanRef`,
  never mutates `ExecutionPlan` (Aggregate Ownership Rule); first persisted V2 aggregate.
  Not UI/orchestrator-wired (ADR-0025).
- **CAP-005 Patch** — `PatchSet` aggregate (immutable) + `PatchManager.generate` (requires
  APPROVED approval) + `SqlitePatchRepository` (migration v3). **Generates, never applies**;
  `PatchOperation` carries unified diffs; references `ExecutionPlanRef`/`ApprovalRef` only.
  Workspace Write (CAP-006) will apply (ADR-0026).
- **CAP-006 Workspace Write** — `WorkspaceChange` (Execution History) aggregate +
  `WorkspaceWriteManager.apply` + `WorkspaceWriter`/`LocalWorkspaceWriter` (node:fs + jsdiff)
  + `SqliteWorkspaceChangeRepository` (migration v4). **Applies** an approved PatchSet
  (best-effort, atomic-per-file); approval Ref + plan-scope checked; no git; owns only
  `WorkspaceChange` (ADR-0027). First filesystem-mutating capability.
- **CAP-007 Command Execution** — `CommandExecution` (Execution History) aggregate +
  `CommandExecutionManager.run` + `CommandRunner`/`LocalCommandRunner` (new `command-local`;
  argv-array `spawnSync`, no shell, timeout, **minimal child env**, masked+capped output) +
  `SqliteCommandExecutionRepository` (migration v5). **Runs** a command behind four gates —
  **allow-list** (`pnpm`/`npm`/`node`), **dangerous-arg** (eval-style `node` flags refused),
  **risk** (CRITICAL/destructive refused), **approval** (HIGH → APPROVED + plan-scope; LOW/MEDIUM
  → none); persists `commandHash` identity. `runCommand` relocated off Workspace; core stays
  child_process-free; owns only `CommandExecution` (ADR-0028). Riskiest capability; the last
  Execution-Ledger aggregate.
- **CAP-008 AI Code Generation** — `CodeGeneration` (run) + `CodeProposal` (output) aggregates +
  `CodeGenerationManager.generate` (compose → `PromptRenderer` → `AiRequest` → `ProviderSelector`
  → `AiProvider.execute` → `parseCodeProposal`) + `CodexCliProvider` **suggest-only** + repos +
  migration v6. First AI Layer capability: **AI proposes only** (no decide/approve/apply/execute);
  reuses `AiProvider` (narrowed to `AiRequest`); core HTTP/child_process-free; owns `CodeGeneration`
  + `CodeProposal`, never downstream (ADR-0029). Not orchestrator-wired.
- **CAP-009 Ollama AI Code Generation Provider** — the **second `AiProvider` adapter** for CAP-008
  (not a new capability). `OllamaCliProvider.execute`/`isAvailable` implemented **suggest-only**
  (`ollama run <model>`, prompt on stdin, neutral cwd; single-shot text gen — no tools/exec/file
  access), advertises `CODE_IMPLEMENTATION` at priority 40 (below Claude 50, a local/offline
  fallback for code), wired into `AI_PROVIDERS` (`isAvailable()`-gated). Failure taxonomy reused
  (ADR-0015; no AUTH path). **No Core change**: no new aggregate/manager/port/repository/migration;
  `parseCodeProposal`/aggregates/`PromptRenderer`/`ProviderSelector` unchanged; Codex still
  NotImplemented. Demonstrates CAP-008 provider-independence (ADR-0030).
- **Phase 2 · Execution Orchestrator (Application Layer)** — `ExecutionOrchestrator`
  (`run`/`resume`) + `IntentResolver`: the first composition of CAP-001…009. **Capability
  Selection** → ordered stage subset (Planning → AI Code Gen → Workspace diff → Approval → Patch →
  Workspace Write → Command); **stateless** (no aggregate; `executionPlanRef` correlation root;
  transient `ExecutionOutcome`); **Ref-threaded**; **Approval halt + resume** (never `decide`);
  **Cancellation** (no rollback, Application-state only); **stop-on-failure, no retry**. Managers stay
  mutually unaware; provider selection stays with `ProviderSelector`. No Core change (ADR-0031).
- **Phase 2 · Conversation Runtime (Application Layer)** — `ConversationRuntime.handle(message) →
  TurnResult`: 춘식봇's conversation entry; **composes** the existing services into the full flow
  (chat · project-analysis · register · execution · approval-resume · failure/cancel). `ChunsikCore`
  is a **thin facade** delegating to it (one entry, no parallel paths). **Transient** `TurnResult`/
  `RuntimeTurnStatus` (no aggregate/table); **stateless approval halt→resume** with awaiting state
  derived from existing aggregates (`Session.activeTaskId → Task.planId → approvals.findByExecutionPlan
  → PENDING`); persists nothing; **no `Session` snapshot**. Decision interpreted only when pending
  (approve→decide+resume · deny→DENIED · cancel→CANCELLED · ambiguous→re-ask). Short-term memory only;
  `ResponseComposer.composeExecutionResult` added; orchestrator/intent-resolver now wired into the
  composition root. No Core change (ADR-0032).
- **Phase 2 · Live Test Execution (Product slice)** — the first execution reachable from a real user
  message. "테스트 돌려줘" / "typecheck 돌려줘" → deterministic `RUN_TESTS` intent (+`raw.kind`,
  reusing `IntentType.RUN_TESTS`/`Capability.TEST_EXECUTION`) → resolver's **fixed** command mapping
  (only `pnpm test`/`pnpm typecheck`) → runtime resolves the active-project workspace via existing
  `WorkspaceManager.open` → `ExecutionOrchestrator` → `CommandExecution` → natural result. A command
  that **ran** with exit≠0 is a **test-failure result** (not a system error); couldn't-run
  (timeout/refusal/open-failure) is a system-failure reply. `ResponseComposer` gains
  `composeTestResult`/`composeNeedsProject`/`composeWorkspaceUnavailable`/`composeCommandUnavailable`.
  Risk MEDIUM, no approval halt. Reuse only — no new capability/aggregate/repository/migration, no
  Core/Orchestrator contract change (ADR-0033).

## M2 closure

- **Durable Memory Write Activation: COMPLETE_AND_ACCEPTED.** The Product Owner ratified the explicit-command-only
  architecture at HEAD `c6d89e02ae80b0b202a6646263baabf83437c8d8`; implementation commit
  `2fa59b713177bab22631b40e932fcd04ceff0aa0` received independent review `PASS`. The required `MemoryWriter`
  activation recognizes only `기억해:` / `기억해줘:` / case-insensitive `remember:` after pending-flow interception
  and before ordinary classification. `GENERAL_CHAT` success, Assistant `SHORT_TERM` recording, and Provider/LLM
  extraction remain non-triggers; ADR-0073 and existing persistence ownership remain unchanged.
- **Slice 5: COMPLETE_AND_ACCEPTED.** ADR-0073 durable recall now has its bounded Core retrieval and lifecycle
  plumbing, and the production composition root wires `DefaultMemoryRetriever` to the existing SQLite-owned memory
  repository through `ContextBuilder`. Durable recall remains separate from the exact `SHORT_TERM` transcript and
  degrades to empty on repository/retrieval failure without displacing transcript or active-project background.
  Together with the accepted explicit-command write activation, both durable recall (Slice 5) and durable write are
  complete. Vector/schema/index work remains deferred and is not part of the ratified M2 scope.
- **Acceptance:** the completed M2 gap assessment and ContextBuilder deterministic ranking slice at commit `8fb8e4b`
  are `COMPLETE / REVIEW PASS` and accepted as the first M2 implementation slice. ContextBuilder token estimation at
  commit `9ef5e7c` is also `COMPLETE / REVIEW PASS`.
- **Overall M2: COMPLETE_AND_ACCEPTED / CLOSED.** Existing provider-neutral seams, multi-provider routing,
  ContextBuilder, PromptComposer, durable recall and explicit-command durable writes, and the Jira, Slack, and
  Confluence read-only connectors are complete for the currently ratified M2 scope. The connector adapters are
  configuration-gated in the composition root.
- **ContextBuilder: COMPLETE for the ratified M2 scope.** It has optional deterministic relevance selection with configurable
  character/token budgets, recency scoring, role weights, bounded keyword-overlap semantic relevance, configurable
  normalized recency/relevance blending, opt-in deterministic lowest-score-first tail compression with a configurable
  per-entry character floor, active-project-first background allocation, and preserved ADR-0063
  provenance/epistemic labels. Selected transcript entries are rendered in their original chronological order to
  preserve PromptComposer's continuity contract. The composition root now supplies explicit GENERAL_CHAT ranking,
  relevance, token-budget, and compression configuration to ConversationRuntime's ContextBuilder. Omitting all Core
  configuration preserves flat N=10 retrieval.
- **PromptComposer: COMPLETE for the ratified M2 scope.** Structured Task/context layering and ADR-0063 authority,
  provenance, and epistemic rendering are implemented; this slice requires no provider-specific prompt shaping.
- **Provider routing: COMPLETE for the ratified M2 scope.** Capability/policy/availability-driven routing and stable
  provider selection exist without Core branching on provider ids.
- **Ollama adapter: COMPLETE; Codex adapter: MISSING (M2-era; superseded).** Ollama implements suggest-only execution
  and availability; Codex remained an explicitly unavailable `NotImplementedError` stub. *Update (#141, 2026-10-07):
  `CodexCliProvider` is real for the chat tier only (`GENERAL_CHAT`, `SUMMARIZATION`, `DOCUMENT_ANALYSIS`,
  `READONLY_LOOKUP`) when `QUOKY_CHAT_PROVIDER=codex` or a runtime selection picks it; `CodexCliVisionProvider` reads
  images (#145). Codex code suggest-only execution is still not implemented.*
- **Jira, Slack, and Confluence connector adapters: COMPLETE (wired).**
  `@chunsik/connector-jira`, `@chunsik/connector-slack`, and `@chunsik/connector-confluence` implement the ADR-0072
  read-only `ConnectorProvider` boundary and are registered by the composition root when their required environment
  configuration is complete. Missing or partial configuration leaves the corresponding connector unregistered.
- **Read-only connector seam: COMPLETE for the ratified M2 scope.** `ConnectorProvider`, `ConnectorManager`, concrete adapter
  packages, and configuration-gated composition-root injection are wired. The registered connector list contains the
  configured Jira, Slack, and Confluence adapters.

## Deferred

- **Codex** — code suggest-only execution not implemented. (M2-era entry; Codex chat and images are delivered, see
  the Personal v3 follow-ups entry at the top.)
- **Workflow** — multi-step planning/execution beyond a single Task is not built.
- **Agent Runtime** — no autonomous tool-using / coding agent.
- **Vector Search** — `VectorProvider` is a local stub; no embeddings/retrieval/semantic search.

## What exists (detail)

- pnpm monorepo; **framework-agnostic core** (domain, ports, application services).
- NestJS composition root wiring ports → providers via injection tokens.
- **Pipeline:** Discord inbound → `ChunsikCore` → resolve Actor → open Session →
  `IntentClassifier` → (REGISTER_PROJECT | PROJECT_ANALYSIS | CHAT) → Task →
  `Planner` → `ContextBuilder` → `PromptComposer` → `CapabilityRouter` → AiProvider →
  Artifact → reply.
- **SQLite (better-sqlite3):** `actors`, `sessions`, `tasks`, `taskRuns`, `artifacts`,
  `memories`, `projects` repositories implemented. Schema applied by a versioned,
  forward-only migration runner keyed on `PRAGMA user_version` (ADR-0020); WAL mode.
- **Project analysis (ADR-0019):** `ProjectAnalyzer.prepare` guards an active project,
  then `WorkspaceProvider.readProjectFiles` reads an allow-list (package.json,
  pnpm-workspace.yaml, README.md, ARCHITECTURE.md, DECISIONS.md, tsconfig*.json),
  8 KB/file cap, 2-level tree, excludes node_modules/dist/build/.git/coverage, and
  unconditionally skips `.env*`/secret-named files. `PromptComposer` renders it as a
  read-only section; the result is stored as a TOOL memory (`kind: 'analysis'`).
- **Observability:** `Logger` seam + `ConsoleLogger` (`[discord]`/`[chunsik]`).

## What is NOT implemented yet

- **AI execution:** (M2-era entry.) Claude + Ollama are implemented; Codex serves the chat tier and images since
  #141/#145, but Codex code suggest-only execution is not implemented.
- **Storage:** all repositories implemented (`approvals` landed in CAP-004 / migration v2).
- **Platform:** `DiscordPlatformAdapter.requestApproval` (no approval UI yet); resume
  after approval is deferred (no current capability reaches the HIGH/CRITICAL path).
- **Deferred:** repository-wide indexing, vector/semantic search, Workflow engine,
  agent runtime, AI HTTP API, PolicyProvider,
  PROJECT/TOOL memory retention.

## Validation

- Current release validation on Node `v22.22.1`: `pnpm typecheck` — PASS (exit 0); `pnpm test` — PASS,
  `119` files / `2653` tests.
- Boundary enforced — Core cannot resolve adapter packages.
- **Live (Sprint 1g):** real `node dist/main.js` Discord round-trip — register a
  project, then a structure question routed to PROJECT_ANALYSIS, read real files,
  returned a grounded answer (7 ports, package→port map, tech stack), persisted as
  TOOL memory; secrets never read. Requires `DISCORD_BOT_TOKEN` + Message Content Intent.
