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