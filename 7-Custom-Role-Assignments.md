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

### This workflow carries out following tasks.

1. [Create Role Assignments at Management Group Scope](#1-create-role-assignments-at-management-group-scope)
1. [Create Role Assignments at Subscription Scope](#2-create-role-assignments-at-subscription-scope)
1. [Create Role Assignments at Resource Group Scope](#3-create-role-assignments-at-resource-group-scope)

## 1. Create Role Assignments at Management Group Scope

**Module (mgRbac)** - This part of the Bicep code will create **Custom Role Assignments** at **Management Group (mg-A2g)** scope. It iterates over `mgRoleAssignments` parameter defined in `customRoleAssignments.json` file to create Custom Role Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| mgRbac                 | `./eslz/modules/authorization/roleAssignments/managementGroup/deploy.bicep`     |

Here's an example of `mgRoleAssignments` parameter to create **Custom Role Assignments**:

**Important** 
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.
- `roleDefinitionIdOrName` must be configured with appropriate value of the `roleDefinitionId` or `roleDefinitionName`.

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


## 2. Create Role Assignments at Subscription Scope


## 3. Create Role Assignments at Resource Group Scope