Step 1: Working with Dashboards, Charts and Metrics
Logon to the SignalFx organisation you have been invited to

Hover over DASHBOARDS in the top menu, and then click on All Dashboards at the bottom
You will see a number of prebuilt dashboards

 

If you are getting metrics already through cloud API integration or the Smart Agent you will see relevant dashboards for the services you are getting metrics for in SignalFx.

Among the dashboards there you will see a Dashboard group called Sample Data. This group exists by default in all SignalFx accounts. Let's take a closer look at it.



In the All Dashboards window expand the Sample Data dashboard group by clicking on it, and then click on Intro to SignalFx dashboard

 

 

You will see a selection of sample charts. To learn more about charts you can click on the Intro to SignalFx, Part 1, 2 and Part 3 dashboards and read the description of the charts and its metrics.

Let's take a look at the Sample charts

Click on the Sample charts dashboard name

 

 

In the SAMPLE CHARTS dashboard you see a selection of charts that shows the different styles, colours and formats you can apply to the different visualisations available.

 

 

 

Let's work on a specific chart.

Click on the three dots (...) on the Latency histogram chart and then on Open

 

 

Click on the different chart type icons to explore each of the visualisations

 

 

See how the chart changes. You can use different ways to visualise your metrics - you choose which chart type fits best for the visualisation you want to have.
For more info on the different chart types see https://docs.signalfx.com/en/latest/charts/chart-planning-creating.html#choosing-a-chart-type

Click on Line chart type

 

 

You will see the line plot.
In the PLOT EDITOR tab under Signal you see the metric Signal (time series) demo.trans.latency we are currently plotting.

 

 

Let's now create a new chart and save it in a new dashboard!

Click on the plus  icon and from the drop down, click on Chart

 

 

You will see a chart template like the following. 

 

 

Let's enter a metric to plot. We are going to use the same metric we saw in step 7, namely demo.trans.latency

In the PLOT EDITOR tab under Signal enter demo.trans.latency
You will instantly see a number of Line plots, like below. The number "18 ts" indicates that we are plotting 18 metric time series in the chart.

 

 

Click on the DATA TABLE tab

 

 

You see now 18 rows, each representing a metics time series with a number of columns. If you swipe over the plot horizontally you will see the metrics in these columns at different times.
In the demo_datacenter column you see that there are two data centers, Paris and Tokyo, for which we are getting metrics.

Let's now select the Paris datacenter to do some analytics - for that we will use a filter.

Let's go back to the PLOT EDITOR tab

 

 

Click on Add filter, wait until it automatically populates, choose demo_datacenter, and then Paris

 

 

In the F(x) column, add the analytic function Percentile:Aggregation, and leave the value to 95 (click outside to confirm)

 

 

For info on the Percentile function and the other functions see:
https://docs.signalfx.com/en/latest/reference/analytics-docs/analytics-reference.html 

Let's now compare with older metrics.

Click on ... and then on Clone in the dropdown to clone that Signal

 

 

You will see a new row identical to A, called B, both visible  and plotted

 

 

For the B Signal, In F(x) add the analytic function Timeshift and enter 7d (7 days = 1 week), and click outside to confirm

 

 

Click on the cogwheel  on the far right, and choose a color, say pink, from Plot Color, to change color for the plot of B

 

 

Click on Close

 

 

Click on the field next to Time and choose Past Day from the dropdown

 

 

We now see datapoint for A for the last day (rolling) as a blue plot, and 7 days ago in pink 

 

 

Click on Area chart icon

 

 

We now have a better view of our two plots

Let's now plot the difference of all metric values for a day with 7 days between

Click on Enter Formula then enter A-B (A minus B) and hide (deselect) all Signals using the eye , except C

 

 

We now see only the difference of all metric values of A and B being plotted. We see that we have some negative values on the plot because a metric value of B has some times larger value than the metric value of A at that time.
If you click on DATA TABLE you can swipe horizontally along the X axis to see the metric values at different times.

Let's apply another function to get the values of C to positive values.
By doing so we will the difference between the metric values for a period of 24 hours with 7 days between. This difference can be used to see an alarming trend if we consider last week to be a baseline (the bigger the number - the more we deviate from the baseline) - but mainly we do this for you to get a bit more training on using functions...

In the PLOT EDITOR for C click on Add Analytics and choose Absolute Value

 

 

You will see the C plot now having only positive values

 

 

>>>Let's now overlay metrics and events to our initial plot to see if there is any correlation with high latency<<<<

To discover and add new metrics to the chart from the ones that are being sent to SignalFx already, click on Browse on the bottom of the screen
Then, in the Metrics sidebar on the right, enter "demo" and click on the search icon to search.

Observe that the Find Metrics option is pre selected

 

 

The metrics search is showing 3 metrics with demo in the name

Select demo.trans.count and click on the Add Plot green button

 

 

Click on the blue eye icon next to C to hide that Signal, and on the greyed eye icon for Signal A to show it

Filter the Paris datacenter (see step 12 above if you need help with this) and function percentile 95 (see step 13 above) and enter 1h in the Time frame for the entire chart

 

 

We see that there is a correlation between latency and number of transactions! Hooray!
Likewise we could check Find Events and find events like deployment events etc. to correlate with.

Click on the  icon to collapse the Metrics sidebar

 

 

Let's take a look at SignalFlow - the analytics language of SignalFx that can be used to setup monitoring as code.

Click on View SignalFlow

 

 

You will see the SignalFlow code that composes the chart we were working on

 

 

...this is the analytics language of SignalFx. Between the many benefits it provides, It can be used to setup monitoring as code. In the next lab we will see it being used in action.
For more info on SignalFlow see:
https://docs.signalfx.com/en/latest/getting-started/concepts/analytics-signalflow.html#signalflow-analytics-language

Click on View Builder to go back to the UI Signal builder 

 

 

 

 

Let's now save our chart.

Click on  and enter a name for you chart, like 'My Latency Chart' and click OK

 

 

In the next window...

Find your name in the list and select it, then click Ok

 

 

You will immediately be transported to the dashboard created under your selected group (make sure the group name on the top right is your email)

 

 

Last but not least, we will change the dashboard's name, by clicking the ... icon on the top right and selecting Dashboard Info

 

 

 

 

Congratulations! You have created your first chart and dashboard!

















































Step 2: Working with Detectors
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














Step 3: Working with Muting Rules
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