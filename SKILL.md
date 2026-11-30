---
name: advisor-ready-paper-structure
description: "Develop research ideas through five-question debate and sourced prior work, choose a method or analysis paper structure, and create an editable Quick Paper. Review and restructure a paper PDF, draft, or outline with an interactive argument map, PDF highlights, and approvable edits. Especially useful for empirical ML/AI."
---

# Advisor-Ready Paper Structure · 不烧心的论文结构审阅

Respect the author's research question, scientific scope, and target format. Choose the workflow that matches what they want to do now.

## Core narrative framework · Writing tips

Arthur's supplied *Writing tips*, maintained in the [shared writing foundation](references/writing-foundations.md), is this skill's core narrative framework. Read its relevant principles and use them throughout research framing, structure, drafting and revision. The five-question debate, method/analysis choice, section playbook and visual presentation apply this framework to the current task. Scale the guidance to the requested sections and artifact.

## Choose the workflow

- When the user sends an approved selection from **Open in Codex** or supplies an approval manifest, follow [the approved revision workflow](references/approved-revisions.md) to produce the revised files and a change record.
- When the user wants to develop an idea, debate a research design, find prior work, or create or fill a Quick Paper, follow the [research ideation workflow](references/research-ideation.md) and its [five-question framing](references/research-framing.md). Iterate on the problem, value, challenges, close prior work and general approach, using targeted literature searches during discussion. Ask for topic confirmation before fixing the formal comparison plan. Before writing, identify whether the primary contribution calls for a method or analysis paper structure. Before replying to each substantive research turn, save the author's point and your takeaway to the Research Wall and update the linked paper blocks and evidence.
- When the user asks to review an existing PDF, draft, or outline, start below. Identify the research question, where the paper makes its central claim and presents its evidence, and what would clarify the argument. Use experiment notes, results, baseline descriptions, figures, and tables when supplied. A target venue is optional. Work on the requested sections, using wider context when it changes their role.


## 1. Establish what the evidence supports

- Read the supplied notes, draft, figures, tables, protocol and results in scope. Give each distinct evidence item an ID such as `E01` and a source locator such as a filename and heading, table row, or figure panel. Record what it directly shows, relevant population/split, comparison and protocol, and where it can support a claim. Classify it as usable, limited, conflicting, or unavailable. A draft assertion, recollection, or analysis plan stays so labeled. Separate direct observation from interpretation.
- For each material comparative claim, identify which baseline tests it and whether the draft explains why that comparison matters. Use the supplied sources to identify the closest or strongest relevant alternatives. Check datasets, splits, metrics and training or inference budgets where they affect the comparison. Record the source and the actual conditions in the relevant review node. Use existing evidence to repair a missing explanation. If a source has not been checked, name the specific source check in the author's working record. If a necessary comparison is confirmed missing, identify the affected conclusion and the material or experiment needed to test it. An incomplete check alone does not justify weakening the author's main claim. Correct a specific factual statement when actual evidence contradicts it. Do not invent baselines, results or literature claims.
- State the strongest defensible conclusion in one or two sentences. Link it to evidence IDs and state its scope. Identify the intended claim if it exceeds the evidence. When a source is ambiguous or contradictory, say what remains open and how it affects the proposed placement or wording of the claim. Report conflicting, null, or unfavorable evidence that changes the conclusion.
- Mark missing evidence or reasoning with gap IDs such as `G01`. Distinguish edits the author can make from the current draft from checks that affect a structural choice or a claim's scope. For each check, name the material, the comparison or verification, and what finding would change the recommendation. Prioritize provenance and comparability when they determine which results belong together. If a check is blocked, give a defensible fallback the author can use now.

## 2. Map the whole argument

