# Read JSON (1*3 arguments)

[Home](Home) › [Flow cards](Flows) › [Actions](Flows-Actions) › Read JSON (1*3 arguments)

Read up to 1 values of each type.

Card ID: `action__get__text1_number1_boolean1`.

## Contents

- [Arguments](#arguments)
- [Output tokens](#output-tokens)
- [How to use it](#how-to-use-it)

## Arguments

- **Existing JSON** (`json`, text; required).
- **Property Path Text 1** (`property_text1`, text; optional).
- **Property Path Number 1** (`property_number1`, text; optional).
- **Property Path Yes/No 1** (`property_boolean1`, text; optional).

## Output tokens

- **Text 1** (`text1`, string).
- **Number 1** (`number1`, number).
- **Yes/No 1** (`boolean1`, boolean).

## How to use it

Supply valid JSON text to **Existing JSON**. Enter each wanted path in
the slot matching its value's type and select the correspondingly numbered
output token. Unused paths use typed defaults. Missing matches and wrong
types can produce an invalid token rather than a default; use an error
branch. Read uses JSONPath and returns the first match.

Try the [first Build and Read example](Getting-Started#make-and-read-your-first-json)
and see [paths and defaults](Paths-and-Behavior).


[Troubleshooting](Troubleshooting)
