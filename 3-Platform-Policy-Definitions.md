### Important Files and their locations for this step.

|  Type                        |  Location                                                |
|:-----------------------------|:---------------------------------------------------------|
| GitHub Workflow file         | `.github/workflows/4-platform-policy-definitions.yml`    |
| Bicep template file          | `./eslz/policy/customPolicyDefinition.bicep` <br> `./eslz/policy/customPolicyDiagLaw.bicep`  <br> `./eslz/policy/customPolicyDiagStgAcct.bicep` |
| Policy Definitions folder    | `./eslz/policy/policyDefinitions/`                       |
| PolicySet Definitions folder | `./eslz/policy/policySetDefinitions/`                    |

**Note** - To avoid [template limits](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/azure-subscription-service-limits#template-limits) we need to separate out custom policy defition creation in 3 separate modules - thereby 3 Bicep template files listed above.

**Folder --> ./eslz/managementServices/policy/policyDefinitions/**  
  - Contains json file(s) representing Policy Definitions
     - e.g. <Policy_Definition_FileName>.json

**Folder --> ./eslz/managementServices/policy/policySetDefinitions/** 
  - Contains json file(s) representing Policy-Set Definitions
      - e.g. <PolicySet_Definition_FileName>.json 

  - Contains json file(s) with parameters for each of the policy definitions in policy-set
      - e.g. <PolicySet_Definition_FileName>.parameters.json


| Folder                                                        | Contains                                                      |  Example                                            |
|:--------------------------------------------------------------|:--------------------------------------------------------------|:----------------------------------------------------|
| `./eslz/managementServices/policy/**policyDefinitions/**`         | json file(s) representing Policy Definitions                  | `<Policy_Definition_FileName>.json`                 |

| Folder                                                        | Contains                                                      |  Example                                            |
|:--------------------------------------------------------------|:--------------------------------------------------------------|:----------------------------------------------------|
| `./eslz/managementServices/policy/policySetDefinitions/`      | - json file(s) representing Policy-Set Definitions <br> - json file(s) with parameters for each of the policy definitions in policy-set              | `<PolicySet_Definition_FileName>.json` <br> `<PolicySet_Definition_FileName>.parameters.json`                |

### Custom Policy & Policy-Set Definition Location

Our **Custom Policy & Policy-Set Definitions** are created/saved at **Management Group (mg-A2g)**. So they can be assigned to resources within child management groups and all of its child resources. More info on [Definition Location](https://docs.microsoft.com/en-us/azure/governance/policy/concepts/scope#definition-location).

### Parameter values provided through GitHub Secrets in Workflow
GitHub Workflow file - `.github/workflows/4-platform-policy-definitions.yml`

| Parameter Name                          | GitHub Secret Name                |
| :---------------------------------------| :-------------------------------- |
| `location`                              | `AZURE_LOCATION`                  |
| `targetMgId`                            | `AZURE_MG_TOP`                    |

### Variables

We are defining two variables.

#### 1. Variable `customPolicyDefinitions`

Variable containing all **Custom Policy Definitions** info. Below is an example of **one** custom policy definition defined through variable. One can add as many policy definitions as needed.

Here's an example of `customPolicyDefinitions` variable:

<details>

<summary>Variable format</summary>

```powershell
var customPolicyDefinitions = [
  {
    name: 'Append-AppService-httpsonly'
    definition: json(loadTextContent('policy/policyDefinitions/policy-def-Append-AppService-httpsonly.json'))
  }
]
```
</details>

#### 2. Variable `customPolicySetDefinitions`

Variable containing all **Custom Policy-Set Definitions** info. Below is an example of **one** custom policy-set definition defined through variable. One can add as many policy-set definitions as needed.

Here's an example of `customPolicySetDefinitions` variable:

<details>

<summary>Variable format</summary>

```powershell
var customPolicySetDefinitions = [
  {
    name: 'Deploy-Sql-Security'
    setDefinition: json(loadTextContent('policy/policySetDefinitions/policy-defset-Deploy-Sql-Security.json'))
    setChildDefinitions: [
      {
        definitionReferenceId: 'SqlDbAuditingSettingsDeploySqlSecurity'
        definitionId: '${targetMgResourceId}/providers/Microsoft.Authorization/policyDefinitions/Deploy-Sql-AuditingSettings'
        definitionParameters: json(loadTextContent('policy/policySetDefinitions/policy-defset-Deploy-Sql-Security.parameters.json')).SqlDbAuditingSettingsDeploySqlSecurity.parameters
      }
      {
        definitionReferenceId: 'SqlDbSecurityAlertPoliciesDeploySqlSecurity'
        definitionId: '${targetMgResourceId}/providers/Microsoft.Authorization/policyDefinitions/Deploy-Sql-SecurityAlertPolicies'
        definitionParameters: json(loadTextContent('policy/policySetDefinitions/policy-defset-Deploy-Sql-Security.parameters.json')).SqlDbSecurityAlertPoliciesDeploySqlSecurity.parameters
      }
      {
        definitionReferenceId: 'SqlDbTdeDeploySqlSecurity'
        definitionId: '${targetMgResourceId}/providers/Microsoft.Authorization/policyDefinitions/Deploy-Sql-Tde'
        definitionParameters: json(loadTextContent('policy/policySetDefinitions/policy-defset-Deploy-Sql-Security.parameters.json')).SqlDbTdeDeploySqlSecurity.parameters
      }
      {
        definitionReferenceId: 'SqlDbVulnerabilityAssessmentsDeploySqlSecurity'
        definitionId: '${targetMgResourceId}/providers/Microsoft.Authorization/policyDefinitions/Deploy-Sql-vulnerabilityAssessments'
        definitionParameters: json(loadTextContent('policy/policySetDefinitions/policy-defset-Deploy-Sql-Security.parameters.json')).SqlDbVulnerabilityAssessmentsDeploySqlSecurity.parameters
      }
    ]
  }
]
```
</details>

## This workflow carries out following tasks.

1. [Create Custom Policy Defintions](#1-create-custom-policy-defintions)
2. [Create Custom Policy-Set Defintions](#2-create-custom-policy-set-defintions)

## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

### 1. Create Custom Policy Defintions

**Module (policyDefinitions)** - This part of the Bicep code will create Custom Policy Definitions. It iterates over `customPolicyDefinitions` variable defined in `./eslz/policy/customPolicyDefinition.bicep` file to create Custom Policy Definitions.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| policyDefinitions      | `./eslz/modules/authorization/policyDefinitions/managementGroup/deploy.bicep`   |

### 2. Create Custom Policy-Set Defintions

**Module (policySetDefinitions)** - This part of the Bicep code will Custom Policy-Set Definitions. It iterates over `customPolicySetDefinitions` variable defined in `./eslz/policy/customPolicyDefinition.bicep` file to create Custom Policy-Set Definitions.

| Module Symbolic Name   |  Module Template File                                                           |
|:-----------------------|:--------------------------------------------------------------------------------|
| policySetDefinitions   | `./eslz/modules/authorization/policySetDefinitions/managementGroup/deploy.bicep`|


### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **4 - platform policy definitions**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.