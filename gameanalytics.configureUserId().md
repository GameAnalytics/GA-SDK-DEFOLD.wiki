### Overview

Set a custom unique user_id identifying the user. Can only be used when custom user id has been enabled during [configuration](Configuring-game.project).


### Syntax

    gameanalytics.configureUserId( id )

##### id <sup>(required)</sup>
_[String](http://docs.coronalabs.com/api/type/String.html)._ The custom id. Must be non-empty.


### Examples

``````lua
local gameanalytics = require 'plugin.gameanalytics_v2'

gameanalytics.configureUserId( "my_custom_id" )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.addBusinessEvent())