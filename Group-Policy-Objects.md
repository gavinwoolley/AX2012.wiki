
To define various settings globally across the AX platform, I have
configured a number of Group Policy Objects.

Below is a summary of the Group Policies.

  **Name**                   **Description / Use**
  -------------------------- --------------------------------------------------------------
  AX Single Sign On          Enables Single Sign on to AX Application

  Drive Mappings             Maps Network Drive for Developer Use

  Server - Firewall          Configures Windows Firewall Rules

  AX Permissions             Defines Permissions and Rights for Users and Admins

  AX Remote App Deployment   Configures and Deploys AX Remote Application to UsersDesktop

  AX RDS LockDown            Configures LockDown On RDS Server


 

<span id="toc_17" class="anchor"><span id="_Toc401927947" class="anchor"></span></span>AX SINGLE SIGN ON - POLICY
-----------------------------------------------------------------------------------------------------------------

 This policy enables the user’s local machine to delegate their current
logged on credentials to be passed through into the AX environment.

This is achieved by enabling:

 

**Computer Configuration\\Policies\\Administrative
Templates\\System\\Credentials Delegation**

 

**Allow delegating default credentials     Enabled**

**Allow delegating fresh credentials       Enabled**

**Allow delegating saved credentials      Enabled**

** **

Once this setting is defined, you also need to specify where you are
allowed to delegate your credentials to.

This is achieved by defining a list of approved servers for credential
delegation.

 

**Add servers to the list:**

**TERMSRV/ax\*.ad.YOURDOMAIN.co.uk**

 

This policy is linked to the top of the domain, so that it applies to
all computers beneath it.

Thus allowing all computers in the Connect House domain to be able to
Single Sign on to AX.

 

<span id="toc_18" class="anchor"><span id="_Toc401927948" class="anchor"></span></span>DRIVE MAPPINGS - POLICY
--------------------------------------------------------------------------------------------------------------

 

This policy is used for mapping connections to network folders as shared
drives.

Currently Connect House use Logon scripts. Which is no longer a
supported method for drive mappings.

I have created this policy in order to start deploying drives in the
recommended manor.

 

Currently the policy maps the **Y:** drive for Developers.

This is filtered via Group Membership, you must be a member of **“AX Dev
Drive Access”** security group.

This is stored locally
on** AX-FAP-01** in** D:\\Shares\\Development\_Data**

