Development PC
==============

The AX Development team need their own full copy of the MS Dynamics AX
environment, due to the way in which you must develop on AX.

Because of this each developer will require a PC capable of running the
full AX platform.

<span id="toc_47" class="anchor"><span id="_Toc401927971" class="anchor"></span></span>HARDWARE REQUIREMENTS
------------------------------------------------------------------------------------------------------------

 

  **Component**   **Specification**
  --------------- ---------------------
  RAM             24GB
  HDD             500GB SSD
  CPU             4 x Core i7 or Xeon

 

<span id="toc_48" class="anchor"><span id="_Toc401927972" class="anchor"></span></span>SOFTWARE REQUIREMENTS
------------------------------------------------------------------------------------------------------------

 

  **Software**             **Version**
  ------------------------ ----------------------------------------------------
  MS Windows with HyperV   8.1
  MS Visual Studio         2013 with Update 4
  MS SQL Server            2014 Standard
  MS SQL Server            2012 – SSDT (SQL Server Data Tools) Component Only
  MS Office                2013 Standard

 

<span id="toc_49" class="anchor"><span id="_Toc401927973" class="anchor"></span></span>IMAGE PREPARATION PROCESS
----------------------------------------------------------------------------------------------------------------

Built a Server 2012 R2 Standard VM

Installed Office 2013 Std (Word, Outlook and Excel only)

Disabled IESC, IE security to prevent downloading files.

