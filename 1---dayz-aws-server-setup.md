## TOC

- TODO

### Prerequisites 

- You'll need an Amazon Web Services (AWS) account
    - requires credit card on file 
- instructions assume you're logged in

### Create Windows EC2 Server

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
