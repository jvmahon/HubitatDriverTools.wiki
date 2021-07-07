# Welcome to the notificationTools wiki.

## 1. Summary of Tool Characteristics
<table>
<thead>
  <tr>
    <th>Description</th>
    <th>This library implements notifications for notification class version 8 as identified in Z-Wave standard SDS13713.</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Classes Supported</td>
    <td>Notification V8</td>
  </tr>
  <tr>
    <td>zwaveEvent handling</td>
    <td>void zwaveEvent(hubitat.zwave.commands.notificationv8.NotificationSupportedReport report, ep = null )<br>void zwaveEvent(hubitat.zwave.commands.notificationv8.EventSupportedReport cmd, ep = null )<br>void zwaveEvent(hubitat.zwave.commands.notificationv8.NotificationReport cmd, ep = null )</td>
  </tr>
  <tr>
    <td>Initialization Function</td>
    <td>To be added</td>
  </tr>
  <tr>
    <td>Refresh Function</td>
    <td>void notificationTools_refresh(ep = null )</td>
  </tr>
  <tr>
    <td>Customization</td>
    <td>Driver operation can be customized using the following user defined functions (explanation to be added)<br>userDefinedNotificationReportFilter(cmd)<br>userDefinedNotificationEventFilter(event)</td>
  </tr>
  <tr>
    <td>Custom Attributes</td>
    <td>See table, below.</td>
  </tr>
  <tr>
    <td>Notification Events Supported</td>
    <td>See table, below.</td>
  </tr>
  <tr>
    <td>S2 Support</td>
    <td>Receipt of S2 encoded messages is handled by dependent library zwaveTools.receivetools</td>
  </tr>
  <tr>
    <td>Dependencies</td>
    <td>#include zwaveTools.receiveTools<br>#include zwaveTools.globalDataTools<br>#include zwaveTools.endpointTools<br>#include zwaveTools.notificationTools</td>
  </tr>
  <tr>
    <td>Sleep / Wake Support</td>
    <td>For sleeping nodes, the Refresh and Initialization functions should be called during&nbsp;&nbsp;a wake (additional explanation to be added)</td>
  </tr>
</tbody>
</table>


### 1.1 Notifications Events that are Handled by this Library


This library supports the following Z-Wave Notification Types and Subtypes (see Zwave Document SDS13713)

* "Event" corresponds to column B of standard SDS13713
* "Event Values" corresponds to column G of standard SDS13713

<table>
<thead>
  <tr>
    <th>Event</th>
    <th>Name</th>
    <th>Event Values</th>
    <th>Capability or Attribute</th>
    <th>Notes</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td rowspan="2">0x01</td>
    <td rowspan="2">Smoke Alarm</td>
    <td>1, 2</td>
    <td>Capability "SmokeDetector"</td>
    <td></td>
  </tr>
  <tr>
    <td>4, 5, 7, 8</td>
    <td>Capability "Consumable"</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">0x02</td>
    <td rowspan="2">CO Alarm</td>
    <td>1, 2</td>
    <td>Capability "CarbonMonoxideDetector"</td>
    <td></td>
  </tr>
  <tr>
    <td>4, 5, 7</td>
    <td>Capability "Consumable"</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">0x03</td>
    <td rowspan="2">CO2 Alarm</td>
    <td>1, 2</td>
    <td>attribute "carbonDioxideDetected"</td>
    <td>This is a custom attribute with values "" or ""</td>
  </tr>
  <tr>
    <td>4, 5, 7</td>
    <td>Capability "Consumable"</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">0x04</td>
    <td rowspan="2">Heat Alarm</td>
    <td>1, 2, 3, 4, 5, 6, 8, 12, 13</td>
    <td>attribute "heatAlarm"</td>
    <td>add custom attribute "heatAlarm" to your driver definition section.<br>Values are:&nbsp;&nbsp;ENUM: [ "normal", "overheat", "underheat", "rapidRise", "rapidFall" ]</td>
  </tr>
  <tr>
    <td>8, 10, 11</td>
    <td>Capability "Consumable"</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="2">0x05</td>
    <td rowspan="2">Water Alarm</td>
    <td>1, 2</td>
    <td>Capability "WaterSensor"</td>
    <td></td>
  </tr>
  <tr>
    <td>5</td>
    <td>Capability "FilterStatus"</td>
    <td>Not sure if any real devices use this, but the<br>zwave spec seemed to match up, so its included!</td>
  </tr>
  <tr>
    <td>0x06</td>
    <td>Access Control</td>
    <td>1, 2, 3, 4, 5, 6, 11, 254</td>
    <td>Capability "Lock"</td>
    <td></td>
  </tr>
  <tr>
    <td rowspan="4">0x07</td>
    <td rowspan="4">Home Security</td>
    <td>1, 2</td>
    <td>Capability "ContactSensor"</td>
    <td></td>
  </tr>
  <tr>
    <td>3, 4, 9</td>
    <td>Capability "TamperAlert"</td>
    <td></td>
  </tr>
  <tr>
    <td>5, 6</td>
    <td>Capability "ShockSensor"</td>
    <td>This is for Glass Breakage detectors</td>
  </tr>
  <tr>
    <td>7, 8</td>
    <td>Capability "Motion"</td>
    <td></td>
  </tr>
  <tr>
    <td>0x09</td>
    <td>System</td>
    <td>5</td>
    <td>attribute "heartbeat"</td>
    <td>Custom attribute. Value is the last heartbeat time.</td>
  </tr>
  <tr>
    <td rowspan="2">0x12</td>
    <td rowspan="2">Gas Alarm</td>
    <td>1, 2, 5</td>
    <td>Capability "GasDetector"</td>
    <td></td>
  </tr>
  <tr>
    <td>6</td>
    <td>Capability "Consumable"</td>
    <td></td>
  </tr>
  <tr>
    <td>0x0E</td>
    <td>Siren</td>
    <td>1</td>
    <td>Capability "Alarm"</td>
    <td></td>
  </tr>
  <tr>
    <td>0x0F</td>
    <td>Water Valve</td>
    <td>1</td>
    <td>Capability "Valve"</td>
    <td></td>
  </tr>
  <tr>
    <td>0x16</td>
    <td>Home Monitoring</td>
    <td>1, 2</td>
    <td>Capability "PresenceSensor"</td>
    <td></td>
  </tr>
