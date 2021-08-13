# Welcome to the sendReceiveTools wiki.

## 1. Summary of Library Operation and Functions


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
<table>
<thead>
  <tr>
    <th>Description</th>
    <th>This library implements Z-wave Send functions including both security and S2 supervision.</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>zwaveEvent handling</td>
    <td>void parse(String description)<br>void zwaveEvent(hubitat.zwave.commands.securityv1.SecurityMessageEncapsulation cmd)<br>void zwaveEvent(hubitat.zwave.commands.multichannelv4.MultiChannelCmdEncap cmd)<br>void zwaveEvent(hubitat.zwave.Command cmd, ep = null ) <br>void zwaveEvent(hubitat.zwave.commands.supervisionv1.SupervisionGet cmd, ep = null ) <br>void zwaveEvent(hubitat.zwave.commands.supervisionv1.SupervisionReport cmd, ep = null )<br></td>
  </tr>
  <tr>
    <td>User Functions</td>
    <td>void basicZwaveSend(hubitat.zwave.Command cmd, ep = null ) // A simple Z-wave send <br>void sendUnsupervised(hubitat.zwave.Command cmd, ep = null ) // Same as basicZwaveSend<br>void sendSupervised(hubitat.zwave.Command cmd, ep = null ) // Send a command using S2 supervision if the device supports S2.<br></td>
  </tr>
  <tr>
    <td>Customization</td>
    <td>The operation of these tools can be customized by defining the following fucntions in your driver code. This is explained below.<br><br>(optional) Map getUserParseMap()<br>(optional) Integer getS2MaxRetries() { return 3} // Max # of S2 retries<br><br>(optional) Integer getS2RetryPeriod() { return 1500 } // Time between S2 retries, in Milliseconds<br>(optional) Map getUserPoorSupervisionSuppportMap()<br><br>(optional) Map getUserSupervisionBrokenMap()<br><br><br></td>
  </tr>
  <tr>
    <td>Notification Events Supported</td>
    <td>See table, below.</td>
  </tr>
  <tr>
    <td>S2 Support</td>
    <td>Yes. On both Send and Receive.</td>
  </tr>
  <tr>
    <td>Dependencies</td>
    <td>None.</td>
  </tr>
  <tr>
    <td>Sleep / Wake Support</td>
    <td>None.</td>
  </tr>
</tbody>
</table>

## 3. Code Operation Notes

### 3.1 Endpoint Handling

This code handles endpoints.


### 3.2 Miscellaneous coding notes:

## 6. Status / Next Steps

## 7. Version History