Installed .NET 3.5 Feature. ("**Dism /online /enable-feature
/featurename:NetFx3 /All /Source:d:\\sources\\sxs /LimitAccess"**)

Mounted AX disk and ran Validate System Components.

Selected the following components : 

**Database**

**Server Components, Application Object Server (AOS)**

**Web Server Components, Help Server**

**Business Intelligence Components, Reporting and Analysis. **

**All Client Components. **

**All Developer Tools. Not Trace Parser**

**Management Utilities. **

**All Data Import / Export Framework Components **

 

Run Validation Utility.

**Using Validation Utility to configure the Pre-Reqs that it can. **

**ADOMD.NET - success**

**ASP.NET - success**

**Web Server Role - success**

**Report Viewer - success**

**Open XML - success**

**MS SQL Client - success**

**MS Vis C++ - success**

**MS Vis Studio Tools 2010 - success**

**WCF Activation - success**

**Windows Identity Foundation - success**

**Windows Search Service - success **

 

Followed Hyper-links in the PreReq report to install 

**Microsoft .NET 3.5 Chart Controls**

**Microsoft Analysis Management Objects**

 

Installed Visual Studio Professional 2013 Update 4. **(Make sure you
deselect the SQL Express DB in custom settings.)**

From **SQL 2012 Disk**, install **SSDT(SQL Server Data
Tools)** formerly **BIDS(Business Intelligence Development
Studio)**component. 

Install **Report Viewer 2012.**

Do all the windows updates. Reboot. 

Run AX Pre-Req Checker again. **Only Pre-Reqs left are SQL related and
this will be installed as part of the install script. **

Mounted** SQL 2014 Standard ISO. **

 

Launched Setup, went to Advanced,** Image Preparation of a stand-alone
instance.**

Selected **DB Engine Service, Analysis Services, Reporting Services,
Data Quality Client, Client Tools Connectivity, Integration Services,
Client Tools SDK, Management Tools SSMS.**

Instance ID: **AXDEV **

***This process installs the necessary binaries for SQL 2014. The
configuration of them is done after the first reboot.***

 

Went to Start Menu, **SQL 2014, Complete SQL Installation.**

Went through completion wizard. Chose **AXDEV** as the **SQL Named
Instance**.\
Specified 2 x SQL Admin groups : **AX Developer Users, AX SQL Admins.**

Enabled **FILESTREAM for I/O**\
Enabled **Analysis Server in MultiDimensional and Data Mining Mode. **\
Install **Report Server. **

Just before pressing Finish there is an option to export the
Configuration Parameters. Exported Parameters to a file. 

 

***This process generates an answer file for the above selected
components, so you can pass it via command line install.***

 

  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ***;SQL Server 2014 Configuration File***

  ***[OPTIONS]***

  ***; Specifies a Setup work flow, like INSTALL, UNINSTALL, or UPGRADE. This is a required parameter. ***

  ***ACTION="CompleteImage"***

  ***; Use the /ENU parameter to install the English version of SQL Server on your localized Windows operating system. ***

  ***ENU="True"***

  ***; Parameter that controls the user interface behavior. Valid values are Normal for the full UI,AutoAdvance for a simplied UI, and EnableUIOnServerCore for bypassing Server Core setup GUI block. ***

  ***;UIMODE="Normal"***

  ***; Setup will not display any user interface. ***

  ***QUIET="False"***

  ***; Setup will display progress only, without any user interaction. ***

  ***QUIETSIMPLE="True"***

  ***; Specify if errors can be reported to Microsoft to improve future SQL Server releases. Specify 1 or True to enable and 0 or False to disable this feature. ***

  ***ERRORREPORTING="False"***

  ***; If this parameter is provided, then this computer will use Microsoft Update to check for updates. ***

  ***USEMICROSOFTUPDATE="False"***

  ***; Displays the command line parameters usage ***

  ***HELP="False"***

  ***; Specifies that the detailed Setup log should be piped to the console. ***

  ***INDICATEPROGRESS="False"***

  ***; Specifies that Setup should install into WOW64. This command line argument is not supported on an IA64 or a 32-bit system. ***

  ***X86="False"***

  ***; Specify a default or named instance. MSSQLSERVER is the default instance for non-Express editions and SQLExpress for Express editions. This parameter is required when installing the SQL Server Database Engine (SQL), Analysis Services (AS), or Reporting Services (RS). ***

  ***INSTANCENAME="AXDEV"***

  ***; Specify that SQL Server feature usage data can be collected and sent to Microsoft. Specify 1 or True to enable and 0 or False to disable this feature. ***

  ***SQMREPORTING="False"***

  ***; Specify the Instance ID for the SQL Server features you have specified. SQL Server directory structure, registry structure, and service names will incorporate the instance ID of the SQL Server instance. ***

  ***INSTANCEID="AXDEV"***

  ***; RSInputSettings\_RSInstallMode\_Description ***

  ***RSINSTALLMODE="DefaultNativeMode"***

  ***; Agent account name ***

  ***AGTSVCACCOUNT="NT Service\\SQLAgent\$AXDEV"***

  ***; Auto-start service after installation.  ***

  ***AGTSVCSTARTUPTYPE="Automatic"***

  ***; Startup type for Integration Services. ***

  ***ISSVCSTARTUPTYPE="Automatic"***

  ***; Account for Integration Services: Domain\\User or system account. ***

  ***ISSVCACCOUNT="NT Service\\MsDtsServer120"***

  ***; The name of the account that the Analysis Services service runs under. ***

  ***ASSVCACCOUNT="NT Service\\MSOLAP\$AXDEV"***

  ***; Controls the service startup type setting after the service has been created. ***

  ***ASSVCSTARTUPTYPE="Automatic"***

  ***; The collation to be used by Analysis Services. ***

  ***ASCOLLATION="Latin1\_General\_CI\_AS"***

  ***; The location for the Analysis Services data files. ***

  ***ASDATADIR="C:\\Program Files\\Microsoft SQL Server\\MSAS12.AXDEV\\OLAP\\Data"***

  ***; The location for the Analysis Services log files. ***

  ***ASLOGDIR="C:\\Program Files\\Microsoft SQL Server\\MSAS12.AXDEV\\OLAP\\Log"***

  ***; The location for the Analysis Services backup files. ***

  ***ASBACKUPDIR="C:\\Program Files\\Microsoft SQL Server\\MSAS12.AXDEV\\OLAP\\Backup"***

  ***; The location for the Analysis Services temporary files. ***

  ***ASTEMPDIR="C:\\Program Files\\Microsoft SQL Server\\MSAS12.AXDEV\\OLAP\\Temp"***

  ***; The location for the Analysis Services configuration files. ***

  ***ASCONFIGDIR="C:\\Program Files\\Microsoft SQL Server\\MSAS12.AXDEV\\OLAP\\Config"***

  ***; Specifies whether or not the MSOLAP provider is allowed to run in process. ***

  ***ASPROVIDERMSOLAP="1"***

  ***; Specifies the list of administrator accounts that need to be provisioned. ***

  ***ASSYSADMINACCOUNTS="CONNECT\\AX SQL Admins" "CONNECT\\AX Developer Users" "NT Authority\\System"***

  ***; Specifies the server mode of the Analysis Services instance. Valid values are MULTIDIMENSIONAL and TABULAR. The default value is MULTIDIMENSIONAL. ***

  ***ASSERVERMODE="MULTIDIMENSIONAL"***

  ***; Startup type for the SQL Server service. ***

  ***SQLSVCSTARTUPTYPE="Automatic"***

  ***; Level to enable FILESTREAM feature at (0, 1, 2 or 3). ***

  ***FILESTREAMLEVEL="3"***

  ***; Name of Windows share to be created for FILESTREAM File I/O. ***

  ***FILESTREAMSHARENAME="AXDEV"***

  ***; Set to "1" to enable RANU for SQL Server Express. ***

  ***ENABLERANU="False"***

  ***; Specifies a Windows collation or an SQL collation to use for the Database Engine. ***

  ***SQLCOLLATION="Latin1\_General\_CI\_AS"***

  ***; Account for SQL Server service: Domain\\User or system account. ***

  ***SQLSVCACCOUNT="NT Service\\MSSQL\$AXDEV"***

  ***; Windows account(s) to provision as SQL Server system administrators. ***

  ***SQLSYSADMINACCOUNTS="CONNECT\\AX SQL Admins" "CONNECT\\AX Developer Users" "NT Authority\\System"***

  ***; Provision current user as a Database Engine system administrator for %SQL\_PRODUCT\_SHORT\_NAME% Express. ***

  ***ADDCURRENTUSERASSQLADMIN="False"***

  ***; Specify 0 to disable or 1 to enable the TCP/IP protocol. ***

  ***TCPENABLED="1"***

  ***; Specify 0 to disable or 1 to enable the Named Pipes protocol. ***

  ***NPENABLED="0"***

  ***; Startup type for Browser Service. ***

  ***BROWSERSVCSTARTUPTYPE="Automatic"***

  ***; Specifies which account the report server NT service should execute under.  When omitted or when the value is empty string, the default built-in account for the current operating system.***

  ***; The username part of RSSVCACCOUNT is a maximum of 20 characters long and***

  ***; The domain part of RSSVCACCOUNT is a maximum of 254 characters long. ***

  ***RSSVCACCOUNT="NT Service\\ReportServer\$AXDEV"***

  ***; Specifies how the startup mode of the report server NT service.  When ***

  ***; Manual - Service startup is manual mode (default).***

  ***; Automatic - Service startup is automatic mode.***

  ***; Disabled - Service is disabled ***

  ***RSSVCSTARTUPTYPE="Automatic"***

  ***; Add description of input argument FTSVCACCOUNT ***

  ***FTSVCACCOUNT="NT Service\\MSSQLFDLauncher\$AXDEV"***
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 

For some reason the install failed due to **UK language** not accepting
the Key. Change language to **US **temporarily to resolve license key
install issue.  Put back to **UK** again after the installer has
finished. 

 

Ran AX Installer again selected the following components:

 

**      - Databases**

**      - Application Object Server (AOS)**

**      - Help Server**

**      - Reporting Services extensions**

**      - Analysis Services configuration**

**      - Debugger**

**      - Management utilities**

**      - Visual Studio Tools**

**      - Client**

**      - Office add-ins**

**      - Remote Desktop Services integration**

**      - Data Import/Export Framework (DIXF) service**

**      - AOS component**

**      - Client component**

 

After AX install finished successfully. Built a Parameter file using the
following
application [dynamics-ax-admin-tools](http://daxmusings.codecrib.com/2013/06/dynamics-ax-admin-tools-codecribaxsetup.html)

For the initial base of the Parameter File, then following [AX
Parameters](https://technet.microsoft.com/en-gb/library/aa548130.aspx?f=255&MSPPError=-2147217396) for
the remaining pieces. 

 

  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  LogDir=C:\\source\\scripts\\log

  AcceptLicenseTerms=1

  HideUI=1

  OptInCEIP=1

  UseMicrosoftUpdate=0

  RunMode=Custom

  BypassWarnings=0

  InstallDatabase=1

  InstallAos=1

  InstallVisualStudioTools=1

  UpgradeAos=0

  InstallRetailHQ=0

  InstallEnterprisePortal=0

  InstallManagementUtilities=1

  InstallSearch=0

  InstallHelpServer=1

  InstallReportingServicesExtensions=1

  InstallManagementReporter=0

  InstallReportDesigner=0

  InstallClientUI=1

  InstallOfficeAddins=1

  InstallRemoteDesktopServicesIntegration=1

  InstallDebugger=1

  InstallTraceParser=0

  InstallNetBusinessConnector=0

  InstallDIXFService=1

  InstallDIXFServer=1

  InstallDIXFClient=1

  InstallPath32Bit=C:\\Program Files (x86)\\Microsoft Dynamics AX\\60

  DbSqlServer=localhost\\AXDEV

  DbSqlDatabaseName=MicrosoftDynamicsAX

  DbSqlModelStoreBaseline=MicrosoftDynamicsAXBaseline

  AdditionalModelFiles="C:\\Source\\AX\_2012\_R3\_Installer\\Models\\Labels\\FoundationLabels.axmodel"

  UpgradeDB=0

  AosPort=2712

  AosNetTcpPort=8201

  AosWsdlPort=8101

  AosInstanceName=MicrosoftDynamicsAX

  AosAccount=CONNECT\\AXDEVAOS

  AosAccountPassword=87gh67ft4WW!

  ClientLanguage=EN-GB

  ClientInstallType=1

  CreateClientDesktopShortcut=1

  ClientAosServer=localhost

  HelpServerWebSite=Default Web Site

  HelpServerPhysicalDirectory=C:\\inetpub\\wwwroot\\DynamicsAX6HelpServer

  HelpServerAccount=CONNECT\\AXDEVPROXY

  HelpServerAccountPassword=98fge36sWE!

  HelpServerInstallContent=C:\\SOURCE\\AX\_2012\_R3\_INSTALLER\\MSI\\HELPCONTENT\\EN-GB\\HELPCONTENT\_EN-GB.MSI;C:\\SOURCE\\AX\_2012\_R3\_INSTALLER\\MSI\\HELPCONTENT\\EN-US\\HELPCONTENT\_EN-US.MSI

  ConfigureAnalysisServices=1

  AnalysisServicesInstance=localhost\$MSOLAP\$AXDEV

  ReportingServicesInstance=AXDEV

  AnalysisServicesOLAPAccounts=CONNECT\\AXDEVAOS

  ManagementAosPort=2712

  ManagementAosNetTcpPort=8201

  ManagementAosServer=localhost

  ManagementServiceUserAccount=CONNECT\\AXDEVAOS

  ManagementServiceUserPassword=87gh67ft4WW!

  ManagementReporterServerPort=4712

  ManagementReporterServer=localhost

  ManagementReporterDbName=ManagementReporter

  DataMartDbName=ManagementReporterDM

  UseExistingAccount=0

  DIXFServiceAccount=CONNECT\\AXDEVAOS

  DIXFServiceAccountPassword=87gh67ft4WW!

  DIXFHostName=localhost

  BusinessConnectorProxyAccount=CONNECT\\AXDEVAOS

  BusinessConnectorProxyAccountPassword=87gh67ft4WW!
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 

**The AX License file is needed during the installation process also. **

 

  -------------------------------------
  LicenseVersion 2

  License \#Connect Distribution

   Properties

    Name \#Connect Distribution

    Serial \#M6094961

    Date \#

   EndProperties

   Codes

    CodeLine \#75

     Value \#e3QK6lpZdUlp7H5WTuhlYQ==

    EndCodeLine

    CodeLine \#56

     Value \#oph/HW4y3yLNljrFExnZdw==

    EndCodeLine

    CodeLine \#1

     Value \#2mhXybl5JfiERAIyB9s1ng==

    EndCodeLine

    CodeLine \#11

     Value \#XRiaJwF7jfzgZwgNMdQ+7A==

    EndCodeLine

    CodeLine \#52

     Value \#dXqgEqfcTmUZqzUb6vuO7g==

    EndCodeLine

    CodeLine \#12

     Value \#vnCeTPHXC5WE04AKCIKZ1w==

    EndCodeLine

    CodeLine \#235

     Value \#/AKgQTmy42AXgQkl+KCtXg==

    EndCodeLine

    CodeLine \#42

     Value \#69xxPyRr0nDDAYSHe7kWKQ==

    EndCodeLine

    CodeLine \#20

     Value \#V4F05TvfONDCqwabOB4LXg==

    EndCodeLine

    CodeLine \#15

     Value \#Byjay8c5PmIzffR27MIe4A==

    EndCodeLine

    CodeLine \#229

     Value \#nMZ2ImiPb47iAXwOhcX0vQ==

    EndCodeLine

    CodeLine \#54

     Value \#fjlJFbL40rvZBguBZd5xjw==

    EndCodeLine

    CodeLine \#25

     Value \#wR36UXkVN5W1BCC+tHkuyw==

    EndCodeLine

    CodeLine \#26

     Value \#txYpx+s5lKuhnvgdlwZo4A==

    EndCodeLine

    CodeLine \#38

     Value \#7+UvKaOGtgdFts5MlCPJaA==

    EndCodeLine

    CodeLine \#39

     Value \#CUvjnBIMMNOgKnw1ZozQjg==

    EndCodeLine

    CodeLine \#147

     Value \#uQ+PVijG7POqxl+mNX0FVA==

    EndCodeLine

    CodeLine \#159

     Value \#9ymWroFptVJY8QLUIqxV9Q==

    EndCodeLine

    CodeLine \#49

     Value \#fj01E1mzfvir+Q9IdSXE4Q==

    EndCodeLine

    CodeLine \#133

     Value \#itYhZk6yE1ZEAiond3Gqkg==

    EndCodeLine

    CodeLine \#155

     Value \#24vOcys1cY2eD5AIKspPKg==

    EndCodeLine

    CodeLine \#150

     Value \#nQU8Oko7MKWx6Ry+DkyiEw==

    EndCodeLine

    CodeLine \#158

     Value \#An4fPDLAVSA/6OJa/2rHCQ==

    EndCodeLine

    CodeLine \#65

     Value \#gJLsvcs63mxkQfRkJbjjPw==

    EndCodeLine

    CodeLine \#3

     Value \#qPSAW4VTAMrRB8FqjS7YYA==

    EndCodeLine

    CodeLine \#2

     Value \#eC1FIjKqyYLGedLnILoCtw==

    EndCodeLine

    CodeLine \#87

     Value \#ITtQNecg/5G4I8LBUYHrBw==

    EndCodeLine

    CodeLine \#88

     Value \#Eo3MY6h8i9/io/ZPtqYkAA==

    EndCodeLine

    CodeLine \#89

     Value \#xrdWm8P81MyNOLTh51FhIQ==

    EndCodeLine

    CodeLine \#10

     Value \#2NzBkjPIxPeuHo/WB9qW9w==

    EndCodeLine

    CodeLine \#81

     Value \#sFnccTQMu5LOhNuFooc7qA==

    EndCodeLine

    CodeLine \#635

     Value \#2stlsEtxHnwweSF+sjcpyQ==

    EndCodeLine

    CodeLine \#35

     Value \#2hbT2PBv4ynPO3bP+FdLOw==

    EndCodeLine

    CodeLine \#37

     Value \#0SzPORoeGXNwuOYoudk9cA==

    EndCodeLine

    CodeLine \#68

     Value \#B1VmB0kkdDBoKbM0vTcp7w==

    EndCodeLine

    CodeLine \#67

     Value \#zA5gWDGjDE+rtSE/rrtNEQ==

    EndCodeLine

    CodeLine \#69

     Value \#VozWnCqYILMVPCT65GklhQ==

    EndCodeLine

    CodeLine \#66

     Value \#RDSB0/l1Wc1u76LPKtP91g==

    EndCodeLine

    CodeLine \#95

     Value \#WLlPXDBtsIklp6haSGiLOA==

    EndCodeLine

    CodeLine \#57

     Value \#St4Y+5JvXS8z1YVjBNEyzg==

    EndCodeLine

    CodeLine \#231

     Value \#X3cNat1GiM2nVxk++OOmww==

    EndCodeLine

    CodeLine \#47

     Value \#X0+8/btZOwFJeNWJm7C4hA==

    EndCodeLine

    CodeLine \#8

     Value \#o45YKWqWqgvHiywUEr2eJw==

    EndCodeLine

    CodeLine \#9

     Value \#eFLjsOngggq0vEvn6tIcnw==

    EndCodeLine

    CodeLine \#36

     Value \#v2JmJuy4XyckU2J5LRyG2w==

    EndCodeLine

    CodeLine \#48

     Value \#+9Xc/eSiQQW/1673bp1KFQ==

    EndCodeLine

    CodeLine \#7

     Value \#wqkSqnynxjLoyPn4aDJEmg==

    EndCodeLine

    CodeLine \#6

     Value \#iVNNJsSxtNU+s9EO43uYCw==

    EndCodeLine

    CodeLine \#53

     Value \#1zMx2VuLLw8qAiVecbZvpA==

    EndCodeLine

    CodeLine \#72

     Value \#IVdwTJhQIuqDu9sDWp8KVw==

    EndCodeLine

    CodeLine \#5

     Value \#DRlJQ0sgmAnlLDBJvgz9lA==

    EndCodeLine

    CodeLine \#31

     Value \#9/+I+yZmAhUmSw+F7MolVw==

    EndCodeLine

    CodeLine \#33

     Value \#fSvxIXmvG2TSjj7JMrQsFQ==

    EndCodeLine

    CodeLine \#14

     Value \#J5g6RKF2NXEfYl84+G5c1Q==

    EndCodeLine

    CodeLine \#43

     Value \#ETw5AyTz8A6xR0MtTbXYqg==

    EndCodeLine

    CodeLine \#45

     Value \#z1zRt2uNx/i0vHimDYbPew==

    EndCodeLine

    CodeLine \#44

     Value \#eP1b57IPNp/+8Pg1g4oDZA==

    EndCodeLine

    CodeLine \#60

     Value \#oe2wOC/w4GmOoXPNOBgiAg==

    EndCodeLine

    CodeLine \#62

     Value \#Eplx13k7GYGHX/Sryx8/xg==

    EndCodeLine

    CodeLine \#61

     Value \#GHpGIJR7QcPHpuFdvt0RPw==

    EndCodeLine

    CodeLine \#63

     Value \#BCHYDV5NX+K6apflmS2u0Q==

    EndCodeLine

    CodeLine \#19

     Value \#RBjWUBIEKBVffj0qDae4GA==

    EndCodeLine

    CodeLine \#70

     Value \#PWVAiPtteU5Iug1rphWsZQ==

    EndCodeLine

    CodeLine \#83

     Value \#vOCr88aS6Yu/x0uSd0Sdww==

    EndCodeLine

    CodeLine \#636

     Value \#PalfScixvdIK4oEzGo2rFg==

    EndCodeLine

    CodeLine \#803

     Value \#4BZZH7lXxO4IYNd2uqcTCQ==

    EndCodeLine

    CodeLine \#655

     Value \#4Qzx8MpEyHHXnzQ6wa4+lQ==

    EndCodeLine

    CodeLine \#656

     Value \#cjEZimyfNshzRFWdag7MWQ==

    EndCodeLine

    CodeLine \#606

     Value \#sKAF5hLl6/ohDv11kI3J8g==

    EndCodeLine

    CodeLine \#1006

     Value \#+iPi4K6xymD/0PWAaMpyAw==

    EndCodeLine

    CodeLine \#1028

     Value \#NL6J5rBFemaIG1weMfEPdg==

    EndCodeLine

    CodeLine \#1032

     Value \#mGhS943HHD4ngW19fOEvng==

    EndCodeLine

    CodeLine \#1033

     Value \#hCUJBRnPEm2+/uvfBviR6Q==

    EndCodeLine

    CodeLine \#1035

     Value \#GvhONyurFggdK1xdhxGdaw==

    EndCodeLine

    CodeLine \#1034

     Value \#ShV3cRqTjzYJDeqSiugIeA==

    EndCodeLine

    CodeLine \#1039

     Value \#2OpAh44dN/Yxi6+2HqW03w==

    EndCodeLine

    CodeLine \#1040

     Value \#mF0gXO2CcM9pCL3BTv37SA==

    EndCodeLine

    CodeLine \#1048

     Value \#HU8H4MX745ZIvUPeo1Gl5Q==

    EndCodeLine

    CodeLine \#1042

     Value \#QgHadu/TkjLI5ZvfivijeA==

    EndCodeLine

    CodeLine \#1049

     Value \#6gtlyEd1TbIUCQXIw9KQbQ==

    EndCodeLine

    CodeLine \#1041

     Value \#JoWuBPQPN1Rq2lAqcQ3azw==

    EndCodeLine

    CodeLine \#1050

     Value \#2hqTd0CX14Nah5joqPBQqQ==

    EndCodeLine

    CodeLine \#1043

     Value \#e3mS5Bv5TsBpGAGqGYBx9w==

    EndCodeLine

    CodeLine \#1038

     Value \#+fEL0RbAp+Tli1CMGnaHjw==

    EndCodeLine

    CodeLine \#1037

     Value \#34HnvDT4EEE3fkL0ET2zug==

    EndCodeLine

    CodeLine \#1051

     Value \#2clvRzmzQpsE+/I7JlHPfA==

    EndCodeLine

    CodeLine \#1054

     Value \#XtPorNeTUgSTTS8Sz9RE/g==

    EndCodeLine

    CodeLine \#1056

     Value \#l66PaZxLklvC7hTaNpLIag==

    EndCodeLine

    CodeLine \#1057

     Value \#8HSxEZ6xO7MR1okRUkyIkQ==

    EndCodeLine

    CodeLine \#1055

     Value \#S9a6XH3ApnQ59ojx1HbY/g==

    EndCodeLine

    CodeLine \#1058

     Value \#kbX0lvS7cF5PzWCdp5STcw==

    EndCodeLine

    CodeLine \#1062

     Value \#ZYDygOBMPxXerXYtM2yMaQ==

    EndCodeLine

    CodeLine \#1060

     Value \#I2TnDfKVKCEeLQA5KlCuew==

    EndCodeLine

    CodeLine \#1061

     Value \#4Sv67HeOpn6u9wYWL6V0vA==

    EndCodeLine

    CodeLine \#1068

     Value \#tudREYRGClb/Yhx3BOGBVw==

    EndCodeLine

    CodeLine \#1069

     Value \#MiMbLWtfBkqFclQw6F9p8Q==

    EndCodeLine

    CodeLine \#1071

     Value \#xSA8ZxQ2OToXv3bztnGlYw==

    EndCodeLine

    CodeLine \#1072

     Value \#phMoR9Bv4kRI7A5IRuUk1Q==

    EndCodeLine

    CodeLine \#1073

     Value \#ZUbqZ0LQaG37OF3m4+Pjpg==

    EndCodeLine

    CodeLine \#1075

     Value \#Ud1ovnNPuaChLJsk8am4tA==

    EndCodeLine

    CodeLine \#1076

     Value \#ruWcG4fSZkOpMWfeOAJyJA==

    EndCodeLine

    CodeLine \#1080

     Value \#MXNxj8mjzeBIkOF5eS00jw==

    EndCodeLine

    CodeLine \#1082

     Value \#vX5Wq39dtFNp6Bc7EilsxA==

    EndCodeLine

    CodeLine \#1083

     Value \#AF/ciV3mzfgxAIq3znNl8Q==

    EndCodeLine

    CodeLine \#1086

     Value \#7bpMCF4FflbQst3m7G9c/Q==

    EndCodeLine

    CodeLine \#1092

     Value \#J8wYt/uj5PPbDEgdP668gQ==

    EndCodeLine

    CodeLine \#1093

     Value \#71rZsxaBeMinkqH7UxTWUg==

    EndCodeLine

    CodeLine \#1111

     Value \#AmH1OjETvjeLAeTa7vfQ4w==

    EndCodeLine

    CodeLine \#1113

     Value \#kAnwkxgWWm+v7b3PZi/XQQ==

    EndCodeLine

    CodeLine \#102

     Value \#SAO8kxU1CpXOzXVyBJ+UIw==

    EndCodeLine

    CodeLine \#103

     Value \#iLzAmqSPS+hmpXHb1ajkfg==

    EndCodeLine

    CodeLine \#105

     Value \#7yQx4NxQ9H63OtJybppcWg==

    EndCodeLine

    CodeLine \#104

     Value \#bcGF+JTpEq88DaxLv6XocQ==

    EndCodeLine

    EndCodes

   EndLicense
  -------------------------------------
  -------------------------------------

 

Put all the Scripts and Source files in the following
directory **C:\\Source\\**

 

The following 2 x registry files are called upon to change the language
from US to UK and then back again. 

 

**US.reg**

  ----------------------------------------------------------------------------------------
  Windows Registry Editor Version 5.00

  [HKEY\_CURRENT\_USER\\Control Panel\\International]

  "Locale"="00000409"

  "LocaleName"="en-US"

  "s1159"="AM"

  "s2359"="PM"

  "sCountry"="United States"

  "sCurrency"="\$"

  "sDate"="/"

  "sDecimal"="."

  "sGrouping"="3;0"

  "sLanguage"="ENU"

  "sList"=","

  "sLongDate"="dddd, MMMM d, yyyy"

  "sMonDecimalSep"="."

  "sMonGrouping"="3;0"

  "sMonThousandSep"=","

  "sNativeDigits"="0123456789"

  "sNegativeSign"="-"

  "sPositiveSign"=""

  "sShortDate"="M/d/yyyy"

  "sThousand"=","

  "sTime"=":"

  "sTimeFormat"="h:mm:ss tt"

  "sShortTime"="h:mm tt"

  "sYearMonth"="MMMM yyyy"

  "iCalendarType"="1"

  "iCountry"="1"

  "iCurrDigits"="2"

  "iCurrency"="0"

  "iDate"="0"

  "iDigits"="2"

  "NumShape"="1"

  "iFirstDayOfWeek"="6"

  "iFirstWeekOfYear"="0"

  "iLZero"="1"

  "iMeasure"="1"

  "iNegCurr"="0"

  "iNegNumber"="1"

  "iPaperSize"="1"

  "iTime"="0"

  "iTimePrefix"="0"

  "iTLZero"="0"

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\Geo]

  "Nation"="242"

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile]

  "Languages"=hex(7):65,00,6e,00,2d,00,47,00,42,00,00,00

  "ShowAutoCorrection"=dword:00000001

  "ShowTextPrediction"=dword:00000001

  "ShowCasing"=dword:00000001

  "ShowShiftLock"=dword:00000001

  "UserLocaleFromLanguageProfileOptOut"=dword:00000001

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile\\en-GB]

  "0809:00000809"=dword:00000001

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile System Backup]

  "Languages"=hex(7):65,00,6e,00,2d,00,55,00,53,00,00,00

  "ShowAutoCorrection"=dword:00000001

  "ShowTextPrediction"=dword:00000001

  "ShowCasing"=dword:00000001

  "ShowShiftLock"=dword:00000001

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile System Backup\\en-US]

  "0409:00000409"=dword:00000001
  ----------------------------------------------------------------------------------------
  ----------------------------------------------------------------------------------------

 

