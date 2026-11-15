# HomeyScript integration

[Home](Home) · [Integrations](Integrations)

HomeyScript can optionally receive the JSON object built by JSON Handler.
Passing one JSON text argument keeps related values together; the script
still needs to parse that text.

## Set up and test

1. Install [HomeyScript](https://homey.app/a/com.athom.homeyscript/).
2. Follow [Send one object to HomeyScript](Examples#send-one-object-to-homeyscript).
3. Connect Build's **JSON** output to the script card's first argument.
4. Use the example's `JSON.parse(args[0])` and confirm the test script returns
   the expected `Kitchen` value.

Parse the argument once rather than treating it as executable code.
JSON Handler Flow cards are not HomeyScript API methods, and a script does
not automatically save the object for later runs. Handle malformed input and
keep private values out of shared scripts.
