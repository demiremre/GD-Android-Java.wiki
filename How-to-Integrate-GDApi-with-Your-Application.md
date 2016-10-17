## Include GDApi using Android Studio

There are two required files to use our GDApi:
* gdapi.jar
* google play services

### _Adding gdapi.jar and Google play services as dependency_

Firstly, as you can see at the picture below, after downloading _gdapi.jar_ file from our page, it is supposed to be placed into "libs" folder under your project. Copy _gdapi.jar_ file and paste it into "libs" folder.

<img src="http://www.gamedistribution.com/images/gd-android/gdand1.png">

Secondly and finally, the library is supposed to be included and compiled at "build.gradle". There are two different ways to do it. The pictures below illustrate how to do it. 

<img src="http://www.gamedistribution.com/images/gd-android/gdand2.png" width="700">
<img src="http://www.gamedistribution.com/images/gd-android/gdand3.png" width="700">

## How to use it

### _Initialize_

There are three parameters required to invoke init function: Game id, user id and activity context which is required to show the ad in.

<img src="http://www.gamedistribution.com/images/gd-android/gdand4.png" width="700">

### _Request Ad_

There are two types ads which the developer can request for: Interstitial and banner ads.

**Interstitial ads** are full screen ads that cover the interface of their host application. They're typically displayed at natural transition points in the flow of an application, such as between activities or during the pause between levels in a game. 

**Banner ads** are rectangular graphic display that stretches across bottom of a website.

The picture below demonstrates how to request for banner and interstitial ads using GDApi. It uses **_ShowBanner()_** function to request and the function gets parameter as a json string.

<img src="http://www.gamedistribution.com/images/gd-android/gdand5.png" width="700">


### _Events_

<img src="http://www.gamedistribution.com/images/gd-android/gdand6.png" width="700">
<img src="http://www.gamedistribution.com/images/gd-android/gdand7.png" width="700">















