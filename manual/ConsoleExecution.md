# Console Execution #

Any method subscribed through the `GlobalEventHandler` or `RelativeEventHandler` can be 
invoked by the `Developer Console`. Since each event is a `string` type, you can write the 
event name into the input field and execute the event. 

The only caveat is that events triggered through the console must not have spaces or any 
character that acts as the input's delimiter. For example,

```
heal all
```

vs

```
healall
```

The former, "heal all" would be parsed as [eventName] [arg0] and attempt to invoke an event "heal" 
and pass an argument "all" indicating that the method subscribed must take a `string` parameter. **If** 
no method exists, nothing will happen. Whereas, "healall" will just be passed [eventName] and invoke 
any subscribed method with an event signature as "healall".

## Logging Console Ouputs ##
To log an event to the console, for each method subscribed, simply invoke `ConsoleOutput.Log(string:message, Color:textColor)`.

```
using ConsoleUI;
using GlobalEvents;
using UnityEngine;

public class Health : MonoBehaviour {

    private float health;

    private void OnEnable() {
        RelativeEventHandler.SubscribeEvent("heal", this, "Heal");
    }

    private void OnDisable() {
        RelativeEventHandler.UnsubscribeEvent("heal", this, "Heal");
    }

    private void Heal(float amount) {
        health += amount;
        ConsoleOutput.Log(string.Format("{0} healed {1} units!", this.name, amount), Color.green);
    }
}
```

You can pass a richtext formatted string to bold, italicize, or colourize different parts of the message.