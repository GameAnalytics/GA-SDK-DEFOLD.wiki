### Overview

Enable manual session handling.

This will disable the automatic session stop/start when the app goes to background/foreground and it is then needed to call [gameanalytics.endSession()](gameanalytics.endSession()) & [gameanalytics.startSession()](gameanalytics.startSession()) manually. Remember to call [gameanalytics.endSession()](gameanalytics.endSession()) when the app is going to background. The first session will always be started automatically when [gameanalytics.initialize()](gameanalytics.initialize()) is called.


### Syntax

	gameanalytics.setEnabledManualSessionHandling( flag )

#### flag <sup>(required)</sup>
_Boolean._  Enable or disable manual session handling.


### Examples

``````lua
gameanalytics.setEnabledManualSessionHandling( true )
``````

<br><br>
[**NEXT &nbsp;→**](gameanalytics.setCustomDimension01())