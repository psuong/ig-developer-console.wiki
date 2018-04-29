# Console #
The Developer Console relies on the `GlobalEventHandler` to handle interactions between the 
command line and the game.

If you're familar with Unix's, Elder Scrolls', Fallout's terminal/console then this console 
acts similar to it.

The Console uses Unity's standard UI to receive inputs. Majority of the work is done through 
the gameObject, `[Console Cmd Executor]`.

## Console UI ##
The `ConsoleUI` component is a simple component which allows any bound key to enable the 
`Developer Console` and allow interactions with the command line.

The default key to show the `Developer Console` is the backtick key, `.

When enabled, the default console looks like the following.

![default-console](https://github.com/psuong/ig-developer-console/blob/develop/images/developer-console-ui.png)

## Interacting with the Console ##
The input located on the bottom of the window is where users interact with the system. Console 
commands are separated by a delimiter, which is usually a space in between each command.

The delimiter can be changed in the `ConsoleCmdExecutor`. The delimiter field is only a `char` field, 
so the space can be replaced by any character that seems reasonable. I would avoid using common 
alphanumeric characters and go for special characters.

![delimiter-field](https://github.com/psuong/ig-developer-console/blob/develop/images/delimiter.png)

### Custom Regexes ###
To "understand" what the user inputs in the input field, custom regular expressesions can be defined. 
If the `Use Custom Regex Pattern` is enabled, a custom inspector shows up which defines expressions 
which are reasonable for: 

* events (the event name format)
* booleans (boolean format, typically just true or false)
* characters (any alphanumeric or special character)
* integers (any numeric value without a decimal point)
* floats (any numeric value defined with a decimal point)
* strings (any character)

But, ***any*** pattern can be defined here. These patterns are then parsed into their respective types, e.g.
float string to float value, int string to integer value, etc.

![custom-regex](https://github.com/psuong/ig-developer-console/blob/develop/images/regexes.png)

Note: All of the regex patterns are defined as regular strings. The regex patterns are passed into the
`ArgParser` class which will initialize the strings are string literals for pattern matching.

Character delimiters are used to pass arguments into the command line and currently the console only supports 
invoking relative events with supplied arguments. Global events with arguments are currently not supported 
through the command line is currently being worked on.

Example:
```
Stop 32606
```

This will execute a relative event "Stop" for an object whose instance Id is 32606. Likewise, a global event 
would be formatted like this:

```
Pause
```

**Note: Case doesn't matter, it's entirely up to you as the developer/designer to figure what which case works best.**

### Console Input ###
The `Developer Console` has two nested child objects:

* `Console Input`
* `Console Output`

The `Console Input` contains Unity Events, with the following methods registered:

* `ConsoleCmdExecutor.TryExecuteCommand`
  * Performs the parsing of the inputs in to their respective types and invokes the global/relative event
  * Executing an event with one or more arguments invokes a Relative Event, while invoking an event with 
  no arguments invokes a Global Event

* `ConsoleInput.SetEmptyField`
  * Makes the input field empty once enter has been preessed

* `CommandHistory.AddConsoleCmd`
  * Stores the unique console input into the history
  * Allows pressing up to access the most recent recent input entered
