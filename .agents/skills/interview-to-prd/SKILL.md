---
name: interview-to-prd
description: "Explore a product idea through a top-down user interview, resolve contradictions, and document an agreed PRD. Use when asked to interview the user, discover requirements, clarify use cases, or turn an unclear idea into a PRD."
---

# Interview to PRD

Guide discovery, not just transcription. Treat proposed solutions as hypotheses:
the user may not yet know the problem, users, or constraints. Do not implement.

## 1. Frame the topic

Read only relevant existing context; do not make the user repeat known facts.
If the topic is vague, ask whom the idea helps, what situation prompted it,
and what outcome they want. Offer a few plausible framings, recommend one with
a reason, and confirm the scope before exploring details. Never invent answers.

## 2. Interview by area

Default to top-down: personas -> primary user's needs -> current and desired
journey -> supporting personas -> business rules and exceptions -> constraints
and success criteria. Adapt the areas to the topic; defer technology choices
unless they materially affect the user experience or feasibility.

- Ask 1-3 focused questions per round, using the host's question/form tool when
  available. Ask only questions whose prerequisites are settled; never bundle
  dependent decisions into one round.
- Give each decision brief context, meaningful options, and a clearly marked
  recommendation with a short rationale. Allow "other" and "not sure"; use an
  open question where options would prematurely constrain discovery.
- Explore one area until aligned, then summarize only its new decisions and
  move on. Use concrete examples to clarify ambiguous terms or behavior.
- Probe contradictions, missing actors, failure paths and consequences. State
  conflicting interpretations neutrally and ask the user to resolve them;
  never silently overwrite an earlier answer or impose the recommendation.
- Look up discoverable facts yourself when needed, using primary sources.
  Separate verified facts, user decisions, recommendations and unknowns.

## 3. Converge efficiently

Keep a compact working record: settled decisions, unresolved contradictions,
open questions and deferred areas. Update it rather than replaying the interview;
do not create extra files unless needed for persistence or requested.
Do not re-ask settled questions unless new information conflicts.

When the user delegates remaining choices, adopt low-risk recommendations and
label them as defaults. Do not invent business-critical answers. Respect a
request to finish: defer unresolved non-blockers instead of exhaustively
enumerating every possible feature.

At each area's boundary, check alignment briefly. Before documenting, present a
short overall synthesis and remaining uncertainties; obtain confirmation, or
honor an explicit instruction to proceed. Do not present unresolved conflicts
as agreed requirements.

## 4. Document the PRD

Use the repository's existing PRD location and format; otherwise choose a
sensible docs location. Keep one concise source of truth covering:

- Problem, goals, personas and scope/non-goals.
- Journeys, functional requirements and observable acceptance conditions.
- Business rules, exception handling and relevant non-functional constraints.
- Success measures; mark unagreed targets as open, not invented.
- Explicit defaults/assumptions, open decisions, risks and deferred work.

Check the PRD against the decisions for omissions and contradictions. Preserve
agreed trade-offs, update directly related vocabulary/docs where required, and
report the document's location. Do not turn recommendations or research options
into selected technology without agreement.
