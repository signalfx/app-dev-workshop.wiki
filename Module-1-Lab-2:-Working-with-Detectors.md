Logon to your account in SignalFx, and click on DASHBOARDS in the menu.

In DASHBOARDS click on your dashboard group (the one with your email address) and then on My Dashboard (or any other name you gave your chart in the previous step) 

OR 

Search for your previously created dashboard's name, and click on that dashboard's name in the results

 

 

Once you see the chart...

Click on the bell icon  on your chart and on New Detector From Chart - ADD YOUR INITIALS TO THE NAME (see next step)
We are going to create a new alert detector from the chart

 

 

IMPORTANT - In the window that opens, add your initials in front of the proposed text, and click on Create Alert Rule
It should be something like this: LL - My Latency Chart Detector

 

 

In the detector window, inside 

Alert signal,

 the signal we will alert on is marked with a bell.
The bell in the 'Alert on' column indicates which Signal is being used to generate the alert

 

 

Click on Proceed to Alert Condition

On 

Alert Condition,

 click on Static Threshold and then on Proceed to Alert Settings

 

 

In 

Alert Settings,

 enter the value "290" in the Threshold box

 

 

Once you set an alert condition, SignalFx shows how many alerts you would get based on the current settings, and in the timeframe set on the upper right corner - in this case, the past day.
Immediately, the platform will start analysing the signals with the current settings, and perform something we call a Pre-flight Check, This enables me to test the alert conditions using the historical data in the platform, to ensure the settings are logical and will not inadvertently generate an alert storm, removing the guess work from configuring alerts in a simple but very powerful way, only available using SignalFx.

I can see that based on my current settings, the amount of alerts I would’ve received in 1 day would've been around 17.

To read more about Detector Previews, please visit this link.

Click on Proceed to Alert Message

In Severity choose Major

 

 

Click on Proceed to Alert Recipients

Click on Add Recipient and then on your email displayed as the first option

 

 

That's the same as entering that email address
OR you can enter another email address by clicking on E-mail...

That's just one example of the many Notification Services SignalFx has available
You can check this out by going to the INTEGRATIONS tab of the top menu, and see Notification Services

 

 

Click on Proceed to Alert Activation

In 

Activate...

 click on Activate Alert Rule

 

 

If you want to get alerts quicker you can click back on Alert Settings and lower the value from 290 to say 280.
If you change the Time to 1h you can see how many alerts you will be getting with the threshold you have chosen based on the metics from the last 1 hour.

Hover over ALERTS in the top menu and then on Detectors

 

 

You will see you alert detector listed here.

Congrats! You have created your first alert detector and activated it!












---

## Step 3: Working with Muting Rules
There are times when you, for a period of time, don't want to be disturbed by notifications for some non critical alerts.
For that you can use muting rules in SignalFx. Let's create one!

Hover over ALERTS in the menu and then on Detectors

 

 

If you created an alert detector in "Working with Detectors" you can click on the three dots (...) on the far right and click on Create Muting Rule...

 

 

In the Muting Rule window check Mute Indefinitely
This will mute the rule permanently, let's say for maintenance windows, until you come back here and uncheck this box

 

 

Click Next and in the new window read the muting rule setup

Click on Mute Indefinitely to confirm
You won't be receiving any email notifications from you alert detector until you resume notifications again.

 

 

To Resume notifications:

Hover over ALERTS in the top menu and click on Muting Rules
You will see the name of the detector you muted notifications for under Detector.

Click on the thee dots (...) on the far right 

Click on Resume Notifications

 

 

Click on Resume to confirm and resume notifications for this detector

 

 

 

Congratulations! You have now resumed your alert notifications!










Once you finish with this Lab, please proceed to Lab 2