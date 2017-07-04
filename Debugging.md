The SDK is designed to be as silent as possible and use very few resources. You will therefore not get much information by default in your development console.  

We have 2 different debug log types that can be enabled / disabled (at any time or during [configuration](Configuring-game.project)).
* info log
* verbose log

Info log
-----------
Short messages will be output when enabled explaining when some action is being performed by the SDK. Sometimes cropping text / values to make it more readable.

Enable info log when implementing the SDK - remember to **turn it off** in production!
``` lua
gameanalytics.setEnabledInfoLog(true)
```

``` ShellSession
 Info/GameAnalytics: Add DESIGN event: {eventId:someEvent, value:0}
 Info/GameAnalytics: Add DESIGN event: {eventId:someOtherEvent, value:100}
 Info/GameAnalytics: Add ERROR event: {severity:info, message:This is some in}
```

Verbose Log
-------------
Console output when each event is added (all fields) in JSON string format. This is the data being submitted to the GA servers for each event.

Enable verbose log when troubleshooting events.
``` lua
gameanalytics.setEnabledVerboseLog(true)
```

This can result in a lot of text. When troubleshooting/debugging events it is therefore recommended to enable/disable when performing the action that need inspection.

Troubleshooting example.
``` lua
 -- enable verbose log
 gameanalytics.setEnabledVerboseLog(true)
 -- add event you need to troubleshoot / inspect
gameanalytics.addDesignEvent {
    eventId = "Some:Event",
    value = 100
}
 -- disable verbose log 
 gameanalytics.setEnabledVerboseLog(false)

```

Go to [gameanalytics.setEnabledInfoLog()](gameanalytics.setEnabledInfoLog()) or [gameanalytics.setEnabledVerboseLog()](gameanalytics.setEnabledVerboseLog()) for more information on how to use these functions.

&nbsp;

[**NEXT &nbsp;→**](Verify-Implementation)
