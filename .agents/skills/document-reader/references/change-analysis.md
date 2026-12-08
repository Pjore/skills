# Change analysis and comparison

Establish the named baseline and target. An item marked new in a specification may already exist in the implementation; an existing field moved into a layout is not necessarily a new field. If no baseline is available, describe a proposal rather than asserting a proven change.

Use requested labels consistently; allow multiple labels for one item:

- **New:** an item or capability is added relative to the stated baseline.
- **Rename:** the same item receives a different name.
- **Re-order:** an existing item changes position or sequence.
- **Re-purpose:** an existing item changes role or meaning.

Requiredness, input type and inheritance are configuration-rule changes, not necessarily changes of purpose. If the user requires only the four labels, explicitly define how those rule changes are mapped, such as **Re-purpose (rule change)**.

For each material item record its change, type, status and source location. Distinguish a source's design statement, an observation of current state, a proposal, an open question and an inference. A reviewer saying “exists but not mandatory” reports the current state; it does not by itself request making the field optional. Questions such as “Should this be renamed?” are not approved decisions.

Cross-check conflicting rules and ambiguous comment targets; report them as decisions to resolve. Check arithmetic, sample-versus-target values and any colour legend against the source.

When comparing summaries, verify concrete omissions and errors against the original evidence rather than treating another summary as ground truth. Different outputs alone do not prove a format caused the difference: prompts, models, tools and source versions may differ. Word counts are not token counts.
