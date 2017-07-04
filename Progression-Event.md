Progression events are used to track **attempts at completing** some part of a game (level, area). A defined area follow a 3 tier hierarchy structure (could be world:stage:level) to indicate what part of the game the player is trying to complete.

When a player is starting a progression attempt a **start** event should be added.
When the player then finishes the attempt a **fail** or **complete** event should be added along with a score if needed.

Add a progression **start** event.
``` lua
gameanalytics.addProgressionEvent {
    progressionStatus = "Start",
    progression01 = "world01",
    progression02 = "stage01",
    progression03 = "level01"
}
```

It is not required to use all 3 if your game does not have them.
* progression01
* progression01 and progression02
* progression01 and progression02 and progression03



Go to [gameanalytics.addProgressionEvent()](gameanalytics.addProgressionEvent()) for more information on how to send a progression event.


> :information_source:  
> For more information on the progression event go [here](http://www.gameanalytics.com/docs/ga-data/).

&nbsp;

[**NEXT &nbsp;→**](Error-Event)