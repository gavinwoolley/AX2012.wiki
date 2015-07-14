<span id="toc_1" class="anchor"><span id="_Toc407095462" class="anchor"></span></span>Deployment Process
========================================================================================================

                The deployment process roughly follows the flowchart for
the "Target Environment" on page 5 of the following slides:-

<http://www.slideshare.net/prathamesh_mjoshi/deploying-customizations-across-microsoft-dynamics-ax-2012-environments-ax2012>

Note that we use the "Model Store" method of deployment.

<span id="toc_2" class="anchor"><span id="_Toc407095463" class="anchor"></span></span>Requirements
==================================================================================================

 

Please note that the host performing the deployment requires the
following components:-

•         Powershell

•         AX client (for database synchronisation)

•         AX Management powershell
module                                                    

These are checked for during start-up and a message will be displayed if
they are not found.

               

 

<span id="toc_3" class="anchor"><span id="_Toc407095464" class="anchor"></span></span>Deployment Steps
======================================================================================================

 

The following steps make up the deployment of a given version of the AX
model.

1.       Download build from TFS Online

2.       Extract drop file archive

3.       Unarchive the model store.

4.       Run deployment script

 

 

 

<span id="toc_4" class="anchor"><span id="_Toc407095465" class="anchor"></span></span>Downloading the build
===========================================================================================================

The build artefacts for all builds are kept on TFS online.  To download
these, use the following steps:-

•         Go into TFS online, and go into the CDSL-Developments project.

•         Click on the BUILD tab.

•         Alter to the "Date" filter (top right) to show all builds.

•         Double-click on the version number of the build you wish to
deploy.

•         Click on the "Download drop as zip", and the build artefacts
will be downloaded as a zip file.

 

<span id="toc_5" class="anchor"><span id="_Toc407095466" class="anchor"></span></span>Extracting the model store
================================================================================================================

Due to the large size of the model store, it is kept as a zip file to
reduce the time spent uploading it.

Before we can deploy it, we need to extract it and move it into the same
directory as the deploy script.

 

<span id="toc_6" class="anchor"><span id="_Toc407095467" class="anchor"></span></span>Running the deployment script
===================================================================================================================

The deployment script is included in the build artefacts and is runnable
from there.

It takes the following parameters

  Parameter name   Description
  ---------------- -----------------------------------------------------
  Target           The name of the environment to deploy to
  RunHeadless      Run the deployment in "headless" or automated mode.

 

The following are recognised targets, and they are case-insensitive:

  Target name   Description
  ------------- ------------------------------------------
  Local         The local machine (for testing purposes)
  Dev           The K3 dev platform
  UAT           The K3 uat platform
  Live          The K3 live platform

 

The script contains all the necessary configuration required for this to
work properly.

NOTE:  When running in headless mode automatically performs all
automatable steps, and all manual steps will not be performed.

Example command line

.\\deploy.ps1 -Target local

During deployment, you will be prompted to run a variety of manual
steps.  These are documented below.

 

 

 

<span id="toc_7" class="anchor"><span id="_Toc407095468" class="anchor"></span></span>Manual deployment steps
-------------------------------------------------------------------------------------------------------------

### <span id="toc_8" class="anchor"><span id="_Toc407095469" class="anchor"></span></span>Rejecting new connections to AOS instances

 

Open up the AX client, and go to System Administration -\> Online users:

Select the "Server Instances" tab, select all instances and click on the
"Reject New clients" button.

 

### <span id="toc_9" class="anchor"><span id="_Toc407095470" class="anchor"></span></span>Republishing Cubes

 

NOTE: This step only needs to be performed if the SQL cubes changed in
the release.

Open the AX client, and go to the development workspace.

Go to Tools -\> Business Intelligence (BI) tools -\> SQL Server Analysis
Services project wizard

 Click Next

 Select the Deploy option, and click on next.\
Select the changed/created project to update and click next.

You will be shown deployment options. These can be accepted, so click
next.  

### <span id="toc_10" class="anchor"><span id="_Toc407095471" class="anchor"></span></span>Creating Role centres

NOTE: This step only needs performing if Role Centres have been changed
in the release.

Role centres are moved as part of the metadata, but still need to be
created as data in AX2012.

 Open the AX client, go to System Administration -\> Profiles

 Click File -\> New or press the “New” button, and enter the Profile ID
and a description.

Select the Role centre from the drop down menu.

Click "Add", and in the resulting dialog, select the User ID and click
OK.

 

 

### <span id="toc_11" class="anchor"><span id="_Toc407095472" class="anchor"></span></span>Accepting new connections to AOS instances

 

Open up the AX client, and go to System Administration -\> Online users:

Follow the instructions for ‘Rejecting new connections to AOS
instances’, but instead of clicking ‘Reject new connections’ as the last
step, click on ‘Accept new connections’.

 

### <span id="toc_12" class="anchor"><span id="_Toc407095473" class="anchor"></span></span>Creating new AIF endpoints

 

NOTE: This step only needs to be performed if new AIF endpoints are
created or removed in the release.

Follow the creation guides for each endpoint.
