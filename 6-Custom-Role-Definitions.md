### Important Files and their locations for this step.

|  Type                  |  Location                                                         |
|:-----------------------|:------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/6-custom-role-definitions.yml`                 |
| Bicep template file    | `./eslz/customRoleDefinitions/mgRoleDefinitions.bicep`            |
| Bicep parameters file  | `./eslz/customRoleDefinitions/.parameters/mgRoleDefinitions.json` |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/customRoleDefinitions/.parameters/mgRoleDefinitions.json`

| Parameter Name                    | Description                               |
| :---------------------------------| :-----------------------------------------|
| `mgRbacRoleDefinitions`           | Array of Custom RBAC role Definitions     |

### This workflow carries out following tasks.

1. [Create Custom RBAC Role Definition(s) at Management Group Scope](#1-create-custom-rbac-role-definitions-at-management-group-scope)

## 1. Create Custom RBAC Role Definition(s) at Management Group Scope

**Module (mgCustomRbac)** - This part of the Bicep code will create Custom Role Definitions. It iterates over `mgRbacRoleDefinitions` variable defined in `./eslz/customRoleDefinitions/.parameters/mgRoleDefinitions.json` file to create Custom Role Definitions.

| Module Symbolic Name   |  Module Template File                                    |
|:-----------------------|:-------------------------------------------------------- |
| mgCustomRbac           | `./eslz/customRoleDefinitions/mgRoleDefinitions.bicep`   |



### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/customRoleDefinitions/.parameters/mgRoleDefinitions.json`


The `mgRbacRoleDefinitions` parameter accepts a JSON Array containing the Network Security Groups (roleName, description, actions, notActions, assignableScopes, managementGroupId).

| Name                                                            | Description                                      |
| :---------------------------------------------------------------| :------------------------------------------------|
| `mgRbacRoleDefinitions`                                                          | Name of Network Security Group                   |



#### Parameter Usage: `mgRbacRoleDefinitions`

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
