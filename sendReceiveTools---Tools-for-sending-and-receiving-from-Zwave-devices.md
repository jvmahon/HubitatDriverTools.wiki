# Welcome to the sendReceiveTools wiki.

## 1. Summary of Library Operation and Functions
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
    <td>#include zwaveTools.receiveTools<br>#include zwaveTools.globalDataTools<br>#include zwaveTools.endpointTools</td>
  </tr>
  <tr>
    <td>Sleep / Wake Support</td>
    <td>For sleeping nodes, the Refresh and Initialization functions should be called during&nbsp;&nbsp;a wake (additional explanation to be added)</td>
  </tr>
</tbody>
</table>

### 1.1 Notifications Events that are Handled by this Library



## 2. Implementing In Your Driver

### 2.1 Dependencies
none

### 2.1 External Interfaces

The following method for use in your driver
`````
void basicZwaveSend(hubitat.zwave.Command cmd, ep = null ) { 

void sendSupervised(hubitat.zwave.Command cmd, ep = null ) 

void sendUnsupervised(hubitat.zwave.Command cmd, ep = null ) { 


`````


## 2.2 Customizing Operation

Integer getS2MaxRetries() { return 3}

Integer getS2RetryPeriod() { return 1500 }

Map getUserPoorSupervisionSuppportMap()


Map getUserSupervisionBrokenMap()


## 3. Code Operation Notes

### 3.1 Endpoint Handling

This code handles endpoints.


### 3.2 Miscellaneous coding notes:

## 6. Status / Next Steps

## 7. Version History
