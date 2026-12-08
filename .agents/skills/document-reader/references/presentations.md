# Presentations

For PPTX, inspect the native package before converting. It is a ZIP of Office Open XML parts; a PDF or image export may omit notes, editor comments or hidden slides.

- Resolve slide order through `ppt/presentation.xml` and its relationships. A part named `slideN.xml` is not guaranteed to be slide N in the presentation. Flag hidden slides and say whether they were included.
- Follow each slide's relationships to its notes and comment parts; do not pair parts by filename numbers. Distinguish substantive speaker notes from slide-number placeholders and boilerplate.
- Inspect legacy and modern comment parts, including replies, when present. Map each comment to its slide and, where possible, its shape, text range or table cell. Use shape IDs, creation IDs and anchor information; if the target is ambiguous, say so. Count actual comments and report resolution status only when explicitly available.
- Extract text from shapes, groups and tables; inspect connectors, diagram parts, charts and chart data where relevant. Text order alone does not establish a diagram's relationships.
- Map embedded images to slides via relationships. Extract only relevant images, but check whether slide shapes, crops or annotations alter their meaning; render the composed slide if needed.
- Treat colour meanings as inferred unless the deck supplies a legend. Do not infer approval, mandatory rules or intent from colour alone. Preserve caveats in notes and resolve conflicts with visible slides as open issues.

Use the presentation's displayed slide number or slide position consistently and identify which one is cited.
