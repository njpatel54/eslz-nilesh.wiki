### Management Groups

|  Type                  |  Location                                                 |
|:-----------------------|:----------------------------------------------------------|
| GitHub Workflow file   | **.github/workflows/1-management-groups.yml**             |
| Bicep deployment file  | **./eslz/managementGroups/deploy.bicep**                  |
| Bicep parameters file  | **./eslz/managementGroups/.parameters/parameters.json**   |

This workflow carries out following tasks.

1. [Create Management Groups](#create-management-groups)
2. [Create Role Assignments for Management Groups](#create-role-assignments-for-management-groups)
3. [Move Subscriptions to Management Groups](#move-subscriptions-to-management-groups)
4. [Create Role Assignments for Subscriptions](#create-role-assignments-for-subscriptions)
5. [Retrieve Tenant Root Management Group](#retrieve-tenant-root-management-group)
6. [Configure Default Management Group Settings](#configure-default-management-group-settings)

The Bicep parameters file

| Parameter Name                         | Description |
| :--------------------------------------| :-- |
| `onboardmg`                            | Settings that sets the default Management Group under which new subscriptions get added in this tenant. |
| `requireAuthorizationForGroupCreation` | Indicates whether RBAC access is required upon group creation under the root Management Group. [More info](https://docs.microsoft.com/en-us/rest/api/managementgroups/hierarchy-settings/create-or-update?tabs=HTTP#request-body)|
| `managementGroups`                     | Array of Management Groups hierarchy |
| `subscriptions`                        | Array of Platform Subscription IDs and corresponding Management Group |
| `tenantid`                             | Azure AD Tenant ID |
| `mgRoleAssignments`                    | Array of Role Assignemnts to be created at Management Group scope |
| `subRoleAssignments`                   | Array of Role Assignemnts to be created at Subscription scope |

### Create Management Groups

This part of the Bicep code iterates over `managementGroups` parameter defined in `parameters.json` to create Management Groups hierarchy.

#### Parameter Usage: `managementGroups`

The `managementGroups` parameter accepts a JSON Array containing the Management Groups (name, displayName, parentId).

**Important** - `parentId` must be replaced with ID of default **Tenant Root Group** management group. (Note - In some organiztion this default **Tenant Root Group** may have renamed.)

Here's an example of specifying a `managementGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
    "managementGroups": {
      "value": [
        {
          "name": "mg-A2g",
          "displayName": "mg-A2g",
          "parentId": "<xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx>"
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

### Create Role Assignments for Management Groups

This part of the Bicep code iterates over `mgRoleAssignments` parameter defined in `parameters.json` to create Role Assignments at Management Group scope.

#### Parameter Usage: `managementGroups`

The `mgRoleAssignments` parameter accepts a JSON Array containing one or more Role Assignments (managementGroupName, roleDefinitionIdOrName, principalIds).

**Important** - `principalIds` must be replaced with ID of default **Tenant Root Group** management group. (Note - In some organiztion this default **Tenant Root Group** may have renamed.)

Here's an example of specifying a `managementGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
    "mgRoleAssignments": {
      "value": [
        {
          "managementGroupName": "mg-A2g",
          "roleDefinitionIdOrName": "Management Group Reader",
          "principalIds": [
            "22892111-6354-43e4-95d8-ce4e8741b018"
          ]
        },
        {
          "managementGroupName": "mg-A2g",
          "roleDefinitionIdOrName": "Management Group Contributor",
          "principalIds": [
            "2e10cea8-b422-4643-bb44-28d625d83ce9"
          ]
        }
      ]
    }
```

</details>

### Move Subscriptions to Management Groups

### Create Role Assignments for Subscriptions

### Retrieve Tenant Root Management Group

### Configure Default Management Group Settings