### Important Files and their locations for this step.

|  Type                  |  Location                                             |
|:-----------------------|:------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/1-management-groups.yml`           |
| Bicep template file    | `./eslz/managementGroups/deploy.bicep`                |
| Bicep parameters file  | `./eslz/managementGroups/.parameters/parameters.json` |

### The Bicep parameters file contains following parameters.
Bicep parameters file - `./eslz/managementGroups/.parameters/parameters.json`

| Parameter Name                         | Description                                                                                             |
| :--------------------------------------| :------------------------------------------------------------------------------------------------------ |
| `onboardmg`                            | Settings that sets the default Management Group under which new subscriptions get added in this tenant. |
| `requireAuthorizationForGroupCreation` | Indicates whether RBAC access is required upon group creation under the root Management Group. [More info](https://docs.microsoft.com/en-us/rest/api/managementgroups/hierarchy-settings/create-or-update?tabs=HTTP#request-body)                                                    |
| `managementGroups`                     | Array of Management Groups hierarchy                                                                    |
| `subscriptions`                        | Array of Platform Subscription IDs and corresponding Management Group                                   |
| `mgRoleAssignments`                    | Array of Role Assignemnts to be created at Management Group scope                                       |
| `subRoleAssignments`                   | Array of Role Assignemnts to be created at Subscription scope                                           |

### Parameter values provided through GitHub Secrets in Workflow
GitHub Workflow file - `.github/workflows/1-management-groups.yml`

| Parameter Name          | GitHub Secret Name                |
| :-----------------------| :-------------------------------- |
| `location`              | `AZURE_LOCATION`                  |
| `tenantid`              | `AZURE_TENANTID`                  |

## Pre-requistes - You must complete these pre-requisites steps before proceeding further.

1.  [Create AAD Security Groups & Retrieve `objectId` for RBAC Role Assignments](#1-create-aad-security-groups--retrieve-objectid-for-rbac-role-assignments)

### 1. Create AAD Security Groups & Retrieve `objectId` for RBAC Role Assignments

Create following AAD Security Groups for Role Assignments purpose.

**Important** - Make sure to replace **xx** with appropriate values before running the commands.

```powershell
az ad group create --display-name "Management Group Reader" --mail-nickname "ManagementGroupReader"
az ad group create --display-name "Management Group Contributor" --mail-nickname "ManagementGroupContributor"
az ad group create --display-name "Management Group Cost Management Reader" --mail-nickname "MGCostManagementReader"
az ad group create --display-name "Management Group Cost Management Contributor" --mail-nickname "MGCostManagementContributor"
az ad group create --display-name "Management Sub Contributor" --mail-nickname "ManagementSubContributor"
az ad group create --display-name "Connectivity Sub Contributor" --mail-nickname "ConnectivitySubContributor"
az ad group create --display-name "Identity Sub Contributor" --mail-nickname "IdentitySubContributor"
az ad group create --display-name "Shared Services Sub Contributor" --mail-nickname "SharedServicesSubContributor"
az ad group create --display-name "Sandbox Sub Contributor" --mail-nickname "SandboxSubContributor"
az ad group create --display-name "Management Sub Owner" --mail-nickname "ManagementSubOwner"
az ad group create --display-name "Connectivity Sub Owner" --mail-nickname "ConnectivitySubOwner"
az ad group create --display-name "Identity Sub Owner" --mail-nickname "IdentitySubOwner"
az ad group create --display-name "Shared Services Sub Owner" --mail-nickname "SharedServicesSubOwner"
az ad group create --display-name "Sandbox Sub Owner" --mail-nickname "SandboxSubOwner"
az ad group create --display-name "Private Endpoint Creators" --mail-nickname "PrivateEndpointCreators" 
az ad group create --display-name "Management Private Endpoint Creators" --mail-nickname "ManagementPrivateEndpointCreators" 
az ad group create --display-name "Connectivity Private Endpoint Creators" --mail-nickname "ConnectivityPrivateEndpointCreators"
az ad group create --display-name "Identity Private Endpoint Creators" --mail-nickname "IdentityPrivateEndpointCreators"
az ad group create --display-name "Shared Services Private Endpoint Creators" --mail-nickname "SharedServicesPrivateEndpointCreators"
az ad group create --display-name "Sandbox Private Endpoint Creators" --mail-nickname "SandboxPrivateEndpointCreators"
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Management Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Connectivity Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Identity Private Endpoint Creators"  --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Shared Services Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Sandbox Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
az ad group create --display-name "Bastion Host Reader" --mail-nickname "BastionHostReader"
az ad group create --display-name "Security Admins" --mail-nickname "SecurityAdmins"
az ad group create --display-name "Application Owners" --mail-nickname "ApplicationOwners"
az ad group create --display-name "Network Admins" --mail-nickname "NetworkAdmins"
```

Once above groups are created then retrieve their `objectId` by running following commands. 

```powerhell 
az ad group list --display-name "Management Group Reader" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Group Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Group Cost Management Reader" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Group Cost Management Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Connectivity Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Identity Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Shared Services Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Sandbox Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Connectivity Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Identity Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Shared Services Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Sandbox Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Connectivity Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Identity Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Shared Services Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Sandbox Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Bastion Host Reader" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Security Admins" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Application Owners" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Network Admins" --query "[].{ID:id}" -o tsv
```

## This workflow carries out following tasks

1. [Create Management Groups](#1-create-management-groups)
2. [Create Role Assignments for Management Groups](#2-create-role-assignments-for-management-groups)
3. [Move Subscriptions to Management Groups](#3-move-subscriptions-to-management-groups)
4. [Create Role Assignments for Subscriptions](#4-create-role-assignments-for-subscriptions)
5. [Retrieve Tenant Root Management Group](#5-retrieve-tenant-root-management-group)
6. [Configure Default Management Group Settings](#6-configure-default-management-group-settings)

## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

## If any steps below describes parameter(s) that is/are relevant to that step then you must update each of the parameter(s) with appropriate values to reflect your deplyment needs before GitHub Workflow execution.

### 1. Create Management Groups

**Module (mg)** - This part of the Bicep code iterates over `managementGroups` parameter defined in `parameters.json` to create Management Groups hierarchy.

| Module Symbolic Name   |  Module Template File                                                |
|:-----------------------|:---------------------------------------------------------------------|
| mg                     | `./eslz/modules/management/managementGroups/deploy.bicep`            | 

#### Parameter Usage: `managementGroups`

The `managementGroups` parameter accepts a JSON Array containing the Management Groups (name, displayName, parentId).

| Name           | Description                                         |
| :--------------| :-------------------------------------------------- |
| `name`         | Name of the Management Group                        |
| `displayName`  | Display Name of the Management Group                |
| `parentId`     | Management Group ID of the parent Management Group  |


**Important** 
- `parentId` must be configured with ID of default **Tenant Root Group** management group. To retrieve this value, go to **Management Groups** and copy value of **ID** property for **Tenant Root Group**. (Note - In some organiztion this default **Tenant Root Group** may have been renamed.) 

Here's an example of specifying a `managementGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
"managementGroups": {
  "value": [
    {
      "name": "mg-A2g",
      "displayName": "mg-A2g",
      "parentId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    },
    {
      "name": "mg-A2g-Platform",
      "displayName": "mg-A2g-Platform",
      "parentId": "mg-A2g"
    },
    {
      "name": "mg-A2g-Connectivity",
      "displayName": "mg-A2g-Connectivity",
      "parentId": "mg-A2g-Platform"
    },
    {
      "name": "mg-A2g-Identity",
      "displayName": "mg-A2g-Identity",
      "parentId": "mg-A2g-Platform"
    },
    {
      "name": "mg-A2g-Management",
      "displayName": "mg-A2g-Management",
      "parentId": "mg-A2g-Platform"
    },
    {
      "name": "mg-A2g-Shared-Services",
      "displayName": "mg-A2g-Shared-Services",
      "parentId": "mg-A2g-Platform"
    },
    {
      "name": "mg-A2g-Landing-Zones",
      "displayName": "mg-A2g-Landing-Zones",
      "parentId": "mg-A2g"
    },
    {
      "name": "mg-A2g-Decommissioned",
      "displayName": "mg-A2g-Decommissioned",
      "parentId": "mg-A2g"
    },
    {
      "name": "mg-A2g-Sandbox",
      "displayName": "mg-A2g-Sandbox",
      "parentId": "mg-A2g"
    }
  ]
}
```

</details>

### 2. Create Role Assignments for Management Groups

**Module (mgRbac)** - This part of the Bicep code iterates over `mgRoleAssignments` parameter defined in `parameters.json` to create Role Assignments at Management Group scope.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| mgRbac                 | `./eslz/modules/authorization/roleAssignments/managementGroup/deploy.bicep`  | 

#### Parameter Usage: `mgRoleAssignments`

The `mgRoleAssignments` parameter accepts a JSON Array containing one or more Role Assignments (managementGroupName, roleDefinitionIdOrName, principalIds).

| Name                      | Description                                      |
| :-------------------------| :------------------------------------------------|
| `managementGroupName`     | Name of the Management Group                     |
| `roleDefinitionIdOrName`  | Azure Role Definition Name                       |
| `principalIds`            | `objectId`'s of user, group or service principal |


**Important** 
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

Here's an example of specifying a `mgRoleAssignments`:

<details>

<summary>Parameter JSON format</summary>

```json
"mgRoleAssignments": {
  "value": [
    {
      "managementGroupName": "mg-A2g",
      "roleDefinitionIdOrName": "Management Group Reader",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    },
    {
      "managementGroupName": "mg-A2g",
      "roleDefinitionIdOrName": "Management Group Contributor",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    }
  ]
}
```

</details>

### 3. Move Subscriptions to Management Groups

**Module (moveSubs)** - This part of the Bicep code iterates over `subscriptions` parameter defined in `parameters.json` to move Subscription(s) under defined Management Group.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| moveSubs               | `./eslz/modules/management/moveSubs/deploy.bicep`                            |

#### Parameter Usage: `subscriptions`

The `subscriptions` parameter accepts a JSON Array containing one or more Subscriptions (subscriptionId, managementGroupName).

| Name                      | Description                                                         |
| :-------------------------| :------------------------------------------------------------------ |
| `subscriptionId`          | `subscriptionId` value of specific Subscription                     |
| `managementGroupName`     | Name of the Management Group under which subscription will be moved |
| `suffix`                  | Suffix of the Subscription                                          |

**Important** 
- `subscriptionId` must be configured with appropriate `subscriptionId` value of specific Subscription.

Here's an example of specifying a `subscriptions`:

<details>

<summary>Parameter JSON format</summary>

```json
"subscriptions": {
  "value": [
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "managementGroupName": "mg-A2g-Management",
      "suffix": "Management"
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "managementGroupName": "mg-A2g-Connectivity",
      "suffix": "Connectivity"
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "managementGroupName": "mg-A2g-Identity",
      "suffix": "Identity"
    }
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "managementGroupName": "mg-A2g-Sandbox",
      "suffix": "Sandbox"
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "managementGroupName": "mg-A2g-Shared-Services",
      "suffix": "SharedServices"
    }
  ]
}

