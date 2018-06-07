## Prerequisites

1. Create a database security group with the following `inbound` rules
> `Custom TCP Rule TCP 3306 dayz-server-group` This is the group for the dayz server   
> `Custom TCP Rule TCP 3306 yourIp/32` your IP so you can run the scripts

2. Install a program on your computer to run SQL like MySQL Workbench

## Database Creation and Configuration 

1. Under RDS create a `db.t2.micro` MySQL database
    - use the free tier settings
    - take note of `database identifier, database name, username, password`
    - attach the security group created above
2. Edit `c:\cfgdayz\HiveExt.ini` & `c:\servertools\WatchDog.bat` to use database connection info
    > Host = This will be under the instance details labeled `Endpoint` like `dayz-db.adfsdf8sdff.us-east-1.rds.amazonaws.com`   
    > Type = MySql  
    > Port = 3306  
    > _These can be whatever you want_  
    > Database = hivemind  
    > Username = dayzhivemind  
    > password = dayzhivemind  

3. Run all SQL files in 1.8.9 then in 1.9.0 from here https://github.com/DayZMod/DayZ/tree/Development/SQL  
    **- Before running `pCleanup.sql` and `pCleanupOOB.sql` you must do a find/replace on `Object_DATA` and replace with `object_data`**
    - There are some Windows/Linux case-sensitive compatibility issues and these were the only two places it occured
    - **OR** you can use the files in the parent repository where I've already made the changes:
[Consolidated config files and server tools](https://github.com/BatteryAcid/dayz-private-server-aws/raw/master/dist/dayz-mod-1.9.0)
    - Also, had to run these instructions to get the privileges correct to be allowed to run the scripts
        - https://stackoverflow.com/a/30874794/1956540

> Head over to [running-dayz-server](https://github.com/BatteryAcid/dayz-private-server-aws/wiki/4-running-dayz-server) to get your DayZ server running