</tbody>
</table>

## 2. Implementing In Your Driver

### 2.1 Dependencies
This library is dependent on globalDataTools.groovy

Your code should include the lines:
`````
#include zwaveTools.globalDataTools
#include zwaveTools.notificationTools
`````

### 2.1 External Interfaces

The following method for use in your driver
`````
void	notificationTools_refresh(ep = null )
`````
This method causes an **immediate **refresh of the notification state of your device by sending notificationGet messages to your device. If your device is "sleepy", then you should add this to your "wake" routine or implement code.

## 2.2 Additional Implementation Notes

In order to make the "refresh" function device-independent, it makes no assumptions about the notification supported by your device. In order to do that, the first time the refresh command is called, it will send a notificationSupportedGet() command to your device. The device will then responds with all of the notifications that it supports. These notifications are stored (using globalDataTools) and then used to perform the refresh.  Note that, to speed operation, the "notificationSupportedGet" needs to be called by only one device of a particular type -- once it gets stored using globalDataTools, the result will be "seen" by any similar device (based on a match of the manufacturer, device type, device ID).

You can speed (and refine) the Notification refresh by defining the following method:
`````
Map<Integer,List> getStoredNotificationList(ep = null )
`````
The getStoredNotificationList function returns a Map which identifies the notifications supported by your end-device. The Map must be of the format
`````
Map<Integer, List> = [ 7:[3, 8], 8:[1, 5], 9:[4, 5]]]
`````
The Map keys are the Z-Wave Event type (column B of SDS 13713). The List for each key are then the event values that are supported (Column G of SDS13713).

This, for example, the map above is for Home Security (7) with events Tampering, and Motion, Power Management with events power applied and voltage drop, and System events "software failure  and heartbeat"  

## 3. Code Operation Notes

### 3.1 Endpoint Handling

This code handles endpoints / child devices in the following manner:

When a notification event occurs, the code will retrieve all child devices associated with an endpoint. Notifications are then dispatched to each child device by a "hasAttribute" test to check if the child device supports the event attribute. If it does, a sendEvent with the notifiction is dispatched to the child.

### 3.2 Miscellaneous coding notes:

#### 3.2.1 sendEvent special fields.  
When a sendEvent message is sent by the driver, it will include the added field "deviceType" and "zwaveOriginalMessage".

* deviceType will always be set to "ZWV" indicating the original device was a Zwave device.
* zwaveOriginalMessage is the packet content of the original zWave notification message expressed as a hex string.

`````
[deviceType:"ZWV", zwaveOriginalMessage:cmd.format()]
`````

These fields are not used by Hubitat, but I've added them in case any application listening on the eventStream wants to know the "full" message in order to do any custom parsing / processing.

## 6. Status / Next Steps

## 7. Version History
