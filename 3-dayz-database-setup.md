
- Under RDS create a `db.t2.micro` MySQL database
    - use the free tier settings
    - take note of `database identifier, database name, username, password`
- Edit `c:\cfgdayz\HiveExt.ini` & `c:\servertools\WatchDog.bat` to include database connection info
> Host = This will be under the instance details labeled `Endpoint` like `dayz-db.adfsdf8sdff.us-east-1.rds.amazonaws.com`   
> Type = MySql  
> Port = 3306  
> _These can be whatever you want_  
> Database = hivemind  
> Username = dayzhivemind  
> password = dayzhivemind  
