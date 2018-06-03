## TL;DR

- start a Windows Server 2012 AMI and make sure you can remote desktop in
- add the below security group rules

## Prerequisites

- You'll need an Amazon Web Services (AWS) account
    - requires credit card on file 
    - If you're new to AWS, the account you setup initially is your `Root Account`.  
        - AWS recommends using an IAM Sub Account to perform work with, up to you: [Create IAM User](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_users_create.html#id_users_create_console)
        - If you do use a sub account, attach AdministratorAccess policy directly just to be quick and have access to everything, then login with that user.
- Full [AWS Docs on Launching/Connected to Windows instances](https://docs.aws.amazon.com/AWSEC2/latest/WindowsGuide/EC2_GetStarted.html#ec2-connect-to-instance-windows) 
- instructions assume you're logged in

## Create Windows EC2 Server

1. Go to Services -> EC2 -> Instances
2. Click Launch Instance
    - Check _Free tier only_ in the left side column
3. Find on the page `ami-2a9a1655` and hit select
    > <img src="https://raw.githubusercontent.com/BatteryAcid/dayz-private-server-aws/master/docs/images/windows-server.png" width="600">  

4. Verify `t2.micro` (Free Tier) is selected
5. Hit Next until `Add Storage` page
    - change the size to `60GB`
    - Note: Unfortunately this moves the selection out of the free tier
        - I ran into an issue with not enough space.  My hope is after some improvements we'll be able to scale back the size to the free tier limit
6. Hit Next until `Configure Security Group`
    - Name the new group something like `dayz-server-group`
    - Add the following rules, select MY_IP for source.  These will be adjusted later.
        > Custom TCP Rule TCP 3389        MY_IP/32 remote desktop from home  
        > Custom UDP Rule UDP 2302 - 2303 MY_IP/32 dayz game ports  
7. Hit `Review and Launch` then `Launch`
    - **Important**
    - a pop-up about `key pairs` should appear.  If you don't have a key, select `Create a new key pair`.  
    - Name it like `20MAY2018-johns-key-1`
    - **Hit Download Key Pair**,  put it in a secure area on your computer that you'll remember.
    - Then hit `Launch Instance`
8. Get Remote Desktop configuration for this instance
    - go to instances view and watch your instance start.  Click on it to view details like IP, etc.
    - once it's done initializing (actually once it shows you the IP you're good), select it and hit `Connect`
    - Follow the instructions on the `Connect To Your Instance` popup
        - download the remote desktop File.  It should prompt you to find the key you saved earlier to generate the password.
        - Then hit `decrypt password` button.  Save the password!
        - Should download a `instance-name.rdp` file
        - Now go to the Remote Desktop section below

> Tip: Once you've created the instance once, you can then select it and hit _Actions -> Launch more like this_ and it pre-fills all this out for you!
***

**Start/Stop Notes**

- you can start/stop with the `Actions` menu  
- If you stop the server (like to save on costs) the IP and DNS both change on restart    
    - When it starts again, update the IP where you connect to the game and the DNS in remote desktop.
    - Or you could setup an [Elastic IP](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/elastic-ip-addresses-eip.html?icmpid=docs_ec2_console) but that won't be covered here.

## Remote Desktop to Server

1. Download your favorite remote desktop client
2. Use the downloaded `instance-name.rdp` and the password to connect
    - hit `continue` if you get a certificate warning message
    - you should now see the desktop

> Tip: use the Disconnect option under the "power" icon, if you wish to end your session.
***

[You are now ready to get started on configuring your DayZ Server](../2-dayz-server-configuration)
