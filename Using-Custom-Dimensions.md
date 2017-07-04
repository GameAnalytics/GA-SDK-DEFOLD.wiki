GameAnalytics support the use of 3 custom dimensions.

* Custom01
* Custom02
* Custom03

During the game it is possible to set the **active** value for each custom dimension dynamically. Once a dimension is set it will be **persisted** across sessions/game-start and automatically be added to these event categories.
* Business
* Resource
* Progression

Setting each custom dimension. To reset a set custom dimension simply just set it to empty string
``` lua
gameanalytics.setCustomDimension01("ninja")
gameanalytics.setCustomDimension02("dolphin")
gameanalytics.setCustomDimension03("horde")

-- reset custom dimension 3
gameanalytics.setCustomDimension03("") 
```

Go to [gameanalytics.setCustomDimension01()](gameanalytics.setCustomDimension01()), [gameanalytics.setCustomDimension02()](gameanalytics.setCustomDimension02()) or [gameanalytics.setCustomDimension03()](gameanalytics.setCustomDimension03()) for more information on how to set a custom dimension.


> :information_source: 
> Read more about custom dimensions [here](http://www.gameanalytics.com/docs/custom-dimensions).

&nbsp;

[**NEXT &nbsp;→**](User-Information)