**UK.reg**

  ----------------------------------------------------------------------------------------
  Windows Registry Editor Version 5.00

  [HKEY\_CURRENT\_USER\\Control Panel\\International]

  "Locale"="00000809"

  "LocaleName"="en-GB"

  "s1159"="AM"

  "s2359"="PM"

  "sCountry"="United Kingdom"

  "sCurrency"="£"

  "sDate"="/"

  "sDecimal"="."

  "sGrouping"="3;0"

  "sLanguage"="ENG"

  "sList"=","

  "sLongDate"="dd MMMM yyyy"

  "sMonDecimalSep"="."

  "sMonGrouping"="3;0"

  "sMonThousandSep"=","

  "sNativeDigits"="0123456789"

  "sNegativeSign"="-"

  "sPositiveSign"=""

  "sShortDate"="dd/MM/yyyy"

  "sThousand"=","

  "sTime"=":"

  "sTimeFormat"="HH:mm:ss"

  "sShortTime"="HH:mm"

  "sYearMonth"="MMMM yyyy"

  "iCalendarType"="1"

  "iCountry"="44"

  "iCurrDigits"="2"

  "iCurrency"="0"

  "iDate"="1"

  "iDigits"="2"

  "NumShape"="1"

  "iFirstDayOfWeek"="0"

  "iFirstWeekOfYear"="2"

  "iLZero"="1"

  "iMeasure"="0"

  "iNegCurr"="1"

  "iNegNumber"="1"

  "iPaperSize"="9"

  "iTime"="1"

  "iTimePrefix"="0"

  "iTLZero"="1"

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\Geo]

  "Nation"="242"

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile]

  "Languages"=hex(7):65,00,6e,00,2d,00,47,00,42,00,00,00

  "ShowAutoCorrection"=dword:00000001

  "ShowTextPrediction"=dword:00000001

  "ShowCasing"=dword:00000001

  "ShowShiftLock"=dword:00000001

  "UserLocaleFromLanguageProfileOptOut"=dword:00000001

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile\\en-GB]

  "0809:00000809"=dword:00000001

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile System Backup]

  "Languages"=hex(7):65,00,6e,00,2d,00,55,00,53,00,00,00

  "ShowAutoCorrection"=dword:00000001

  "ShowTextPrediction"=dword:00000001

  "ShowCasing"=dword:00000001

  "ShowShiftLock"=dword:00000001

  [HKEY\_CURRENT\_USER\\Control Panel\\International\\User Profile System Backup\\en-US]

  "0409:00000409"=dword:00000001
  ----------------------------------------------------------------------------------------
  ----------------------------------------------------------------------------------------

 

