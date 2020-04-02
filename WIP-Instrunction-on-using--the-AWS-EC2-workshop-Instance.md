## Summary of this wiki page:
* Use AWS EC2 to deploy a Ubuntu server prebuild for the work shop.
* Explain the extra steps needed to  run the workshop on this instance

***

## * Step 1 Starting the workshop instance
     
1. Login into your AWS account using the [AWS console](https://signin.aws.amazon.com) 
   and go to the EC2 service page.
   As the Workshop Instance currently only resides in AWS Frankfurt please change your region to Frankfurt 
   by changing the drop-down list at the top of the screen

![Frankfurt selection](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/AWS-SelectFrankfurt.jpg)

2.  Click the blue **launch instance** button to go to the instance selection page and search for
    the workshop  by typing the name _**App-Dev-Workshop**_ into the search box,
    You should find  get 1 result in the Community AMI's, and click on the on the Result link:

![Result found](https://github.com/signalfx/app-dev-workshop/blob/master/screenshots/AWS-AMI-select.jpg)

3.  This should bring you to the 






Login ssh ubuntu@(IP-ADRESS]
Password will be provided by the facilitator
First command needed to raise the level of the ubuntu user to run the commands without errors:
sudo -s
Check if you have a workshop directory by running ls and the workshop subdirectory should be there