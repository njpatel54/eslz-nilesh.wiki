
| Parameter Name                    | Group Name                               | Role Assignment Scope            | Role Name                   |
| :---------------------------------| :--------------------------------------- |:-------------------------------- |:--------------------------- |
| `mgRoleAssignments`               | Management Group Reader                  | mg-A2g                           | Reader                      |
| `mgRoleAssignments`               | Management Group Contributor             | mg-A2g                           | Contributor                 |


```powershell
az ad group create --display-name "Management Group Reader" --mail-nickname "ManagementGroupReader"
az ad group create --display-name "Management Group Contributor" --mail-nickname "ManagementGroupContributor"
```

| Parameter Name                    | Group Name                               | Role Assignment Scope            | Role Name                   |
| :---------------------------------| :--------------------------------------- |:-------------------------------- |:--------------------------- |
| `subRoleAssignments`              | Management Sub Contributor               | Management Subscription          | Contributor                 |
| `subRoleAssignments`              | Connectivity Sub Contributor             | Connectivity Subscription        | Contributor                 |
| `subRoleAssignments`              | Identity Sub Reader                      | Identity Subscription            | Contributor                 |
| `subRoleAssignments`              | Shared Services Sub Contributor          | Shared Services Subscription     | Contributor                 |
| `subRoleAssignments`              | Sandbox Sub Reader                       | Sandbox Subscription             | Contributor                 |

```powershell
az ad group create --display-name "Management Sub Contributor" --mail-nickname "ManagementSubContributor"
az ad group create --display-name "Connectivity Sub Contributor" --mail-nickname "ConnectivitySubContributor"
az ad group create --display-name "Identity Sub Contributor" --mail-nickname "IdentitySubContributor"
az ad group create --display-name "Shared Services Sub Contributor" --mail-nickname "SharedServicesSubContributor"
az ad group create --display-name "Sandbox Sub Contributor" --mail-nickname "SandboxSubContributor"
```