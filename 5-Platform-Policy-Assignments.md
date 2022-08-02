### Important Files and their locations for this step.

|  Type                  |  Location                                                                    |
|:-----------------------|:-----------------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/eslz-mg-policy-assignment.yml`                            |
| Bicep template file    | `./eslz/managementServices/mg.policy.assignment.bicep`                       |
| Bicep parameters file  | `./eslz/managementServices/.parameters/mg.policy.assignment.parameters.json` |

### The Bicep parameters file contains following parameters.

| Parameter Name                       | Description                                                                                  |
| :------------------------------------| :--------------------------------------------------------------------------------------------|
| `policyAssignments`           | Array of individual Policy & Policy-Set assignment configuration including assignment scope         |

### This workflow carries out following tasks.

1. [Create Policy Assignment at MG Scope](#1-create-policy-assignment-at-mg-scope)


## 1. Create Policy Assignment at MG Scope

**Module (policyAssignment_mg)** - This part of the Bicep code will create Custom Policy & Policy-Set Assignments at **Management Group (mg-A2g)** scope. It iterates over `policyAssignments` parameter defined in `mg.policy.assignment.parameters.json` file to Custom Policy & Policy-Set Assignments.

Here's an example of `policyAssignments` parameter to **assign Custom Policy Definition**:

<details>

<summary>Parameter JSON format</summary>

```json
"policyAssignments": {
    "value": [
        {                    
            "name": "Deploy-AzActivity-Log",
            "description": "Ensures that Activity Log Diagnostics settings are set to push logs into Log Analytics workspace.",
            "displayName": "Deploy Diagnostic Settings for Activity Log to Log Analytics workspace",
            "policyDefinitionId": "/providers/Microsoft.Authorization/policyDefinitions/2465583e-4e78-4c15-b6be-a36cbc7c8b0f",
            "parameters": {
                "effect": {
                    "value": "DeployIfNotExists"
                },
                "logAnalytics": {
                    "value": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourcegroups/rg-ccs-prod-usva-siem/providers/microsoft.operationalinsights/workspaces/log-ccs-prod-usva-logs"
                }
            },
            "nonComplianceMessage": "Activity Logs must be sent to Log Ananlytics Workspace.",                    
            "enforcementMode": "Default",
            "metadata": {},                    
            "scope": null,
            "notScopes": [],
            "location": "usgovvirginia",
            "identity": "SystemAssigned",                    
            "roleDefinitionIds": [
                "/providers/microsoft.authorization/roleDefinitions/749f88d5-cbae-40b8-bcfc-e573ddc772fa",
                "/providers/microsoft.authorization/roleDefinitions/92aaf0da-9dab-42b6-94a3-d43ce8d16293"
                ],
                "managementGroupId": "mg-A2g"
        }
    ]      
}
```
</details>


Here's an example of `policyAssignments` parameter to **assign Custom Policy-Set Definition**:

<details>

<summary>Parameter JSON format</summary>

```json
"policyAssignments": {
    "value": [
        {
            "name": "NIST-SP-800-171-Rev-2",
            "description": "This initiative includes policies that address a subset of NIST SP 800-171 Rev. 2 requirements. Policies may be added or removed in future releases. For more information, visit https://aka.ms/nist800171r2-initiative.",
            "displayName": "NIST SP 800-171 Rev. 2",
            "policyDefinitionId": "/providers/Microsoft.Authorization/policySetDefinitions/03055927-78bd-4236-86c0-f36125a10dc9",
            "parameters": {
                "logAnalyticsWorkspaceIDForVMAgents": {
                    "value": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourcegroups/rg-ccs-prod-usva-siem/providers/microsoft.operationalinsights/workspaces/log-ccs-prod-usva-logs"
                },
                "membersToExcludeInLocalAdministratorsGroup": {
                    "value": "john@contoso.com"
                },                            
                "membersToIncludeInLocalAdministratorsGroup": {
                    "value": "admin@contoso.com"
                }
            },
            "nonComplianceMessage": "NIST SP 800-171 Rev. 2 must be enabled",                    
            "enforcementMode": "Default",
            "metadata": {},                    
            "scope": null,
            "notScopes": [],
            "location": "usgovvirginia",
            "identity": "SystemAssigned",                                        
            "roleDefinitionIds": [
                "/providers/microsoft.authorization/roleDefinitions/b24988ac-6180-42a0-ab88-20f7382dd24c"
                ],
            "managementGroupId": "mg-A2g"
        }

    ]      
}
```
</details>