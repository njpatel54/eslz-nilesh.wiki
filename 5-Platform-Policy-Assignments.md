### Important Files and their locations for this step.

|  Type                  |  Location                                                                    |
|:-----------------------|:-----------------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/5-platform-policy-assignments.yml`                        |
| Bicep template file    | `./eslz/policy/policy.assignment.bicep`                                      |
| Bicep parameters file  | `./eslz/policy/.parameters/mg.policy.assignment.parameters.json` <br> `./eslz/policy/.parameters/sub.policy.assignment.parameters.json` <br> `./eslz/policy/.parameters/rg.policy.assignment.parameters.json` | 

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/policy/.parameters/mg.policy.assignment.parameters.json`

| Parameter Name                  | Description                                                                                  |
| :-------------------------------| :--------------------------------------------------------------------------------------------|
| `mgPolicyAssignments`           | Array of individual Policy & Policy-Set assignment configurations at Management Group scope  |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/policy/.parameters/sub.policy.assignment.parameters.json`

| Parameter Name                  | Description                                                                                  |
| :-------------------------------| :--------------------------------------------------------------------------------------------|
| `subPolicyAssignments`           | Array of individual Policy & Policy-Set assignment configurations at Subscription scope     |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/policy/.parameters/rg.policy.assignment.parameters.json`

| Parameter Name                  | Description                                                                                  |
| :-------------------------------| :--------------------------------------------------------------------------------------------|
| `rgPolicyAssignments`           | Array of individual Policy & Policy-Set assignment configurations at Resource Group scope    |

## This workflow carries out following tasks.

1. [Create Policy Assignment at Management Group Scope](#1-create-policy-assignment-at-management-group-scope)
2. [Create Policy Assignment at Subscription Scope](#2-create-policy-assignment-at-subscription-scope)
3. [Create Policy Assignment at Resource Group Scope](#3-create-policy-assignment-at-resource-group-scope)

## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)


### 1. Create Policy Assignment at Management Group Scope

**Module (policyAssignment_mg)** - This part of the Bicep code will create Custom Policy & Policy-Set Assignments at **Management Group (mg-A2g)** scope. It iterates over `mgPolicyAssignments` parameter defined in `mg.policy.assignment.parameters.json` file to create Custom Policy & Policy-Set Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| policyAssignment_mg    | `./eslz/modules/authorization/policyAssignments/managementGroup/deploy.bicep`   |

Here's an example of `mgPolicyAssignments` parameter to **assign Custom Policy Definition(s)**:

<details>

<summary>Parameter JSON format</summary>

```json
"mgPolicyAssignments": {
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

Here's an example of `mgPolicyAssignments` parameter to **assign Custom Policy-Set Definition(s)**:

<details>

<summary>Parameter JSON format</summary>

```json
"mgPolicyAssignments": {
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

### 2. Create Policy Assignment at Subscription Scope

**Module (policyAssignment_sub)** - This part of the Bicep code will create Custom Policy & Policy-Set Assignments at **Subscription** scope. It iterates over `subPolicyAssignments` parameter defined in `sub.policy.assignment.parameters.json` file to create Custom Policy & Policy-Set Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| policyAssignment_sub   | `./eslz/modules/authorization/policyAssignments/subscription/deploy.bicep`      |

Here's an example of `subPolicyAssignments` parameter to **assign Custom Policy Definition(s)**:

<details>

<summary>Parameter JSON format</summary>

```json
"subPolicyAssignments": {
    "value": [
        {                    
            "name": "Deploy-NSGFlowLogs-TrafficAnalytics",
            "description": "Deploys NSG flow logs and traffic analytics to a storageaccountid with a specfied retention period.",
            "displayName": "Deploys NSG flow logs and traffic analytics",
            "policyDefinitionId": "/providers/Microsoft.Management/managementGroups/mg-A2g/providers/Microsoft.Authorization/policyDefinitions/Deploy-Nsg-FlowLogs",
            "parameters": {
                "effect": {
                    "value": "DeployIfNotExists"
                },
                "storageAccountResourceId": {
                    "value": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-prod-usva-siem/providers/Microsoft.Storage/storageAccounts/stccsprodusva3o3x"
                }
            },
            "nonComplianceMessage": "NSG must be configured for Flow Logs and traffic analytics to a storageaccountid with a specfied retention period.",                    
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
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        }
    ]
}
```
</details>


Here's an example of `subPolicyAssignments` parameter to **assign Custom Policy-Set Definition(s)**:

<details>

<summary>Parameter JSON format</summary>

```json
"subPolicyAssignments": {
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
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        } 
    ]
}
```
</details>

### 3. Create Policy Assignment at Resource Group Scope

**Module (policyAssignment_rg)** - This part of the Bicep code will create Custom Policy & Policy-Set Assignments at **Subscription** scope. It iterates over `rgPolicyAssignments` parameter defined in `rg.policy.assignment.parameters.json` file to create Custom Policy & Policy-Set Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| policyAssignment_rg    | `./eslz/modules/authorization/policyAssignments/resourceGroup/deploy.bicep`     |

Here's an example of `rgPolicyAssignments` parameter to **assign Custom Policy Definition(s)**:

<details>

<summary>Parameter JSON format</summary>

```json
"rgPolicyAssignments": {
    "value": [
        {                    
            "name": "Deploy-NSGFlowLogs-TrafficAnalytics",
            "description": "Deploys NSG flow logs and traffic analytics to a storageaccountid with a specfied retention period.",
            "displayName": "Deploys NSG flow logs and traffic analytics",
            "policyDefinitionId": "/providers/Microsoft.Management/managementGroups/mg-A2g/providers/Microsoft.Authorization/policyDefinitions/Deploy-Nsg-FlowLogs",
            "parameters": {
                "effect": {
                    "value": "DeployIfNotExists"
                },
                "storageAccountResourceId": {
                    "value": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-prod-usva-siem/providers/Microsoft.Storage/storageAccounts/stccsprodusva3o3x"
                }
            },
            "nonComplianceMessage": "NSG must be configured for Flow Logs and traffic analytics to a storageaccountid with a specfied retention period.",                    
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
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "resourceGroupName": "rg-ccs-prod-usva-siem"
        }
    ]
}
```
</details>


Here's an example of `rgPolicyAssignments` parameter to **assign Custom Policy-Set Definition(s)**:

<details>

<summary>Parameter JSON format</summary>

```json
"rgPolicyAssignments": {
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
            "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
            "resourceGroupName": "rg-ccs-prod-usva-siem"
        } 
    ]
}
```
</details>

### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **5 - platform policy assignments**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.