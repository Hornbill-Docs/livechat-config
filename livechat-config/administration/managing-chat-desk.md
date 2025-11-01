---
layout: article-toc
---

# Introduction
In Hornbill, Live Chat is available in both the Service and Customer portals, an optional popup can be displayed giving quicker access to a chat agent.

## Configuration 

|Setting Name|Description|Default|
|-|-|-|
|Enabled|Enable / Disable Chat functionality in the Self Service Portal|False|
|Busy|Manually enable the Busy Message preventing any new sessions|False|
|Show Self Service Popup|Enable the Self Service Popup|True|
|Notification Team|Team used to send New Chat Session Notifications||
|Maximum Active Channels|Maximum number of pending and active sessions, once this number is reached new sessions will be prevented and the customers will be shown a busy message|5|
|Operation Calendar|Service Level Calendar used to provide working hours for when Self Service Chat is available||

![Live Chat Configuration Popup/_books/livechat-config/images/lc_administration.png)


## Customization 

|Setting Name|Description|Default|
|-|-|-|
|Border Radius| Top left and right border radius in pixels for the popup| 0|
|Background Colour|Background Colour for the Popup|Blue|
|Icon & Header Colour|Colour of Chat Icon and header text|White|
|Show confirmation message on the popup before initiating chat|Show a "configurable" message after the user clicks on the icon, to confirm they want to start a chat session|false|
|Confirmation Question|The confirmation message if the above option is ticked, this message supports wiki markup|Have you taken a look at our FAQ's, as you may be able to find the answer to your question here|
|Confirmation button|The confirm button text|	Continue to Chat|
|Close button|The close button text|Close|

![Live Chat Customization Popup/_books/livechat-config/images/lc_administration2.png)
