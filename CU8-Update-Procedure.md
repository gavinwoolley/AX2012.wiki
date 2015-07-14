<span id="toc_53" class="anchor"></span>**Introduction to Updates**

To perform an update to the MS Dynamics AX system it is not as simple as
other hot-fixes, there is no next, next finish. 

The update installer itself may be very small, but this is generally a
cataloguing and download tool, which will scan through a list of 1000's
of updates to find required patches relevant to your system.

This section describes in detail how to perform a **"Cumulative
Update"** or **"Service Pack".**

 

<span id="toc_54" class="anchor"></span>**Pre-Update Steps**

<span id="toc_55" class="anchor"></span>**Single User Mode**

First thing to do before starting this procedure is to ensure that
everyone is aware of the pending update as the installation procedure
can take many hours. Ask all of the users to exit the system for the
duration of the update.

To ensure they cannot re-connect during the installation phase, we need
to put the system into** Single User Mode. **

<span id="toc_56" class="anchor"></span>**To enter single-user mode**

1.  Launch the MS Dynamics Client for the Environment you wish to
    update.

2.  **Click  System Administration** \> **Common \> Users \>** **Online
    users**.

3.  Click the **Server Instances** tab to see a list of all instances of
    the AOS that are running.

4.  Select a server instance, click **Reject new clients**, and then
    click **OK** to confirm that you want to stop the AOS from accepting
    new client sessions.

> In the **Status** column, the status changes to **Draining**. This
> status means that no users can start a new client session in the AOS
> instance. However, rejecting new clients does not end any current
> sessions.

1.  Repeat step four for all server instances that are running.

After you set the AOS instances to reject new client sessions, end all
current client sessions. Before you do, make sure that all users who
have active client sessions have finished their work.

<span id="toc_57" class="anchor"></span>**To end client sessions**

 

1.  In the **Online users** form, click the **Client Sessions** tab.

2.  Select the user sessions that you want to end (other than a single
    administrative user session), and then click **End sessions**.

3.  In the **End sessions** window, click **OK**, and then
    click **Close**.

4.  Note this may take 5 - 10 minutes to end all the connected users
    sessions. 

<span id="toc_58" class="anchor"></span>**Backup **

Before you begin take a full backup of
the **Business** and **Model** **Store Databases** using **SSMS** (SQL
Server Management Studio)

If you have the facility in your HyperVisor, also take a snapshot of the
virtual machines (NOT THE SQL DB) hosting AX before carrying out the
update procedure. 

** **

<span id="toc_59" class="anchor"></span>**Prerequisites **

Most updates have some sort of prerequisites, carefully read through the
documentation to find out if you are required to make and changes prior
to installing the patch. 

<span id="toc_60" class="anchor"></span>**CU8 Prerequisistes**

For the installation of CU8 to be successful the required components are
as follows :

 

  **Required Pre Requisite Component**                       
  -------------------------------------------- ----------------------------------------------------------------------------------------------------
  **SQL CLR Types 2012**                       
  **Report Viewer 2012**                      
  **AX 2012 RTM **                             
  **Visual Studio Pro 2013 with Update 4**     
  **AX 2012 R3 CU8 Update Installer**         
  **Visual Studio Team Explorer 2012 Addin**  

 

-   Firstly install **SQL CLR Types**  (This
    needs installing onto all servers except the SQL Server, as this
    already has a higher version). (This should only take a couple of
    seconds) 

<!-- -->

-   Then install **Report Viewer 2012**  (This
    only needs installing onto all servers). This should only take a
    couple of seconds as it will quickly update the current version to
    the 2012 runtime.

<!-- -->

-   **Visual Studio 2010 Tools **for AX 2012 has been depreciated and
    now requires **Visual Studio 2013 Professional or Higher Tools**.
    This component only runs on the RDS Server(s), as this is where the
    Development happens. 

<!-- -->

-   On the RDS Server(s), Run as **Admin** the
    original **setup.exe **from the **AX 2012 RTM ISO **   Click on **Install MS Dynamics
    AX. **Click **Next**, then** Remove Components. **Under **Developer
    Tools** mark** Visual Studio Tools.**Click on **Remove **and wait
    for this process to complete. (*This may take 5-10 minutes*)

