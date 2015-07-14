I have set up a build server for the AX environment  create the model store from our code, ready to be deployed up to DEV, UAT and PROD. 
The build server is basically the AX Development Image i have set up on the WDS Server. Plus a couple of things  done to get TFS set up and installed onto it. 
Hardware

250gb storage - Just one big C drive will do. The data is only temporarily staged there, so is not important and does not need backing up. 
24gb ram
4 cores

Software


Build using the AX Image on the deployment server following these steps : 

·           Initially put the network card into the it-support port group.

·          Boot the new Virtual Machine using PXE and Press F12 when prompted.

·         Then choose from the list of images Server 2012 R2 Installer, this will boot into the Windows PE environment.

·         Choose the locale of English (United Kingdon)

·         You will be asked to login in the format DOMAIN\USERNAME

·         For the server choose  Server 2012 R2 with AX 2012 R3 CU8.

·         Once the image has downloaded and installed, login as yourself .

·          You will need to rename the computer to the name you have it earlier in HyperV "AX-DEV-PC-(YourInitials)"

·          Also it will need moving in ADUC to the correct location 

·         On the desktop, launch Install SQL and AX as Administrator. This will install silently then reboot.

·       Change the Port Group to the win-svr1 port group. Test to ensure you can still communicate with the machine 


TFS Setup 

Inserted the TFS Foundation server 2013 cd and ran the installer.

 
Accept the license & click ‘Install Now’.   It installed the TFS administrative console and I was taken to the following screen:-
 
Select Configure Team Foundation Build Service and click Start Wizard.

You will be taken to the following screen:-

 
Click on “Team Project Collection” and click the browse button.
In the dialog that appears, click the servers button.
In the “Add/Remove Team Foundation Server” dialog that appears, click on Add.
In the “Add team foundation server” dialog, enter the name/url as
https://cdsl-dev.visualstudio.com
and click ok.  You’ll need to log into TFS online.  It might be worth creating an account just for build agents!
Select the new team foundation server, and Close the “Add/Remove Team Foundation Server” dialog.
In the “Connect to Team Project Collection” dialog, you’ll see a collection called “DefaultCollection”. Click on it, and click the ‘Connect’ button.
Click “Next”.

I clicked on “Configure Team Foundation Build Service”, and was taken to the following window.

 
I selected the “Replace an existing build machine”option, and replaced AX-BUILD-01.  I Clicked Next, and was taken to the following screen.

 I entered the build server AD account information (AXFTSSVC).
I then clicked “Next”, and then “Verify”.  I saw that the configuration was verified successfully:

  
I then clicked on “Configure”.  After a while the following screen appeared:-
  

I clicked Next, the Closed the wizard and closed the configuration centre.
To verify the installation, I went into Visual Studio, connected to our TFS Online instance,  and went into the Builds window.   From the “Actions” menu, I selected “Manage Build Controllers”
In the resulting dialog, I checked to ensure that there was an available Dynamics AX Build Controller:

 I clicked on the build agent, and selected Properties, and ensured that the correct computer name was shown:

  

