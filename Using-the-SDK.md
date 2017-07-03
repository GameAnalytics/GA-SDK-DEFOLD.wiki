Now we should be ready for adding code to activate the SDK!  
There are 3 phases the SDK will go through.  

1. configuration
2. initialization
3. adding events or changing dimensions

&nbsp;

**Configuration** calls configure settings for the SDK and some will **not** be able to be altered after initialize has been called. Read more about configuration [here](Configuring-game.project).

**Initialize** call will start the SDK and activate the first session. The SDK is automatically intialized when the Defold GameAnalytics extension is loaded. It uses the keys set in the game.project file.

Once the project dependency has been added the SDK should be ready use from any lua script in the project.

&nbsp;

[**NEXT &nbsp;→**](About-Events)