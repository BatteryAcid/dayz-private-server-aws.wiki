## Foreword 
- This guide is largely based on the post linked below, big thanks to them! 
    - I tried to keep the folder/file names and structure the same as what was used in the reference guide:  
    [The Dead Return: How-To Create Your Own DayZ Mod Vanilla Server](https://helpthedeadreturn.wordpress.com/2015/12/01/how-to-create-your-own-dayzmod-vanilla-server/)
- For the most part this can be used as a general reference for a clean/fresh Vanilla DayZ server configuration.  The major difference between this and the guide linked above is that it uses a remote database not on the Windows Server.  
    - There are some minor AWS specific parts
    - I tried to consolidate the downloads into a structure that should ease installment
    - Does NOT currently cover upgrading an existing installation to the latest version

# 1 Downloads
**Tools**  
- Firefox  
- 7-Zip  
- Sublime Text 3 (or whatever text editor you prefer, or just use Notepad!)  

**Configuration Files from the parent repository**  
- [Consolidated config files and server tools](https://github.com/BatteryAcid/dayz-private-server-aws/raw/master/dist/dayz-mod-1.9.0/support-files.zip)  

**DayZ Server Mod Files and Chernarus Mission**  
- http://se1.dayz.nu/latest/1.9.0/Stable/29/
    - @DayZMod_Server-1.9.0-Full.rar
    - dayz_1337.chernarus.rar  

**Windows Server Support Files**   
> make sure to get both x86 and x64 versions installed  
> **Next time try without x64 version**
- [Visual C++ Redistributable for Visual Studio 2012 Update 4](https://www.microsoft.com/en-us/download/details.aspx?id=30679)  
- [Visual C++ Redistributable Packages for Visual Studio 2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784)  
- [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)  
- [Microsoft Visual C++ 2010 SP1 Redistributable Package (x86)](https://www.microsoft.com/en-us/download/details.aspx?id=8328)

**MySQL Shell**
- Since we are not running a MySQL Database on our DayZ server, we just need something to connect and execute database queries, so we'll use MySQL Shell
- Two options to get it:
    1. Download the shell itself and extract it to `c:\Program Files\MySQL\<copy_here>`
        - [MySQL Shell 8.0.11](https://dev.mysql.com/downloads/shell/)  
    - _OR_
    2. Download MSI installer, which downloads and places it for you.
        - Once in the installer, select custom, select shell
        > <img src="https://raw.githubusercontent.com/BatteryAcid/dayz-private-server-aws/master/docs/images/mysql-msi-installer.png" width="600">  

**SteamCMD**  
- [SteamCMD for Windows](https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip)  

# 2 Setup

- Create folders
    - `c:\steamcmd`
    - `c:\arma2`
    - `c:\arma2oa`
    - `c:\arma2oa\MPMissions`

- Extract  
    - `support-files.zip` in place (downloads folder)
        - copy `servertools` directory -> `c:\servertools`
        - unzip the following where they are inside `c:\servertools\`
            - Bec.zip
            - DaRT.zip
        - copy the `cfgdayz` directory -> `c:\cfgdayz`
        - extract `c:\cfgdayz\BattlEye\Battleye-Filters-1.9.zip` in place  
            - move the extracted files to the `c:\cfgdayz\BattlEye\` level
            - Should look something like:
            > c:\cfgdayz\BattlEye\addbackpackcargo.txt  
            > c:\cfgdayz\BattlEye\addmagazinecargo.txt  
            > ...
        - we'll come back to all of these  
    - `streamcmd.zip` -> `c:\steamcmd`
    - `@DayZMod_Server-1.9.0-Full.rar` -> `c:\arma2oa`
        - Extracted files should look something like:
        > c:\arma2oa\\@Dayz  
        > c:\arma2oa\\@Hive  
        > ...
    - `dayz_1337.chernarus.rar` -> `c:\arma2oa\MPMissions`
        - Extracted files should look something like:
        > c:\arma2oa\MPMissions\dayz_1337.chernarus\config_dist.sqf  
        > ...

# 3 Installation

1. Install games and Arma2 servers
    - open PowerShell and run:  
        `cd c:\steamcmd`  
        `.\steamcmd.exe`
    - You should now be inside the Steam shell.  Run the following:
       - steam> `login yourUserName`
       - may have to verify the server by entering code sent to email on account

    - install Arma2
       - steam> `force_install_dir c:\arma2\`
       - steam> `app_update 33900`
           - Note: my Arma2 game ID was 33900, but I think newer purchases were ID'ed by 33910
           - So use which ever works, or visit Community Hub from game inside Stream portal

    - install Arma2oa
       - steam> `force_install_dir c:\arma2oa\`
       - steam> `app_update 33930`  

    - install Arma2 and Arma2oa servers
       - Steam recommends doing these from a separate account, but up to you
       - steam> `login anotherAccount`  
       **arma2server:**
       - steam> `force_install_dir c:\arma2\`
       - steam> `app_update 33905`  
       **arma2oaserver:**
       - steam> `force_install_dir c:\arma2oa\`
       - steam> `app_update 33935`
       - steam> `quit`

    - SteamCMD Docs for reference [https://developer.valvesoftware.com/wiki/SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)

2. Run `C:\arma2oa\DirectX\DXSETUP.exe`
    - installs the DirectX requirements

3. Back in the Downloads folder, run (just double-click on) `create_addons_link.bat`
    - this creates a SYMLINK in `c:\arma2oa` to the `addons` folder in `c:\arma2` 

4. Run all the executables downloaded for Visual C++ Redistributable 

5. Run the MySQL Shell installer

# 4 Configuration

1. Make a copy of `c:\arma2oa\MPMissions\dayz_1337.chernarus\config_dist.sqf`, then rename to `config.sqf`
    - Edit `config.sqf` and set `dayZ_instance = 1337;`
    - you can set `dayZ_serverName` to show watermark in bottom left during gameplay (max 6 characters)
    - You can edit `dayz_ServerMessages` to display custom login messages

2. Delete folder `c:\arma2oa\cfgdayz`
    - The `arma2oaserver` can read these files which makes it susceptible to hackers/scripters 

3. Edit `c:\cfgdayz\server.cfg`
    - `hostname`: name of the server that shall be displayed in the public server list
    - `passwordAdmin`: Password to become server admin. When you're in Arma MP and connected to the server, type '#login xyz'
    - `motd`: for setting the message of the day
    - `maxPlayers'
    - `verifySignatures = 1;`
    - `requiredBuild = 131129;` (or higher if a new build of arma2oa is released)
    - `template = dayz_1337.Chernarus;`

4. Edit `c:\cfgdayz\BattlEye\BEServer.cfg`
    - Set `RconPassword`, do not leave empty
    - Used with DaRT and other admin Tools.
    - Note: While the server is running this file is locked and renamed for the instance

5. Edit `c:\cfgdayz\HiveExt.ini`
    - At this point we haven't setup the database but once you have the host/endpoint, name, username, password, then you can fill these out.  **Just don't forget.**
    - Verify `type = MySql` and uncommented
    - you can also change the time of day to a fixed (or Static) time.  
    - _Checkout the [dayz-database-setup](https://github.com/BatteryAcid/dayz-private-server-aws/wiki/3-dayz-database-setup) to finish the configuration when done here._

6. Edit `c:\servertools\WatchDog.bat`
    - `MYSQLExe` has to be changed to point to MySQL Shell executable 
        - Like `set MYSQLExe="C:\Program Files\MySQL\MySQL Shell 8.0\bin\mysqlsh.exe"` 
    - otherwise just look over all the `set` lines to make sure they look correct
    - Also, under function `:StartMysql` make sure `--sql` is added right before `--execute` parameter  
        - because we're using the shell we have to tell it to use SQL by default (go figure)
    - _Checkout the [dayz-database-setup](https://github.com/BatteryAcid/dayz-private-server-aws/wiki/3-dayz-database-setup) to finish the configuration when done here._

7. Edit `c:\servertools\BEC\config\config.cfg`
    - Verify the following:
        - `Ip = 127.0.0.1`
        - `Port = 2302`
        - `BePath = C:\cfgdayz\BattlEye`
   - Comment out `BeCustomBanFiles`, `WhiteListFile`, and `WhiteListKickMsg` unless of course you're using them

8. Edit `c:\windows\system32\drivers\etc\hosts`
    - BEC is no longered maintained but will still try to _Phone home_, so to short circuit this quicker, add the following  
        > 127.0.0.1 ibattle.org   
        > 127.0.0.1 www.ibattle.org

9. Back in PowerShell, add the firewall settings.  Run the following:
> - netsh advfirewall firewall add rule name="ArmA 2 OA UDP 2302" protocol=UDP dir=in localport=2302 action=allow  
> - netsh advfirewall firewall add rule name="ArmA 2 OA UDP 2303” protocol=UDP dir=in localport=2303 action=allow  
> - netsh advfirewall firewall add rule name="ArmA 2 OA UDP outbound” protocol=UDP dir=out localport=any action=allow  
> - netsh advfirewall firewall add rule name="ArmA 2 OA TCP 3306” protocol=TCP dir=in localport=3306 action=allow  
  
10. Edit `c:\steam_appid.txt`, set it to `224580`
    - this is the DayZ mod game id and is required.

