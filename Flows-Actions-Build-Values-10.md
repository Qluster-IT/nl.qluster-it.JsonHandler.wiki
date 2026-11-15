# Build JSON (10*3 arguments)

[Home](Home) › [Flow cards](Flows) › [Actions](Flows-Actions) › Build JSON (10*3 arguments)

Build with up to 10 values of each type.

Card ID: `action__set__text10_number10_boolean10`.

## Contents

- [Arguments](#arguments)
- [Output tokens](#output-tokens)
- [How to use it](#how-to-use-it)

## Arguments

- **Existing JSON** (`json`, text; optional).
- **Property Path Text 1** (`property_text1`, text; optional).
- **Text 1** (`text1`, text; optional).
- **Property Path Text 2** (`property_text2`, text; optional).
- **Text 2** (`text2`, text; optional).
- **Property Path Text 3** (`property_text3`, text; optional).
- **Text 3** (`text3`, text; optional).
- **Property Path Text 4** (`property_text4`, text; optional).
- **Text 4** (`text4`, text; optional).
- **Property Path Text 5** (`property_text5`, text; optional).
- **Text 5** (`text5`, text; optional).
- **Property Path Text 6** (`property_text6`, text; optional).
- **Text 6** (`text6`, text; optional).
- **Property Path Text 7** (`property_text7`, text; optional).
- **Text 7** (`text7`, text; optional).
- **Property Path Text 8** (`property_text8`, text; optional).
- **Text 8** (`text8`, text; optional).
- **Property Path Text 9** (`property_text9`, text; optional).
- **Text 9** (`text9`, text; optional).
- **Property Path Text 10** (`property_text10`, text; optional).
- **Text 10** (`text10`, text; optional).
- **Property Path Number 1** (`property_number1`, text; optional).
- **Number 1** (`number1`, number; optional).
- **Property Path Number 2** (`property_number2`, text; optional).
- **Number 2** (`number2`, number; optional).
- **Property Path Number 3** (`property_number3`, text; optional).
- **Number 3** (`number3`, number; optional).
- **Property Path Number 4** (`property_number4`, text; optional).
- **Number 4** (`number4`, number; optional).
- **Property Path Number 5** (`property_number5`, text; optional).
- **Number 5** (`number5`, number; optional).
- **Property Path Number 6** (`property_number6`, text; optional).
- **Number 6** (`number6`, number; optional).
- **Property Path Number 7** (`property_number7`, text; optional).
- **Number 7** (`number7`, number; optional).
- **Property Path Number 8** (`property_number8`, text; optional).
- **Number 8** (`number8`, number; optional).
- **Property Path Number 9** (`property_number9`, text; optional).
- **Number 9** (`number9`, number; optional).
- **Property Path Number 10** (`property_number10`, text; optional).
- **Number 10** (`number10`, number; optional).
- **Property Path Yes/No 1** (`property_boolean1`, text; optional).
- **Yes/No 1** (`boolean1`, yes/no; optional).
- **Property Path Yes/No 2** (`property_boolean2`, text; optional).
- **Yes/No 2** (`boolean2`, yes/no; optional).
- **Property Path Yes/No 3** (`property_boolean3`, text; optional).
- **Yes/No 3** (`boolean3`, yes/no; optional).
- **Property Path Yes/No 4** (`property_boolean4`, text; optional).
- **Yes/No 4** (`boolean4`, yes/no; optional).
- **Property Path Yes/No 5** (`property_boolean5`, text; optional).
- **Yes/No 5** (`boolean5`, yes/no; optional).
- **Property Path Yes/No 6** (`property_boolean6`, text; optional).
- **Yes/No 6** (`boolean6`, yes/no; optional).
- **Property Path Yes/No 7** (`property_boolean7`, text; optional).
- **Yes/No 7** (`boolean7`, yes/no; optional).
- **Property Path Yes/No 8** (`property_boolean8`, text; optional).
- **Yes/No 8** (`boolean8`, yes/no; optional).
- **Property Path Yes/No 9** (`property_boolean9`, text; optional).
- **Yes/No 9** (`boolean9`, yes/no; optional).
- **Property Path Yes/No 10** (`property_boolean10`, text; optional).
- **Yes/No 10** (`boolean10`, yes/no; optional).

## Output tokens

- **JSON** (`json`, string).

## How to use it

Leave **Existing JSON** empty for a new object, or supply valid JSON text.
Fill a path and its corresponding value; leave unused paths empty.
The **JSON** output is a new text token. Text, number and yes/no values are written in that order; match each numbered path to its value.
Build paths are dot-split and have an important existing-parent limitation;
read [Build paths](Paths-and-Behavior#build-paths) before updating nested data.

Try the [first Build and Read example](Getting-Started#make-and-read-your-first-json).


[Troubleshooting](Troubleshooting)
