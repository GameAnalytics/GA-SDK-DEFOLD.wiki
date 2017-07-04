Business events are used to track in-app purchases with real money.

> :information_source:  
> Mobile games can be hacked and distributed illegally.  
> Hacking an app will often involve faking/simulating all purchase requests. This will result in several Business events being sent to GameAnalytics for transactions that never occurred.
>  
> GameAnalytics provide the option of **receipt validation** for each purchase sent to GA servers. This process can ensure that revenue metrics reflect the actual spending in your game.

>:warning: 
> Some configuration is needed before receipt validation will be active.  
> Read information about validation and requirements for different platforms [here](http://www.gameanalytics.com/docs/purchase-validation).

Receipt validation in Corona is supported for the following stores.
 - **App Store** (iOS)
 - **Google Play Store** (Android)

Go to [gameanalytics.addBusinessEvent()](gameanalytics.addBusinessEvent()) to see how to send a business event.

&nbsp;

[**NEXT &nbsp;→**](Resource-Event)