```

</details>

### 4. Create Role Assignments for Subscriptions

**Module (subRbac)** - This part of the Bicep code iterates over `subRoleAssignments` parameter defined in `parameters.json` to create Role Assignments at Subscription scope.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| subRbac                | `./eslz/modules/authorization/roleAssignments/subscription/deploy.bicep`     |

#### Parameter Usage: `subRoleAssignments`

The `subRoleAssignments` parameter accepts a JSON Array containing one or more Role Assignments (subscriptionId, roleDefinitionIdOrName, principalIds).

| Name                      | Description                                      |
| :-------------------------| :----------------------------------------------- |
| `subscriptionId`          | `subscriptionId` value of specific Subscription  |
| `roleDefinitionIdOrName`  | Azure Role Definition Name                       |
| `principalIds`            | `objectId`'s of user, group or service principal |


**Important** 
- `subscriptionId` must be configured with appropriate `subscriptionId` value of specific Subscription. <br>
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

Here's an example of specifying a `subRoleAssignments`:

<details>

<summary>Parameter JSON format</summary>

```json
"subRoleAssignments": {
  "value": [
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "roleDefinitionIdOrName": "Contributor",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "roleDefinitionIdOrName": "Contributor",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "roleDefinitionIdOrName": "Contributor",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "roleDefinitionIdOrName": "Contributor",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "roleDefinitionIdOrName": "Contributor",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    },
    {
      "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
      "roleDefinitionIdOrName": "Contributor",
      "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
      ]
    }
  ]
}
```

</details>

### 5. Retrieve Tenant Root Management Group

**Resource (rootmg)** - This part of the code retrieves default **Tenant Root Group** management group resource. This will be used in next step to define Default Management Group Settings.

### 6. Configure Default Management Group Settings

**Resource (mgSettings)** - This part of the code configures Default Management Group Settings. 

#### Parameter Usage: `onboardmg` and `requireAuthorizationForGroupCreation`

The `onboardmg` parameter accepts string value of Management Group ID that will be configured as `defaultManagementGroup`.
The `requireAuthorizationForGroupCreation` parameter accepts bool value. 


| Parameter Name                         | Description                                                                                             |
| :--------------------------------------| :------------------------------------------------------------------------------------------------------ |
| `onboardmg`                            | Settings that sets the default Management Group under which new subscriptions get added in this tenant. |
| `requireAuthorizationForGroupCreation` | Indicates whether RBAC access is required upon group creation under the root Management Group. [More info](https://docs.microsoft.com/en-us/rest/api/managementgroups/hierarchy-settings/create-or-update?tabs=HTTP#request-body)                                                    |

**Important** 
- Make sure to provide appropriate value for `onboardmg` to meet your organization's need.

Here's an example of specifying `onboardmg`:

<details>

<summary>Parameter JSON format</summary>

```json
"onboardmg": {
  "value": "mg-A2g-Landing-Zones"
}
```

</details>

Here's an example of specifying `requireAuthorizationForGroupCreation`:

<details>

<summary>Parameter JSON format</summary>

```json
"requireAuthorizationForGroupCreation": {
  "value": true
}
```

</details>


### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **1 - management group**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.


