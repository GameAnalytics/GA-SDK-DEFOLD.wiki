### Overview

Add new design event.

Used to track any type of design event that you want to measure i.e. GUI elements or tutorial steps. Custom dimensions are not supported for design events.


### Syntax

	gameanalytics.addDesignEvent( options )

#### options <sup>(required)</sup>
_Table._ Required paramaters: 
* **eventId** (String): The event string can have 1 to 5 parts. The parts are separated by ':' with a max length of 64 each. e.g. `"world1:kill:robot:laser"` 

Optional parameters: 
* **value** (Number): number value of event


### Examples

``````lua
gameanalytics.addDesignEvent {
    eventId = "design:event"
}
gameanalytics.addDesignEvent {
    eventId = "design:event",
    value = 10
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addErrorEvent())