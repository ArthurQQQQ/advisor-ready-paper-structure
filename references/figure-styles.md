# Paper-figure style and references

Use this optional branch when the author wants concept illustrations, method diagrams, graphical abstracts, or visual alternatives for paper figures. Begin with the figure's role in the argument, the supplied evidence and the author's confirmed reference. A structure review or prose edit can simply plan the needed displays.

## Confirmed profile: blue-and-white academic technical illustration

Arthur selected a slide showing a data center connected to two power producers. Carry forward its visual treatment for his paper figures unless he supplies another direction. The slide is the style reference; its subject matter belongs to that presentation. Earlier candidate galleries remain unselected.

The working record retains the source slide and reference image. Use these traits to make the profile portable:

| Element | Treatment |
| --- | --- |
| Background and hierarchy | White ground, blue headings, navy labels and near-black explanatory text. Pale blue grouping surfaces and cool gray rules support the hierarchy. |
| Starting palette | White `#FFFFFF`, academic blue `#2454A5`, navy `#183F68`, pale blue `#EDF3FB`, cool outline `#B8CBE5`, teal `#008C82`. These are implementation choices derived from the reference, not sampled source colors. |
| Technical illustration | Precise fine outlines, cool blue-gray materials, restrained translucent layers and light shading. Use coherent isometric or cutaway detail where it explains structure. |
| Connections | Thin teal or navy routes with clear endpoints and enough separation to follow each dependency. Use arrowheads for directed computation; keep direction and branch conditions explicit. |
| Information density | A readable main flow with useful local detail. Align related modules, reserve space around routes, and keep labels legible at the intended paper width. |
| Typography and tables | Clear sans-serif labels, a small set of text sizes, aligned numeric columns and light grouping. Emphasize the relevant comparison with restrained blue or teal. |

For an abstract ML structure diagram, represent the actual tokens, document segments, evidence stacks, modules, matrices, gates and computational connections in this treatment. Physical illustrations are useful when the task itself involves physical objects. The reference's servers and power plants do not become components of an unrelated method. Give a small mechanism expansion more space when it explains the core insight.

In manuscript figures, use short panel headings and put the full explanation in the caption. The slide's university logo, navigation tabs and page number belong to its presentation layout. Adapt figure content and scientific labels to the destination. Keep source assets and attribution in the working record unless their inclusion is requested.

## Carry the choice forward; explore alternatives when requested

1. **Set the content.** Identify whether the figure is an abstract structure/method schematic, an empirical plot or a visual-example montage. Specify its reader question, exact modules/labels, directed connections, branch conditions, source/gap IDs and destination. Identify proposed components and unknown results before styling.
2. **Reuse the chosen reference.** Use the confirmed profile above or the paper's more specific profile. When the author requests exploration, show a few actual figures matching the requested period, venue/status and aesthetic, with source links and exact figure locations. Inspect the pixels before describing visual traits. Verify conference status and declared AI provenance when relevant; appearance and year do not establish either. Use the author's rejection feedback to find different examples.
3. **Record the selection.** Save the confirmed direction in the paper's working artifact directory, for example `figure-style.md`, with source, location, what to borrow, palette, type roles, line/arrow treatment, density, destination and affected figure IDs. Reuse an existing selection without asking the author to choose it again. For a new direction, distinguish a recommendation from an author-approved choice.
4. **Draw the real figure.** After the reference is selected, translate its relevant organizational ideas to the current figure brief. If the author requests generated alternatives, produce a few versions with the same scientific content, information density, aspect ratio and comparable label sizes. Use the available image-generation tool for illustrations, or vector/typesetting tools for exact technical content. Preserve the current study's identities and status; reference-paper claims, data and examples do not become this study's evidence. For an image edit, include the actual target through the tool's supported reference mechanism and keep the original. If generation is unavailable, deliver the briefs and prompts and say what has not been rendered.
5. **Check what the image says.** Inspect labels, paragraph/source IDs, module membership, arrow endpoints and direction, loop destinations, branch logic, qualifiers and proposed/completed status. In particular, check that every success path passes through each required condition. Correct a misleading connector or changed label before treating the image as a usable diagram. Review legibility at the intended display size.

Keep the choice lightweight: one representative diagram can establish the style for the paper. Generate alternatives again when requested or when a different destination materially changes the design.

Use the figure area to explain the research with examples, comparisons, object structure, computation or a useful local expansion. Size text and elements for the intended paper width. Put the figure's full title and explanation in the caption, using short panel headings inside where they help readers navigate.

## Preserve scientific meaning across styles

- Generate concept and method illustrations from verified or explicitly proposed content. A proposed mechanism, risk gate or target stays labeled as such. A population-level evaluation target is not an achieved result or an automatically equivalent per-example threshold.
- Plot measured curves, bars, uncertainty intervals, heatmaps and numerical tables from their actual source data with deterministic plotting or typesetting tools. Reuse the chosen palette and typography while preserving scales, observations, missing values and uncertainty. Never generate plausible measurements to fill an empty results panel.
- An empty result remains empty in a Quick Paper, with the next action adjacent to it. A concept drawing can explain the planned comparison without predicting its outcome.
- Use color together with labels, shape or line treatment. Preserve readability at the final manuscript, slide or web size. Inspect contrast and the actual exported figure.
- For exact formulas, small technical labels or editable delivery, use vector/typeset elements as needed and verify them against the brief. An image-generation PNG is a raster draft; describe an editable SVG/PDF as delivered only after creating and inspecting it.

For data-plot implementation and export, use the available scientific-visualization capability or equivalent plotting tools. Verify the actual venue's requirements when submission preparation is part of the request.

## Generation brief

Keep content and style separate so that changing the style does not change the research:

```text
Figure ID and destination: [current figure; manuscript / slides / web]
Reader question and scientific status: [what it explains; supported / proposed]
Content: [exact modules, labels, connections and branch conditions]
Evidence and gaps: [source IDs; missing facts or result cells]
Visual reference: [verified paper, figure, URL and organizational traits to borrow]
Layout: [aspect ratio, panel order, label hierarchy and density]
Checks: [required paths, qualifiers and labels to preserve]
```

For example, a planned early-stopping diagram can show read prefix → cited answer → support check → planned risk gate → stop or continue. A stop branch must follow both checks. The continue branch returns to the next unread part; unread content never enters the current answer. A displayed 5% false-stop target describes the evaluation objective, with calibration and achieved results left open until measured.
