Resource events are used to register the flow of your in-game economy (virtual currencies) - the **Sink** (subtract) and the **Source** (add) for each virtual currency.

>:information_source:  
>Before calling the resource event it is needed to specify what discrete values can be used for currencies and item types in the [Configuration phase](Configuration).


**Source** (add) Gem currency from an in-app purchase.
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addResourceEvent {
    flowType = "Source",
    currency = "Gems",
    amount = 400,
    itemType = "IAP",
    itemId = "Coins400"
}
````

**Sink** (subtract) Gem currency to buy an item.
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addResourceEvent {
    flowType = "Sink",
    currency = "Gems",
    amount = 400,
    itemType = "Weapons",
    itemId = "SwordOfFire"
}
````

**Sink** (subtract) Gem currency to **Source** (buy) some amount of another virtual currency (BeamBooster).
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addResourceEvent {
    flowType = "Sink",
    currency = "Gems",
    amount = 100,
    itemType = "Boosters",
    itemId = "BeamBooster5Pack"
}
gameanalytics.addResourceEvent {
    flowType = "Source",
    currency = "BeamBooster",
    amount = 5,
    itemType = "Gems",
    itemId = "BeamBooster5Pack"
}
````

**Sink** (subtract) 3 BeamBooster currency that were used during a level.
``` lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.addResourceEvent {
    flowType = "Sink",
    currency = "BeamBooster",
    amount = 3,
    itemType = "Gameplay",
    itemId = "BeamBooster5Pack"
}
```

<br>

Go to [gameanalytics.addResourceEvent()](gameanalytics.addResourceEvent()) for more information on how to send a resource event.


> :warning:
> Be careful to **not** call the resource event too often ! 
> 
> In a game where the user collect coins fairly fast you should **not** call a Source event on each pickup. Instead you should count the coins and send a single Source event when the user either complete or fail the level.


> :information_source:  
> For more information on the resource event go [here](http://www.gameanalytics.com/docs/ga-data/) .

&nbsp;

[**NEXT &nbsp;→**](Progression-Event)