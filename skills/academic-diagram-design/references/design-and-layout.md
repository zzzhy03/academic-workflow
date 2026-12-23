# Design and Layout

Use this reference to plan a figure or revise its visual expression. For supplied
images, combine it with [Assets and workspace](assets-and-workspace.md); for final
output, use [Export and review](export-and-review.md).

## Express the scientific content

Identify what the reader should understand, which entities and relationships are
necessary, and where the contribution lies. Resolve ambiguous operations or arrow
meanings before drawing them. Name a module after understanding its function, using
concise scholarly wording consistent with the manuscript.

Establish whether the main message concerns structure, a process, relationships,
or a state. If several are shown, make their visual meanings distinguishable.
Data flow and control flow need clear conventions when they appear together.
Use containment for a meaningful grouping and connectors for the relationships
actually specified by the method. Distinguish a callout from a connection within
the system.

Allocate space according to importance, information density, and final-size
readability. Compress routine or repeated steps when their meaning remains clear.
A caption can carry explanation that would overcrowd a panel. Do not introduce
modules, claims, or geometry merely to fill space.

## Choose the composition

Choose a structure that fits the relationships. Useful options include:

| Relationship | Composition and point to watch |
| --- | --- |
| Ordered transformations | A pipeline with clear input and output; compress minor steps before making an excessively wide chain. |
| Parallel paths or fusion | Align corresponding operations and show where paths combine; distinguish shared from independent processing when relevant. |
| Overall method and a key detail | An overview with a linked detail panel; make clear that the enlargement is not another execution stage. |
| Iteration or feedback | Show what returns, what changes, and where the loop ends. |
| Categories or hierarchy | Use containment, a tree, or a matrix; reserve arrows for relationships with meaningful direction. |
| Qualitative comparison | Align cases and methods with comparable views and scales; callouts point to visible evidence. |

Use separate panels when they make distinctions such as training versus inference
clearer. Give each panel a specific job and keep its reading order consistent with
the caption. Share labels or legends where repetition would waste space.

Treat these compositions as examples. Even for the same architecture, a figure
about fusion may align the branches at their meeting point, while a figure about
supervision may emphasize which outputs each loss compares.

Use spacing, alignment, and contrast to guide the eye. A tinted region can tie
related steps together. Repeated cards, header bars, badges, or shadows can make
every step look equally important or suggest clickable controls. Try removing
those treatments and keep what improves grouping, reading order, or visual
balance. Apply the same judgment to concept sketches.

## Explore a visual direction when useful

When the scientific structure is clear but the composition or style remains
unresolved, a generated raster sketch can help choose a direction. Start with one;
generate another only if it answers an unresolved question or compares a materially
different composition. Skip this for an established layout or a small revision.

Provide the intended relationships, panel roles, emphasis, and restrained visual
style. Use little text. Evaluate composition and hierarchy rather than polishing
generated spelling or arrows. Generated labels, equations, and topology are not
scientific evidence: reconstruct the selected direction as editable elements using
the actual specification. Keep any imported concept reference separate from final
content and exclude it from the publication export.

Save the reference visibly in the design workspace so the user can review it.
Stop generating references once the direction is sufficient to proceed.

## Make the subject large within the paper allocation

A figure is scaled to fit its allocated paper width or height. Empty background
and padding consume that same allocation, reducing the visible size of the useful
content. Treat compactness as part of composition from the start.

After preparing tight asset crops, minimize unnecessary image-to-image gaps, panel
padding, distance between labels and images, and the outer figure margin. Avoid
adding another blank border around each already-cropped asset. Retain the space
needed to distinguish groups, prevent touching or overlap, and keep text readable.

Adapt panel proportions to the actual subjects. Preserve aspect ratios and
scientific content; a tall or narrow subject need not fill both dimensions.
For a series of comparable figures, use consistent scales and type, considering
the page with the tightest space budget.

## Calculate and refine the layout

