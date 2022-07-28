
Deployment can bootstrap an entire Azure tenant without any infrastructure dependencies. For that the user must first have **Owner** permission on the tenant **root** before deploying.

*Note: Once you have completed the deployment, you can remove the Owner permission from the tenant root, as it will no longer be needed for any subsequent operations.*

To achieve this following is required:

*   A user that is Global Administrator in the Azure Active Directory

*   Elevation of privileges of this user which grants him/her the **User Access Administrator** permission at the tenant root scope

*   Assign **owner** role at the tenant root scope via Azure CLI or PowerShell (Note: There’s no portal UX to make this roleAssignment)


## 1. Install Azure Active Directory (AAD) Pre-requisites
Azure Active Directory (AAD) pre-requisites items including Groups, Service Principal and Role Assignments are required to perform subsequent deployment steps.  This step is intended to be executed **one time** on first deployment.  It is packaged as a single PowerShell script (**deploy-aadprereqs.ps1**) and intended to be executed interactively from a PowerShell instance with access to the management plane of target Azure environment.  

Script is located at **/eslz/0-pre-requisites/deploy-aadprereqs.ps1**

### a. What does this script (**deploy-aadprereqs.ps1**) do?

|  Type                                    |  Role  | Role Assignment Scope                                                     | Group Members|
|:-----------------------------------------|:-------|:--------------------------------------------------------------------------|:-------------|
| AzureAD App<br>Name: **`azure-eslz-deployer`**| N/A    | N/A                                                                       | N/A          |
| AzureAD Service Principal for App<br>Name: **`azure-eslz-deployer`**| N/A   | N/A                                                  | N/A          |
| AzureAD Group<br>Name:  **`azure-platform-owners`** | Owner | /providers/Microsoft.Management<br>/managementGroups/root_management_group_id | AzureAD SPN (azure-entlz-deployer)|
| AzureAD Group<br>Name: **`azure-platform-readers`** | Reader| /providers/Microsoft.Management<br>/managementGroups/root_management_group_id | Currently LoggedIn User |


### b. Before running the script, elevate access to all subscriptions and management groups.

The user running the script must be elevated to **User Rights Administrator** temporarily in Azure Active Directory (Properties tab, see below). (Note - After the script runs successfully the account should be removed from this role).

![](./media/0-User-Rights-Administrator.jpg)

### c. Run the script (**deploy-aadprereqs.ps1**).

- Make sure to login using the user/account which was granted elevated access in step (b)
- Launch PowerShell as an Administrator.
- Run Script **deploy-aadprereqs.ps1**


### d. Generate a client Secret for the **azure-entlz-deployer** account in the App Registrations blade.  

![](./media/0-Client-Secret.jpg)

### Make a note of the following ... 
- **`Client Secret value`**
- **`Application ID`**
- **`Tenant ID`**

## 2. Create GitHub Repository Secrets

Note - You should have at least following subscriptions already created.
- Management Subscription
- Connectivity Subscription
- Identity Subscription
- Sandbox Subscription
- Shared Services Subscription
- Landing Zone Subscription

### Create new GitHub Repository Secrets as mentioned below:

|  Secret Name              |  Value Format                                                 | Notes                                         |
|:--------------------------|:--------------------------------------------------------------| :---------------------------------------------|
| `AZURE_CREDENTIALS`         | { <br>   "clientId": "xxxxx-xxxx-xxxx-xxx-xxxxxx", <br>  "clientSecret": "xxxxx-xxxx-xxxx-xxx-xxxxxx", <br>       "subscriptionId": "xxxxx-xxxx-xxxx-xxx-xxxxxx", <br>     "tenantId": "xxxxx-xxxx-xxxx-xxx-xxxxxx" <br>         } | Provide appropriate values for <br> - **clientId**<br> - **clientSecret**<br> - **tenantId**<br><br> For **subscriptionId**, provide SubID <br>of Management Subscription.|
| `AZURE_ENVIRONMENT`         | AzureUSGovernment                                             | Azure Cloud Environment         |
| `AZURE_LOCATION`            | USGovVirginia                                                 | Azure Region                    |
| `AZURE_MG_TOP`              | mg-A2g                                                        | Top Level Management Group      |
| `AZURE_RG`                  | Resource Group Name                                           | To test notScope policy setting |                 
| `AZURE_MGMTSUBSCRIPTIONID`  | xxxxx-xxxx-xxxx-xxx-xxxxxx                                    | Management Subscription ID      |
| `AZURE_CONNSUBSCRIPTIONID`  | xxxxx-xxxx-xxxx-xxx-xxxxxx                                    | Connectivity Subscription ID    |
| `AZURE_IDENSUBSCRIPTIONID`  | xxxxx-xxxx-xxxx-xxx-xxxxxx                                    | Identity Subscription ID        |
| `AZURE_SANDSUBSCRIPTIONID`  | xxxxx-xxxx-xxxx-xxx-xxxxxx                                    | Sandbox Subscription ID         |
| `AZURE_SSVCSUBSCRIPTIONID`  | xxxxx-xxxx-xxxx-xxx-xxxxxx                                    | Shared Services Subscription ID |
| `AZURE_LZ01SUBSCRIPTIONID`  | xxxxx-xxxx-xxxx-xxx-xxxxxx                                    | Landing Zone Subscription ID    |

### 3. Run GitHub Workflows
The GitHub workflows should be executed in the following order:
- 1-management-groups.yml
- 2-management-services.yml
- 3-platform-vnets.yml
- eslz-platform-policy-definitions.yml
- eslz-mg-policy-assignment.yml
- eslz-sub-policy-assignment.yml
- eslz-rg-policy-assignment.yml