<!-- -->

-   Now that you have removed the previous version of **AX Visual Studio
    Tools**, we need to update the **Visual Studio
    Installation **to** 2013 Update 4 (This requires at least 6GB of
    available space). ** run the
    "**vs\_professional.exe" **as** Admin. **It will prompt you for some
    additional components, only select **"MS SQL Server Data
    Tools"** and **"MS Office Developer Tools"** ** **and then install
    the product.* (This may take 30 minutes or longer)*

<!-- -->

-   On the AOS Server you are performing the upgrade from ensure you
    either have **Visual Studio Team Explorer 2012** from above
    location, or the **Full Visual Studio 2013 with Update 4**. *(This
    is needed for the automatic Code merge, so wherever you perform the
    code upgrade, this component is required)*

 

<span id="toc_61" class="anchor"></span>**Update Installer**

The actual update installer provided by MS to update Dynamics AX is a
package downloader which requires you to login to Microsoft Lifecycle
Services in order to download any of the updates. Once you have done
this once in the DEV environment you will have created
an **.axupdate** package which can be used to update any other MS
Dynamics AX environment, Desktop DEV, UAT or PROD.

-   For the first server you are going to be updating , run the** Update
    Installer **** **on one of the **AOS
    Servers**. Press Next. Accept the terms. Then choose **"Download and
    Install Updates". **This will cause a browser window to open
    requesting that you sign into** MS Lifecycle Services. **Sign in and
    select the update you want to install, i.e** "Cumulative Update
    8". **It will then take you back to the package installer and give
    you the option of either **Binary **or **Application Updates. Select
    Both. Press Next. **It will briefly download a couple of components,
    then ask you to select which **Model Store** you want to update. It
    will default to the configured model store for your environment.
    Press Next. 

<!-- -->

-   The next phase is to** Select Application Updates,** by default it
    shows you every single update ever.  You need to filter these out to
    the relevant ones we require. From the **Region/Country **select
    only** Global Functionality**, **United Kingdom** and**United
    States. **From **Fix Type**, **Module** and **License
    Code **leave **All** selected. Press** Next** and it will do a
    quick **Conflict Detection.**

<!-- -->

-   If conflicts are detected it will present you with the **Review
    Conflicts** screen.

<!-- -->

-   Before launching the** Impact Analysis Wizard **take the system out
    of **Single User Mode, **as the wizard calls upon the AX client and
    needs to be able to login to perform the analysis. 

<!-- -->

-   Click on** Impact Analysis Wizard, **firstly it will ask you to
    choose a **Client Configuration, **leave on default **"Original
    Installed". **Next select the **model store for impact analysis**,
    again the default one should be your current** Model Store.**

<!-- -->

-   On the **Select baseline model store page,** choose the **Default
    Baseline Model** store. *(The contents of the Baseline Model Store
    will be deleted in order to perform the analysis)(This can be a very
    lengthy operation, took me 3 hours to run)*

<!-- -->

-   The **Results **page will be displayed next, this lists objects that
    are affected and the number of** cross-references**. Click **Open
    the impact analysis results log file **to view the results. The
    results are an XML file showing you the **Object Name**, **Path,
    Associated Model **and which** Layer** it exists on. The main
    indication whether it will cause a problem or not is the **XREF
    count**. If this **equals 0 **there are no conflicts in the code and
    it is safe for you to continue. If you an encounter a **XREF
    count=1** then you will need to speak to one of the AX developers
     who will assist you in moving the conflicting code into a separate
    project, allowing you to continue the update and work on the code
    conflicts at a later stage. *(Example below)*

 

  ----------------------------------------------------------------------------------------------------------------------------------------------------
     

  - \<impactanalysis\_summary impacts="14"\>

  - \<object name="generatePostalAddressGlobal" path="\\Classes\\DMFLogisticsAddressHelper\\generatePostalAddressGlobal" model="Syp - Model Files"\>

  - \<layers\>

    \<layer name="sys" /\>

    \<layer name="usr" /\>

    \</layers\>

    \<xref count="0" /\>

    \</object\>
  ----------------------------------------------------------------------------------------------------------------------------------------------------
  ----------------------------------------------------------------------------------------------------------------------------------------------------

 

