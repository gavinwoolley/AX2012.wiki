Overview 
---------

All of the data in AX is held in a SQL DB, there are numerous DB's on
the SQL servers. 

These are all backed up on a daily basis see Backup section.

The 3 x primary DB's for AX are : 

  Name                     Usage 
  ------------------------ -----------------------------------------------------------
  AX63\_CDS\_XXX           All Company Data and Product Configurations
  AX63\_CDS\_XXX\_model    All Code and Scripts that CH or K3 have created
  AX63\_CDS\_XXXBaseline   Contains data from MS Updates *(KB's, Service Packs etc)*

(*the XXX value represents either DEV, UAT or PROD)*

 

Recovery
--------

In order to perform a recovery on AX in the event of corruption or
disaster, we need to recover the relevant SQL DB. 

Ensure you have taken a backup of the data before you recover over the
top.

Close all connections to AX and stop the AOS service. 

Either using SQL Backup Pro or SQL Server Management Studio, recover the
required database(s) over the top or to a new instance if necessary.
 *(The DB backups live on the SQL Server E: drive for 30 x days and on
Tivoli for 1 x year) *

Once the database is back in place. We need to perform an application
Compile. Using a command similar to the following *(alter as per your
environment paths)*: 

 

***"C:\\Program Files\\Microsoft Dynamics
AX\\60\\Server\\AX63\_CDS\_DEV\\bin\\axbuild.exe" xppcompileall /s=01
/altbin="C:\\Program Files (x86)\\Microsoft Dynamics
AX\\60\\Client\\Bin" /compiler="C:\\Program Files\\Microsoft Dynamics
AX\\60\\Server\\AX63\_CDS\_DEV\\bin\\ax32serv.exe" /workers=3***

 

 

After the Compile has finished, Start the AOS service and launch the AX
client.

Go into a new Development Workspace, Click the Build menu, the go down
to Generate Full CIL and wait for that process to complete. 

 

The final step is to perform a DB Sync. Again in the Development
Workspace. Right click on the Data Dictionary and click Synchronise. 

 

Now AX should be back on the version of code and scripts from before the
issue. 

 

 
=
