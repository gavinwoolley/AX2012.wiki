AX has a facility called the Enterprise Portal. This displays the
HomePage you see when you log in to AX and it also provides a Web Based
method of accessing AX.

The Enterprise Portal runs out of Sharepoint 2013 hosted on the ENT
servers.

**PROD Central Admin Site** : http://ax-ent-01:8081/default.aspx

**PROD AX Portal - **http://ax-ent-01:83/sites/DynamicsAx/

**PROD Enterprise Search
URL** : http://ax-ent-01:84/sites/DynamicsAxClientSearch/\_vti\_bin/search.asmx


**Administrator Permissions **: I have created AD Global Security Group
called **"AX SharePoint Administrators"**, added all the usual suspects
into the group. 

From time to time we need to update the Enterprise Portal content with
code contained in the AOT. 

To perform this action you need to use a utility called
AXUpdatePortal.exe. More info
here https://msdn.microsoft.com/en-us/library/dd261467.aspx?f=255&MSPPError=-2147217396

The AxUpdatePortal utility is found in the following location on the IIS
server on which Enterprise Portal is installed:

**C:\\Program Files\\Microsoft Dynamics AX\\60\\Setup**

 

This will take the code from the AOT and apply it into IIS. 

In order to run this Utility the user running the AxUpdatePortal.exe
needs to have the following permissions:

 

1.  Needs to be a Sharepoint Administrator  -- You can check this by
    going on the EP server to Administrative Tools \> Sharepoint Central
    Administration.  If you can get in you are an administrator.

2.  A site collection administrator for the EP site -- Check this in
    Administrative Tools \> Sharepoint Central Administration \>
    Application Management \> Site collection administrators.  Choose
    the EP site collection and make yourself the secondary site
    collection administrator if you are not the primary one.

3.  Run the command prompt that calls the AxUpdatePortal utility as an
    administrator -- To do this go to your Start button in Windows and
    in Accessories find the Command Prompt application.  Right-click on
    it and choose Run as administrator.  Once the prompt is open path to
    the AxUpdatePortal install location by default it is C:\\Program
    Files\\Microsoft Dynamics AX\\60\\Setup and run the
    AxUpdatePortal.exe

4.  AX administrator

 

After you have made changes to the Enterprise Portal either by editing
the site in the AOT or applying some sort of AX update like CU8 or CU9
you will need to run this utility in order to update the code in IIS
from the AOT.
