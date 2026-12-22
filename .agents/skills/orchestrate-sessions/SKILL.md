---
name: orchestrate-sessions
description: Coordinate implementation across multiple agent sessions when the user explicitly requests multi-session orchestration or parallel coding sessions.
---

# Orchestrate sessions

1. Honor the requested session mechanism and model or mode. Verify the actual
   configuration from session metadata; report what cannot be verified.
   Otherwise choose the least costly model adequate for each bounded
   assignment; use stronger reasoning where it resolves a real cross-layer
   risk.
2. Resolve prerequisites and shared interfaces before dispatch, and
   preflight shared fixtures and infrastructure with a short probe. Use the
   fewest independent, substantial assignments; handle prerequisite probes
   and work that is not independently substantial in one session, and do
   dependent work in sequence. Give each session exclusive ownership,
   acceptance checks and a stop condition. Assign shared dependencies,
   wiring, generated artifacts and integration to one owner.
   Before delegating implementation in a worktree, record its intended base
   commit and verify `git -C <worktree> rev-parse HEAD` matches it. For
   stacked work, use the parent PR's current head SHA, not an assumed trunk
   branch. If the SHA differs or cannot be verified, hold dispatch, report
   the expected and actual SHA (or verification error), correct or recreate
   the worktree, and verify again.
   Name existing helpers that sessions must reuse in the interface. Keep
   prompts to scope, interface, checks and report format; link source
   requirements and guidance instead of restating them.
3. Request one concise completion or blocker report: outcome, changed paths,
   checks, unresolved issues and necessary handoffs. Ask for details only
   when needed; avoid duplicate reports, repeated polling and automatic
   message-limit extensions. Do not relay stale reports as current results.
   At milestones, record session IDs and usage totals so child sessions and
   inline reviews are counted once.
4. After dispatch, keep the coordinator available for reports; avoid
   synchronous waits or long work that blocks incoming messages. Handle
   queued reports before sending more work. Use short, batched handoffs.
5. Assign exclusive ownership of shared browsers, services and mutable test
   data. When sessions share a checkout, the coordinator alone stages,
   commits and changes Git state; sessions never stash, switch, reset, clean
   or rebase it and take baselines from a separate worktree or base snapshot.
   Budget CPU and memory; serialize costly checks when constrained.
   Integrate the combined result and validate requested end-to-end behavior
   in logical chunks. Review handoffs by changed-path inventory and
   production or interface diffs before test detail. Publish review and
   check results against the exact commit SHA they cover. Reuse valid
   results; after integration, rerun only for changed inputs or integration
   risk. Do not equate reports with acceptance.
6. On cancellation, stop or instruct active sessions to stop, cancel pending
   work where supported and verify statuses. Report unconfirmed stops and
   preserve uncommitted work.
