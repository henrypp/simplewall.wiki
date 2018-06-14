### How it works?
The simplewall is implemented through WFP (Windows Filtering Platform) at user-mode level (no drivers etc.). [MSDN (en.)](https://msdn.microsoft.com/en-us/library/windows/desktop/aa363967(v=vs.85).aspx)

### Disabling of Windows Firewall is required?
Partially yes (read below).

### Did it compatible with Windows Firewall?
Yes. simplewall installs and configure his own WFP (Windows Filtering Platform) provider, it means that simplewall does not change any of Windows Firewall configuration, but Windows Firewall filters have high priority and processed first, thats why you need disable Windows Firewall.

### How can i disable Windows Firewall?
Use command line (run as administrator).

**disable_wf.bat**

~~~bat
@echo off

rem Disable WF profiles
netsh advfirewall set allprofiles state off

rem Disable WF services (does not worked on Windows 10 Redstone 4+)
sc config mpssvc start= disabled
sc config mpsdrv start= disabled
sc stop mpssvc
sc stop mpsdrv

~~~

**restore_wf.bat**
~~~bat
@echo off

rem Restore WF services
sc config mpsdrv start= auto
sc config mpssvc start= auto
sc start mpsdrv
sc start mpssvc

rem Restore WF profiles
netsh advfirewall set allprofiles state on
~~~

### How can i view all installed filters
Use command line (run as administrator).

**dump_wfp.bat**
~~~bat
@echo off

cd /d %USERPROFILE%\Desktop

netsh wfp show filters
netsh wfp show state
~~~

Filters information will be dumped into `filters.xml`, WFP (Windows Filtering Platform) information with all provider, callouts, layers for _ALL firewalls_ will be dumped into `wfpstate.xml` file, open in any text editor and read.

### How can i use 3-rd party software to view log

simplewall uses CSV (Comma-Separated Values) text file as log database.

* Download [CSVFileView](https://www.nirsoft.net/utils/csv_file_view.html) utility from Nirsoft.
* Add line `LogViewer=.\csvfileview.exe` into `simplewall.ini`.
* Restart simplewall.

![](https://www.nirsoft.net/utils/csvfileview.png)