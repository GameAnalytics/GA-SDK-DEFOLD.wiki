### Overview

Add new error event.

Used to track custom error events in the game. You can group the events by severity level and attach a message.


### Syntax

	gameanalytics.addErrorEvent( options )

##### options <sup>(required)</sup>
_Table._ Required paramaters: 
* **severity** (String): severity of error, value must be 'Critical', 'Debug', 'Error', 'Info' or 'Warning' 

Optional parameters: 
* **message** (String): error message


### Examples

``````lua
gameanalytics.addErrorEvent {
    severity = "Critical",
    message = "This is a message!!"
}
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setEnabledInfoLog())