-   Once you are happy that there are either no code conflicts or you
    have moved the conflicting code into a separate project to evaluate
    at a later stage, you can carry on and press Next to continue the
    installation to the **Review Updates **stage. 

<!-- -->

-   Click on each component one by one and in the right hand pane, it
    will show you if there any other pre-requisites required. If there
    are, exit the installer and install the required components. Then
    relaunch the installer pointing it at the axupdate file you just
    created. Step through until you get back to the **Review
    Updates **stage and confirm that there are no other pre-reqs
    required. 

<!-- -->

-   Then press **Next** again to be presented with the option to save a
    copy of the updates you have just catalogued. Save a copy of the
    updates as an .**axupdate **file, this can be then used later to
    speed up the installation process on the other servers. *(This may
    take a while as there is a couple of GB of updates)*

<!-- -->

-   Once you have saved a copy of the updates, put a check in the
    box **"Install selected updates on this computer". **Before
    pressing **Next **ensure you have put the system back into **Single
    User Mode **and you have flushed out any users who may be in.  Then
    on the **Review Components** phase, arrow down through each update
    type and if there are remaining **Pre-Requisites** they will be
    highlighted in the right hand pane. Install them if there are any,
    if not continue the update process. Press Next to install the
    update. Once the update has installed, review the log files, if all
    ok carry on to the next step.

<span id="toc_62" class="anchor"></span>**Post Update Steps**

-   Stop **AOS Service** if running. 

-   Open **Microsoft Dynamics AX 2012 Management Shell** from the Start
    Menu, run the command ***Initialize-AXModelStore * ***(This command
    reinitializes the default model store)*

<!-- -->

-   **Restart the AOS Service ***(This may take some time as it is
    installing various components in the background)*

-   If your are performing the update to an **Enterprise Portal
    Server** perform an **IISRESET**

<span id="toc_63" class="anchor"></span>**Software Update Checklist**

-   Start the** AX client **on the **AOS server, **when it launches you
    will be presented with a windows informing you that **The model
    store has been modified. **Choose Option 1 **(Start the software
    update checklist) **it will do a quick compile on the new **Update
    Checklist **and then present you with it.

1.  Upgrade Preparation

    1.  Restart the **AOS Service** again, and then launch the **AX
        Client**. Go to **System Administration, Setup,
        Checklists,Software Update Checklist **to re-launch the
        checklist.

2.  Code Upgrade

    1.  **Compile Application**, quit AX client software, stop the** AOS
        Service, **open an elevated command prompt and run the
        following** **command changing from** DEV,
        UAT** or **PROD** paths depending on where you are.

*C:\\Program Files\\Microsoft Dynamics
AX\\60\\Server\\**AX63\_CDS\_DEV**\\bin\\axbuild.exe  xppcompileall
 /s=01 /altbin="C:\\Program Files (x86)\\Microsoft Dynamics
AX\\60\\Client\\Bin" /compiler="C:\\Program Files\\Microsoft Dynamics
AX\\60\\Server\\**AX63\_CDS\_DEV**\\bin\\ax32serv.exe" /workers=4  *

*(The workers value is calculated by the number of CPU cores you have.
i.e 2xCPU Core = 3 x workers. 4xCPU Core = 6 x workers. 1 1//2 threads
per CPU Core) *

1.  Check the compile logs from the following location :* "C:\\Program
    Files\\Microsoft Dynamics AX\\60\\Server\\**AX63\_CDS\_DEV**\\Log"*

2.  Start AOS Service, launch the AX client. 

3.  Go back to the **Software Update Checklist**, and start the section
    titled ***"Detect Code Upgrade Conflicts" **(This option creates an
    upgrade project that contains any conflicting models elements) (Get
    a Developer to resolve any conflicts found) *

