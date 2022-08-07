### Important Files and their locations for this step.

|  Type                  |  Location                                             |
|:-----------------------|:------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/7-custom-role-assignments.yml`     |
| Bicep template file    | `./eslz/roles/customRoleAssingments.bicep`            |
| Bicep parameters file  | `./eslz/roles/.parameters/customRoleAssignments.json` |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/roles/.parameters/customRoleAssignments.json`

| Parameter Name                    | Description                           |
| :---------------------------------| :-------------------------------------|
| `mgRoleAssignments`           | Array of Custom RBAC role Definitions     |
| `subRoleAssignments`           | Array of Custom RBAC role Definitions    |
| `rgRoleAssignments`           | Array of Custom RBAC role Definitions     |

### This workflow carries out following tasks.

1. [Create Role Assignments at Management Group Scope](#1-create-role-assignments-at-management-group-scope)
1. [Create Role Assignments at Subscription Scope](#2-create-role-assignments-at-subscription-scope)
1. [Create Role Assignments at Resource Group Scope](#3-create-role-assignments-at-resource-group-scope)

## 1. Create Role Assignments at Management Group Scope


## 2. Create Role Assignments at Subscription Scope


## 3. Create Role Assignments at Resource Group Scope