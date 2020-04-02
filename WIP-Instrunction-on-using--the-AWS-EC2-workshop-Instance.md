## Summary of this wiki page:
* Use AWS EC2 to deploy a Ubuntu server prebuild for the work shop.
* Explain the extra steps needed to  run the workshop on this instance

***

## * Step 1 Starting the workshop instance
     
Login into your AWS account using the [AWS console](https://signin.aws.amazon.com) and go to the EC2 service page

Currently only in AWS Frankfurt
Instance ID ls
Login ssh ubuntu@(IP-ADRESS]
Password will be provided by the facilitator
First command needed to raise the level of the ubuntu user to run the commands without errors:
sudo -s
Check if you have a workshop directory by running ls and the workshop subdirectory should be there