4.  Again go back to the **Software Update Checklist**, and now start
    the section titled ***"Merge Code Automatically"***

5.  Once the Code Merge has completed, you need to Compile into*** .NET
    CIL ***by running the following command from and elevated command
    prompt **"C:\\Program Files (x86)\\Microsoft Dynamics
    AX\\6.0\\Client\\Bin\\AX32.exe" -startupCmd=compileil"**

6.  Check Compile logs : **"C:\\Program Files\\Microsoft Dynamics
    AX\\60\\Server\\AX63\_CDS\_UAT\\bin\\XppIL\\Dynamics.Ax.Application.dll.log"**

7.  Restart all AOS instances

8.  Launch AX Client, go back to **Software Update
    Checklist, **Run **Detect Upgrade Scripts. **

9.  Run **Presynchronise**, if this fails. Ensure your batch server is
    in the group **DataUpdate. **Check **Batch Jobs **status to ensure
    job completes successfully. 

10. Next 

11. If there are any remaining items on the **Software Update
    Checklist **get a developer to complete these items. 

<span id="toc_64" class="anchor"></span>**Validate the Update**

1.  Check the Install Log for any errors during installation
    : ***"C:\\ProgramData\\Microsoft\\Dynamics AX\\Dynamics AX Setup
    Logs" ***

2.  Test the Dynamics AX system functionality, ensure that the change
    has not affected other areas of the system

3.  If you encounter any errors with the Binary installer you will have
    to request that K3 revert the machine from a snapshot. 

4.  If you encounter any errors on the Code portion of the update. You
    would have to perform a DB restore using the AX Recovery Process
    outlined below. 

<span id="toc_65" class="anchor"></span>**Update Remaining Servers**

Now that the AOS Server, DB and Client have been updated we need to get
the remaining servers updated (Report Server, Enterprise Portal and
Batch Server).

Install all the Pre-requisites on each other server, followed by the
AXUPDATE you downloaded previously. 

<span id="toc_66" class="anchor"></span>**Enterprise Portal Update
Procedure**

Run the AXUPDATE utility and point it to the downloaded update package
you previously created.

Run the Enterprise Portal update utility, AXUpdatePortal.exe, on all
Enterprise Portal web servers. The

utility deploys web-related items from the Application Object Tree (AOT)
to all Enterprise Portal sites on a

web server. 

 

-   Open an elevated command prompt.

-   cd C:\\Program Files\\Microsoft Dynamics AX\\60\\Setup

-   AxUpdatePortal -updateWebSites -iisreset -verbose \>
    "C:\\EPUpdate.log"

-   Check the Log file created. 

 

<span id="toc_67" class="anchor"></span>**Initialize Role Center
profiles**

You must complete this procedure from a computer that is running a
Microsoft Dynamics AX client.

1\. Open the Initialize user profiles form. Click Organizational
administration \> Setup \> Role center \>

Initialize role center profiles.

2\. Select the profiles that your organization uses, and then click OK.

3\. When you are asked whether you want to overwrite a profile record,
click No to all.

4\. When you are asked whether you want to overwrite a cue, click No to
all.

5\. When you are asked whether you want to overwrite a quick link, click
No to all.

6\. When you are asked whether you want to overwrite a time period, click
No to all

 

<span id="toc_68" class="anchor"></span>**Reports Server Update
Procedure**

Because the Code upgrade has already been performed, any changes to
actual reports would have done in the Code upgrade. Now it is just the
Binaries that require updating on the Report Server. 

Install the Pre-requisites as above, then run the AXUPDATE utility and
point it to the downloaded update package you previously created.

Once you have installed the Binaries successfully, you need to re-deploy
all the reports again. 

1.  In AX, go to System administration, Setup, Business intelligence,
    Reporting Services, Report servers form.

2.  Clicked on ‘Create report folder’ option in above form.

3.  Using AX 2012 Management Shell run this command to get all SSRS
    reports deployed: ***Publish-AXReport -Reportname \****

4.  You can check the reports exist and work by browsing to the
    following address : http://ax-dev-rs-01/Reports/