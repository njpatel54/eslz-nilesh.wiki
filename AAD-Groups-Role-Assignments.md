
| Parameter Name - `mgRoleAssignments`                   |
| :------------------------------------------------------| 
| Parameter Name                    | Group Name                               | Role Assignment Scope            | Role Name                   |
| :---------------------------------| :--------------------------------------- |:-------------------------------- |:--------------------------- |
| `mgRoleAssignments`               | Management Group Reader                  | mg-A2g                           | Reader                      |
| `mgRoleAssignments`               | Management Group Contributor             | mg-A2g                           | Contributor                 |
| `subRoleAssignments`              | Management Sub Contributor               | Management Subscription          | Contributor                 |
| `subRoleAssignments`              | Connectivity Sub Contributor             | Connectivity Subscription        | Contributor                 |
| `subRoleAssignments`              | Identity Sub Reader                      | Identity Subscription            | Contributor                 |
| `subRoleAssignments`              | Shared Services Sub Contributor          | Shared Services Subscription     | Contributor                 |
| `subRoleAssignments`              | Sandbox Sub Reader                       | Sandbox Subscription             | Contributor                 |

```powershell
az ad group create --display-name "Management Group Reader" --mail-nickname "ManagementGroupReader"
az ad group create --display-name "Management Group Contributor" --mail-nickname "ManagementGroupContributor"
```