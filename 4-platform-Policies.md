### Important Files and their locations for this step.

|  Type                  |  Location                                              |
|:-----------------------|:-------------------------------------------------------|
| GitHub Workflow file   | .github/workflows/eslz-platform-policy-definitions.yml |
| Bicep template file    | ./eslz/managementServices/customPolicyDefinition.bicep |
| Policy Definitions     | ./eslz/managementServices/policy/policyDefinitions/    |
| PolicySet Definitions  | ./eslz/managementServices/policy/policySetDefinitions/ |

### This workflow carries out following tasks.

1. [Create Custom Policy Defintions](#1-create-custom-policy-defintions)
2. [Create Custom Policy-Set Defintions](#2-create-custom-policy-set-defintions)

### Variables

We are defining two variables.

1. Variable containing all **Custom Policy Definitions** info. Below is an example of **one** custom policy definition defined through variable. One can add as many policy definitions as needed.

```json
var customPolicyDefinitions = [
  {
    name: 'Append-AppService-httpsonly'
    definition: json(loadTextContent('policy/policyDefinitions/policy-def-Append-AppService-httpsonly.json'))
  }
]
```

2. Variable containing all **Custom Policy-Set Definitions** info. Below is an example of **one** custom policy-set definition defined through variable. One can add as many policy-set definitions as needed.

```json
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



## 1. Create Custom Policy Defintions

## 2. Create Custom Policy-Set Defintions