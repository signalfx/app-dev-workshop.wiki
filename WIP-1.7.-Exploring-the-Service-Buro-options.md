## Summary of this lab:

*  How to keep track of the usage of SignalFx in your organization.
*  Learn how to keep track of spend by exploring the Billing and Usage interface.
*  Create a team and add members to team
*  Discover how you can restrict usage for teams by creating separate access token's and set limits.

---

## Step 1: Let's see what has been created!

1. To see who is registered and what is being build inside your organization, right click on the *settings* icon on the top right of the SignalFx UI,
![Settings Icon](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/M1-l7-1.jpg)
   (It may also look like this ![gray user icon](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/M1-l7-2.jpg) ).
   From the drop down, select the **Organizations Settings → Organization Overview** tab, this will provide 
   you with the following dashboard that shows you how your SignalFx organization is being used:
   
![Organization overview](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/M1-l7-3.jpg)

2. On the right, you will see a list of registered users (blurred in the above screenshot), and the various 
   charts that show you the number of registered users, chart's and dashboards created and growth trends,
   The screenshot is taken from an actual organization, the workshop organization  your are looking at,
   may have less data to work with.
   Take a minute to explore the various charts in the Organization over view of the workshop instance.

***

## Step 2: Let's see what we've spend!
1. If you want to see what your spend is against your contract you can either select the  *settings* icon 
   on the top right of the SignalFx UI again,
![Settings Icon](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/M1-l7-1.jpg)
   but this time select the **Organizations Settings → Usage and Billing** tab, or the faster way, 
   select the **Usage and Billing** tab from the left pane!

![Left pane](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/M1-l7-4.jpg)

   Given this will recalculate the usage across your organization you will see a spinning ![Spinner wait](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/m1-l7-5.jpg)
    
***

2. You should see a screen similar like the one below  that will give you an overview of the current usage, 
   the average usage  and your entitlement per category : Nodes, Containers, Customer Metrics and 
   High Resolution Metrics.  
   For more information on what these are please read [ Billing and Usage information](https://docs.signalfx.com/en/latest/admin-guide/usage.html#viewing-billing-and-usage-information) 

![Billing and Usage](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/M1-l7-6.jpg)

   You can find the category count inside the 4 red boxes below the graphs, the entitlement is shown
   in red above each graph, The graph will also show you how you are currently doing.
   on the right side in teh red box you see information about your organizations and entitlement duration.
   on your screen your looking at the actual information form the workshop organization

3. 4