<html>
<body>
<!--StartFragment--><html><head></head><body><h1>AWS IAM Identity Center - CloudFormation Deployment Guide</h1>
<h2>Overview</h2>
<p>This solution deploys AWS IAM Identity Center (formerly AWS SSO) resources across three CloudFormation stacks, designed to be deployed in order:</p>

Stack | Template | Description
-- | -- | --
1 | 01-permission-sets.yaml | Creates 6 Permission Sets
2 | 02-groups.yaml | Creates 2 Identity Center Groups
3 | 03-users-and-assignments.yaml | Creates Users and assigns them to Groups


<h3>Deploy</h3>
<blockquote>
<p><strong>Important:</strong> This stack requires <code>CAPABILITY_NAMED_IAM</code> because it creates an IAM Role.</p>
</blockquote>
<pre><code class="language-bash">aws cloudformation deploy \
  --template-file 03-users-and-assignments.yaml \
  --stack-name sso-users \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    IdentityStoreId=d-XXXXXXXXXX \
    User1UserName=john.doe \
    User1FirstName=John \
    User1LastName=Doe \
    User1Email=john.doe@example.com \
    User1GroupId=&lt;InfraAdminGroupId-from-stack-2&gt; \
    User2UserName=jane.smith \
    User2FirstName=Jane \
    User2LastName=Smith \
    User2Email=jane.smith@example.com \
    User2GroupId=&lt;InfraReadOnlyGroupId-from-stack-2&gt;
</code></pre>
<h3>Troubleshooting the Lambda Custom Resource</h3>
<p>If the stack fails, check CloudWatch Logs for the Lambda function:</p>
<pre><code class="language-bash">aws logs describe-log-groups \
  --log-group-name-prefix /aws/lambda/sso-users

aws logs tail /aws/lambda/sso-users-IdentityStoreUser
</code></pre>
<p>Common issues:</p>
<ul>
<li><strong>User already exists:</strong> The Identity Store does not allow duplicate usernames. Delete the existing user first or use a different username.</li>
<li><strong>Permission errors:</strong> Ensure the Lambda role has <code>identitystore:*</code> permissions.</li>
<li><strong>Timeout:</strong> The Lambda has a 120-second timeout. If the Identity Store API is slow, increase it in the template.</li>
</ul>
<hr>
<h2>Full Deployment Script</h2>
<pre><code class="language-bash">#!/bin/bash
set -e

# ============================================
# Configuration - UPDATE THESE VALUES
# ============================================
INSTANCE_ARN="arn:aws:sso:::instance/ssoins-XXXXXXXXXXXXXXXX"
IDENTITY_STORE_ID="d-XXXXXXXXXX"
REGION="us-east-1"

# User 1
USER1_USERNAME="john.doe"
USER1_FIRSTNAME="John"
USER1_LASTNAME="Doe"
USER1_EMAIL="john.doe@example.com"

# User 2
USER2_USERNAME="jane.smith"
USER2_FIRSTNAME="Jane"
USER2_LASTNAME="Smith"
USER2_EMAIL="jane.smith@example.com"

# ============================================
# Stack 1: Permission Sets
# ============================================
echo "Deploying Stack 1: Permission Sets..."
aws cloudformation deploy \
  --region $REGION \
  --template-file 01-permission-sets.yaml \
  --stack-name sso-permission-sets \
  --parameter-overrides \
    InstanceArn=$INSTANCE_ARN

echo "Stack 1 deployed successfully."

# ============================================
# Stack 2: Groups
# ============================================
echo "Deploying Stack 2: Groups..."
aws cloudformation deploy \
  --region $REGION \
  --template-file 02-groups.yaml \
  --stack-name sso-groups \
  --parameter-overrides \
    IdentityStoreId=$IDENTITY_STORE_ID

echo "Stack 2 deployed successfully."

# Retrieve Group IDs
INFRA_ADMIN_GROUP_ID=$(aws cloudformation describe-stacks \
  --region $REGION \
  --stack-name sso-groups \
  --query "Stacks[0].Outputs[?OutputKey=='InfraAdminGroupId'].OutputValue" \
  --output text)

