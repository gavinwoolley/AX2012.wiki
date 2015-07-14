`
	Connect via SSMS to Analysis Services.&nbsp;</p>
<p>
	Excert from the following article :&nbsp;https://technet.microsoft.com/en-us/library/aa570082.aspx</p>
<div class="introduction" style="color: rgb(42, 42, 42); font-family: 'Segoe UI', 'Lucida Grande', Verdana, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 17.5499992370605px">
	<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
		Security for analysis cubes is set up independently from security for Microsoft Dynamics AX. To grant users access to cubes, you must assign the users to database roles in Microsoft SQL Server Analysis Services.</p>
	<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
		When you deploy the cubes that are included with Microsoft Dynamics AX, default roles are created in the database where you deploy the cubes. The following procedures explain how you can assign users to these default roles.</p>
	<div class="alert">
		<table style="border-collapse: separate; margin-bottom: 20px; margin-top: 20px; padding: 0px; border-right-style: none; border-bottom-style: none; border-top-color: rgb(187, 187, 187); border-left-color: rgb(187, 187, 187); border-spacing: 0px">
			<tbody>
				<tr>
					<th align="left" style="padding: 10px 8px; color: rgb(99, 99, 99); border-top-style: none; border-left-style: none; border-right-color: rgb(187, 187, 187); border-bottom-color: rgb(187, 187, 187); background-color: rgb(237, 237, 237)">
						<img alt="Important" class="cl_IC46226" id="alert_caution" src="https://i-technet.sec.s-msft.com/areas/global/content/clear.gif" style="border: 0px; overflow: hidden; padding-right: 5px" title="Important" /><strong>Important</strong></th>
				</tr>
				<tr>
					<td style="padding: 10px 8px; vertical-align: top; border-top-style: none; border-left-style: none; border-right-color: rgb(187, 187, 187); border-bottom-color: rgb(187, 187, 187)">
						<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
							Keep the following information in mind when assigning users to roles in Analysis Services:</p>
						<ul>
							<li>
								<p style="margin-bottom: 0px; line-height: 18px">
									Role members have permission to view all data in the cubes that the role has access to. For example, if you assign a user to the&nbsp;<strong>Project supervisor</strong>&nbsp;role, that user will have access to all data in the Project accounting cube.</p>
							</li>
							<li>
								<p style="margin-bottom: 0px; line-height: 18px">
									The default roles that are created in Analysis Services are not synchronized with the security roles in Microsoft Dynamics AX. For example, if you modify the permissions of the&nbsp;<span class="label" style="font-weight: 700">Accountant</span>&nbsp;role in Microsoft Dynamics AX, it does not affect the&nbsp;<span class="label" style="font-weight: 700">Accountant</span>&nbsp;role in Analysis Services.</p>
							</li>
						</ul>
					</td>
				</tr>
			</tbody>
		</table>
	</div>
</div>
<div style="color: rgb(42, 42, 42); font-family: 'Segoe UI', 'Lucida Grande', Verdana, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 17.5499992370605px">
	<h2 class="LW_CollapsibleArea_TitleDiv" style="font-size: 13px; font-weight: normal; margin: 9px 0px 19px; padding: 0px">
		<a class="LW_CollapsibleArea_TitleAhref" style="outline: none; color: rgb(0, 0, 0)" title="Click to collapse. Double-click to collapse all."><span class="LW_CollapsibleArea_Title" style="display: block; color: rgb(42, 42, 42); font-size: 1.692em">Assign users to a database role</span></a></h2>
	<div class="LW_CollapsibleArea_HrDiv" style="padding-top: 0px">
		&nbsp;</div>
	<div class="sectionblock" style="padding-left: 15px; padding-bottom: 20px">
		<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
			Complete the following procedure to assign users to a database role.</p>
		<ol>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					In SQL Server Management Studio, connect to your Analysis Services instance.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					In the tree view, expand the&nbsp;<span class="label" style="font-weight: 700">Databases</span>&nbsp;&gt;&nbsp;<span class="label" style="font-weight: 700">[Database Name]</span>&nbsp;&gt;&nbsp;<span class="label" style="font-weight: 700">Roles</span>&nbsp;node.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					Right-click the appropriate role, and then click&nbsp;<span class="label" style="font-weight: 700">Properties</span>. The&nbsp;<span class="label" style="font-weight: 700">Edit Role &ndash; [Role Name]</span>&nbsp;form is displayed.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					In the&nbsp;<span class="label" style="font-weight: 700">Select a page</span>&nbsp;area, click&nbsp;<span class="label" style="font-weight: 700">Membership</span>.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					Click&nbsp;<span class="label" style="font-weight: 700">Add</span>. The&nbsp;<span class="label" style="font-weight: 700">Select Users or Groups</span>&nbsp;form is displayed.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					Add the appropriate Active Directory users or user groups to this role.</p>
				<ul>
					<li>
						<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
							To add an Active Directory user to the role, enter the user&rsquo;s name in the following format: [DomainName]\[UserName]. Click&nbsp;<span class="label" style="font-weight: 700">OK</span>.</p>
					</li>
					<li>
						<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
							To add an Active Directory group to the role, complete the following steps:</p>
						<ol style="list-style-type: lower-alpha">
							<li>
								<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
									Click&nbsp;<span class="label" style="font-weight: 700">Object Types</span>.</p>
							</li>
							<li>
								<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
									In the&nbsp;<span class="label" style="font-weight: 700">Object Types</span>&nbsp;form, select the&nbsp;<span class="label" style="font-weight: 700">Groups</span>&nbsp;check box. Click&nbsp;<span class="label" style="font-weight: 700">OK</span>.</p>
							</li>
							<li>
								<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
									The&nbsp;<span class="label" style="font-weight: 700">Select Users or Groups</span>&nbsp;form is redisplayed. Enter the name of the user group in the following format: [DomainName]\[UserGroupName]. Click&nbsp;<span class="label" style="font-weight: 700">OK</span>.</p>
							</li>
						</ol>
					</li>
				</ul>
				<div class="alert">
					<table style="border-collapse: separate; margin-bottom: 20px; margin-top: 20px; padding: 0px; border-right-style: none; border-bottom-style: none; border-top-color: rgb(187, 187, 187); border-left-color: rgb(187, 187, 187); border-spacing: 0px">
						<tbody>
							<tr>
								<th align="left" style="padding: 10px 8px; color: rgb(99, 99, 99); border-top-style: none; border-left-style: none; border-right-color: rgb(187, 187, 187); border-bottom-color: rgb(187, 187, 187); background-color: rgb(237, 237, 237)">
									<img alt="Note" class="cl_IC101471" id="alert_note" src="https://i-technet.sec.s-msft.com/areas/global/content/clear.gif" style="border: 0px; overflow: hidden; padding-right: 5px" title="Note" /><strong>Note</strong></th>
							</tr>
							<tr>
								<td style="padding: 10px 8px; vertical-align: top; border-top-style: none; border-left-style: none; border-right-color: rgb(187, 187, 187); border-bottom-color: rgb(187, 187, 187)">
									<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
										Analysis Services supports Windows authentication only. Users who do not have Active Directory accounts will not be able to access cube data. This means that users who access Enterprise Portal for Microsoft Dynamics AX using claims-based authentication will not be able to view cube data in reports and web parts.</p>
									<p style="margin-bottom: 0px; line-height: 18px">
										If you configure Enterprise Portal to use claims-based authentication, you should remove the reports and web parts that were designed to display cube data. For more information about using claims-based authentication with Enterprise Portal, see&nbsp;<a href="https://technet.microsoft.com/en-us/library/jj860379.aspx" rel="nofollow" style="color: rgb(0, 102, 221)" target="_blank">Flexible Authentication in Microsoft Dynamics AX 2012</a>.</p>
								</td>
							</tr>
						</tbody>
					</table>
				</div>
			</li>
		</ol>
	</div>
</div>
<div style="color: rgb(42, 42, 42); font-family: 'Segoe UI', 'Lucida Grande', Verdana, Arial, Helvetica, sans-serif; font-size: 13px; line-height: 17.5499992370605px">
	<h2 class="LW_CollapsibleArea_TitleDiv" style="font-size: 13px; font-weight: normal; margin: 9px 0px 19px; padding: 0px">
		<a class="LW_CollapsibleArea_TitleAhref" style="outline: none; color: rgb(0, 0, 0)" title="Click to collapse. Double-click to collapse all."><span class="LW_CollapsibleArea_Title" style="display: block; color: rgb(42, 42, 42); font-size: 1.692em">Specify which cubes a database role has access to</span></a></h2>
	<div class="LW_CollapsibleArea_HrDiv" style="padding-top: 0px">
		&nbsp;</div>
	<div class="sectionblock" style="padding-left: 15px; padding-bottom: 20px">
		<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
			Complete the following procedure to specify which cubes a database role has access to. To see a list of the cubes each role has access to by default, see&nbsp;<a href="https://technet.microsoft.com/en-us/library/hh404117.aspx" rel="nofollow" style="color: rgb(0, 102, 221)" target="_blank">Default Analysis Services roles</a>.</p>
		<ol>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					In SQL Server Management Studio, connect to your Analysis Services instance.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					In the tree view, expand the&nbsp;<span class="label" style="font-weight: 700">Databases</span>&nbsp;&gt;&nbsp;<span class="label" style="font-weight: 700">[Database Name]</span>&nbsp;&gt;&nbsp;<span class="label" style="font-weight: 700">Roles</span>&nbsp;node.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					Right-click the appropriate role, and then click&nbsp;<span class="label" style="font-weight: 700">Properties</span>. The&nbsp;<span class="label" style="font-weight: 700">Edit Role &ndash; [Role Name]</span>&nbsp;form```` is displayed.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					In the&nbsp;<span class="label" style="font-weight: 700">Select a page</span>&nbsp;area, click&nbsp;<span class="label" style="font-weight: 700">Cubes</span>. A list of the cubes that are contained in the database is displayed.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					In the&nbsp;<span class="label" style="font-weight: 700">Access</span>&nbsp;column, specify the type of access that you want the selected role to have for each cube. You can select&nbsp;<span class="label" style="font-weight: 700">None</span>,&nbsp;<span class="label" style="font-weight: 700">Read</span>, or&nbsp;<span class="label" style="font-weight: 700">Read/Write</span>.</p>
			</li>
			<li>
				<p style="margin-bottom: 0px; padding-bottom: 15px; line-height: 18px">
					Click&nbsp;<span class="label" style="font-weight: 700">OK</span>.</p>
			</li>
		</ol>
	</div>
</div>
<p>
	&nbsp;</p>
`