**The following batch file installs SQL, AX and Symantec Antivirus. **

 

  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  @echo off

  title MS Dynamics AX 2012 R3 and SQL 2014 Silent Installer

  color a1

  echo \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

  echo \*\* Make sure you run this as ADMIN\*\*

  echo \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

  echo \*\*     Close and Start again      \*\*

  echo \*\*     If you did not             \*\*

  echo \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

  pause

  echo Changing Language from UK to US

  regedit /s "C:\\Source\\Scripts\\SQLImageComplete-1\\US.reg"

  echo Installing SQL Server 2014 - Please Wait.....

  "C:\\Program Files\\Microsoft SQL Server\\120\\Setup Bootstrap\\SQLServer2014\\setup.exe" /IACCEPTSQLSERVERLICENSETERMS /PID=P7FRV-Y6X6Y-Y8C6Q-TB4QR-DMTTK /ConfigurationFile="C:\\Source\\Scripts\\SQLImageComplete-1\\ConfigurationFile.ini"

  echo Changing Language Back to UK

  regedit /s "C:\\Source\\Scripts\\SQLImageComplete-1\\UK.reg"

  echo. Changing Time Zone to GMT

  tzutil /s "GMT Standard Time"

  echo Installing MS Dynamics AX 2012 R3 - Please Wait.....

  "C:\\Source\\AX\_2012\_R3\_Installer\\setup.exe" ParmFile="C:\\Source\\Scripts\\SQLImageComplete-1\\AX\_Parameter-LocalHost.txt"

  echo Stopping AOS Service

  net stop AOS60\$01

  echo Restoring AX Configuration DB from UAT Environment

  sqlcmd -E -S localhost\\AXDEV -Q "RESTORE DATABASE [MicrosoftDynamicsAX] FROM  DISK = N'C:\\Source\\backup\\AX\_Trans.bak' WITH FILE = 1,  NOUNLOAD,  REPLACE,  STATS = 5"

  echo Restoring AX Model DB from UAT Environment

  sqlcmd -E -S localhost\\AXDEV -Q "RESTORE DATABASE [MicrosoftDynamicsAX\_model] FROM  DISK = N'C:\\Source\\backup\\AX\_Model.bak' WITH FILE = 1,  NOUNLOAD,  REPLACE,  STATS = 5"

  echo Setting AX DBs to Simple Recovery Model

  sqlcmd -SLocalHost\\AXDEV -Q"ALTER DATABASE MicrosoftDynamicsAX SET RECOVERY SIMPLE"

  sqlcmd -SLocalHost\\AXDEV -Q"ALTER DATABASE MicrosoftDynamicsAX\_model SET RECOVERY SIMPLE"

  echo Truncating Existing Log Files

  sqlcmd -SLocalHost\\AXDEV -Q"USE [MicrosoftDynamicsAX] DBCC SHRINKFILE (N'MicrosoftDynamicsAX\_log' , 0, TRUNCATEONLY) WITH NO\_INFOMSGS"

  sqlcmd -SLocalHost\\AXDEV -Q"USE [MicrosoftDynamicsAX\_model] DBCC SHRINKFILE (N'MicrosoftDynamicsAX\_model\_log' , 0, TRUNCATEONLY) WITH NO\_INFOMSGS"

  echo Starting AOS Service

  net start AOS60\$01

  echo Installing License File

  "C:\\Program Files (x86)\\Microsoft Dynamics AX\\60\\Client\\Bin\\AX32.exe" -startupcmd=LoadLicense\_"c:\\Source\\License\\CDS\_License.txt" -startupCmd=Synchronize

  echo Stopping AOS Service

  net stop AOS60\$01

  echo Performing AX Re-Compile

  "C:\\Program Files\\Microsoft Dynamics AX\\60\\Server\\MicrosoftDynamicsAX\\bin\\axbuild.exe"  xppcompileall  /s=01 /altbin="C:\\Program Files (x86)\\Microsoft Dynamics AX\\60\\Client\\Bin" /compiler="C:\\Program Files\\Microsoft Dynamics AX\\60\\Server\\MicrosoftDynamicsAX\\bin\\ax32serv.exe" /workers=3  

   

  echo Starting AOS Service

  net start AOS60\$01

  echo Regenerating .NET CIL

  "C:\\Program Files (x86)\\Microsoft Dynamics AX\\60\\Client\\Bin\\AX32.exe" -startupCmd=compileil

  echo Synchronising DB

  "C:\\Program Files (x86)\\Microsoft Dynamics AX\\60\\Client\\Bin\\AX32.exe" -startupCmd=Synchronize

  echo Installing Symantec Endpoint Protection

  "\\\\ch-av-01.ad.connect-distribution.co.uk\\Packages\\Servers-Standard-Small-Package\\My Company\_ConnectHouse\_Servers\_WIN64BIT\\Symantec Endpoint Protection version 12.1.5337.5000 - English\\setup.exe"

  echo \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

  echo \*\*  Installation Phase Complete \*\*

  echo \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

  echo \*Server will restart in 5 Minutes\*

  echo \*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*\*

  timeout 300

  shutdown -r -t 1
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
  ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

 

