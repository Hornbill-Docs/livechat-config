---
layout: article-toc
---

# Introduction
In Hornbill, Live Chat is available in both the Service and Customer portals, an optional popup can be displayed giving quicker access to a chat agent.

## Configuration 


This document details the configuration keys used across the application for managing notifications, self-service chat functionality, and user interface preferences.

## 1. Notification and Assignment Settings (`app.setting.notification.*`)

These settings control how and to whom new session notifications are routed.

| Setting Key | Description | Value Type | Example Value | 
|---|---|---|---|
| `app.setting.notification.notificationMessagePopup` | Controls whether a small pop-up or toast notification is displayed when a new message is received within an *active* and assigned chat session. | Boolean (True/False) | | 
| `app.setting.notification.notificationPopup` | Controls the primary display method for new session assignments or general system notifications (e.g., desktop notification, in-app banner). | Boolean (True/False) | | 
| `app.setting.notification.team` | Specifies the default team or group responsible for receiving new session assignment notifications. This is typically the queue for unassigned sessions. | String | `1stLineSupport` | 

## 2. Agent-Side Self-Service Configuration (`app.setting.selfservice.*`)

These settings manage the overall operational status and capacity limits of the SelfService chat functionality from the administrator's perspective.

| Setting Key | Description | Value Type | Example Value | 
|---|---|---|---|
| `app.setting.selfservice.busy` | Temporarily enables or disables the SelfService chat functionality. When disabled, an "unavailable" or busy message is typically displayed to end-users. | Boolean (True/False) | | 
| `app.setting.selfservice.enabled` | The master switch to globally activate or deactivate the SelfService chat feature. | Boolean (True/False) | | 
| `app.setting.selfservice.maxChannels` | Defines the total number of pending or active chat sessions the system will handle before displaying a 'busy' message to subsequent visitors. | Integer | `5` | 
| `app.setting.selfservice.operationalCalendar` | References a service level calendar used to determine the official working hours of the chat service. | String | `247` | 

## 3. Application View and Internal State (`app.view.*`)

These are typically transient or internal settings that store the current state or user preferences within the application's view layer.

| Setting Key | Description | Value Type | Example Value | 
|---|---|---|---|
| `app.view.event.userNotifications` | An internal object used to store active or queued user notification objects within the application's view state for display. | JSON Object | `{}` | 
| `app.view.sessions.status.filter` | Stores the user's preference for which session statuses (e.g., 'Active', 'Pending', 'Closed') are filtered and visible in the main Sessions List view. | JSON Array of Strings | `[]` | 

## 4. Guest/Client-Side Self-Service UI (`guest.app.setting.selfservice.*`)

These settings control the appearance and behavior of the SelfService chat interface as seen by the end-user/guest.

| Setting Key | Description | Value Type | Example Value | 
|---|---|---|---|
| `guest.app.setting.selfservice.popup.showChatConfirmation` | Controls whether the end-user sees a confirmation message (e.g., a modal) before the chat session is fully initialized and starts transferring data. | Boolean (True/False) | | 
| `guest.app.setting.selfservice.popupConfig` | A JSON-encoded object containing CSS style properties used to customize the visual appearance of the SelfService chat pop-up window (e.g., colors, borders, and radii). | JSON String/Object | `{"border-top-left-radius":32,"border-top-right-radius":32,"background-color":"#ffffff","border-color":"#47536d","border-width":2,"border-bottom":"0"}` | 
| `guest.app.setting.selfservice.showSSPopup` | The master toggle to enable or disable the display of the initial SelfService pop-up window that invites the guest to chat. | Boolean (True/False) | |