Assign concrete positions and sizes to visible elements. Derive repeated gaps,
baselines, and connector routes from shared values. After changes to text, assets,
or structure, recompute affected bounds and inspect the result.

Use actual rendered text and image bounds rather than relying on empty frames or
nominal text boxes. A user's rough arrangement can establish intent while still
requiring alignment and spacing corrections. Choose manual placement or layout
tools according to which produces the intended geometry.

For a new complex figure, settle the structure before detailed decoration. Use a
simple skeleton where helpful, then refine with real assets. Local edits should
preserve unrelated, already-approved content.

## Typography and visual consistency

Judge type relative to the paper's body text at the final inserted size. Keep main
labels close to body-text size; use roughly **0.5–2 times the body-text size** as an
adjustable range for secondary labels through prominent headings. The lower end
must still be readable. This is not a requirement to use either extreme.

Compute the canvas-to-print scale before sizing labels (target paper width
divided by artboard width) so the chosen editor point or pixel sizes match the
intended printed body-text scale from the first draft. Prefer a typeface
compatible with the manuscript's publication style over default UI sans-serifs
when both remain legible at final size.

Keep peer labels consistent in font, size, weight, capitalization, and notation.
Use actual glyph appearance to compare figures; identical editor font sizes do not
guarantee identical printed size after scaling. Check subscripts and edge labels
as well as headings.

Distinguish prose labels from mathematical notation. Before drawing a variable,
check its definition, any custom macros, and the rendered manuscript when available.
Match the actual glyphs, case, weight, slant, accents, and indices. For example,
`F_i`, `\mathbf{F}_i`, and `\mathcal{F}_i` can denote different objects. Use proper
math typography and avoid simulating a symbol by styling an ordinary capital.
Where the paper is silent, follow nearby notation and avoid inventing distinctions.

Ask what the reader needs from an equation. In an overview, show which two
outputs a reconstruction loss compares and label it `\mathcal{L}_{\mathrm{rec}}`
if that is the paper's notation. Leave its expansion in the text. Keep an
expression when the operation itself explains the contribution, and give it
enough room to read.

Use consistent visual treatment for the same semantic role. Keep arrows direct,
their endpoints clear, and their direction faithful to the method. Assign a meaning
to differences such as solid and dashed lines. Avoid decorative connectors.

Reuse the manuscript's exact module names, symbols, and section numbers rather
than inventing informal shorthand or interface prompts. Keep schematic
primitives faithful to the actual representation (for example, straight
segments rather than smoothed curves for polylines) and draw equivalent
geometric elements—such as vertices, anchors, or endpoints—with one consistent
visual convention across the figure.

Use a small, coherent palette with sufficient contrast. Support essential color
distinctions with labels, shape, or another cue when needed. Icons should help
recognition; keep their style and weight consistent. Decoration should not obscure
the mechanism or occupy space needed by the content.

## Preserve useful editability

Keep text as text where possible, assets replaceable, and connectors editable as
coherent objects. Group elements by semantic unit so the user can move or replace
a module without collecting scattered layers.

When importing SVG or other artwork, distinguish visual fidelity from text and
structural editability. Outlined text is not editable text; check transforms,
cropping, layer order, and line styles. Explain relevant conversion limitations
instead of claiming an exact editable reconstruction.

## Review the explanation as a reader

Trace the principal path or relationship through the figure using its labels and
caption. Check that important inputs, outputs, and connections can be identified,
and that the visual emphasis reflects their role in the scientific explanation.
Simplify secondary detail when it hides the main organization. Ensure that the
caption explains essential symbols and that the manuscript discusses the figure's
contribution to the argument.

## Source basis

Scientific expression and visual-organization guidance is informed by Justin Zobel,
*Writing for Computer Science*, third edition, Springer, 2014, Chapter 11,
pp. 166–178, particularly the revised diagrams in Figures 11.9–11.12 and the
caption comparison in Figure 11.17. Editable-workspace and layout procedures also
reflect this collection's figure-production experience.
[Book and chapter access](https://doi.org/10.1007/978-1-4471-6639-9)
