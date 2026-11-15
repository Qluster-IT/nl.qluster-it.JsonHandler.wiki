# Build JSON (1*3 arguments)

[Home](Home) › [Flow cards](Flows) › [Actions](Flows-Actions) › Build JSON (1*3 arguments)

Build with up to 1 values of each type.

Card ID: `action__set__text1_number1_boolean1`.

## Contents

- [Arguments](#arguments)
- [Output tokens](#output-tokens)
- [How to use it](#how-to-use-it)

## Arguments

- **Existing JSON** (`json`, text; optional).
- **Property Path Text 1** (`property_text1`, text; optional).
- **Text 1** (`text1`, text; optional).
- **Property Path Number 1** (`property_number1`, text; optional).
- **Number 1** (`number1`, number; optional).
- **Property Path Yes/No 1** (`property_boolean1`, text; optional).
- **Yes/No 1** (`boolean1`, yes/no; optional).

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
