### Important Files and their locations for this step.

|  Type                  |  Location                                                                                                        |
|:-----------------------|:-----------------------------------------------------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/9-landing-zone-policy-assignment.yml`                                                         |
| Bicep template file    | `./eslz/landingZones/policy.assignment.bicep`                                                                    |
| Bicep parameters file  | `./eslz/landingZones/.parameters/policy.assignment.parameters.json`                                              |


### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/landingZones/.parameters/policy.assignment.parameters.json`  

| Parameter Name                  | Description                                                                                  |
| :-------------------------------| :--------------------------------------------------------------------------------------------|
| `deployVMBackup`                | Policy assignment configurations for `Deploy-VM-Backup` policy                               |

## Pre-requistes - You must complete these pre-requisites steps before proceeding further.

1.  [Update `policy.assignment.bicep` file](#1-update-policyassignmentbicep-file)

### 1. Update `policy.assignment.bicep` file

Update following parameter in `policy.assignment.bicep` file with `subscriptionId` value of your newly created subscription. File is lcoated at `./eslz/landingZones/policy.assignment.bicep`.

```json
param subscriptionId string = 'xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx'
```


## This workflow carries out following tasks

1. [Create Policy Assignment & Remediation for Exisiting Resources](#1-create-policy-assignment--remediation-for-exisiting-resources)

## Steps to Run a GitHub Workflow

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)


### 1. Create Policy Assignment & Remediation for Exisiting Resources

**Module (policyAssignment)** - This part of the Bicep code will create Custom Policy & Policy-Set Assignments at **Subscription** scope. It iterates over all parameters (representing single policy and/or polisySet definitions) defined in `policy.assignment.parameters.json` file to create Custom Policy & Policy-Set Assignments.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| policyAssignment       | `./eslz/landingZones/policy.assignment.bicep`                                   |

Here's an example of one of the policy assignment parameter called `deployVMBackup` to **assign Custom Policy Definition(s)**:

**Important** 
- `backupPolicyId` must be configured with appropriate `resourceId` representing backup policy configured for Recovery Services Vault in same subscription as VM.
- `inclusionTagName` and `inclusionTagValue` represents the tag key/pair values defined in `lzTags.json`. Make sure values are provided exactly same as in `lzTags.json` file.

<details>

<summary>Parameter JSON format</summary>

```json
{
    "name": "Deploy-VM-Backup",
    "description": "Enforce backup for all virtual machines by backing them up to an existing central recovery services vault in the same location and subscription as the virtual machine. Doing this is useful when there is a central team in your organization managing backups for all resources in a subscription. You can optionally include virtual machines containing a specified tag to control the scope of assignment. See https://aka.ms/AzureVMCentralBackupIncludeTag.",
    "displayName": "Configure backup on virtual machines with a given tag to an existing recovery services vault in the same location",
    "policyDefinitionId": "/providers/Microsoft.Management/managementGroups/mg-A2g/providers/Microsoft.Authorization/policyDefinitions/Deploy-VM-Backup",
    "parameters": {
        "effect": {
            "value": "DeployIfNotExists"
        },
        "vaultLocation": {
            "value": "usgovvirginia"
        },
        "inclusionTagName": {
            "value": "ProjectID"
        },
        "inclusionTagValue": {
            "value": [
                "lzxx"
            ]
        },
        "backupPolicyId": {
            "value": "/subscriptions/xxxxxx-xxxx-xxxx-xxxxxxxxx/resourcegroups/rg-lzxx-usva-mgmt/providers/microsoft.recoveryservices/vaults/rsv-lzxx-usva/backuppolicies/lzxxvmBackupPolicy"
        }
    },
    "nonComplianceMessage": "Virutal Machines must be backed up to Recovery Services Vault in the same location.",
    "enforcementMode": "Default",
    "metadata": {},
    "scope": null,
    "notScopes": [],
    "location": "usgovvirginia",
    "identity": "SystemAssigned",
    "roleDefinitionIds": [
        "/providers/microsoft.authorization/roleDefinitions/9980e02c-c2be-4d73-94e8-173b1dc7cf3c",
        "/providers/microsoft.authorization/roleDefinitions/5e467623-bb1f-42f4-a55d-6e525e11384b"
    ]
}
```

</details>

### Steps to Run a GitHub Workflow

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **9 - landing zone policy assignment**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.