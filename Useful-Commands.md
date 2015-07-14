Useful Commands
===============

 

### Compile AX (with 3 x worker threads)

* "C:\\Program Files\\Microsoft Dynamics
AX\\60\\Server\\AX63\_CDS\_UAT\\bin\\axbuild.exe"  xppcompileall  /s=01
/altbin="C:\\Program Files (x86)\\Microsoft Dynamics
AX\\60\\Client\\Bin" /compiler="C:\\Program Files\\Microsoft Dynamics
AX\\60\\Server\\AX63\_CDS\_UAT\\bin\\ax32serv.exe" /workers=3  *

 

### Compile into CIL

*"C:\\Program Files (x86)\\Microsoft Dynamics
AX\\60\\Client\\Bin\\AX32.exe" -startupCmd=compileil*

 

### Synchronise DB

*C:\\Program Files (x86)\\Microsoft Dynamics
AX\\60\\Client\\Bin\\AX32.exe" -startupCmd=Synchronize*

 

###  Query AOS for Models

*get-axmodel*

 

### Query DB for Models

*AxUtil list /db:MicrosoftDynamicsAX\_model /s:LocalHost\\AXDEV*

 

 

### Export Model Store

*Export-AXModelStore -File C:\\Source\\AA\_DEV.axmodelstore *

 

### Import Model Store

*Import-AXModelStore -File D:\\ModelStoreTemp\\AA\_DEV.axmodelstore *

 

### Create Temporary Model Store

*1. Open SQL Server Management Studio*

*2. Connect to the SQL Server instance where AX database resides*

*3. Expand to Databases \> [AxDatabaseName] \> Security \> Schemas*

*4. Right click \> New schema*

*5. Type in the temporary schema name (Eg. TempSchema) and select the
schema owner and click "OK"*

 

### Initialize Temporary Model Store

*Initialize-AXModelStore -AOSAccount "CONNECT\\AXAOSACC" -SchemaName
TempSchema -Server AX-UAT-SQL-01\\SQL\_AX\_DEV1 -Database
AX63\_CDS\_DEV\_Model*

 

### Import into Temporary Model Store Schema

*Import-AXModelStore -Server AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database
AX63\_CDS\_UAT\_Model -File C:\\Source\\K3\_DEV.axmodelstore
 -SchemaName TempSchema -Verbose*

###  

Apply TempSchema to AOS and Backup Current Schema

 

*Import-AXModelStore -Server AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database
AX63\_CDS\_UAT\_Model -Apply:TempSchema -BackupSchema:BackupSchema -Verbose*

### Update Reports on Report Server (Must be ran from Report Server Management Shell)

*Publish-AXReport -Reportname \**

 

### Cleanup the Temp Schema's. 

 

*    Initialize-AXModelStore -Server
AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database AX63\_CDS\_UAT\_Model -Drop
TempSchema*

*    Initialize-AXModelStore -Server
AX-UAT-SQL-01\\SQL\_AX\_UAT1 -Database AX63\_CDS\_UAT\_Model -Drop
BackupSchema*

 

### Common Parameters 

All these cmdlet's supports the common parameters: Verbose, Debug,
ErrorAction, ErrorVariable, OutBuffer, OutVariable, WarningAction, and
WarningVariable.
