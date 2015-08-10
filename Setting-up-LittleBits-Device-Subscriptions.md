# Overview
This page describes how to connect LittleBits sensors and generally any [LittleBits input bit](http://littlebits.cc/shop?filter=Input) to Salesforce. The message (or event) received from the device within Salesforce is handled by [Salesforce Visual Flow](https://help.salesforce.com/apex/HTViewHelpDoc?id=vpm_building_blocks.htm&language=en_US), or more specifically a [Autolaunched Flows](https://help.salesforce.com/HTViewHelpDoc?id=vpm_admin_flow_type.htm&language=en_US) that you create. This is a very flexible tool in Salesforce, meaning the possibilities are practically endless in terms of what you can do in Salesforce in response to messages from your latest device! 

You will have to have some experience with **Visual Flow**, but don't be scared its quite easy to use and i'll walk you through some examples to get you started! Plus there are many many [great resources](http://thewizardnews.com/tag/flow/) in the Salesforce Community to help you.

## Configuring your Org

**IMPORTANT NOTE:** You are about to create a public site to your org, please ensure you review the [Force.com Sites documentation](https://help.salesforce.com/HTViewHelpDoc?id=sites_overview.htm) for further details on what this means. Your site will not be interactive for humans, but will allow your devices to talk to your Salesforce org, using the Guest user.

1. Go to **Sites** under **Setup** and set a Domain for your org
2. Create a new **Site**, for example 'yournamelittlebitsubs'
3. Click the **Site** (Site Label) from the Site list and click **Public Access Settings**
4. Add the **LittleBitsSubscriberResource Apex** class to the Profile
5. Test the REST Resource for receiving events, using the following URL as a template, change the domain name and instance accordingly, you should see the message "LittleBits Subscriber Resource Ready!" https://yournamelittlebitsubs-developer-edition.eu5.force.com/services/apexrest/lbc/subscriber 
6. Configure the **Subscription Site URL** under the **LittleBits Custom Setting** under Setup. The URL should take the form of the following example, with the Domain name and instance replaced accordingly, https://yournamelittlebitsubs-developer-edition.eu5.force.com (check the URL from your Site definition, as some URL's in format).
6. Create a **Flow**, with at least one none-UI step in it, such as Record Create, see here for the variables pass to the Flow, name them accordingly. Save the Flow and make it Active.
7. Create a **LittleBits Device Subscription** and select the event you want, the 'ignite' event is a good one to start with (only one event at a time is currently supported) as it represents a button press (press the button for at least a second). Complete the Flow Name and tick Active.
8. Finally, use the **LittleBits Manage Flow Factory** tab to dynamically create a small class and associated test class in your org, this helps the connector access your Flow's dynamically. Repeat this step each time you reference a new Flow in any device subscription.