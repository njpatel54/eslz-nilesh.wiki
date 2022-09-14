## Management Group level Role Assignments

| Parameter Name                    | Group Name                               | Role Assignment Scope            | Role Name                   |
| :---------------------------------| :--------------------------------------- |:-------------------------------- |:--------------------------- |
| `mgRoleAssignments`               | Management Group Reader                  | mg-A2g                           | Reader                      |
| `mgRoleAssignments`               | Management Group Contributor             | mg-A2g                           | Contributor                 |


```powershell
az ad group create --display-name "Management Group Reader" --mail-nickname "ManagementGroupReader"
az ad group create --display-name "Management Group Contributor" --mail-nickname "ManagementGroupContributor"
```
## Subscription level Role Assignments

| Parameter Name                    | Group Name                               | Role Assignment Scope            | Role Name                   |
| :---------------------------------| :--------------------------------------- |:-------------------------------- |:--------------------------- |
| `subRoleAssignments`              | Management Sub Contributor               | Management Subscription          | Contributor                 |
| `subRoleAssignments`              | Connectivity Sub Contributor             | Connectivity Subscription        | Contributor                 |
| `subRoleAssignments`              | Identity Sub Contributor                 | Identity Subscription            | Contributor                 |
| `subRoleAssignments`              | Shared Services Sub Contributor          | Shared Services Subscription     | Contributor                 |
| `subRoleAssignments`              | Sandbox Sub Contributor                  | Sandbox Subscription             | Contributor                 |

```powershell
az ad group create --display-name "Management Sub Contributor" --mail-nickname "ManagementSubContributor"
az ad group create --display-name "Connectivity Sub Contributor" --mail-nickname "ConnectivitySubContributor"
az ad group create --display-name "Identity Sub Contributor" --mail-nickname "IdentitySubContributor"
az ad group create --display-name "Shared Services Sub Contributor" --mail-nickname "SharedServicesSubContributor"
az ad group create --display-name "Sandbox Sub Contributor" --mail-nickname "SandboxSubContributor"
```

| Parameter Name                    | Group Name                               | Role Assignment Scope            | Role Name             |
| :---------------------------------| :--------------------------------------- |:-------------------------------- |:--------------------- |
| `subRoleAssignments`              | Management Sub Owner                     | Management Subscription          | Owner                 |
| `subRoleAssignments`              | Connectivity Sub Owner                   | Connectivity Subscription        | Owner                 |
| `subRoleAssignments`              | Identity Sub Owner                       | Identity Subscription            | Owner                 |
| `subRoleAssignments`              | Shared Services Sub Owner                | Shared Services Subscription     | Owner                 |
| `subRoleAssignments`              | Sandbox Sub Owner                        | Sandbox Subscription             | Owner                 |

```powershell
az ad group create --display-name "Management Sub Owner" --mail-nickname "ManagementSubOwner"
az ad group create --display-name "Connectivity Sub Owner" --mail-nickname "ConnectivitySubOwner"
az ad group create --display-name "Identity Sub Owner" --mail-nickname "IdentitySubOwner"
az ad group create --display-name "Shared Services Sub Owner" --mail-nickname "SharedServicesSubOwner"
az ad group create --display-name "Sandbox Sub Owner" --mail-nickname "SandboxSubOwner"
```

## Role Assignments related to Privated Endpoint configuration

| Group Name                                | Role Assignment Scope            | Resource Group Name      | Role Name (Custom)                                   |
| :---------------------------------------- |:-------------------------------- |:------------------------ |:---------------------------------------------------- |
| Private Endpoint Creators                 | Connectivity Subscription        | rg-ccs-prod-usva-dnsz    | Deploy Private Endpoint - Private DNS A Contributor  |
| Management Private Endpoint Creators      | Management Subscription          | rg-ccs-prod-usva-vnet    | Deploy Private Endpoint - Networking Permissions     |
| Connectivity Private Endpoint Creators    | Connectivity Subscription        | rg-ccs-prod-usva-vnet    | Deploy Private Endpoint - Networking Permissions     |
| Identity Private Endpoint Creators        | Identity Subscription            | rg-ccs-prod-usva-vnet    | Deploy Private Endpoint - Networking Permissions     |
| Shared Services Private Endpoint Creators | Shared Services Subscription     | rg-ccs-prod-usva-vnet    | Deploy Private Endpoint - Networking Permissions     |
| Sandbox Private Endpoint Creators         | Sandbox Subscription             | rg-ccs-prod-usva-vnet    | Deploy Private Endpoint - Networking Permissions     |

```powershell
az ad group create --display-name "Private Endpoint Creators" --mail-nickname "PrivateEndpointCreators" 
az ad group create --display-name "Management Private Endpoint Creators" --mail-nickname "ManagementPrivateEndpointCreators" 
az ad group create --display-name "Connectivity Private Endpoint Creators" --mail-nickname "ConnectivityPrivateEndpointCreators"
az ad group create --display-name "Identity Private Endpoint Creators" --mail-nickname "IdentityPrivateEndpointCreators"
az ad group create --display-name "Shared Services Private Endpoint Creators" --mail-nickname "SharedServicesPrivateEndpointCreators"
az ad group create --display-name "Sandbox Private Endpoint Creators" --mail-nickname "SandboxPrivateEndpointCreators"
```

| Group Name                  | Group Members                    | 
| :---------------------------|:-------------------------------- |
| Private Endpoint Creators   | Management Private Endpoint Creators <br> Connectivity Private Endpoint Creators  <br> Identity Private Endpoint Creators  <br> Shared Services Private Endpoint Creators  <br> Sandbox Private Endpoint Creators        | 

