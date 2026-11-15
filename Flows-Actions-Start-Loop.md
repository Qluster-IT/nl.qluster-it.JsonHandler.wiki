# Start Flowcard with Loop

[Home](Home) › [Flow cards](Flows) › [Actions](Flows-Actions) › Start Flowcard with Loop

Starts a named trigger for each collection item.

Card ID: `action__loop__text1`.

This action is marked for Advanced Flow.

## Contents

- [Arguments](#arguments)
- [Output tokens](#output-tokens)
- [How to use it](#how-to-use-it)

## Arguments

- **Loopnaam** (`name`, select or type; optional).
- **Tag** (`namebytag`, text; optional).
- **Collection** (`loop`, text; required).
- **Text 1** (`text1`, text; optional).
- **Yes** (`waittofinish`, yes/no; optional).

## Output tokens

This card declares no output tokens.

## How to use it

Use the selected **Loopnaam**, or leave it empty and supply the name via
**Tag**; the selected name takes precedence. **Collection** must be JSON
text representing an array or object. **Text 1** is passed to the trigger.
**Wait to Finish** defaults in the listener to waiting unless explicitly
false; No does not guarantee completion of downstream work. Invalid JSON
fails the action, while an empty collection produces no iterations.

Follow the [complete loop example](Looping#a-small-example), including
timing and type details.


[Troubleshooting](Troubleshooting)
