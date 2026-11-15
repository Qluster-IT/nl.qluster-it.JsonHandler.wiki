# This Flowcard started (1 text)

[Home](Home) › [Flow cards](Flows) › [Triggers](Flows-Triggers) › This Flowcard started (1 text)

Starts once per matching loop item.

Card ID: `trigger__loop__text1`.

## Contents

- [Arguments](#arguments)
- [Output tokens](#output-tokens)
- [How to use it](#how-to-use-it)

## Arguments

- **Loopname** (`name`, select or type; required).

## Output tokens

- **Item as text** (`loopvaluestring`, string).
- **Item as number** (`loopvaluenumber`, number).
- **Item as yes/no** (`loopvalueboolean`, boolean).
- **Key** (`loopkey`, string).
- **Index** (`loopindex`, number).
- **Text 1 (argument)** (`text1`, string).

## How to use it

Save and enable this trigger with a name matching the loop action.
Each item produces its matching typed token; the unused item tokens
contain defaults. **Key** is a property name or an array index as text;
**Index** is the zero-based array index or `-1` for an object. The
optional action text appears as **Text 1 (argument)**.

Follow the [complete loop example](Looping#a-small-example).


[Troubleshooting](Troubleshooting)
