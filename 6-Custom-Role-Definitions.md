### Important Files and their locations for this step.

|  Type                  |  Location                                         |
|:-----------------------|:--------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/6-custom-role-definitions.yml` |
| Bicep template file    | `./eslz/roles/mgRoleDefinitions.bicep`            |
| Bicep parameters file  | `./eslz/roles/.parameters/mgRoleDefinitions.json` |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/roles/.parameters/mgRoleDefinitions.json`

| Parameter Name                    | Description                               |
| :---------------------------------| :-----------------------------------------|
| `mgRbacRoleDefinitions`           | Array of Custom RBAC role Definitions     |

### This workflow carries out following tasks.

1. [Create Custom RBAC Role Definition(s) at Management Group Scope](#1-create-custom-rbac-role-definitions-at-management-group-scope)

## 1. Create Custom RBAC Role Definition(s) at Management Group Scope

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


| Custom Role Definition Name                         | Description                                                                                                            |
| :---------------------------------------------------| :----------------------------------------------------------------------------------------------------------------------|
| Network management (NetOps)                         | Platform-wide global connectivity management: Virtual networks, UDRs, NSGs, NVAs, VPN, Azure ExpressRoute, and others. |
| Security operations (SecOps)                        | Security administrator role with a horizontal view across the entire Azure estate and the Azure Key Vault purge policy |
| Application owners (DevOps/AppOps)                  | Contributor role granted for application/operations team at resource group level                                       |
| Subscription owner                                  | Delegated role for subscription owner derived from subscription Owner role                                             |
| Deploy Private Endpoint - Networking Permissions    | Allows you to configure virtual NIC representing Private Endpoint and link it to specific Virtual Network's subnet     |
| Deploy Private Endpoint - Private DNS A Contributor | Allows you to manage DNS A records for Private Endpoint(s)                                                             |


## Role assignments considerations for Private Endpoints.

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