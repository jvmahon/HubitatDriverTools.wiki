# Welcome to the notificationTools wiki.

## General Characteristics

## External Interfaces

The following method are exposedto be
`````
void	notificationTools_refresh(ep = null )
`````
## methods your driver should define
In order to notificationTools_refresh, your driver **may, but is not required to,** define the following methods:
`````
Map<Integer,List> getStoredNotificationList(ep = null )
`````
The getStoredNotificationList function returns a Map which identifies the notifications supported by your end-device. 

## Endpoint Handling

## Notifications Supported
This library supports the following Z-Wave Notification Types and Subtypes (see Zwave Document SDS13713)

| Event# | Name | Event Values | Capability or Attribute| Notes |
| ----- | ---- | ------------ | ----------------------- | ----- |
0x01 | Smoke Alarm | 1, 2 <br> 4, 5, 7, 8 | Capability "SmokeDetector" <br> Capability "Consumable"|  |
0x02 | CO Alarm  | 1, 2 <br> 4, 5, 7 | Capability "CarbonMonoxideDetector" <br> Capability "Consumable"|  |
0x03 | CO2 Alarm   | 1, 2 <br> 4, 5, 7 | attribute "carbonDioxideDetected" <br> Capability "Consumable"| Add custom "carbonDioxideDetected" attribute to your driver definition section |
0x04 | Heat Alarm    | 1, 2, 3, 4, 5, 6, 8, 12, 13 <br> 8, 10, 11 | attribute "heatAlarm" <br> Capability "Consumable"| Add custom "heatAlarm" attribute to your driver definition section <br> "heatAlarm" can have the enumerated values["normal", "overheat", "underheat", "rapidRise", "rapidFall"] |
0x05 | Water Alarm | 1, 2 <br> 5 | Capability "WaterSensor" <br> Capability "FilterStatus"| |
0x06 | Access Control | 1, 2 <br> 3, 4, 9 <br> 5, 6 <br> 7, 8 | Capability "ContactSensor" <br> Capability "TamperAlert" <br> Capability "ShockSensor" <br> Capability "MotionSensor" | * Note that the ShockSensor capability has been used for glass breakage detectors
0x07 | Home Security
0x12 | Gas Alarm
0x14 | Siren
0x15 | Water Valve
0x18 | Gas Detector
0x22 | Presence


## Code Notes / Please Contribute . . .


## Status / Next Steps

## Version History

