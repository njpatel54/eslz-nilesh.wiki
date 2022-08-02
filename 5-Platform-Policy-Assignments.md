### Important Files and their locations for this step.

|  Type                  |  Location                                                                  |
|:-----------------------|:---------------------------------------------------------------------------|
| GitHub Workflow file   | .github/workflows/eslz-mg-policy-assignment.yml                            |
| Bicep template file    | ./eslz/managementServices/mg.policy.assignment.bicep                       |
| Bicep parameters file  | ./eslz/managementServices/.parameters/mg.policy.assignment.parameters.json |

### This workflow carries out following tasks.

1. [Create Policy Assignment at MG Scope](#1-create-policy-assignment-at-mg-scope)
2. [Create Custom Policy-Set Defintions](#2-create-custom-policy-set-defintions)


## 1. Create Policy Assignment at MG Scope

**Module (policyAssignment_mg)** - This part of the Bicep code will create Custom Policy Assignments at Management Group s. It iterates over `customPolicyDefinitions` variable defined in `./eslz/managementServices/customPolicyDefinition.bicep` file to create Custom Policy Definitions.


## 2. Create Custom Policy-Set Defintions

**Module (policySetDefinitions)** - This part of the Bicep code will Custom Policy-Set Definitions. It iterates over `customPolicySetDefinitions` variable defined in `./eslz/managementServices/customPolicyDefinition.bicep` file to create Custom Policy-Set Definitions.