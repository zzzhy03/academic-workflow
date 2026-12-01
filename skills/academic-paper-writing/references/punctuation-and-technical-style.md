# Punctuation and Technical Style

Use the relevant sections when editing punctuation, notation, formulas, or algorithm
descriptions. Follow the manuscript's template and established technical conventions.
Check semantic effects before making a typographic correction.

## Punctuate the intended meaning

Check sentence boundaries, paired punctuation, and the relationship between clauses.
A long sentence may need reorganization when punctuation alone cannot make its
structure clear.

| Element | Editing decision |
| --- | --- |
| Commas | Determine whether a clause identifies a subset or adds information about an already identified object. Pair commas around an insertion and make list-item boundaries clear |
| Colons | Use where a statement introduces an explanation, consequence, or list, checking the grammar of the lead-in |
| Semicolons | Use to separate closely related independent clauses or complex list items when this clarifies their relationship |
| Apostrophes | Check possession, contraction, and plurality separately. Distinguish its from it's and ordinary plurals such as CPUs from possessives |
| Parentheses | Keep the surrounding sentence grammatical. Place information that governs the main claim where readers will recognize its importance |
| Quotation marks | Preserve the meaning and attribution of quoted text. Keep code literals exact when positioning adjacent sentence punctuation |
| Hyphens and dashes | Clarify the grouping of compound modifiers. Distinguish word joining, ranges, and mathematical minus signs in typesetting |
| Capitals and emphasis | Follow heading levels, proper names, defined notation, and the template. Use emphasis where it carries a useful distinction |

For example, the constructed sentence “Models that use external data are evaluated
separately” selects a class of models. “The three models, which use external data,
are evaluated separately” adds information about three identified models. Changing
the commas or relative clause can therefore change what the sentence claims.

Keep an abbreviation's punctuation and the enclosing sentence's punctuation
consistent. Check automatic word breaks and awkward separations between numbers
and units. Use the project's citation and cross-reference commands for their
intended purpose.

Place each citation close to the statement it supports. If a sentence combines
several sources, make their respective contributions clear. A sentence should
remain grammatical under the required citation style. Verify the source of quoted
wording and mark the extent of quotation accurately.

## Explain mathematical content

Before a definition or equation, establish what is being defined, computed, or
shown and why it is needed. Identify the objects, variable types, domains, and
conditions required to understand it. After a consequential result, explain how
it is used in the argument or method.

For a long proof, give the main strategy and the roles of supporting lemmas. State
the theorem and its conditions precisely enough for the reader to identify the
claim. Keep the inferential steps that require insight visible. Routine algebra
can be compressed when the intended reader can readily reconstruct it. A diagram
or a concrete example may help explain the reasoning.

Choose familiar notation and use each symbol consistently. If adopting notation
from several sources, explain the correspondence. Check quantifier scope, range
endpoints, index domains, and assumptions attached to equality or implication.
Use technical terms such as “metric” or “equivalent” in the sense established by
the surrounding mathematics.

## Make formulas readable

Treat an equation embedded in a sentence as part of its grammar, including any
trailing punctuation. Display an expression when its importance or complexity
warrants it, and number expressions that need reference. Align multi-line
derivations to reveal the relationship between steps.

Introduce meaningful intermediate quantities when they simplify a dense expression.
Check that subscripts, accents, primes, and similarly shaped characters remain
distinguishable at the printed size. Use consistent mathematical fonts, upright
function names and units where appropriate, and the actual symbols required by
the notation. Verify the rendered equation after editing.

Report comparable quantities with a consistent, justified precision. Give units,
the base of any percentage change, and the meaning of approximations. Explain
ambiguous unit conventions explicitly. Use the number checks in
[Writing and consistency](writing-and-consistency.md).

## Describe algorithms at a useful level

State the task, input, output, assumptions, and relevant data structures. Explain
the steps and any conditions that affect the output or applicability. When
comparing algorithms, identify differences in the tasks they can perform or the
inputs they accept.

Choose pseudocode, prose steps, or interleaved explanation and code according to
what makes the method understandable. A familiar mathematical operation can
compress routine implementation detail. A step that hides a substantive design
decision needs further explanation. Keep the method implementable from its
description without requiring the reader to invent its essential parts.

Check initialization, branches, updates, iteration order where relevant, and
termination. Use variable names and notation consistently between prose,
formulas, diagrams, and algorithms. Explain unfamiliar programming constructs or
express them in a form the intended readers understand.

Establish correctness and performance claims with the evidence appropriate to the
paper. For an asymptotic analysis, specify the size variables, case being analyzed,
cost model, and relevant assumptions. Include preprocessing or data-structure
construction when it affects the claimed cost. In discussing measured performance,
consider data distribution, implementation, resource trade-offs, and system
conditions. Explain how theoretical and experimental results bear on each other.

## Source basis

Adapted from Justin Zobel, *Writing for Computer Science*, third edition, Springer,
2014. Chapter 8, pp. 123–130 addresses punctuation and formatting, Chapter 9,
pp. 131–143 addresses mathematical expression, and Chapter 10, pp. 145–155
addresses algorithm presentation. The relative-clause example is constructed for
this skill. Specific conventions follow the current manuscript and field.
[Book and chapter access](https://doi.org/10.1007/978-1-4471-6639-9)