For a whole-paper review or writing handoff, identify the primary contribution as a method or analysis paper using the [framing guide](references/research-framing.md#choose-the-papers-organizing-contribution). Explain the evidence-based choice and mark it provisional when needed. Use the five questions to locate missing reasoning, then choose the corresponding structure.

Use [the section playbook](references/section-playbook.md) to adapt the map to the manuscript's topic, contribution, and venue. For a whole-paper review, cover the title and abstract, introduction, related work where relevant, method, experimental setup, substantive results in the proposed order, discussion, conclusion, and appendices as applicable. Use the paper's actual section names or concrete proposed headings. Group minor subsections under the node where their material belongs. For narrower reviews, map the requested sections and include adjacent context where a handoff depends on it.

Number the proposed structure so readers can follow it, including subsections such as 1.1, 1.2, and 1.3. Label each node with a short section or result name. Show the reading order and use connections only where a section hands an assumption, design choice, result, or limitation to another. Keep parallel experiments and supporting analyses distinct, especially when they test different populations, outcomes, or claims.

For each reviewed node, identify the manuscript passage that bears on it. Quote a short exact span, with enough surrounding text to read it in context, and record its verified PDF page, section, figure, or table. For a proposed addition, anchor the highlight to the existing claim that needs support and explain the missing link in the review. If no passage is available, leave the source open and name the material needed.

Describe what the current material supports, the specific reasoning or comparison still needed where applicable, and one or two concrete edits. Use direct verbs and name the affected heading, paragraph, figure, or table. For a move or split, name the current location and the destination. Keep source locations and evidence limits traceable in the review.

Assign each node the severity of its most consequential open issue.

| Marker | When to use it |
|---|---|
| Red | A central claim, comparison, or result lacks essential information. Surface this gap first. |
| Yellow | The argument needs a material clarification, revision, or verification. |
| Green | A small, evidence-supported change can improve wording, transitions, or placement. |
| Blank | The section serves its role as written and has no proposed changes. |

The introduction leads from a concrete problem to the key idea and a bounded evidence preview. The method or study-design section explains the key idea and follows the actual research flow. Each experiment connects its purpose, comparison and reading guide, observation, interpretation, and implication for a design or claim. The conclusion returns to the opening question, states supported findings and limits, and draws future work from those limits. Other paper types may organize the argument around a proof, dataset, synthesis, or case.

## 3. Leave visible gaps and plan the displays

Write the outline in the manuscript language. For bilingual guidance, give the edit in both requested languages when needed. Use the same evidence and gap IDs across languages.

At a substantive gap, say what to add or verify as one of the node's edits. For a separate annotated draft, put the note at the exact location in the author's preferred second language. Keep all visible report text at a comfortably readable size.

Plan only figures and tables needed for an argument. Reserve each at its intended section with a provisional title, the claim it would support, source or gap IDs, and enough specification to build it. For a figure give panels, axes/units or diagram components and the intended comparison. For a table give rows, columns, metric, analysis set, and uncertainty where applicable. Leave missing data cells and plot regions empty. Mark them with an adjacent note, never with dummy numbers, fabricated panels, or a claim that assumes the result.

When the author wants to draw paper diagrams or compare visual directions, follow [the paper-figure reference workflow](references/figure-styles.md). Carry forward the confirmed blue-and-white academic technical-illustration profile unless the author specifies another reference. Adapt its visual treatment to the current study's modules and connections. When exploring a new direction, show actual examples matching the request, verify their status and provenance where relevant, and record the author's choice. Use the same scientific content when generated alternatives are requested. Check labels and branch logic after generation. Render measured results from real data using plotting tools.

## 4. Deliver a compact review

1. **Verdict.** Lead with one short sentence that states the most consequential structural change. Include an evidence boundary when it determines the recommendation.
2. **Interactive argument map.** Use [the HTML scaffold](assets/annotated-outline.html) and follow the schema documented above its inline `report-data` JSON block. Lead with the title, verdict, and central map. Selecting a numbered node by pointer, keyboard, or direct link shows the support, precise gap if applicable, and edits on the left. For a PDF, use [the PDF bundler](scripts/bundle-pdf.py) to embed the source PDF and viewer in the report, which opens offline. The right panel opens the matching original page and highlights the verified passage. If the page match is unavailable, state that clearly and show the verified excerpt or source location when available. For draft or outline input, show the corresponding excerpt and locator. On narrow screens, keep the map first, followed by the review and source. Provide a full audit or review table when requested.
3. **Approval and revision.** Prepare each adoptable suggestion as a replacement in editable source supplied by the author. Name its relative file path, include a unique exact span from that file, and give the complete replacement. Keep proposed replacements independent and check their claims against the cited evidence. Follow the scaffold's `report.adoption` schema and use a version-specific ID for the source snapshot. Per-suggestion approval and **Approve all** apply selected replacements to a browser working copy. **Open in Codex** prepares a task with the current approvals for the author to send. The ZIP contains the changed source files, revision record, and approval manifest. Record suggestions that require new evidence, an experiment, a source check, or editable input as pending tasks with the specific requirement. Keep the supplied originals available for comparison.
4. **Markdown fallback.** If HTML output is unavailable or the user requests Markdown, start with the same verdict and a compact map. Place the source location, evidence, severity, any gap, and one or two edits under the relevant node.

Check that the verdict and map are clear before opening a node. Verify that the PDF page, highlight, and review match the selected node, every quoted span is in the draft, and each material gap has a next action. In the revision record, identify each approved change by node and state whether it applied, needs material, or could not be matched. Verify the downloaded source against the approved replacements and leave a clear next action for any match failure. Keep each recommendation in one place.
