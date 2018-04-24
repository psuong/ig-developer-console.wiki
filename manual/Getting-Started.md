# Getting Started #

To set up a scene properly to use the Developer Console, you can copy and paste the following from the 
`Developer-Console.unity` scene.

![copy-paste](../images/copy-paste.png)

The `Developer Console` gameObject is a UI which is responsible for:

* Displaying the Console information
* Interacting with the Console to execute commands

Meanwhile, the `[Console Command Executor]` contains a script, `ConsoleCmdExecutor`, which is responsible 
for translating the console command's string input into their respective types (e.g. 50 is an `int` while 
50.0 is a `float`.

## How is everything hooked up? ##
The console command input uses the UI's `UnityEvent` to send a string to the `ConsoleCmdExecutor`, where 
the string is split and each argument is parsed into their respective types. Once parsed, the arguments are 
used to invoke a **Relative Event** or **Global Event** based on the number of arguments.

For example:

* `killall` is considered a **Global Event** since there is only *1* argument.
* `heal 32606 50.0` is considered a **Relative Event** since there is more than one argument.

The reason behind this is that currently, as of .NET 3.5 version, the `RelativeEventHandler` and `GlobalEventHandler`
work differently.
