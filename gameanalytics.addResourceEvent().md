### Overview

Add new resource event. 

Resources events are used to track your in-game economy. From setting up the event you will be able to see three types of events in the tool. Flow, the total balance from currency spent and rewarded. Sink is all currency spent on items, and lastly source, being all currency rewarded in game.


### Syntax

	gameanalytics.addResourceEvent( options )

#### options <sup>(required)</sup>
_Table._ Required paramaters: 
* **flowType** (String): Add ('Source') or substract ('Sink') resource, value must be 'Source' or 'Sink'
* **currency** (String): one of the available resource currencies 
* **amount** (Number): amount sourced or sinked, must be greater than zero 
* **itemType** (String): one of the available item types 
* **itemId** (String): item id, max length=32


### Examples

``````lua
gameanalytics.addResourceEvent {
    flowType = "Sink",
    currency = "gold",
    amount = 10,
    itemType = "lives",
    itemId = "5lives"
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addProgressionEvent())