The AX installer outputs to the
following LogDir **C:\\Source\\scripts\\log.**

 

****\*\*\*Note on additional steps that would be useful\*\*\* ****

***Would be nice to add the following to the process, automatically
renaming the old AOS instance in the Configuration DB and auto
publishing of reports after the whole process completes. Using something
like  Publish-AXReport -Reportname \* from an AX Management Shell.***

 

BUILD PROCESS
-------------

To set up the Developer workstation 2 x images have been created on
Connect Distributions Deployment server

(**CH-DEPLOYMENT**)

•A Windows 8.1 x64 Professional image for the Desktop.

•A Windows Server 2012 R2 image with SQL 2014 and MS Dynamics AX 2012 R3
CU8. 

 

Both of these are delivered via WDS (Windows Deployment Services).

•The user must initially **PXE** boot their physical desktop and **Press
F12** when prompted.

•Then choose from the list of boot images **Server 2012 R2
Installer, **this will boot into the Windows PE environment.

•Choose the locale of **English (United Kingdon)**

•You will be asked to login in the format **CONNECT\\USERNAME**

•For the desktop choose **Windows 8.1 Professional x64**

•Then choose which drive or partition you wish to install on to.  (If
existing partitions in place, delete and consolidate all of them)

•Pressing next will start the imaging process off.

