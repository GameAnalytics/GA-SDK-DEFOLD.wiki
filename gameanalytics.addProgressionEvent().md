### Overview

Add new progression event.


### Syntax

	gameanalytics.addProgressionEvent( options )

#### options <sup>(required)</sup>
_Table._ Required paramaters: 
* **progressionStatus** (String): status of added progression, value must be 'Start', 'Complete' or 'Fail' 
* **progression01** (String): 1st progression e.g. world01

Optional parameters: 
* **progression02** (String): 2nd progression e.g. level01 
* **progression03** (String): 3rd progression e.g. phase01 
* **score** (Number): the player's score


### Examples

``````lua
gameanalytics.addProgressionEvent {
    progressionStatus = "Start",
    progression01 = "world01"
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    score = 100
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Fail",
    progression01 = "world01",
    progression02 = "level01"
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    progression02 = "level01",
    score = 100
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Start",
    progression01 = "world01",
    progression02 = "level01",
    progression03 = "phase01"
}
gameanalytics.addProgressionEvent {
    progressionStatus = "Complete",
    progression01 = "world01",
    progression02 = "level01",
    progression03 = "phase01",
    score = 100
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addDesignEvent())