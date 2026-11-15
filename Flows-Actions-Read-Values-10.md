# Read JSON (10*3 arguments)

[Home](Home) › [Flow cards](Flows) › [Actions](Flows-Actions) › Read JSON (10*3 arguments)

Read up to 10 values of each type.

Card ID: `action__get__text10_number10_boolean10`.

## Contents

- [Arguments](#arguments)
- [Output tokens](#output-tokens)
- [How to use it](#how-to-use-it)

## Arguments

- **Existing JSON** (`json`, text; required).
- **Property Path Text 1** (`property_text1`, text; optional).
- **Property Path Text 2** (`property_text2`, text; optional).
- **Property Path Text 3** (`property_text3`, text; optional).
- **Property Path Text 4** (`property_text4`, text; optional).
- **Property Path Text 5** (`property_text5`, text; optional).
- **Property Path Text 6** (`property_text6`, text; optional).
- **Property Path Text 7** (`property_text7`, text; optional).
- **Property Path Text 8** (`property_text8`, text; optional).
- **Property Path Text 9** (`property_text9`, text; optional).
- **Property Path Text 10** (`property_text10`, text; optional).
- **Property Path Number 1** (`property_number1`, text; optional).
- **Property Path Number 2** (`property_number2`, text; optional).
- **Property Path Number 3** (`property_number3`, text; optional).
- **Property Path Number 4** (`property_number4`, text; optional).
- **Property Path Number 5** (`property_number5`, text; optional).
- **Property Path Number 6** (`property_number6`, text; optional).
- **Property Path Number 7** (`property_number7`, text; optional).
- **Property Path Number 8** (`property_number8`, text; optional).
- **Property Path Number 9** (`property_number9`, text; optional).
- **Property Path Number 10** (`property_number10`, text; optional).
- **Property Path Yes/No 1** (`property_boolean1`, text; optional).
- **Property Path Yes/No 2** (`property_boolean2`, text; optional).
- **Property Path Yes/No 3** (`property_boolean3`, text; optional).
- **Property Path Yes/No 4** (`property_boolean4`, text; optional).
- **Property Path Yes/No 5** (`property_boolean5`, text; optional).
- **Property Path Yes/No 6** (`property_boolean6`, text; optional).
- **Property Path Yes/No 7** (`property_boolean7`, text; optional).
- **Property Path Yes/No 8** (`property_boolean8`, text; optional).
- **Property Path Yes/No 9** (`property_boolean9`, text; optional).
- **Property Path Yes/No 10** (`property_boolean10`, text; optional).

## Output tokens

- **Text 1** (`text1`, string).
- **Text 2** (`text2`, string).
- **Text 3** (`text3`, string).
- **Text 4** (`text4`, string).
- **Text 5** (`text5`, string).
- **Text 6** (`text6`, string).
- **Text 7** (`text7`, string).
- **Text 8** (`text8`, string).
- **Text 9** (`text9`, string).
- **Text 10** (`text10`, string).
- **Number 1** (`number1`, number).
- **Number 2** (`number2`, number).
- **Number 3** (`number3`, number).
- **Number 4** (`number4`, number).
- **Number 5** (`number5`, number).
- **Number 6** (`number6`, number).
- **Number 7** (`number7`, number).
- **Number 8** (`number8`, number).
- **Number 9** (`number9`, number).
- **Number 10** (`number10`, number).
- **Yes/No 1** (`boolean1`, boolean).
- **Yes/No 2** (`boolean2`, boolean).
- **Yes/No 3** (`boolean3`, boolean).
- **Yes/No 4** (`boolean4`, boolean).
- **Yes/No 5** (`boolean5`, boolean).
- **Yes/No 6** (`boolean6`, boolean).
- **Yes/No 7** (`boolean7`, boolean).
- **Yes/No 8** (`boolean8`, boolean).
- **Yes/No 9** (`boolean9`, boolean).
- **Yes/No 10** (`boolean10`, boolean).

## How to use it

Supply valid JSON text to **Existing JSON**. Enter each wanted path in
the slot matching its value's type and select the correspondingly numbered
output token. Unused paths use typed defaults. Missing matches and wrong
types can produce an invalid token rather than a default; use an error
branch. Read uses JSONPath and returns the first match.

Try the [first Build and Read example](Getting-Started#make-and-read-your-first-json)
and see [paths and defaults](Paths-and-Behavior).


[Troubleshooting](Troubleshooting)
