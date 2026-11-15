# Build JSON (5 Json's)

[Home](Home) › [Flow cards](Flows) › [Actions](Flows-Actions) › Build JSON (5 Json's)

Insert up to 5 parsed JSON values.

Card ID: `action__set__json5`.

## Contents

- [Arguments](#arguments)
- [Output tokens](#output-tokens)
- [How to use it](#how-to-use-it)

## Arguments

- **Existing JSON** (`json`, text; optional).
- **Property Path Json 1** (`property_json1`, text; optional).
- **Json 1** (`json1`, text; optional).
- **Property Path Json 2** (`property_json2`, text; optional).
- **Json 2** (`json2`, text; optional).
- **Property Path Json 3** (`property_json3`, text; optional).
- **Json 3** (`json3`, text; optional).
- **Property Path Json 4** (`property_json4`, text; optional).
- **Json 4** (`json4`, text; optional).
- **Property Path Json 5** (`property_json5`, text; optional).
- **Json 5** (`json5`, text; optional).

## Output tokens

- **JSON** (`json`, string).

## How to use it

Leave **Existing JSON** empty for a new object, or supply valid JSON text.
Fill a path and its corresponding value; leave unused paths empty.
The **JSON** output is a new text token. Each nonempty Json input is parsed as JSON before insertion; malformed JSON fails the card.
Build paths are dot-split and have an important existing-parent limitation;
read [Build paths](Paths-and-Behavior#build-paths) before updating nested data.

Try the [array insertion example](Examples#insert-a-whole-array).


[Troubleshooting](Troubleshooting)
