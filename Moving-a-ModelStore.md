Move a ModelStore
=================

The suggested method for deploying Dynamics AX2012 code into production
environment (Eg. Go live) is to import the model store. This is the
fastest and cleanest way to handle a Code Change.

There’re two ways to import model store:

1\. Using PowerShell

2\. Using AXUtil.exe

 

The rest of the article below will use PowerShell as the AXUtil will be
obsolete in future version of Dynamics AX. *(Although the PowerShell
cmdlet actually calls upon AXUtil.exe) *

 

 

The steps:
----------

#### Export model store from your source (Eg. UAT environment)

- Export model store

  

#### Import model store to destination (Eg. Production environment)

- Create a temporary schema

- Import model store to temporary schema

- Apply the model store

 

 

Start Dynamics **AX PowerShell **from here: All Programs \>
Administrative Tools \> Microsoft Dynamics AX Management Shell

 

Export model store
------------------

Export model store is quite straight forward.

*Syntax: Export-AXModelStore -File \<filename\> -Details*

 

**eg. Export-AXModelStore -File
C:\\Source\\AA\_DEV.axmodelstore -Details**

 

 

What happen behind the scene?

The **Export-AXModelStore **connect to SQL server and access the AX
database, then select and save the data into file (with the file name
you specified in the command).

 

It gets the database name from AX server (AOS) configuration.

 

 

Import model store
------------------

 

Create a temporary schema

Create a temporary schema in AX database to be used on next step during
import model store.

 

**Steps:**

 

1\. Run the following command to create and initialize a new TempSchema
in your chosen model store DB.

***Initialize-AXModelStore -AOSAccount "CONNECT\\AXAOSACC" -SchemaName
TempSchema -Server AX-UAT-SQL-01\\SQL\_AX\_DEV1 -Database
AX63\_CDS\_DEV\_Model***

 

 

 

 

**Import model store to temporary schema**

Syntax: Import-AXModelStore -File \<filename\> -SchemaName 

***Eg. Import-AXModelStore -Server
AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database
AX63\_CDS\_UAT\_Model -File C:\\Source\\K3\_DEV.axmodelstore  -SchemaName
TempSchema -Verbose***

 

What happen behind the scene?

The Import-AXModelStore read the \*.axmodelstore file and do bulk
insert.

It uses .NET SqlBulkCopy class and through TDS (Tabular Data Stream)
pushing the data into AX model store tables.

 

If during this process you come across ID Conflicts you may require a
Developer to resolve these. (Or reference the Conflict Resolution Guide)

 

 

Once it has been confirmed that the ID Conflicts have been resolved, you
should be safe to Import the ModelStore and apply it. 

If you had no conflicts, you can carry on with the next section. 

 

 

-   To Import the ModelStore into TempSchema. 

***Import-AXModelStore -Server AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database
AX63\_CDS\_UAT\_Model -File C:\\Source\\K3\_DEV.axmodelstore  -SchemaName
TempSchema -Verbose***

 

-   If the above is successful you can now apply it. Ensure all users
    are out of the system. 

**Stop AOS Service **on all AOS and Batch Servers. 

 

-   Purge Contents of XppIL directory.  

***(Delete all the loose files, not folders in this Dir. C:\\Program
Files\\Microsoft Dynamics AX\\60\\Server\\AX63\_CDS\_DEV\\bin\\XppIL)***

-   Apply TempSchema to AOS and Backup Current Schema

***Import-AXModelStore -Server AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database
AX63\_CDS\_UAT\_Model -Apply:TempSchema -BackupSchema:BackupSchema -Verbose***

**Start AOS Service **on all AOS and Batch Servers.

-   Perform DB Sync using following command. 

***"C:\\Program Files (x86)\\Microsoft Dynamics
AX\\60\\Client\\Bin\\AX32.exe" -startupCmd=Synchronize***

 

 

If the client works. Great. If not you can apply the BackupSchema. 

Stop AOS's. Run Import-AXModelStore changing apply to your BackupSchema.
Start AOS's. Perform DB sync.


If it worked as expected. Just cleanup the Temp Schema's. 


***    Initialize-AXModelStore -Server
AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database
AX63\_CDS\_UAT\_Model -Drop TempSchema***

***    Initialize-AXModelStore ***-***Server
AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database
AX63\_CDS\_UAT\_Model -Drop BackupSchema***



***That should be it. If any errors or warnings come up. You may need
assistance from an AX Developer***.
