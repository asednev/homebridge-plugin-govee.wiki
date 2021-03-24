##  Preface

Out of the box, Home app for iOS 14 and macOS 11 Big Sur does not provide a way to create automations based on values (or ranges) for temperature and humidity. Fortunately, HomeKit platform supports such automations. App Store has several 3rd party apps that can help to create and manage such automations.

This article will walk you through the configuration of humidity based automations using [Controller for HomeKit](https://apps.apple.com/us/app/controller-for-homekit/id1198176727) app for iOS.

## Prerequisites

You will need the following

* Accessory connected to your HomeKit that produces temperature or humidity values
* Accessory connected to your HomeKit that you want to control (e.g. smart outlet)
* [Controller for HomeKit](https://apps.apple.com/us/app/controller-for-homekit/id1198176727) app installed on your iPhone

## Controller for HomeKit

1. Open Controller app. 
   
   ![](https://github.com/asednev/homebridge-plugin-govee/blob/master/assets/IMG_0219.jpg?raw=true)
1. Go to "Automations", tap "+" to create a new automation. 
1. Type in the name (e.g. "Low humidity") and select "Event-based"

   ![](https://raw.githubusercontent.com/asednev/homebridge-plugin-govee/master/assets/IMG_0220.jpg)
1. Under section `IF One of These Events Occur`
   1. tap "+ Add Start Event"
   1. select Accessory
   1. _(navigate through menus - selection room, then select an accessory)_
   1. select desired characteristic e.g. "Current Relative Humidity"
    
   ![](https://raw.githubusercontent.com/asednev/homebridge-plugin-govee/master/assets/IMG_0225.jpg)
   1. **very important:** select "Any value" _(don't be tempted to specify a numberic value quite yet)_

   ![](https://raw.githubusercontent.com/asednev/homebridge-plugin-govee/master/assets/IMG_0226.jpg)
   1. tap "Save"
1. Under section `AND The Following Conditions are Met`
   1. tap "+ Add Condition"
   1. select Accessory
   1. navigate the menus and select the same accessory and characteristic as in the previous step (e.g. "Current Relative Humidity")
   1. select desired comparison operator (e.g. "less than or equal to")
   1. specify a target value (e.g. 45)
   
   ![](https://raw.githubusercontent.com/asednev/homebridge-plugin-govee/master/assets/IMG_0228.jpg)
   1. tap "Save"
1. Under section `THEN Execute These Scenes`
   1. tap "+ Add Scene"
   1. tap "+" in the toolbar
   1. give new scene a name (e.g. "Turn On Outlet")
   1. tap "+" at the bottom, select outlet to control, and desired end state e.g. "on"
   
   ![](https://raw.githubusercontent.com/asednev/homebridge-plugin-govee/master/assets/IMG_0229.jpg)
1. Lastly, don't forget to toggle on "Activate Automation".
   
   ![](https://raw.githubusercontent.com/asednev/homebridge-plugin-govee/master/assets/IMG_0230.jpg)