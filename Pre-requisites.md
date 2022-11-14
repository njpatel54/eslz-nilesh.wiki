
Deployment can bootstrap an entire Azure tenant without any infrastructure dependencies. For that, the user must have **Owner** permission at the tenant **root** before deploying.

*Note: Once you have completed the deployment, you can remove the Owner permission from the tenant root, as it will no longer be needed for any subsequent operations.*

To achieve this following is required:

*   A user that is **Global Administrator** in the Azure Active Directory
*   Elevation of privileges of this user which grants him/her the **User Access Administrator** permission at the tenant root scope (This is covered in **step 1** below)
*   Assign **Owner** role at the tenant root scope via Azure CLI or PowerShell (Note: There’s no portal UX to make this roleAssignment) (This is covered in **step 2** below)

Following steps needs to be carried out.

1. [Elevate Access to manage Azure resources in the directory](#1-elevate-access-to-manage-azure-resources-in-the-directory)
2. [`Owner` Role Assignment at tenant Root Scope (if not already configured)](#2-owner-role-assignment-at-tenant-root-scope-if-not-already-configured)
3. [Configure Azure Active Directory (AAD) Pre-requisites](#3-configure-azure-active-directory-aad-pre-requisites)
4. [Assign `SubscriptionCreator` role to Azure AD App SPN](#4-assign-subscriptioncreator-role-to-azure-ad-app-spn)
5. [Create GitHub Repository Secrets](#5-create-github-repository-secrets) 


## 1. Elevate Access to manage Azure resources in the directory

1. Login to Azure portal as a user with **Global Administrator** privilege.

2. Open **Azure Active Directory**.

3. Under **Manage**, select **Properties**. Then under **Access management for Azure resources** set the toggle to **Yes**.

    ![](./media/0-User-Rights-Administrator.jpg)

## 2 `Owner` Role Assignment at tenant Root Scope (if not already configured)

If account running these steps don't have `owner` role at tenant root scope ("/") then run following commands to grant that access.
You can use either Bash (CLI) or PowerShell to create the roleAssignment for the current user who will do the deployment.

```powershell
#sign  into AZ CLI, this will redirect you to a web browser for authentication, if required
az login

#assign Owner role to Tenant root scope  ("/") as a Owner (gets object Id of the current user (az login))
az role assignment create --scope '/' --role 'Owner' --assignee-object-id $(az ad signed-in-user show --query id --output tsv)
```

**Important** - It might take few minutes to recognize your role assignment.

## 3. Configure Azure Active Directory (AAD) Pre-requisites
Azure Active Directory (AAD) pre-requisites items including Groups, Service Principal and Role Assignments are required to perform subsequent deployment steps.  This step is intended to be executed **one time** on first deployment.  It is packaged as a single PowerShell script (**deploy-aadprereqs.ps1**) and intended to be executed interactively from a PowerShell instance with access to the management plane of target Azure environment.  

Script Location - **./eslz/0-pre-requisites/deploy-aadprereqs.ps1**

### What does this script (**deploy-aadprereqs.ps1**) do?

|  Type                                    |  Role  | Role Assignment Scope                                                     | Group Members|
|:-----------------------------------------|:-------|:--------------------------------------------------------------------------|:-------------|
| AzureAD App<br>Name: **`azure-eslz-deployer`**| N/A    | N/A                                                                       | N/A          |
| AzureAD Service Principal for App<br>Name: **`azure-eslz-deployer`**| N/A   | N/A                                                  | N/A          |
| AzureAD Group<br>Name:  **`azure-platform-owners`** | Owner | /providers/Microsoft.Management<br>/managementGroups/root_management_group_id | AzureAD SPN (azure-entlz-deployer)|
| AzureAD Group<br>Name: **`azure-platform-readers`** | Reader| /providers/Microsoft.Management<br>/managementGroups/root_management_group_id | Currently LoggedIn User |

### Run the script (**deploy-aadprereqs.ps1**).

1. Make sure to login using the user/account which was granted elevated access in [1. Elevate Access to manage Azure resources in the directory](https://github.com/njpatel54/eslz-nilesh/wiki/Pre-requisites#1-elevate-access-to-manage-azure-resources-in-the-directory).

2. Launch **PowerShell** as an **Administrator**.

3. Run Script **deploy-aadprereqs.ps1**

4. Once the script runs successfully, grant `azure-eslz-deployer` service principal Azure AD `Global Reader` role assignment. To do that, open **Azure Active Directory**.

5. Then go to **Roles and administrators** and select **Global Reader** role. 

6. Click **Add assignments** and select `azure-eslz-deployer` and click **Add** to complete role assignment.

    ![](./media/0-AAD-Reader-Role-Assignment.jpg)

### Generate a client Secret for the **azure-entlz-deployer** account in the App Registrations blade.  

1. Login to Azure portal as a user with **Global Administrator** privilege.

2. Open **Azure Active Directory**.

3. Under **Manage**, select **App registrations**. Select Azure AD Application named **azure-entlz-deployer**.

4. Record **Application (client) ID** and **Directory (tenant) ID**. These values will be used to create GitHub Repository Secret later on.

    ![](./media/0-AppId-TenantId.jpg)

5. Select **Certificates & secrets** and then click **+ New client secret** to create client secret.

6. On **Add a client secret** page, provide appropriate **Description** for this secret and choose appropriate expiration time under **Expires**. Click **Add**.

    **Note** Whenever, your secret expires in the future, you will need to update the GitHub Secret called `AZURE_CREDENTIALS` with new secret vaule.

7. **Important** - Make sure to copy the **Value** of the newly created client secret as this will be needed in the steps below. Once you move away from this screen, you will not be able to view this **Value** again.

    ![](./media/0-Client-Secret.jpg)



## 4. Assign `SubscriptionCreator` role to Azure AD App SPN

To create Azure Subscription programatically using Service Principal (SPN), you must assign **SubscriptionCreator** role to SPN.

Following links provides more details.

- [Programmatically create Azure Enterprise Agreement subscriptions with the latest APIs](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/programmatically-create-subscription-enterprise-agreement?tabs=rest)

- [Assign roles to Azure Enterprise Agreement service principal names](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/assign-roles-azure-service-principals#find-your-spn-and-tenant-id)

- [More info can be found here for **SubscriptionCreator** role.](https://learn.microsoft.com/en-us/azure/cost-management-billing/manage/assign-roles-azure-service-principals#permissions-that-can-be-assigned-to-the-spn)

- [Enrollment Account Role Assignments - Put](https://learn.microsoft.com/en-us/rest/api/billing/2019-10-01-preview/enrollment-account-role-assignments/put?tabs=HTTP)

To achieve this you need following information.

|  Name              |  Value                                                 | Notes                                         |
|:-----------------------------|:--------------------------------------------------------------| :---------------------------------------------|
| `billingAccountName`         | Billing Account number                                        | Run `az billing account list` to retrieve this info |
| `enrollmentAccountName`      | Enrollment Account Number                                     | Run `az billing account list` to retrieve this info                 |
| `billingRoleAssignmentName`  | Unique GUID value to be used as Role Assignment Name          | You can generate a GUID using the``New-Guid` PowerShell command. You can also use the [Online GUID / UUID Generator website](https://guidgenerator.com/) to generate a unique GUID. |
| `principalId`                | `objectId` of the Azure AD App Service Principal              | Go to **Azure Active Directory --> Enterprise Applications --> azure-eslz-deployer** to find out `objectId` of SPN called `azure-eslz-deployer` |
| `principalTenantId`          | Azure AD Tenant ID                                            | Go to **Azure Active Directory** in portal to find this info          |

### Assign **SubscriptionCreator** role to SPN.

1. Log in to Azure Portal using User account which has **EA Admin** role permission in Azure EA Portal.

2. Launch Cloud Shell using Bash.

3. Make sure to update values for `billingAccountName`, `enrollmentAccountName`, `billingRoleAssignmentName`, `principalId` and `principalTenantId` before running the following command.

```powershell
billingAccountName="xxxxxxx"
enrollmentAccountName="xxxxxx"
billingRoleAssignmentName="xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"
principalId="xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"
principalTenantId="xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"
az rest --method put -u "https://management.usgovcloudapi.net/providers/Microsoft.Billing/billingAccounts/$billingAccountName/enrollmentAccounts/$enrollmentAccountName/billingRoleAssignments/$billingRoleAssignmentName?api-version=2019-10-01-preview" --headers "{​​​​​\"content-type\":\"application/json\"}​​​​​" --body "{​​​​​\"properties\": {​​​​​\"principalId\": \"$principalId\",\"principalTenantId\": \"$principalTenantId\",\"roleDefinitionId\": \"/providers/Microsoft.Billing/billingAccounts/$billingAccountName/enrollmentAccounts/$enrollmentAccountName/billingRoleDefinitions/a0bcee42-bf30-4d1b-926a-48d21664ef71\"}​​​​​}​​​​​"
```

billingAccountName="xxxxxxx"
enrollmentAccountName="xxxxxx"
billingRoleAssignmentName="xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"
principalId="xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"
principalTenantId="xxxxx-xxxxx-xxxxx-xxxxx-xxxxx"
az rest --method put -u "https://management.usgovcloudapi.net/providers/Microsoft.Billing/billingAccounts/$billingAccountName/enrollmentAccounts/$enrollmentAccountName/billingRoleAssignments/$billingRoleAssignmentName?api-version=2019-10-01-preview" --headers "{​​​​​\"content-type\":\"application/json\"}​​​​​" --body "{​​​​​\"properties\": {​​​​​\"principalId\": \"$principalId\",\"principalTenantId\": \"$principalTenantId\",\"roleDefinitionId\": \"/providers/Microsoft.Billing/billingAccounts/$billingAccountName/enrollmentAccounts/$enrollmentAccountName/billingRoleDefinitions/a0bcee42-bf30-4d1b-926a-48d21664ef71\"}​​​​​}​​​​​"

**Note** You will need to perform this Role Assignment task for each **Enrollment Accounts**.

## 5. Create GitHub Repository Secrets

**Note** - You should have at least following subscriptions already manually created as a pre-requisite.

- Management Subscription
- Connectivity Subscription
- Identity Subscription
- Sandbox Subscription
- Shared Services Subscription
- Landing Zone Subscription

### Create new GitHub Repository Secrets as mentioned below:

|  Secret Name              |  Value Format                                                 | Notes                                         |
|:--------------------------|:--------------------------------------------------------------| :---------------------------------------------|
| `AZURE_CREDENTIALS`         | { <br>   "clientId": "xxxxx-xxxx-xxxx-xxx-xxxxxx", <br>  "clientSecret": "xxxxx-xxxx-xxxx-xxx-xxxxxx", <br>       "subscriptionId": "xxxxx-xxxx-xxxx-xxx-xxxxxx", <br>     "tenantId": "xxxxx-xxxx-xxxx-xxx-xxxxxx" <br>         } | Provide appropriate values for <br> - **clientId (also called Application ID)**<br> - **clientSecret**<br> - **tenantId**<br><br> For **subscriptionId**, provide SubID <br>of Management Subscription.|
| `AZURE_TENANTID`            | "xxxxx-xxxx-xxxx-xxx-xxxxxx"                                  | Azure AD Tenant ID                  |
| `AZURE_ENVIRONMENT`         | AzureUSGovernment                                             | Azure Cloud Environment             |
| `AZURE_LOCATION`            | USGovVirginia                                                 | Azure Region                        |
| `AZURE_MG_TOP`              | mg-A2g                                                        | Top Level Management Group          |
| `AZURE_ENROLLMENTID`        | "xxxx"                                                        | Last 4 digits of your Enrollment ID |
| `AZURE_MGMTSUBSCRIPTIONID`  | "xxxxx-xxxx-xxxx-xxx-xxxxxx"                                  | Management Subscription ID          |
| `AZURE_CONNSUBSCRIPTIONID`  | "xxxxx-xxxx-xxxx-xxx-xxxxxx"                                  | Connectivity Subscription ID        |
| `AZURE_IDENSUBSCRIPTIONID`  | "xxxxx-xxxx-xxxx-xxx-xxxxxx"                                  | Identity Subscription ID            |
| `AZURE_SANDSUBSCRIPTIONID`  | "xxxxx-xxxx-xxxx-xxx-xxxxxx"                                  | Sandbox Subscription ID             |
| `AZURE_SSVCSUBSCRIPTIONID`  | "xxxxx-xxxx-xxxx-xxx-xxxxxx"                                  | Shared Services Subscription ID     |


### Steps to create GitHub Repository Secrets. 

**Important** Repeat following steps to create **all** the GitHub Repository Secrets listed in above table. 

1. Login to GitHub.

2. Select your repository and click on **Settings** tab.

3. Select **Security** --> **Secrets** --> **Actions**.

4. Click on **New repository secret**.

    ![](./media/0-GitHub-Repo-Secret-1.jpg)

5. Provide **Name** and **Value**. Then click **Add secret**.

    ![](./media/0-GitHub-Repo-Secret-2.jpg)
