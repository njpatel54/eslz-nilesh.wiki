### Important Files and their locations for this step.

|  Type                  |  Location                                                  |
|:-----------------------|:-----------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/4-platform-custom-role-definitions.yml` |
| Bicep template file    | `./eslz/roles/mgRoleDefinitions.bicep`                     |
| Bicep parameters file  | `./eslz/roles/.parameters/mgRoleDefinitions.json`          |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/roles/.parameters/mgRoleDefinitions.json`

| Parameter Name                    | Description                               |
| :---------------------------------| :-----------------------------------------|
| `mgRbacRoleDefinitions`           | Array of Custom RBAC role Definitions     |

### Parameter values provided through GitHub Secrets in Workflow
GitHub Workflow file - `.github/workflows/6-custom-role-definitions.yml`

| Parameter Name                          | GitHub Secret Name                |
| :---------------------------------------| :-------------------------------- |
| `location`                              | `AZURE_LOCATION`                  |

## This workflow carries out following tasks

1. [Create Custom RBAC Role Definition(s) at Management Group Scope](#1-create-custom-rbac-role-definitions-at-management-group-scope)


## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)


### 1. Create Custom RBAC Role Definition(s) at Management Group Scope

**Module (mgCustomRbac)** - This part of the Bicep code will create Custom Role Definitions. It iterates over `mgRbacRoleDefinitions` variable defined in `./eslz/roles/.parameters/mgRoleDefinitions.json` file to create Custom Role Definitions.

| Module Symbolic Name   |  Module Template File                    |
|:-----------------------|:-----------------------------------------|
| mgCustomRbac           | `./eslz/roles/mgRoleDefinitions.bicep`   |


#### Parameter Usage: `mgRbacRoleDefinitions`

The `mgRbacRoleDefinitions` parameter accepts a JSON Array containing the Network Security Groups (roleName, description, actions, notActions, assignableScopes, managementGroupId).

| Name                   | Description                                                                                                 |
| :----------------------| :-----------------------------------------------------------------------------------------------------------|
| `roleName`             | Display Name of the custom role definition.                                                                 |
| `description`          | Description of the custom role definition.                                                                  |
| `actions`              | An array of strings that specifies the control plane actions that the role allows to be performed.          |
| `notActions`           | An array of strings that specifies the control plane actions that are excluded from the allowed `actions`.  |
| `assignableScopes`     | An array of strings that specifies the scopes that the role is available for assignment.                    |
| `managementGroupId`    | Management Group ID                                                                                         |


Here's an example of specifying a `mgRbacRoleDefinitions`:

<details>

<summary>Parameter JSON format</summary>

```json
{
    "roleName": "Security operations (SecOps)",
    "description": "Security administrator role with a horizontal view across the entire Azure estate and the Azure Key Vault purge policy",
    "actions": [
        "*/read",
        "*/register/action",
        "Microsoft.KeyVault/locations/deletedVaults/purge/action",
        "Microsoft.PolicyInsights/*",
        "Microsoft.Authorization/policyAssignments/*",
        "Microsoft.Authorization/policyDefinitions/*",
        "Microsoft.Authorization/policyExemptions/*",
        "Microsoft.Authorization/policySetDefinitions/*",
        "Microsoft.Insights/alertRules/*",
        "Microsoft.Resources/deployments/*",
        "Microsoft.Security/*",
        "Microsoft.Support/*"
    ],
    "notActions": [],
    "assignableScopes": [],
    "managementGroupId": "mg-A2g"
}
```

</details>

Here is the list of Custom Role Definitions defined in `./eslz/roles/.parameters/mgRoleDefinitions.json` file.


| Custom Role Definition Name                         |Description                                              |
| :---------------------------------------------------| -----------------------------------------------------------------------------------------------------|
| Network management (NetOps)  | Platform-wide global connectivity management: Virtual networks, UDRs, NSGs, NVAs, VPN, Azure ExpressRoute, and others. |
| Security operations (SecOps) | Security administrator role with a horizontal view across the entire Azure estate and the Azure Key Vault purge policy |
| Application owners (DevOps/AppOps) | Contributor role granted for application/operations team at resource group level                                 |
| Subscription owner                 | Delegated role for subscription owner derived from subscription Owner role                                       |
| Deploy Private Endpoint - Networking Permissions | Allows you to configure virtual NIC representing Private Endpoint and link it to specific Virtual Network's subnet |
| Deploy Private Endpoint - Private DNS A Contributor | Allows you to manage DNS A records for Private Endpoint(s)                     |
| Bastion Host Reader                                 | Allows you to Read Bastion Host(s)                                             |
| Subscription contributor                            | Delegated role for subscription contributor derived from subscription Contributor role|


### Role assignments considerations for Private Endpoints.

- Private DNS Zones are created in Connectivity Subscription. DNS A record for Private Endpoints will be created in these zones.

    | Subscription                | Resource Group Name    |
    |:----------------------------|:---------------------- | 
    | Connectivity Subscription   | rg-ccs-prod-usva-dnsz  |

- Private Endpoint will be created in Landing Zones or IRAD Subscriptions using Subnet from Virtual Networks in respective subscriptions. 

For example, if someone wants to create **Private Endpoint** in one of the **Landing Zone Subscription**, then user must be granted following role assingments.


| Custom Role Definition                              | Custom Role Assignment Scope                                                                |
| :---------------------------------------------------| :-------------------------------------------------------------------------------------------|
| Deploy Private Endpoint - Networking Permissions    | `/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-prod-usva-vnet` <br> Replace `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` with **appropriate Landing Zone Subscription ID** |
| Deploy Private Endpoint - Private DNS A Contributor | `/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-prod-usva-dnsz` <br> Replace `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` with **Connectivity Subscription ID** |

### Role assignments considerations for Bastion Host in Peered Hub-and-Spoke Environment.


When VNet peering is configured, Azure Bastion can be deployed in hub-and-spoke or full-mesh topologies. Azure Bastion deployment is per virtual network, not per subscription/account or virtual machine. Once you provision the Azure Bastion service in your virtual network, the RDP/SSH experience is available to all your VMs in the same VNet and peered VNets. This means you can consolidate Bastion deployment to single VNet and still reach VMs deployed in a peered VNet, centralizing the overall deployment.

Permissions required to RDP/SSH into your VMs using Bastion Host in Peered Hub-and-Spoke Environment ...

- Ensure you have read access to both the target VM and the peered VNet.
- Verify that you have read access to the following resources:
    - Reader role on the virtual machine.
    - Reader role on the NIC with private IP of the virtual machine.
    - Reader role on the Azure Bastion resource.
    - Reader role on the virtual network (for peered virtual networks).

For example, since our Bastion Hosts will be created in **Conectivity Subscription**, you need to assign this role as shown below.

| Custom Role Definition  | Custom Role Assignment Scope                                                                |
| :-----------------------| :-------------------------------------------------------------------------------------------|
| Bastion Host Reader     | `/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-prod-usva-vnet` <br> Replace `xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx` with **Connectivity Subscription ID** |

### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **4 - platform custom role definitions**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.