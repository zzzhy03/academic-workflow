# Writing and Consistency

Use this reference while drafting a passage, making a focused revision, or updating
results. Full-manuscript review is covered in
[Review and delivery](review-and-delivery.md).
For sentence-level expression, use [Language and style](language-and-style.md).
For formulas, algorithms, and punctuation, use
[Punctuation and technical style](punctuation-and-technical-style.md).

## Describe the actual operation clearly

Understand the operation, its object, and the result or purpose needed to follow
the method. Use verbs that distinguish checking, removing, correcting, transforming,
and other materially different actions. When the implementation or intended meaning
is uncertain, identify the specific question rather than supplying a plausible
technical detail.

Write complete, direct sentences with clear subjects and relationships. Keep
parallel steps grammatically coordinated. Remove redundancy and ambiguity without
adding jargon or unnecessary qualifiers to make the prose sound scholarly.
Preserve already-clear wording and the collaborators' reasonable style.

Retain the scope, conditions, and strength of the claim when simplifying.
Do not introduce new results, causal explanations, novelty claims, or citations to
make a passage sound more complete. When a factual attribution needs verification,
use the actual source rather than inferring it from a familiar title or method name.

## Fit the explanation to its location

Let the main paper carry the essential problem, reasoning, method, and evidence.
Place detailed settings, prompts, extra derivations, and additional results in
supplementary material when that suits the manuscript and page budget. Give readers
a valid pointer when that detail is needed.

Provide a coherent passage for review when a paragraph is being rewritten. For
small edits, keep the surrounding structure intact. Adding supplementary detail
does not require expanding a main-paper sentence that is already accurate.

Use manuscript labels for figure and section references instead of hard-coded
numbers. Put explanations where readers need them, avoiding duplicate descriptions
across the body, caption, and supplementary text.

## Check consistency around the change

Check the locations affected by the meaning of the edit:

- Names, abbreviations, capitalization, symbols, indices, and units refer to the
  same concepts throughout the relevant passages.
- Definitions, conditions, method order, and descriptions agree between the main
  paper and supplement.
- Captions describe the current image, its panels, labels, and methods.
- Numerical statements and conclusions agree with the corresponding tables.
- Prompts, templates, or examples still match the protocol they illustrate when
  those materials are part of the requested change.

A related location may already be correct. Change it only when needed. If two
sources disagree on a scientific fact, explain the discrepancy and ask for the
missing decision rather than silently selecting one.

## Check numbers as part of filling them

Use the supplied values and existing evidence. Check relevant totals and components,
means and weights, units, display precision, repeated results, and statements of
improvement. Distinguish a percentage-point change from a relative percentage
change when interpreting quantitative claims.

Before applying a mathematical constraint, understand the metric's definition,
evaluation population, and aggregation order. Different averaging orders or
denominators can make apparently inconsistent results valid. Apply theoretical
checks only when their assumptions hold.

Compute derived values from available unrounded data when possible. If only rounded
table values are available, allow for their precision; do not change numbers solely
to make an equality hold at the displayed decimal places.

Reuse a result elsewhere only when it represents the same comparison and evaluation
condition. If a result is missing, retain an appropriate draft placeholder or flag
the gap; do not treat a missing value as zero or infer an experimental outcome.

Point out definite errors or suspicious relationships with a concise reason.
Passing consistency checks is not proof that the original experimental computation
was correct. Ask for raw data only when it is needed to settle a material issue,
not as a prerequisite for every table edit.

## Report experimental evidence clearly

Explain what question each experiment addresses and how the measured property
relates to that question. Give the information needed to assess the comparison
and reproduce the relevant conditions, using existing records and materials.
Depending on the claim, this may include the following.

- The choice and implementation of baselines, and whether the compared systems
  perform the same task under comparable conditions.
- Data sources, volume, preparation, sampling, and limitations relevant to the
  intended application or population.
- How parameters were chosen and how the evaluation relates to the data used for
  development or tuning.