The share name of the folder
is [**\\\\AX-FAP-01\\devs\$**](file:///\\ax-fap-01\devs$)

The share and security permissions are set to** “AX Dev Drive
Access” **security group also.

 

This Policy is linked to the top of the domain and filtered by User
Security Group Membership.

AX PERMISSIONS - POLICY
-----------------------

 

This policy is used to define various permissions throughout the AX
environment.

This policy is linked to the AX Servers OU.

The following edits to the security policy have been made.

  -----------------------------------------------------------------------------------------
  **Name**                                            **Description / Use**
  --------------------------------------------------- -------------------------------------
  Allow log on through Terminal Services - Services   BUILTIN\\Administrators,
                                                      
                                                      NT AUTHORITY\\Authenticated Users,
                                                      
                                                      CONNECT\\AX Administrators,
                                                      
                                                      CONNECT\\AX RDS Access,
                                                      
                                                      BUILTIN\\Remote Desktop Users

  Deny Log on Locally                                 Guest, CONNECT\\AX Service Accounts

  Deny Log on through Terminal Services               CONNECT\\AX Service Accounts
  -----------------------------------------------------------------------------------------

 

The following changes to Local groups on the AX servers has been
implemented.

  **Name**                               **Description / Use**
  -------------------------------------- ----------------------------------------------------------
  Add to Local Administrators Group      CONNECT\\AX Administrators, CONNECT\\AX Service Accounts
  Add to Local Event Log Readers Group   CONNECT\\AX RDS Dev Access

 

<span id="toc_23" class="anchor"><span id="_Toc401927951" class="anchor"></span></span>AX REMOTE APP DEPLOYMENT - POLICY
------------------------------------------------------------------------------------------------------------------------

 

This policy is designed to deploy the AX Remote Application to the end
users’ desktop.

The policy is linked to the Departments OU, where all of the users in
Connect Distribution reside.

This is achieved by using the inbuilt Control Panel feature of Windows 7
/ 8 “**Remote App and Desktop Connections (RADC)”**

For Windows 8.1 machines, they have the native ability to be able to
lookup published resources utilizing a connection URL defined by a Group
Policy Setting.

For Windows 7 machines, the same can be achieved but there is no Group
Policy Template available. To define the connection URL to this platform
a Logon Script is ran from the Group Policy Object, this calls upon a
PowerShell command which in turn adds the settings into the user’s
connection feed.

All of these files live within the Group Policy Object, the contents of
the files is shown below:

 

**Logon Script Name:** *RDP\_App.bat*

 

**Script Contents
: **Powershell.exe -executionpolicy bypass -file \\\\ad.YOURDOMAIN.co.uk\\SysVol\\ad.YOURDOMAIN.co.uk\\Policies\\{495AAE30-EC3E-444F-B2B4-E8BFE8C42516}\\User\\Scripts\\Logon\\Install-RADCConnection.ps1 \\\\connect\\sysvol\\ad.YOURDOMAIN.co.uk\\Policies\\{495AAE30-EC3E-444F-B2B4-E8BFE8C42516}\\User\\Scripts\\Logon\\feed.wcx

 

**PowerShell Script Name:** *Install-RADCConnection.ps1*

* *

**Script Contents :**

\<\#

.SYNOPSIS

    Installs a connection in RemoteApp and Desktop Connections.

.DESCRIPTION

    This script uses a RemoteApp and Desktop Connections
bootstrap file(a .wcx file) to set up a connection in Windows 7
workstation. No user interaction is required.It sets up a connection
only for the current user. Always run the script in the user's session.

The necessary credentials must be available either as domain credentials
or as cached credentials on the local machine. (You can use Cmdkey.exe
to cache the credentials.)

Error status information is saved in event log: (Applications and
Services\\Microsoft\\Windows\\RemoteApp and Desktop Connections).

.Parameter WCXPath

    Specifies the path to the .wcx file   

.Example   

PS C:\\\> Install-RADCConnection.ps1 c:\\test1\\work\_apps.wcx

Installs the connection in RemoteApp and Desktop Connections using
information

in the specified .wcx file.

\#\>

Param(

    [parameter(Mandatory=\$true,Position=0)]

    [string]

    \$WCXPath

)

function CheckForConnection

{

    Param (

        [parameter(Mandatory=\$true,Position=0)]

        [string]

        \$URL

    )

    [string] \$connectionKey = ""

    [bool] \$found = \$false

 

    foreach (\$connectionKey in get-item 'HKCU:\\Software\\Microsoft\\Workspaces\\Feeds\\\*' 2\> \$null) 

    {

        if (
(\$connectionKey | Get-ItemProperty -Name URL).URL -eq \$URL)

        {

            \$found = \$true

            break

        }

    }

    return \$found

}

\# Process the bootstrap file

[string] \$wcxExpanded = [System.Environment]::ExpandEnvironmentVariables(\$WCXPath) 

[object[]] \$wcxPathResults = @(Get-Item \$wcxExpanded 2\> \$null)

 if (\$wcxPathResults.Count -eq 0)

{

    Write-Host @"

 

The .wcx file could not be found.

"@

    exit(1)

}

if (\$wcxPathResults.Count -gt 1)

{

    Write-Host @"

Please specify a single .wcx file.

"@

    exit(1)

}

[string] \$wcxFile = \$wcxPathResults[0].FullName

[xml] \$wcxXml = [string]::Join("", (Get-Content -LiteralPath \$wcxFile)) 

[string] \$connectionUrl = \$wcxXml.workspace.defaultFeed.url

if (-not \$connectionUrl)

{

    Write-Host @"

The .wcx file is not valid.

"@

    exit(1)

}

 

if ((CheckForConnection \$connectionUrl))

{

    Write-Host @"

The connection in RemoteApp and Desktop Connections already exists.

"@

    exit(1)

}

Start-Process -FilePath rundll32.exe -ArgumentList 'tsworkspace,WorkspaceSilentSetup',\$wcxFile -NoNewWindow -Wait

\# check for the Connection in the registry

if ((CheckForConnection \$connectionUrl))

{

    Write-Host @"

Connection setup succeeded.

"@

}

else

{

    Write-Host @"

Connection setup failed.

Consult the event log for failure information:

(Applications and Services\\Microsoft\\Windows\\RemoteApp and Desktop
Connections).

"@  

    exit(1)

}

 

**WCX File Name:** *feed.wcx*

 

**WCX File Contents :**

 

 \<?xml version="1.0" encoding="UTF-8" standalone="yes"?\>

\<workspace name="Enterprise Remote
Access" xmlns="http://schemas.microsoft.com/ts/2008/09/tswcx"xmlns:xs="http://www.w3.org/2001/XMLSchema"\>

   \<defaultFeed url="https://ax.YOURDOMAIN.co.uk/RDWeb/Feed/webfeed.aspx"
/\>

\</workspace\>

<span id="toc_24" class="anchor"><span id="_Toc401927952" class="anchor"></span></span>AX RDS LOCKDOWN – POLICY
---------------------------------------------------------------------------------------------------------------

 

This policy is designed to lock out certain features on the Remote
Desktop Server hosting the Dynamics AX Application. To prevent users
from inadvertently causing problems.

***Computer Lockdown Settings***

 

Prevent access to: **%AllUsersProfile%\\Microsoft\\Windows\\Start
Menu\\Programs\\Administrative Tools.**

** **

**System/Group Policy**

Enable Group Policy loopback: To allow user settings to be applied only
to certain computers.

 

**System/Server Manager**

Do Not Display Server Manager.

 

**Windows Components/Remote Desktop Services/Remote Desktop Session
Host/Connections**

Restrict Remote Desktop User to a Single Session.

 

**Windows Components/Remote Desktop Services/Remote Desktop Session
Host/Profiles**

Configure Remote Desktop Services Profile
Location: [**\\\\AX-FAP-01\\Profiles\$**](file:///\\ax-fap-01\Profiles$)

This will create a folder beneath this path for the user profile data
(APPDATA), so if they log onto a different RDS server they still have
the same settings follow them around.

 

**Windows Components/Remote Desktop Services/Remote Desktop Session
Host/Security**

Set client connection encryption level: High Level (enforces 128bit
encryption on RDS connections)

 

***User Lockdown Settings***

 

**Control Panel**

Show only specified Control Panel items: Mail, Devices and Printers,
Printers

 

**Start Menu and Taskbar**

Go to the desktop instead of Start when signing in:** Enabled**

Remove and prevent access to the Shut Down, Restart, Sleep, and
Hibernate commands: **Enabled **

Remove the Action Centre icon: **Enabled**

** **

**System**

**Windows Components/AutoPlay Policies**

Turn off Autoplay

 

**Windows Components/Credential User Interface**

Do not display the password reveal button

 

**Windows Components/File Explorer**

Hide these specified drives in My Computer: **Restrict A, B, C and D
drives only**

Remove CD Burning features:** Enabled **

Remove Hardware tab:** Enabled **

Remove Security tab**: Enabled**

 

**Windows Components/Windows Update**

Remove access to use all Windows Update features: Enabled

 

 

<span id="toc_19" class="anchor"></span>
