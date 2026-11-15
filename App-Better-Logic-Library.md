# Better Logic Library integration

[Home](Home) · [Integrations](Integrations)

BLL can optionally store JSON text between Flow runs. JSON Handler builds
or reads the supplied text; it does not automatically persist the result.
This is a storage connection, not BLL expression decoding inside JSON Handler.

## Set up and test

1. Install BLL and create a text variable initialized to a valid small JSON
   object or array.
2. Read that variable and pass the text to the relevant JSON Handler input.
3. Build a harmless change, then save Build's **JSON** output back to the
   variable using BLL's text-variable action.
4. Read it again and verify the test property.

Follow [storage and BLL guidance](Integrations#better-logic-library) and
[BLL's lists and JSON guide](https://github.com/Qluster-IT/nl.qluster-it.BetterLogicLibrary/wiki/BLL-Lists-JSON).
Concurrent read-modify-write Flows can overwrite each other's changes.
Keep JSON as data and do not execute received JSON as JavaScript.
