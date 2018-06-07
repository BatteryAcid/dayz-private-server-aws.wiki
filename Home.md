## Welcome to the dayz-private-server wiki!
- Contents include instructions on how to host a **Vanilla DayZ Private Server on AWS**
- When finished you and your friends should be able to connect and play! (with limitations, see below)
- Big thanks to [The Dead Return: How-To Create Your Own DayZ Mod Vanilla Server](https://helpthedeadreturn.wordpress.com/2015/12/01/how-to-create-your-own-dayzmod-vanilla-server/), this is largely based on that guide
- For any questions/suggestions/corrections/comments please use the Issues tab

## Why AWS
- Wanted to make this for users who may have experience with AWS or would like to learn.  Lots of cool stuff there.
- More resilient to failures: if your database and Arma2 servers are running on the same machine and crash, you potentially loose everything.  With a remote database, your Arma2 server can crash and you just spin up a new one.
- Database backups are included automatically with AWS and retained for 7 days by default.
    - it's also very easy to create Snapshots of important points in the server's history

## Prerequisites

- Must own both games `Arma2` and `Arma2 Operation Arrowhead` 
- Of Course you'll also need the `DayZ Mod` game as well to play and test server connection
- All are available through Steam.

## Limitations
- Just getting started with hosting DayZ servers and Windows Servers in general, so there may be a few things I overlooked or may not be aware of
- By using the smaller Free Tier instance, we may run into CPU cycle throttling.  You could just up the instance size but then your costs are going to rise. 
- more improvements are sure to come

## Estimated Monthly Costs
- tried to configure the cheapest options
- improvements to the DayZ server configuration will be needed to completely optimize server costs
- TODO