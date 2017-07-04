Every game is special. Therefore some needed events might not be covered by our [other event types](About Events). The **design event** is available for you to add your own event-id hierarchy. 

>:information_source:
> Please note that custom dimensions and progression filters will not be added on design and error events. Therefore you cannot (at the moment) filter by these when viewing design or error metrics.


To add a design event call the following method.
``` lua
gameanalytics.addDesignEvent {
    eventId = "Kill:Sword:Robot"
}
```

It is also possible to add a float value to the event.  
This will (in addition to **count**) make the **mean** and **sum** aggregation available in the tool.

``` lua
gameanalytics.addDesignEvent {
    eventId = "BossFights:FireLord:KillTimeUsed",
    value = 234
}
```


Go to [gameanalytics.addDesignEvent()](gameanalytics.addDesignEvent()) for more information on how to send a resource event.


> :warning:  
> It is important to not generate an excessive amount of unique nodes possible in the event hierarchy tree.  
>
> A bad implementation example.  
> [level_name]:[weapon_used]:[damage_done]  
>  
> level_name could be 100 values, weapon_used could be 300 values and damage_done could be 1-5000 perhaps.
> This will generate an event hierarchy with:  
>  
> 100 * 300 * 5000 = 1.5M possible nodes.  
>
> This is far too many. Also the damage should be put as a value and not in the event string. The processing will perhaps be blocked for a game doing this and cause other problems when browsing our tool.  
>  
> The maximum amount of unique nodes generated should be around 10k.  


> :information_source:  
> Please read our event guide [here](http://www.gameanalytics.com/docs/ga-data/).
> You will get the most benefit of GameAnalytics when understanding **what** and **how** to track.

&nbsp;

[**NEXT &nbsp;→**](Using-Custom-Dimensions)