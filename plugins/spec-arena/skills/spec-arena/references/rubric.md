# Rubric, reviewer brief and report template

## Rubric

Score each return 1 (poor) to 5 (excellent). Every score cites one to three places in the code as file:line.

| Item | What a 5 looks like |
| --- | --- |
| (a) Platform conventions | Uses the platform's published building blocks where they exist; follows its documented patterns for validation, data access, public and internal boundaries, and types |
| (b) DRY | No duplicated helpers, types or constants |
| (c) Reuse | Builds on existing libraries and the project's shared pieces; invents an abstraction only where none existed |
| (d) Clean code | Clear names, small functions, no dead code, no layer without a caller |
| (e) Fidelity | Every invariant of the unit is implemented and a test fails when it is broken |
| (f) Size | No more code than the unit needed, and no less |

Replace "the platform" with the stack in use and list its three or four conventions that matter most, so both reviewers mark the same things.

## Reviewer brief

> You are an independent architecture reviewer. The folder <path> holds N returns, one per subfolder with a random id. Each was written by a different anonymous author for one of the units described in <path>/units/. Read only that folder and write only to <your output folder>. Do not look for or guess at who wrote what.
>
> Score every return on the rubric below, 1 to 5 per item, each with file:line evidence. Compare returns of the same unit with each other before settling scores. Generated and vendored files are not the author's code.
>
> Write scores.json as an array of { id, unit, scores, evidence, invented_instead_of_reused, best_thing, worst_thing }, and notes.md ranking the returns of each unit with the lines that decided it.

## Report template

    # <question> : <one-sentence verdict>

    ## Verdict
    The answer, what qualifies it, and confidence (high, medium or low) with the reason.

    ## What was run
    Arms, units, models, time box, and the table of measures per run.

    ## Blind review
    Scores per return, then mean score per arm, per model and per item, each shown per reviewer. For a crossed arena, the arm-by-model table with runs per cell, naming any cell that is empty or was built on different units; when a cell is empty or cells cover different units, mark the pooled means as unfit for ranking and rank only within matched cells. Reviewer agreement; any score the lead overruled and why.

    ## Telling examples
    Two or three side-by-side excerpts, each with file:line.

    ## Keep, check, cut, fix
    One row per spec element with its bucket and the run that decided it.

    ## Limits
    Runs per cell, unit size, missing environment, reviewer and builder lab overlap, contamination.
