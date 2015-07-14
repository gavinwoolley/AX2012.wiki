Report Server
=============

### URLS to Access Report Server Manager

**PROD - **http://AX-RS-01/Reports

 

### URLS to Access Report Server Web Service 

**PROD - **http://AX-RS-01/ReportServer

 

The permissions to access reports are separate to the AX Permissions. 

Follow these steps to assign users and groups to the DynamicsAXBrowser
role on the Report Manager website.

1.  Open the Report Manager website for the Reporting Services instance.
    By default, the URL is
    http://[SSRSServerName]:80/Reports\_[SSRSInstanceName].

2.  Click the **DynamicsAX** folder.

3.  Click **Folder Settings**.

4.  Click **Security**.

5.  Click **New Role Assignment**.

6.  Enter the Active Directory user name or group to assign to the
    DynamicsAXBrowser role.

7.  Select the **DynamicsAXBrowser** role.

8.  Click **OK**.

 

I have given the **DynamicsAXBrowser** role to the following groups

**PROD : CONNECT\\AX RDS Access**

So basically anyone that can access the environment, can access the
reports. 

 

They could even attempt to run a report. Sounds scary. But they can only
query data that their AX security permissions grant. 

 

### Report Server Administrators 

The site administrators are anyone in the local admin group.

 

 

### Update Reports on Report Server (Must be ran from Report Server Management Shell)

To deploy updated reports to the server from the AOT. Run the following
command on the Report Server. 

***Publish-AXReport -Reportname \****

 

 

**Configure a new Reporting Services
instance** : https://technet.microsoft.com/en-us/library/hh389764.aspx
