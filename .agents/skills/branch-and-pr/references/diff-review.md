# Diff and PR review

Use this reference for review and summary requests; it does not authorize edits, comments,
approval, or merge. Follow the user's requested scope and output format. Load the HTML template
only when asked for a standalone page.

## Evidence first

1. Resolve the explicit repository and PR or diff; record base and head SHAs, title, description,
   changed-file inventory and relevant checks. For a PR, prefer `gh pr view` with selected
   `--json` fields and `gh pr diff --name-only`, using `--repo OWNER/REPO`. Use the actual PR base,
   including a parent branch for a stacked PR; never assume `main`. For a local diff, distinguish
   committed, staged, unstaged and untracked changes as requested.
2. Read the actual patch and enough surrounding code to understand behavior and layer boundaries.
   For large diffs, inspect the inventory first, then bounded per-area patches and targeted context;
   avoid repeatedly dumping the full diff. A local `git diff BASE...HEAD` is valid only after
   verifying the local commits and merge base represent the PR snapshot. Use the PR's patch if
   they differ. Check review discussion only when relevant or requested; paginate where needed.
3. Distinguish confirmed defects from questions, trade-offs and hypotheses. Cite exact changed
   lines at the reviewed revision; for deleted files or deleted-only lines link to the base
   revision and say so. Report missing evidence, author-reported tests versus independently run
   checks, and any limits in checks or diff coverage. Do not equate approval with implementation
   success or infer passing checks from missing results.

For a code review, prioritize actionable findings with evidence, impact and reproducible
conditions; don't manufacture findings. A summary should explain intent, affected components,
architectural consequences, scope and trade-offs, without implying a complete defect audit.

## Optional HTML brief

Copy [the template](../templates/diff-review.html) to the user-requested location. If unspecified,
use session artifact storage; move it into the repository only when asked. Adapt it to the request:

- Give an executive summary, impacted areas, architectural impact and evidence/limitations.
  When file-by-file coverage is requested, include **every** changed file—including tests,
  generated files and documentation—with a summary, low/medium/high review-priority label,
  exact line link and a specific author question. Risk is judgment, not a confirmed defect.
- If alternatives are requested, give 2–5 actionable pivots with affected areas, pros, cons,
  and rough net code change ranges. State the baseline, assumptions, included work and
  uncertainty; do not imply estimates are measured or additive. Note changed product guarantees
  and migration/consistency costs. Omit pivots when not requested.
- Replace every placeholder, remove the illustrative card and unused optional sections, and
  preserve relevant user-supplied image references as requested. Escape untrusted PR text as
  HTML; never insert it as executable JavaScript or markup. Keep CSS and filtering script inline,
  no external runtime dependencies, and do not embed credentials or private data inadvertently.
- Verify the inventory against the reviewed diff, line anchors against the pinned revision, and
  links/claims against the evidence. Open the saved page and exercise all filters, including
  reset, and a narrow viewport. If browser validation is unavailable, state that explicitly.

For an integrated browser, first open the file URL. If the file is untrusted or the browser is
remote, serve only the report over a loopback-only HTTP listener and verify readiness. Use the
exact private forwarded URL from the user's environment; do not guess a proxy hostname or expose
a public server. Give the complete report path, not just the server root. Stop task-owned helpers
after use unless the user needs continued access.