- Hardware, software, resource limits, and measurement procedures that affect the
  result being reported.
- For human assessments, the task, instructions, participant selection, and handling
  of bias or disagreement that the study actually used.
- The data, code, settings, and supplementary descriptions needed to trace the
  reported outcome.

Explain the main observation, connect it to the evidence, and state its implication
for the question. Separate measured outcomes from proposed explanations through
precise wording. A gain in an aggregate score needs further support before it can
be attributed to a particular component. Discuss plausible alternative explanations
when they affect the conclusion, including implementation quality, resources,
data differences, and interactions among components.

Inspect surprising outcomes against relevant bounds, expected trends, and the
measurement process. Explain anomalies when evidence permits, and identify
unresolved behavior that limits the interpretation. Report failures and exceptions
that materially affect the main claim. A negative experiment supports conclusions
within the scope and sensitivity of the test.

## Explain aggregation and uncertainty

Identify what a reported summary combines, such as examples, repeated runs,
data splits, participants, or different tasks. Choose a summary that expresses
the property under discussion. A mean can hide skew, outliers, or distinct groups
that need separate explanation or a distribution plot.

State the meaning of reported variation or intervals, the number of observations
or runs, and relevant sources of variability. Standard deviation, standard error,
and a confidence interval communicate different properties. Check that the label,
calculation, and interpretation agree.

When a statistical test supports a claim, report the comparison and method used,
with the assumptions and design information needed to interpret it. Match wording
about significance to the actual analysis. An inconclusive test leaves uncertainty
about the difference. Claims of equivalence require suitable evidence. Discuss the
magnitude of the observed effect and its relevance alongside any test result.
Consult appropriate methodological sources when selecting or checking a specific
test, threshold, or sample-size calculation.

Repeated measurement can reveal random variability. Systematic effects require
examining the experimental conditions. Keep reported precision consistent with the
measurement and the variability, while preserving enough detail to compare results.

## Make result tables easy to read

Use native LaTeX tables by default for manuscript results. Preserve an existing
clear structure where possible. Make method names, conditions, metric names, units,
and comparison groups understandable without excessive abbreviations.

Keep the order and precision of comparable metrics consistent. Mark the best
results using the intended comparison set, metric direction, and treatment of ties.
Do not invent separate ranking groups or force a method into an inapplicable
condition merely to fill the table.

Prioritize legibility over packing every number into one table. Simplify headings,
group columns meaningfully, or move secondary detail to the supplement before
shrinking the type excessively. Align numerical entries and use spacing and rules
that clarify the comparisons.

After values or structure change, recheck emphasis and the associated prose.
Use the final PDF to confirm the table fits and remains readable.

## Use figures and captions as evidence

Choose a table when exact values or structured comparisons are important. A plot
can clarify trends, distributions, or trade-offs. A short statement may be sufficient
for a simple result. Select displays for the information they contribute to the
argument and explain their important findings in the text.

Label quantities, units, conditions, and any uncertainty marks. Keep comparable
panels consistent where that enables direct comparison. Choose scales that show
the relevant behavior, and disclose transformations or truncated axes when they
affect interpretation. Connect plotted points only when that connection has a
meaning. Explain sorting or aggregation used to reveal a pattern.

Captions should identify the objects or comparisons, explain essential symbols,
and provide conditions needed to read the display. The accompanying text should
interpret the evidence and its significance. Verify that both match the current
figure and that references lead to the intended result.

## Source basis

Evidence and display guidance is adapted from Justin Zobel, *Writing for Computer
Science*, third edition, Springer, 2014, Chapter 4, pp. 38–44, Chapter 11,
pp. 157–178, Chapter 14, pp. 198–215, and Chapter 15, pp. 217–236. Numerical
verification and manuscript consistency procedures also reflect this collection's
existing workflow. Check calculations and technical assumptions directly when
applying an example from any source.
[Book and chapter access](https://doi.org/10.1007/978-1-4471-6639-9)
