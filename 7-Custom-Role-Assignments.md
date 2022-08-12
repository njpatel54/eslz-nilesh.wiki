### Important Files and their locations for this step.

|  Type                  |  Location                                             |
|:-----------------------|:------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/7-custom-role-assignments.yml`     |
| Bicep template file    | `./eslz/roles/customRoleAssingments.bicep`            |
| Bicep parameters file  | `./eslz/roles/.parameters/customRoleAssignments.json` |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/roles/.parameters/customRoleAssignments.json`

| Parameter Name                    | Description                           |
| :---------------------------------| :-------------------------------------|
| `mgRoleAssignments`           | Array of Custom RBAC role Definitions     |
| `subRoleAssignments`           | Array of Custom RBAC role Definitions    |
| `rgRoleAssignments`           | Array of Custom RBAC role Definitions     |

### Parameter values provided through GitHub Secrets in Workflow
GitHub Workflow file - `.github/workflows/7-custom-role-assignments.yml`

| Parameter Name                          | GitHub Secret Name                |
| :---------------------------------------| :-------------------------------- |
| `location`                              | `AZURE_LOCATION`                  |

## This workflow carries out following tasks.

1. [Retrieve Custom Role Definition IDs](#1-retrieve-custom-role-definition-ids)
2. [Create Role Assignments at Management Group Scope](#2-create-role-assignments-at-management-group-scope)
3. [Create Role Assignments at Subscription Scope](#3-create-role-assignments-at-subscription-scope)
4. [Create Role Assignments at Resource Group Scope](#4-create-role-assignments-at-resource-group-scope)

## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

### 1. Retrieve Custom Role Definition IDs

Retrieve custom Role Definition IDs by running following command. These role definition IDs will be used to perform role assignments later in this guide.

In this example, we are retrieving **Custom Role Definitions** from `mg-A2g` Management Group Scope.

```powershell
az role definition list --custom-role-only true --scope "/providers/Microsoft.Management/managementGroups/mg-A2g" --query "[].{ID:id, RoleName:roleName, Name:name, RoleType:roleType}" -o table
```

### 2. Create Role Assignments at Management Group Scope

**Module (mgRbac)** - This part of the Bicep code will create **Custom Role Assignments** at **Management Group (mg-A2g)** scope. It iterates over `mgRoleAssignments` parameter defined in `customRoleAssignments.json` file to create Custom Role Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| mgRbac                 | `./eslz/modules/authorization/roleAssignments/managementGroup/deploy.bicep`     |

Here's an example of `mgRoleAssignments` parameter to create **Custom Role Assignments**:

**Important** 
- `roleDefinitionIdOrName` must be configured with appropriate value of the `roleDefinitionId` or `roleDefinitionName`.
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

<details>

<summary>Parameter JSON format</summary>

```json
"mgRoleAssignments": {
    "value": [
        {
            "managementGroupName": "mg-A2g",
            "description": "Security operations (SecOps)",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "managementGroupName": "mg-A2g",
            "description": "Application owners (DevOps/AppOps)",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "managementGroupName": "mg-A2g",
            "description": "Network management (NetOps)",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        }
    ]
}
```
</details>


### 3. Create Role Assignments at Subscription Scope

**Module (subRbac)** - This part of the Bicep code will create **Custom Role Assignments** at **Management Group (mg-A2g)** scope. It iterates over `subRoleAssignments` parameter defined in `customRoleAssignments.json` file to create Custom Role Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| subRbac                | `./eslz/modules/authorization/roleAssignments/subscription/deploy.bicep`        |

Here's an example of `subRoleAssignments` parameter to create **Custom Role Assignments**:

**Important** 
- `subscriptionId` must be configured with appropriate value of the `subscriptionId`.
- `roleDefinitionIdOrName` must be configured with appropriate value of the `roleDefinitionId` or `roleDefinitionName`.
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

<details>

<summary>Parameter JSON format</summary>

```json
"subRoleAssignments": {
    "value": [
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "description": "Subscription owner",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "description": "Subscription owner",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "description": "Subscription owner",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "description": "Subscription owner",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "description": "Subscription owner",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "description": "Subscription owner",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        }
    ]
}
```
</details>


### 4. Create Role Assignments at Resource Group Scope

**Module (rgRbac)** - This part of the Bicep code will create **Custom Role Assignments** at **Management Group (mg-A2g)** scope. It iterates over `rgRoleAssignments` parameter defined in `customRoleAssignments.json` file to create Custom Role Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| rgRbac                 | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`       |

Here's an example of `rgRoleAssignments` parameter to create **Custom Role Assignments**:

**Important** 
- `subscriptionId` must be configured with appropriate value of the `subscriptionId`.
- `resourceGroupName` must be configured with appropriate value of the Resource Group Name.
- `roleDefinitionIdOrName` must be configured with appropriate value of the `roleDefinitionId` or `roleDefinitionName`.
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

<details>

<summary>Parameter JSON format</summary>

```json
"rgRoleAssignments": {
    "value": [
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "resourceGroupName": "rg-ccs-prod-usva-dnsz",
            "description": "Deploy Private Endpoint - Private DNS A Contributor",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "resourceGroupName": "rg-ccs-prod-usva-vnet",
            "description": "Deploy Private Endpoint - Networking Permissions",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "resourceGroupName": "rg-ccs-prod-usva-vnet",
            "description": "Deploy Private Endpoint - Networking Permissions",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "resourceGroupName": "rg-ccs-prod-usva-vnet",
            "description": "Deploy Private Endpoint - Networking Permissions",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        },
        {
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "resourceGroupName": "rg-ccs-prod-usva-vnet",
            "description": "Deploy Private Endpoint - Networking Permissions",
            "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        }
    ]
}
```
</details>







### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **7 - platform role assignments**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.