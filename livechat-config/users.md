---
layout: article-toc
---
# Users
In the Live Chat Setup, use the list of users in the main pane to manage who is using a subscription for Live Chat. You can add and remove users from this list to provide or take away access.

## Assigning users
Provided there are available subscriptions, click the **Assign User** button to allocate a subscription to a user.

Adding a user to the list reserves a subscription for that user.  Live Chat [roles](/livechat-config/roles) must be allocated to the users' accounts before they can access the Live Chat app.

## Removing users
To remove a user from the list, select the check box next to the User ID and then click the **Remove User** button (the bin icon).

:::note
Removing a user from this list does not remove any assigned Live Chat roles or rights. The subscription may be automatically reassigned the next time the user logs in if the setting `subscription.application.allocateOnLogin` is set to `ON`.
:::

## Advanced

The following platform setting will automatically add a user to this list when they have been assigned a Live Chat role or right. 
|Setting|Description|Default|
|-|-|-|
|`subscription.application.allocateOnLogin`|When set to TRUE, a user who has been granted rights to an application will automatically be granted an application subscription when a free subscription for that application is available.|ON|