INFRA_READONLY_GROUP_ID=$(aws cloudformation describe-stacks \
  --region $REGION \
  --stack-name sso-groups \
  --query "Stacks[0].Outputs[?OutputKey=='InfraReadOnlyGroupId'].OutputValue" \
  --output text)

echo "InfraAdmin Group ID: $INFRA_ADMIN_GROUP_ID"
echo "InfraReadOnly Group ID: $INFRA_READONLY_GROUP_ID"

# ============================================
# Stack 3: Users
# ============================================
echo "Deploying Stack 3: Users..."
aws cloudformation deploy \
  --region $REGION \
  --template-file 03-users-and-assignments.yaml \
  --stack-name sso-users \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    IdentityStoreId=$IDENTITY_STORE_ID \
    User1UserName=$USER1_USERNAME \
    User1FirstName=$USER1_FIRSTNAME \
    User1LastName=$USER1_LASTNAME \
    User1Email=$USER1_EMAIL \
    User1GroupId=$INFRA_ADMIN_GROUP_ID \
    User2UserName=$USER2_USERNAME \
    User2FirstName=$USER2_FIRSTNAME \
    User2LastName=$USER2_LASTNAME \
    User2Email=$USER2_EMAIL \
    User2GroupId=$INFRA_READONLY_GROUP_ID

echo "Stack 3 deployed successfully."
echo ""
echo "============================================"
echo "Deployment complete!"
echo "============================================"
</code></pre>
<hr>
<h2>Teardown</h2>
<p>Delete stacks in reverse order to avoid dependency issues:</p>
<pre><code class="language-bash">aws cloudformation delete-stack --stack-name sso-users
aws cloudformation wait stack-delete-complete --stack-name sso-users

aws cloudformation delete-stack --stack-name sso-groups
aws cloudformation wait stack-delete-complete --stack-name sso-groups

aws cloudformation delete-stack --stack-name sso-permission-sets
aws cloudformation wait stack-delete-complete --stack-name sso-permission-sets
</code></pre>
<hr>
<h2>Adding More Users</h2>
<p>To add additional users, duplicate the parameter and resource blocks in <code>03-users-and-assignments.yaml</code>. For each new user, add:</p>
<ol>
<li>A set of parameters (<code>UserNUserName</code>, <code>UserNFirstName</code>, <code>UserNLastName</code>, <code>UserNEmail</code>, <code>UserNGroupId</code>)</li>
<li>A new <code>Custom::IdentityStoreUser</code> resource referencing those parameters</li>
</ol>
<hr>
<h2>Assigning Permission Sets to Groups on Accounts</h2>
<p>To assign a Permission Set to a Group on a specific AWS account, you can use the AWS CLI:</p>
<pre><code class="language-bash">aws sso-admin create-account-assignment \
  --instance-arn "arn:aws:sso:::instance/ssoins-XXXXXXXXXXXXXXXX" \
  --target-id "123456789012" \
  --target-type AWS_ACCOUNT \
  --permission-set-arn "&lt;PermissionSetArn-from-stack-1&gt;" \
  --principal-type GROUP \
  --principal-id "&lt;GroupId-from-stack-2&gt;"
</code></pre>
<p>Example — Assign AdministratorAccess to InfraAdmin on account 123456789012:</p>
<pre><code class="language-bash">ADMIN_PS_ARN=$(aws cloudformation describe-stacks \
  --stack-name sso-permission-sets \
  --query "Stacks[0].Outputs[?OutputKey=='AdministratorAccessPermissionSetArn'].OutputValue" \
  --output text)

INFRA_ADMIN_GID=$(aws cloudformation describe-stacks \
  --stack-name sso-groups \
  --query "Stacks[0].Outputs[?OutputKey=='InfraAdminGroupId'].OutputValue" \
  --output text)

aws sso-admin create-account-assignment \
  --instance-arn "arn:aws:sso:::instance/ssoins-XXXXXXXXXXXXXXXX" \
  --target-id "123456789012" \
  --target-type AWS_ACCOUNT \
  --permission-set-arn "$ADMIN_PS_ARN" \
  --principal-type GROUP \
  --principal-id "$INFRA_ADMIN_GID"
</code></pre></body></html><!--EndFragment-->
</body>
</html>