•Once complete, choose your regional settings and create a local admin
user account. (This is only a temporary measure until we have a new MDT
server in place, Case 23802)   The machine will reboot. 

•Login using your domain credentials and install HyperV role using the
PowerShell command below.

•**Enable-WindowsOptionalFeature -FeatureName Microsoft-Hyper-V-All -Online -All**

•Reboot and then create a new Virtual Switch using the following
command.

•**New-VMSwitch –Name "vSwitch1 LAN" –NetAdapterName Ethernet**

•Build a new virtual machine for the AX server with the following
settings.

**Name the machine AX-DEV-PC-(YourInitials) **

**Choose Generation 1 machine, because Generation 2 Machines will not
PXE boot.**

**Store the machine on the 500GB SSD Drive. Create a root folder
called VirtualMachines.**

**Allocate 2048 as Startup Memory. Tick use Dynamic Memory. **

**On the connection use "vSwitch1 LAN"**

**Choose Attach a Virtual Hard Disk later. Press Next, then Finish. **

**Go into the settings for the new VM. **

**Add a Legacy Network Adaptor, attach to "vSwitch1 LAN"**

**BIOS – Startup Order – Boot from Legacy Network Adaptor**

**Memory - Startup 2048MB. Enabled Dynamic Memory. Minimum 2048MB.
Maximum 20480MB**

