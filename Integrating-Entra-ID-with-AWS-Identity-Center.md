<html>
<body>
<!--StartFragment--><html><head></head><body><h1>Entra ID as Identity Provider for AWS IAM Identity Center</h1>
<p><strong>Last Updated:</strong> February 2026</p>
<h2>Overview</h2>
<p>This guide covers the setup of Microsoft Entra ID (formerly Azure AD) as an external identity provider for AWS IAM Identity Center (successor to AWS Single Sign-On). This integration uses SAML 2.0 for authentication and SCIM for automatic user/group provisioning.</p>
<h2>Prerequisites</h2>
<ul>
<li>Microsoft Entra ID tenant with admin access</li>
<li>AWS account with IAM Identity Center enabled</li>
<li>Admin access to AWS IAM Identity Center</li>
<li>Users in Entra ID must have <strong>First Name</strong> and <strong>Last Name</strong> populated (required for SCIM provisioning)</li>
</ul>
<hr>
<h2>Phase 1: Create the Enterprise Application in Entra ID</h2>
<ol>
<li>In the Entra admin center, go to <strong>Enterprise applications → New application</strong></li>
<li>Search for <strong>AWS IAM Identity Center (successor to AWS Single Sign-On)</strong> in the gallery</li>
<li>Select the gallery app and create it. Do NOT use the non-gallery option — the gallery app has pre-configured SAML and SCIM settings.</li>
</ol>
<hr>
<h2>Phase 2: Configure AWS IAM Identity Center (External IdP)</h2>
<ol>
<li>In the AWS Console, go to <strong>IAM Identity Center → Settings → Identity source</strong></li>
<li>Click <strong>Actions → Change identity source → External identity provider</strong></li>
<li><strong>Download the AWS SAML metadata file</strong> — you will upload this to Entra ID later</li>
<li>Keep this page open — you will need the SCIM endpoint and access token in Phase 4</li>
</ol>
<hr>
<h2>Phase 3: Configure SAML Single Sign-On</h2>
<blockquote>
<p>⚠️ This must be done before SCIM provisioning.</p>
</blockquote>
<h3>In Entra ID:</h3>
<ol>
<li>In your AWS IAM Identity Center enterprise app, go to <strong>Single sign-on → SAML</strong></li>
<li>Upload the AWS SAML metadata file (downloaded in Phase 2) to configure the basic SAML settings</li>
<li><strong>Download the Federation Metadata XML</strong> from the Entra ID SAML configuration page</li>
</ol>
<h3>In AWS:</h3>
<ol>
<li>Upload the Entra ID Federation Metadata XML to the <strong>Identity provider metadata</strong> section in AWS IAM Identity Center</li>
</ol>
<hr>
<h2>Phase 4: Configure SCIM Provisioning</h2>
<h3>In AWS:</h3>
<ol>
<li>In IAM Identity Center Settings, enable <strong>Automatic provisioning</strong></li>
<li>Copy the <strong>SCIM endpoint</strong> URL</li>
<li>Click <strong>Generate access token</strong> and copy it immediately (you can only view it once)</li>
</ol>
<h3>In Entra ID:</h3>
<ol>
<li>Go to <strong>Provisioning → Connect your application</strong></li>
<li>Enter the <strong>Tenant URL</strong> (SCIM endpoint) and <strong>Secret Token</strong> (access token)</li>
<li>Click <strong>Test Connection</strong> to verify connectivity</li>
<li>Click <strong>Save</strong></li>
<li>Click <strong>Start provisioning</strong> from the top toolbar</li>
</ol>
<hr>
<h2>Phase 5: Assign Users and Groups</h2>
<ol>
<li>In the Entra ID enterprise app, go to <strong>Users and groups → Add user/group</strong></li>
<li>Select the users or groups to provision to AWS and click <strong>Assign</strong></li>
<li>Wait for provisioning cycle to complete (up to 40 minutes for initial sync)</li>
<li>Verify users appear in <strong>AWS IAM Identity Center → Users</strong></li>
</ol>
<hr>
<h2>Phase 6: Assign AWS Permissions</h2>
<ol>
<li>In AWS IAM Identity Center, create or select a <strong>Permission set</strong></li>
<li>Go to <strong>AWS accounts</strong>, select the target account(s)</li>
<li>Assign the provisioned user/group to the account with the desired permission set</li>
</ol>
<hr>
<h2>Troubleshooting</h2>

Error | Cause | Fix
-- | -- | --
"name: The attribute name is required" | User is missing First Name or Last Name in Entra ID | Edit the user in Entra ID and populate the name fields. Also verify attribute mappings: givenName → name.givenName, surname → name.familyName
"Duplicate unique attribute value for emails.value" (409 Conflict) | A user with the same email already exists in AWS IAM Identity Center | Go to AWS IAM Identity Center → Users, find and delete the duplicate user, then retry provisioning
Provisioning shows "Initial sync not run" | Provisioning has not been started yet | Click "Start provisioning" from the Provisioning page toolbar
Provisioning method shows "Manual" in AWS | Automatic provisioning not enabled on AWS side | In AWS IAM Identity Center Settings, enable automatic provisioning to get the SCIM endpoint and token


<hr>
<h2>Key Notes</h2>
<ul>
<li><strong>Order matters:</strong> Configure SAML first, then SCIM provisioning</li>
<li><strong>Always use the gallery app:</strong> "AWS IAM Identity Center (successor to AWS Single Sign-On)" has pre-configured settings</li>
<li><strong>User requirements:</strong> Every user must have First Name, Last Name, Display Name, and a unique email address</li>
<li><strong>SCIM token expiry:</strong> The access token can only be viewed once. If lost, generate a new one and update Entra ID</li>
<li><strong>Provisioning interval:</strong> Fixed at 40 minutes. Use "Provision on demand" to test individual users immediately</li>
<li><strong>Clean up duplicates:</strong> Before enabling SCIM, delete any manually created users in AWS IAM Identity Center that match Entra ID users</li>
<li><strong>Group-based access:</strong> Best practice is to assign groups (not individual users) to permission sets in AWS, and manage membership in Entra ID</li>
<li><strong>MFA:</strong> Can be enforced on the Entra ID side via Conditional Access policies</li>
</ul></body></html><!--EndFragment-->
</body>
</html>