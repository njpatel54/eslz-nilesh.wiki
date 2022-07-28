### Management Groups

GitHub Workflow file  - **.github/workflows/1-management-groups.yml**

Bicep deployment file - **./eslz/managementGroups/deploy.bicep**

Bicep parameters file - **./eslz/managementGroups/.parameters/parameters.json**

|  Name                  |  Location                                                 |
|:-----------------------|:----------------------------------------------------------|
| GitHub Workflow file   | **.github/workflows/1-management-groups.yml**             |
| Bicep deployment file  | **./eslz/managementGroups/deploy.bicep**                  |
| Bicep parameters file  | **./eslz/managementGroups/.parameters/parameters.json**   |

This workflow carries out following tasks.

1. Create Management Groups
2. Create Role Assignments for Management Groups
3. Move Subscriptions to Management Groups
4. Create Role Assignments for Subscriptions
5. Retrieve Tenant Root Management Group
6. Configure Default Management Group Settings


### Parameter Usage: `addressPrefixes`

The `addressPrefixes` parameter accepts a JSON Array of string values containing the IP Address Prefixes for the Virtual Network (vNet).

Here's an example of specifying a single Address Prefix:


<details>

<summary>Parameter JSON format</summary>

```json
"addressPrefixes": {
    "value": [
        "10.1.0.0/16"
    ]
}
```

</details>