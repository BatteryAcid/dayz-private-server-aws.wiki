## Foreword 
- This guide is largely based on the post linked below, big thanks to them! 
    - I tried to keep the folder/file names and structure the same as what was used in the reference guide:  
    [The Dead Return: How-To Create Your Own DayZ Mod Vanilla Server](https://helpthedeadreturn.wordpress.com/2015/12/01/how-to-create-your-own-dayzmod-vanilla-server/)
- For the most part this can be used as a general reference for Vanilla DayZ server configuration.  The major difference between this and the guide linked above is that it uses a remote database not on the Windows Server.  
    - There are some minor AWS specific parts
    - I tried to consolidate the downloads into a structure that should ease installment

# Downloads
> Tools
- Firefox
- 7-Zip
- Sublime Text 3 (or whatever text editor you prefer)
> Configuration Files
- TODO: from this repo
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
> DirectX (Required for Arma2oaserver to run)
- [DirectX End-User Runtimes (June 2010)](https://www.microsoft.com/en-ca/download/details.aspx?id=8109&NavToggle=True)
> SteamCMD
- [SteamCMD for Windows](https://steamcdn-a.akamaihd.net/client/installer/steamcmd.zip )

# Setup

- create folders
    - `c:\steamcmd`
    - `c:\arma2`
    - `c:\arma2oa`

- extract and moving
- SteamCMD Docs [https://developer.valvesoftware.com/wiki/SteamCMD](https://developer.valvesoftware.com/wiki/SteamCMD)

# Configuration