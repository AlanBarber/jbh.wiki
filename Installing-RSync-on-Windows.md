_NOTE: While this method does work, it should be considered deprecated._

_I suggest all Windows 10 users move to use the [Bash on Ubuntu on Windows](https://msdn.microsoft.com/en-us/commandline/wsl/install-win10) tool to run Jekyll and manage your blog with JBH!_

----

If you are using JBH on Windows with Msysgit aka Git Bash you will find that your only publish option is SCP (Secure Copy). Msysgit does not include RSync as part of the install but it's very easy to install.

### Step One

Download "_mingw-get-setup.exe_" from the [MinGW SourceForge Project Site](http://sourceforge.net/projects/mingw/files/Installer/)

### Step Two 

Run "_mingw-get-setup.exe_" to install the MinGW installer. 

When the MinGW Installation Manager loads select the "MSYS" option on the left bar and then find and select only the "msys-rsync" bin package. From the menu select "Apply Changes". This will download and install rsync onto your computer.

### Step Three

Copy the following four files from the MinGW MSys bin folder "_C:\MinGW\msys\1.0\bin\_" to the Git bin folder "_C:\Program Files (x86)\Git\bin_"

 - msys-iconv-2.dll
 - msys-intl-8.dll
 - msys-popt-0.dll
 - msys-1.0.dll
 - rsync.exe

Once you have copied the files you can delete the entire MinGW install folder if you do not need it anymore.