**Processor 4 x Virtual CPU**

**Go to IDE Controller and add a new Hard Drive, Choose VHDX and Fixed
Size of 150GB. **

**Remove the default network adaptor assigned.**

•Boot the new Virtual Machine using** PXE** and **Press F12** when
prompted.

•Then choose from the list of images **Server 2012 R2 Installer, **this
will boot into the Windows PE environment.

•Choose the locale of **English (United Kingdon)**

•You will be asked to login in the format **CONNECT\\USERNAME**

•For the server choose ** Server 2012 R2 with AX 2012 R3 CU8.**

•Once the image has downloaded and installed, login as yourself .

• You will need to rename the computer to the name you have it earlier
in HyperV "**AX-DEV-PC-(YourInitials)"**

• Also it will need moving in ADUC to the correct location 

•On the desktop, launch **Install SQL and AX as Administrator**. This
will install silently then reboot.

•AX is now installed and working. There is one change you need to make
to the **AOS server configuration. **Launch AX and go to **System
Administration,  Setup, System, Server Configuration**. Delete all
records other than for current machine and tick check box for** ‘is
batch server’. **Close the window and your done. 

 

 

SYNCHRONISE DESKTOP DEV WITH UAT ENVIRONMENT
--------------------------------------------

Once the new AX Desktop Development machine is built, it will be built
with an out of date copy of the UAT DB. 

In order to bring this machine in sync with the current UAT environment
we have written a script which grabs the latest backup of UAT and
restores it to the Desktop Development PC. It then re-maps the required
fields to your server name and performs a Compile, CIL Generation and
Sync. 

To run the script on the DEV PC : 

Download the script from : RestoreUATBackupScript

Store it somewhere locally, ensure you have Admin rights to AX and SQL
on that box. Then run the script as Admin. 

Wait a couple of hours and it should have fully restored the current UAT
environment to your machine and recompiled the application. 

Launch the AX client on the desktop to confirm you have a replica of the
UAT environment running on your local PC.