```powershell
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Management Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Connectivity Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Identity Private Endpoint Creators"  --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Shared Services Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "Sandbox Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
```

## Role Assignments related to Bastion Host

| Group Name                                | Role Assignment Scope            | Resource Group Name      | Role Name (Custom)   |
| :---------------------------------------- |:-------------------------------- |:------------------------ |:-------------------- |
| Bastion Host Reader                       | Connectivity Subscription        | rg-ccs-prod-usva-vnet    | Bastion Host Reader  |

```powershell
az ad group create --display-name "Bastion Host Reader" --mail-nickname "BastionHostReader" 
```

## Role Assignments related to Security Admin, Application Owners & Network Admins

| Group Name                  | Role Assignment Scope            | Role Name (Custom)                  |
| :---------------------------|:-------------------------------- |:----------------------------------- |
| Security Admins             | mg-A2g                           | Security operations (SecOps)        |
| Application Owners          | mg-A2g                           | Application owners (DevOps/AppOps)  |
| Network Admins              | mg-A2g                           | Network management (NetOps)         |

```powershell
az ad group create --display-name "Security Admins" --mail-nickname "SecurityAdmins"
az ad group create --display-name "Application Owners" --mail-nickname "ApplicationOwners"
az ad group create --display-name "Network Admins" --mail-nickname "NetworkAdmins"
```

## Retrieve Custom Role Definition `id`


```powershell
az role definition list --custom-role-only true --name "Subscription owner" --query "[].{ID:id}" -o tsv
az role definition list --custom-role-only true --name "Network management (NetOps)" --query "[].{ID:id}" -o tsv
az role definition list --custom-role-only true --name "Security operations (SecOps)" --query "[].{ID:id}" -o tsv
az role definition list --custom-role-only true --name "Application owners (DevOps/AppOps)" --query "[].{ID:id}" -o tsv
az role definition list --custom-role-only true --name "Deploy Private Endpoint - Networking Permissions" --query "[].{ID:id}" -o tsv
az role definition list --custom-role-only true --name "Deploy Private Endpoint - Private DNS A Contributor" --query "[].{ID:id}" -o tsv
az role definition list --custom-role-only true --name "Bastion Host Reader" --query "[].{ID:id}" -o tsv
```

## Retrieve Security Groups `objectId`

```powershell
az ad group list --display-name "Management Group Reader" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Group Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Connectivity Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Identity Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Shared Services Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Sandbox Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Connectivity Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Identity Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Shared Services Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Sandbox Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Management Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Connectivity Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Identity Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Shared Services Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Sandbox Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Bastion Host Reader" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Security Admins" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Application Owners" --query "[].{ID:id}" -o tsv
az ad group list --display-name "Network Admins" --query "[].{ID:id}" -o tsv
```

## Landing Zone - Subscription level Role Assignments

| Group Name                               | Role Assignment Scope            | Role Name                                       |
| :--------------------------------------- |:-------------------------------- |:----------------------------------------------- |
| LZ01 Sub Owner                           | LZ01 Subscription                | Subscription owner                              |
| LZ01 Sub Contributor                     | LZ01 Subscription                | Contributor                                     |
| LZ01 SQL Server Admins                   | Azure SQL Server                 | SQL Server AAD Administrator                    |
| LZ01 Backup Contributor                  | rg-ccs-sand-usva-mgmt            | Backup Contributor                              |

```powershell
az ad group create --display-name "LZ01 Sub Owner" --mail-nickname "LZ01SubOwner"
az ad group create --display-name "LZ01 Sub Contributor" --mail-nickname "LZ01SubContributor"
az ad group create --display-name "LZ01 SQL Server Admins" --mail-nickname "LZ01SQLServerAdmins"
az ad group create --display-name "LZ01 Backup Contributor" --mail-nickname "LZ01BackupContributor"
```
## Landing Zone - Role Assignments related to Privated Endpoint configuration

| Group Name                                | Role Assignment Scope            | Resource Group Name      | Role Name (Custom)                                   |
| :---------------------------------------- |:-------------------------------- |:------------------------ |:---------------------------------------------------- |
| LZ01 Private Endpoint Creators            | LZ01 Subscription                | rg-ccs-prod-usva-vnet    | Deploy Private Endpoint - Networking Permissions     |

```powershell
az ad group create --display-name "LZ01 Private Endpoint Creators" --mail-nickname "LZ01PrivateEndpointCreators"
```

| Group Name                  | Group Members                    | 
| :---------------------------|:-------------------------------- |
| Private Endpoint Creators   | LZ01 Private Endpoint Creators   | 

```powershell
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "LZ01 Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
```

<!-- 
az ad group list --display-name "LZ03 Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "LZ03 Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "LZ03 SQL Server Admins" --query "[].{ID:id}" -o tsv
az ad group list --display-name "LZ03 Backup Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "LZ03 Private Endpoint Creators" --query "[].{ID:id}" -o tsv


az ad group create --display-name "LZ03 Sub Owner" --mail-nickname "LZ03SubOwner"
az ad group create --display-name "LZ03 Sub Contributor" --mail-nickname "LZ03SubContributor"
az ad group create --display-name "LZ03 SQL Server Admins" --mail-nickname "LZ03SQLServerAdmins"
az ad group create --display-name "LZ03 Backup Contributor" --mail-nickname "LZ03BackupContributor"
az ad group create --display-name "LZ03 Private Endpoint Creators" --mail-nickname "LZ03PrivateEndpointCreators"
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "LZ03 Private Endpoint Creators" --query "[].{ID:id}" -o tsv)

-->