Problems and Fixes
==================

This article is for any common problems and fixes within the AX
environment that we come across. 

AX Client wont launch
=====================

 

If you experience a problem where the AX client (AX32.exe) wont launch.
Or launches, presents you with the splash screen then disappears. We
have found this to be a problem with the Cache files that the AX client
creates as it is being ran. \
To resolve this issue, it is as simple as deleting the cache files and
then relaunch the client.\
The cache files are \*.AUC and \*.KTI files, and these reside within the
users profile. i.e **C:\\Users\\USERNAME\\AppData\\Local or Roaming.**

The current fix for this is as follows.  I have written a batch file
that deletes these Cache files. 

  --------------------------------------------------------------------------------------
  @echo off\
  color 30\
  del "%USERPROFILE%\\AppData\\Local\\ax\*.kti"\
  del "%USERPROFILE%\\AppData\\Local\\ax\*.auc"\
  del "%USERPROFILE%\\AppData\\Roaming\\ax\*.auc"\
  del "%USERPROFILE%\\AppData\\Roaming\\ax\*.kti"\
  del "\\\\ax-fap-01\\profiles\$\\%username%.CONNECT.V2\\AppData\\Roaming\\ax\*.auc"\
  del "\\\\ax-fap-01\\profiles\$\\%username%.CONNECT.V2\\AppData\\Roaming\\ax\*.kti"\
  cls\
  \
  \
  Echo AX Client Cache Now Purged - Relaunch AX Client and Try Again\
  Echo.\
  Echo If problems still persist launching the AX Client - Please Contact CDS Support\
  echo.\
  pause
  --------------------------------------------------------------------------------------
  --------------------------------------------------------------------------------------

 

To launch the batch file which will clear the AX Client Cache. Look in
your Start Menu in the same place you find the other Remote Applications
published by the RDS servers. You will see an additional icon
entitled **AX UAT/DEV/PROD - CleanAXCache. **
