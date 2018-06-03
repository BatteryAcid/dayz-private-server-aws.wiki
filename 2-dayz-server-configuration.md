## Foreword 
- This guide is largely based on the post linked below, big thanks to them! 
    - I tried to keep the folder/file names and structure the same as what was used in the reference guide:  
    [The Dead Return: How-To Create Your Own DayZ Mod Vanilla Server](https://helpthedeadreturn.wordpress.com/2015/12/01/how-to-create-your-own-dayzmod-vanilla-server/)
- For the most part this can be used as a general reference for a clean/fresh Vanilla DayZ server configuration.  The major difference between this and the guide linked above is that it uses a remote database not on the Windows Server.  
    - There are some minor AWS specific parts
    - I tried to consolidate the downloads into a structure that should ease installment
    - Does NOT currently cover upgrading an existing installation to the latest version

# 1 Downloads
> Tools
- Firefox
- 7-Zip
- Sublime Text 3 (or whatever text editor you prefer)
> Configuration Files from the parent repository
- [Consolidated config files and server tools](https://github.com/BatteryAcid/dayz-private-server-aws/raw/master/dist/dayz-mod-1.9.0/support-files.zip)
> DayZ Server Mod Files and Chernarus Mission 
- http://se1.dayz.nu/latest/1.9.0/Stable/29/
    - @DayZMod_Server-1.9.0-Full.rar
    - dayz_1337.chernarus.rar
> Windows Server Support Files  
- [Visual C++ Redistributable for Visual Studio 2012 Update 4](https://www.microsoft.com/en-us/download/details.aspx?id=30679)
- [Visual C++ Redistributable Packages for Visual Studio 2013](https://www.microsoft.com/en-us/download/details.aspx?id=40784)
- [Visual C++ Redistributable for Visual Studio 2015](https://www.microsoft.com/en-us/download/details.aspx?id=48145)
> MySQL (Not the full Server, just need to be able to execute commands)
- [MySQL Shell 8.0.11](https://dev.mysql.com/downloads/shell/)
> TODO: remove, not needed DirectX (Required for Arma2oaserver to run)
- [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-ca/download/details.aspx?id=8109&NavToggle=True)
> SteamCMD
- [SteamCMD for Windows](https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip )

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
            > `c:\cfgdayz\BattlEye\addbackpackcargo.txt`  
            > `c:\cfgdayz\BattlEye\addmagazinecargo.txt`  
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
# 3 Configuration

- Install games TODO:
- SteamCMD Docs [https://developer.valvesoftware.com/wiki/SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)
