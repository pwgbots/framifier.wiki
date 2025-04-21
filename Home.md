# Welcome to the FRAMifier wiki!

> [!NOTE]
> For now, this is no more than a scratchpad for ideas, known bugs, etc.

## Conceptual issues to resolve
The main conceptual issue I'm chewing on is how aspects on connections between functions should be interpreted.   
Currently, aspects are associated with the function (tail node) of the last connection they were added to. This is not sound.

To properly simulate **dynamic** system behavior, aspects should be like variables that can take on new values.   
_(to be continued)_

## Programming issues to resolve
Aspects displayed on connections can be selected (will turn red) and then deleted (using the X-button on the left).
When the same aspect (names are unique) is added to multiple connections, deleting an aspect will only remove it from the connection on which it is selected.