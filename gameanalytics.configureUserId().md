### Overview

Set a custom unique user_id identifying the user. Can only be used when custom user id has been enabled during [configuration](Configuring-game.project). Initializes SDK once it is called.


### Syntax

    gameanalytics.configureUserId( id )

##### id <sup>(required)</sup>
_String._ The custom id. Must be non-empty.


### Examples

``````lua
gameanalytics.configureUserId( "my_custom_id" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addBusinessEvent())