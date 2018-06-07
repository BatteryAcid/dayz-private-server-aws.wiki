
1. Under RDS create a `db.t2.micro` MySQL database
    - use the free tier settings
    - take note of `database identifier, database name, username, password`
2. Edit `c:\cfgdayz\HiveExt.ini` & `c:\servertools\WatchDog.bat` to include database connection info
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