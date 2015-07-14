Remote Desktop Servers
======================

 

To run the MS Dynamics AX application within Connect Distribution, I
have created a Remote Application which is presented on the user’s
desktop and start menu. This is delivered via the AX Remote App
Deployment GPO.

The following section describes how the Remote Desktop Servers have been
configured and how the application presented to the users.

 

<span id="toc_33" class="anchor"><span id="_Toc401927961" class="anchor"></span></span>REMOTE DESKTOP SERVER SETUP
------------------------------------------------------------------------------------------------------------------

 

There are a number of server roles required in order to set up an RDS
environment correctly. 

These have been split across various servers to provide a balanced load.

 

The 4 x Roles involved in an RDS setup are as follows:

 

### CONNECTION BROKER

 

-   Allows users to reconnect to their existing sessions in a
    load-balanced RD Session Host server farm. This prevents a user with
    a disconnected session from being connected to a different
    RD Session Host server in the farm and starting a new session.

>  

-   Enables you to evenly distribute the session load among RD Session
    Host servers in a load-balanced RD Session Host server farm.

 

-   Provides users access to virtual desktops hosted on
    RD Virtualization Host servers and to RemoteApp programs hosted on
    RD Session Host servers through RemoteApp and Desktop Connection.

 

### WEB ACCESS

 

•Remote Desktop Web Access (RD Web Access), formerly Terminal Services
Web Access (TS Web Access), enables users to access RemoteApp and
Desktop Connection through the **Start** menu on a computer that is
running Windows 7 / 8  or through a Web browser. RemoteApp and Desktop
Connection provides a customized view of RemoteApp programs and virtual
desktops to users.

 

### SESSION HOST

 

•A Remote Desktop Session Host (RD Session Host) server is the server
that hosts Windows-based programs or the full Windows desktop for Remote
Desktop Services clients. Users can connect to an RD Session Host server
to run programs, to save files, and to use network resources on that
server. Users can access an RD Session Host server by using Remote
Desktop Connection or by using RemoteApp.

 

### LICENSING SERVER

 

•Remote Desktop Licensing (RD Licensing), formerly Terminal Services
Licensing (TS Licensing), manages the Remote Desktop Services client
access licenses (RDS CALs) that are required for each device or user to
connect to a Remote Desktop Session Host (RD Session Host) server.

 

•When a client—either a user or a device—connects to an RD Session Host
server, the RD Session Host server determines if an RDS CAL is needed.
The RD Session Host server then requests an RDS CAL from a Remote
Desktop license server on behalf of the client attempting to connect to
the RD Session Host server. If an appropriate RDS CAL is available from
a license server, the RDS CAL is issued to the client, and the client is
able to connect to the RD Session Host server.

<span id="toc_38" class="anchor"><span id="_Toc401927962" class="anchor"></span></span>RDS ROLE CONFIGURATION
-------------------------------------------------------------------------------------------------------------

 

Overview of the RDS roles configured:

 

  **Server Name/Environment**   **Role**
  ----------------------------- ---------------------------------------------
  **Production**                 
  AX-RDS-01                     Connection Broker, Web Access, Session Host
  AX-RDS-02                     Session Host
  AX-RDS-03                     Session Host
  AX-FAP-01                     RDS License Server
  **DEV**                        
  AX-RDS-01                     Connection Broker, Web Access
  AX-DEV-RDS-01                 Session Host
  AX-FAP-01                     RDS License Server
  **UAT**                        
  AX-RDS-01                     Connection Broker, Web Access
  AX-UAT-RDS-01                 Session Host
  AX-FAP-01                     RDS License Server

 

The Licensing Server, Connection Broker and Web Access Role is shared
between all 3 x environments.

There are dedicated Session Hosts per Environment.

 
 

<span id="toc_40" class="anchor"><span id="_Toc401927964" class="anchor"></span></span>RDS WEBSITE CUSTOMIZATION
----------------------------------------------------------------------------------------------------------------

 

One method of connecting to the RemoteApps hosted for the AX environment
is via the Web Interface.

I have edited the design of the RDWeb site to allow for a default login
domain to be set of **ad.YOURDOMAIN.co.uk**

This was achieved by following the guide from this site
: <http://msfreaks.wordpress.com/2013/12/29/step-by-step-customizing-rd-web-access-2012-r2/>

I have also made a couple of changes in IIS to redirect traffic from the
default site to RDWEB.

This was achieved by setting a Permanent (301) HTTP Redirect to /RDWEB

And to redirect HTTP to HTTPS using MS URL Rewrite.

 

<span id="toc_41" class="anchor"><span id="_Toc401927965" class="anchor"></span></span>RDS SERVER CERTIFICATE
-------------------------------------------------------------------------------------------------------------

 

All connections to the RDS servers are secured using a wildcard SSL
certificate.

** **

  **Certificate**           **Hash**   **Issuer**   **Key**         **Expiry**
  ------------------------- ---------- ------------ --------------- ------------
  **\*.YOURDOMAIN.co.uk**   SHA1       ComodoSSL    RSA 2048 Bits   28/11/15

** **

 

<span id="toc_42" class="anchor"><span id="_Toc401927966" class="anchor"></span></span>RDS WEB CONNECTION
---------------------------------------------------------------------------------------------------------

 

A website has been set up on AX-RDS-01 under the DNS alias
of [https://ax.YOURDOMAIN.co.uk/](https://ax.connect-distribution.co.uk/)

If a user browses to this site and logs in with their domain
credentials, they are presented with the versions of AX they have
permission to run.

These are delivered from the site as an RDP file which runs using your
local Remote Desktop Client.

The site works best with IE as there is an ActiveX component which needs
to be installed.

 

<span id="toc_43" class="anchor"><span id="_Toc401927967" class="anchor"></span></span>RDS REMOTEAPP’S
------------------------------------------------------------------------------------------------------

 

RemoteApps are delivered to the desktop of users at Connect House once
they have been added to one of the AX [Security
Groups](https://espares.fogbugz.com/default.asp?W92#_Security_Groups).

This is achieved using the [AX Remote App Deployment -
Policy](https://espares.fogbugz.com/default.asp?W92#_AX_Remote_App)

This is the preferred method of working with MS Dynamics.

 

<span id="toc_44" class="anchor"><span id="_Toc401927968" class="anchor"></span></span>RDS COLLECTIONS
------------------------------------------------------------------------------------------------------

 

Within the AX RDS setup we have 3 x Collections. A Collection is a set
of Session Hosts or Applications that the Session Hosts present to the
users.

 

  <span id="_Hlk401761392" class="anchor"></span>**Collection**   **Session Hosts**
  --------------------------------------------------------------- ---------------------------------
  AX Live                                                         AX-RDS-01, AX-RDS-02, AX-RDS-03
  AX DEV                                                          AX-DEV-RDS-01
  AX UAT                                                          AX-UAT-RDS-01
