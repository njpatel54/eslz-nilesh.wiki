### Important Files and their locations for this step.

|  Type                  |  Location                                                                                                        |
|:-----------------------|:-----------------------------------------------------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/8-landing-zone.yml`                                                                           |
| Bicep template file    | `./eslz/landingZones/deploy.bicep`                                                                               |
| Bicep parameters file  | `./eslz/landingZones/.parameters/parameters.json` <br> `./eslz/platformVNets/.parameters/privateDNSZones.json` <br> `./eslz/platformVNets/.parameters/fwpolicyRuleCollectionGroups.json` |
| json file for Tags     | `./eslz/landingZones/lzTags.json`                                                                                |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/platformVNets/.parameters/parameters.json`

| Parameter Name                       | Description                                                                 |
| :------------------------------------| :---------------------------------------------------------------------------|
| `billingAccount`                     | Billing Account Number                                                      |
| `enrollmentAccount`                  | Enrollment Account Number                                                   |
| `subscriptionAlias`                  | Subscription Alias                                                          |
| `subscriptionDisplayName`            | Subscription Display Name                                                   |
| `subscriptionWorkload`               | Subscription Workload                                                       |
| `managementGroupId`                  | Management Group ID under which newly created Subscription will be moved    |
| `subscriptionOwnerId`                | Subscription Owner ID - UPN                                                 |
| `suffix`                             | Suffix                                                                      |
| `lzSqlDeploy`                        | Bool to deploy "lzSql" module or not                                        |
| `lzVmsDeploy`                        | Bool to deploy "lzVms" module or not                                        |
| `lzSaDeploy`                         | Bool to deploy "lzSa" module or not                                         |
| `lzAkvDeploy`                        | Bool to deploy "lzAkv" module or not                                        |
| `subRoleAssignments`                 | Subscription Role Assignments                                               |
| `rgRoleAssignments`                  | Resource Group Role Assignments                                             |
| `budgets`                            | Budgets                                                                     |
| `diagSettingName`                    | Diagnostic Settings Name                                                    |
| `networkSecurityGroups`              | Network Security Groups                                                     |
| `routes`                             | Routes for Route Table                                                      |
| `vNets`                              | Virtual Networks                                                            |
| `storageaccount_sku`                 | Storage Account SKU                                                         |
| `blobServices`                       | Storage Account blob services configuration                                 |
| `fileServices`                       | Storage Account file services configuration                                 |
| `tableServices`                      | Storage Account table services configuration                                |
| `queueServices`                      | Storage Account queue services configuration                                |
| `stgGroupIds`                        | Storage Account sub-resource IDs for Private Endpoint creation              |
| `publicNetworkAccessForIngestion`    | Public Network Access setting for Ingestion (LAW)                           |
| `publicNetworkAccessForQuery`        | Public Network Access setting for Query (LAW)                               |
| `keyVaultNetworkAcls`                | Key Vault Network ACLs                                                      |
| `sqlAdministratorLogin`              | Azure SQL Adminstrator Login ID                                             |
| `sqlAdministratorLoginPassword`      | Azure SQL Adminstrator Password                                             |
| `administrators`                     | Azure SQL Administrators Configuration                                      |
| `databases`                          | Azure SQL Databases configuration                                           |  
| `virtualMachines`                    | Azure Virtual Machines configuration                                        |
| `softwareUpdateConfigurations`       | Deployment Schedules for Update Management                                  |
| `defenderSecurityContactProperties`  | Defender for Cloud Security Contact Properties                              |
| `dataConnectorsSubs`                 | Sentinel Data Connectors to be configred at Subscription scope level        |
| `actionGroups`                       | Action Groups to be utilized for Alert Notifications                        |
| `projowner`                          | Project Owner (e.g. `ccs`, `proj`)                                          |
| `region`                             | Region (e.g. `usva`, `ustx`, `usaz`)                                        |
| `platformProjOwner`                  | Parameter to be used to reference resource names deployed at platform level |
| `platformOpScope`                    | Parameter to be used to reference resource names deployed at platform level |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/platformVNets/.parameters/privateDNSZones.json`

We are utilizing same file as in [5 - Platform VNets](https://github.com/njpatel54/eslz-nilesh/wiki/5-Platform-VNets#the-bicep-parameters-file-contains-following-parameters-2).

### Parameter values provided through GitHub Secrets in Workflow
GitHub Workflow file - `.github/workflows/8-landing-zone.yml`

| Parameter Name                          | GitHub Secret Name                |
| :---------------------------------------| :-------------------------------- |
| `location`                              | `AZURE_LOCATION`                  |
| `connsubid`                             | `AZURE_CONNSUBSCRIPTIONID`        |
| `mgmtsubid`                             | `AZURE_MGMTSUBSCRIPTIONID`        |


### Tags

`lzTags.json` is located at **./eslz/landingZones/lzTags.json** and contains all the tags that will be utilized for different Azure resoruces. Currently, we have tags grouped under parameter called `lzTags` for all platform resoruces/deployments. Aditional parameter can be created to group tags for additional needs.

**Important** 
- `SecurityContactEmail` & `TechContactEmail` must be replaced with appropriate e:mail address.

Here's an example of `lzTags.json` file:

<details>

<summary>Parameter JSON format</summary>

```json
{
  "lzTags": {
    "value": {
        "Customer": "LZ Customer",
        "ProjectID": "LZ01",
        "ProjectName": "LZ Prod Workload",
        "SecurityContactEmail": "your@email.com",
        "TechContactEmail": "your@email.com"
    }
  }
}
```
</details>

**Action** Update `lzTags.json` file with appropriate names/values to reflect your deplyment needs.

### Variables

1. `tags` variable is created using contnet from `tag.json` file.

    **var tags = json(loadTextContent('lzTags.json'))**

2. `combinedTags` variable is created by combining two values (`dynamictags` & `tags.lzTags.value`) using `union` function. This varibale will be used to assign tags to all Azure Resoruces created in this step.

    **var combinedTags = union(dynamictags, tags.lzTags.value)**


## Pre-requistes - You must complete these pre-requisites steps before proceeding further.

1.  [Create AAD Security Groups & Retrieve `objectId` for RBAC Role Assignments](#1-create-aad-security-groups--retrieve-objectid-for-rbac-role-assignments)
2.  [Create & Update Landing Zone Parameter file](#2-create--update-landing-zone-parameter-file)
3.  [Create & Update Landing Zone Tags file](#3-create--update-landing-zone-tags-file)
4.  [Create & Update Landing Zone Policy Assignment Parameters file](#4-create--update-landing-zone-policy-assignment-parameters-file)

### 1. Create AAD Security Groups & Retrieve `objectId` for RBAC Role Assignments

If you are deploying Landing Zone called **lzxx** then create following AAD Security Groups for Role Assignments purpose.

**Important** - Make sure to replace **xx** with appropriate values before running the commands.

```powershell
az ad group create --display-name "lzxx Sub Contributor" --mail-nickname "lzxxSubContributor"
az ad group create --display-name "lzxx Sub Owner" --mail-nickname "lzxxSubOwner"
az ad group create --display-name "lzxx Backup Contributor" --mail-nickname "lzxxBackupContributor"
az ad group create --display-name "lzxx Private Endpoint Creators" --mail-nickname "lzxxPrivateEndpointCreators"
az ad group create --display-name "lzxx SQL Server Admins" --mail-nickname "lzxxSQLServerAdmins"
az ad group create --display-name "lzxx Cost Management Reader" --mail-nickname "lzxxCostManagementReader"
az ad group create --display-name "lzxx Cost Management Contributor" --mail-nickname "lzxxCostManagementContributor"
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "lzxx Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
```

Once above groups are created then retrieve their `objectId` by running following commands. 

```powerhell 
az ad group list --display-name "lzxx Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Backup Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx SQL Server Admins" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Cost Management Reader" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Cost Management Contributor" --query "[].{ID:id}" -o tsv
```


### 2. Create & Update Landing Zone Parameter file

**Important** - You must create and update Landing Zone paramete file in `./eslz/landingZones/lzParameterFiles` folder. 

1. Create Landing Zone parameters file. (Note - If you have created Landing Zone Subscription called **lzxx** then your parameter file needs to named as `lzxx.parameters.json`.)

2. Once `lzxx.parameters.json` file is created, copy all the content from `./eslz/landingZones/.parameters/parameters.json` file into your newly created file.

3. Make necessary parameters updates in `lzxx.parameters.json` and save the file. 

4. Now, copy all the updated content from `lzxx.parameters.json` file and then overwrite content into `./eslz/landingZones/.parameters/parameters.json` file.

### 3. Create & Update Landing Zone Tags file

**Important** - You must create and update Landing Zone tags file in `./eslz/landingZones/lzTagsFiles` folder. 

1. Create Landing Zone tags file. (Note - If you have created Landing Zone Subscription called **lzxx** then your parameter file needs to named as `lzxx.lzTags.json`.)

2. Once `lzxx.lzTags.json` file is created, copy all the content from `./eslz/landingZones/lzTags.json` file into your newly created file.

3. Make necessary updates in `lzxx.lzTags.json` file with appropriate key/pair tag values and save the file.

4. Now, copy all the updated content from `lzxx.lzTags.json` file and then overwrite content into `./eslz/landingZones/lzTags.json` file.

**Important** - One of the tag called "projectID" is being also used in one of the Policy Assigment so keep the value format consistent as shown below. Make sure to replace **XX** with appropriate values before running the commands.

```json
"ProjectID": "lzxx"
```

### 4. Create & Update Landing Zone Policy Assignment Parameters file

**Important** - You must create and update Landing Zone paramete file in `./eslz/landingZones/lzParameterFiles` folder. 

1. Create Landing Zone Policy Assignment parameters file. (Note - If you have created Landing Zone Subscription called **lzxx** then your parameter file needs to named as `lzxx.policy.assignment.parameters.json`.)

2. Once `lzxx.policy.assignment.parameters.json` file is created, copy all the content from `./eslz/landingZones/.parameters/policy.assignment.parameters.json` file into your newly created file.

3. Make necessary parameters updates in `lzxx.policy.assignment.parameters.json` and save the file. 

4. Now, copy all the updated content from `lzxx.policy.assignment.parameters.json` file and then overwrite content into `./eslz/landingZones/.parameters/policy.assignment.parameters.json` file.

## This workflow carries out following tasks

**Important** - Make sure that you have completed [Post Deplpoyment Task - Create Key Vault Secrets](https://github.com/njpatel54/eslz-nilesh/wiki/2-Management-Services#2-post-deplpoyment-task---create-key-vault-secrets) step before moving forward. This is the required pre-reuisite for this workflow.


1.  [Retrieve an exisiting Key Vault (From Management Subscription)](#1-retrieve-an-exisiting-key-vault-from-management-subscription)
2.  [Retrieve an existing Log Analytics Workspace (Sentinel - From Management Subscription)](#2-retrieve-an-existing-log-analytics-workspace-sentinel---from-management-subscription)
3.  [Create Subscription](#3-create-subscription)
    - 3.1 [Create Subscription]()
    - 3.1 [Move Subscription to Management Group]()
4.  [Create Resoruce Groups](#4-create-resoruce-groups)
    - 4.1 [Create Resoruce Groups]()
    - 4.2 [Create Role Assignments for Resoruce Group]()
5.  [Create Log Analytics Workspace](#5-create-log-analytics-workspace)
    - 5.1 [Create Log Analytics Workspace]()
6.  [Configure Subscription](#6-configure-subscription)
    - 6.1 [Create Role Assignments for Subscription]()
    - 6.2 [Configure Diagnostics Settings for Subscriptions]()
    - 6.3 [Configure Tags for Subscription]()
7.  [Create Virtual Network](#7-create-virtual-network)
    - 7.1 [Create Route Table (Connectivity Subscription)]()
    - 7.2 [Create Virtual Network]()
    - 7.3 [Create Network Security Group(s)]()
    - 7.4 [Attach NSG & Route Table to Subnets]()
8.  [Update Virtual Network Links on Private DNS Zones](#8-update-virtual-network-links-on-private-dns-zones)
    - 8.1 [Update Virtual Network Links on Provate DNS Zones]()
9.  [Create Storage Account](#9-create-storage-account)
    - 9.1 [Create Storage Account]()
    - 9.2 [Create Private Endpoint for Storage Account]()
10. [Create Azure Key Vault](#10-create-azure-key-vault)
    - 10.1 [Create Azure Key Vault]()
    - 10.2 [Create Private Endpoint for Key Vault]()
11. [Create SQL Server(s)](#11-create-sql-server)
    - 11.1 [Create Primary Azure SQL Server]()
    - 11.2 [Create Secondary Azure SQL Server]()
    - 11.3 [Create Azure SQL Database]()
    - 11.4 [Create Azure SQL Server Failover Group]()
12. [Create Virtual Machine(s)](#12-create-virtual-machines)
    - 12.1 [Retrieve an exisiting Key Vault (From Management Subscription)]()
    - 12.2 [Create Virtual Machines]()
13. [Create Recovery Services Vault](#13-create-recovery-services-vault)
    - 13.1 [Create Recovery Services Vault]()
    - 13.2 [Create Role Assignment for Recovery Services Vault's System Managed Identity (PrivateDNSZones RG)]()
    - 13.3 [Create Role Assignment for Recovery Services Vault's System Managed Identity (VNet RG)]()
    - 13.4 [Create Role Assignment for Recovery Services Vault's System Managed Identity (MGMT RG)]()
    - 13.5 [Create Private Endpoint for Recovery Services Vault]()
14. [Create Software Update Management Configuration](#14-create-software-update-management-configuration)
    - 14.1 [Create Automation Account Software Update Configuration]()
15. [Create Disk Accesses Resource](#15-create-disk-accesses-resource)
    - 15.1 [Create Disk Access Resoruce]()
    - 15.2 [Create Private Endpoint for Disk Access Resource]()
16. [Configure Defender for Cloud](#16-configure-defender-for-cloud)
    - 16.1 [Configure Defender for Cloud]()
17. [Configure Sentinel Data Connectors - Subscription Level](#17-configure-sentinel-data-connectors---subscription-level)
18. [Create Action Group(s)](#18-create-action-groups)
    - 18.1 [Create Action Group(s)]()
19. [Create Alerts](#19-create-alerts)
    - 19.1 [Create Activity Log Alert Rules]()
    - 19.2 [Create Service Health Alert Rules]()
    - 19.3 [Create Metric Alert Rules - All Resources in Subscription]()
20. [Update Firewall Policy Rule Collection Groups](#20-update-firewall-policy-rule-collection-groups)
    - 20.1 [Update Firewall Policy Rule Collection Groups]()


## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

## Each of the steps below describes parameter(s) that is/are relevant to that step. You must update each of the parameter(s) with appropriate values to reflect your deplyment needs before GitHub Workflow execution.

### 1. Retrieve an exisiting Key Vault (From Management Subscription)

**Resource (akv)** - This part of the code retrieves existing **Key Vault** created in **Management Subscription** in earlier step. Key Vault contains several secrets that will be utilized by Azure resources during their creation/configuration.

### 2. Retrieve an existing Log Analytics Workspace (Sentinel - From Management Subscription)

### 3. Create Subscription

**Module (sub)** - This part of the Bicep code will create **Azure Subscription** using `billingAccount`, `enrollmentAccount`, `subscriptionAlias`, `subscriptionDisplayName`, `subscriptionWorkload`, `managementGroupId` and `subscriptionOwnerId` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| sub                    | `./eslz/landingZones/wrapperModule/createSub.bicep`                          |

Here's an example of specifying `billingAccount`, `enrollmentAccount`, `subscriptionAlias`, `subscriptionDisplayName`, `subscriptionWorkload`, `managementGroupId` and `subscriptionOwnerId`:

**Important** 
- `billingAccount`, `enrollmentAccount`, `subscriptionAlias`, `subscriptionDisplayName`, `subscriptionWorkload`, `managementGroupId` and `subscriptionOwnerId` must be configured with appropriate values.

<details>

<summary>Parameter JSON format</summary>

```json
"billingAccount": {
    "value": "xxxxxxxx"
},
"enrollmentAccount": {
    "value": "xxxxxx"
},
"subscriptionAlias": {
    "value": "mySubscription"
},
"subscriptionDisplayName": {
    "value": "mySubscription"
},
"subscriptionWorkload": {
    "value": "Production"
},
"managementGroupId": {
    "value": "mg-A2g-Landing-Zones"
},
"subscriptionOwnerId": {
    "value": "your@email.com"
}
```

</details>

### 4. Create Resoruce Groups

**Module (rgs)** - This part of the Bicep code will create **Resoruce Groups** using `resoruceGroups` and `rgRoleAssignments` parameters defined in `deploy.bicep` file and `parameters.json` file respectively.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rgs                    | `./eslz/landingZones/wrapperModule/resourceGroup.bicep`                          |

Here's an example of `resoruceGroups` parameter.

<details>

<summary>Parameter JSON format</summary>

```powershell
param wlRgName string = 'rg-${projowner}-${opscope}-${region}-wl01'

param vnetRgName string = 'rg-${projowner}-${opscope}-${region}-vnet'

param resourceGroups array = [
  wlRgName
  vnetRgName
]
```

</details>

Here's an example of `rgRoleAssignments` parameter.

**Important** 
- `roleDefinitionIdOrName` and `principalIds` must be configured with appropriate values.

<details>

<summary>Parameter JSON format</summary>

```json
"rgRoleAssignments": {
    "value": [
    {
        "subscriptionId": "",
        "resourceGroupName": "rg-ccs-prod-usva-vnet",
        "description": "Deploy Private Endpoint - Networking Permissions",
        "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        ]
    }
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                            |
| :---------------------------| :------------------------------- |:-------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`     | `subscriptionId` output of `sub` module|

### 5. Create Log Analytics Workspace

**Module (lzLoga)** - This part of the Bicep code will create **Log Analytics Workspace** using `publicNetworkAccessForIngestion` and `publicNetworkAccessForQuery` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzLoga                 | `./eslz/landingZones/wrapperModule/logAnalytics.bicep`                       |

Here's an example of specifying `publicNetworkAccessForIngestion` and `publicNetworkAccessForQuery`:

<details>

<summary>Parameter JSON format</summary>

```json
"publicNetworkAccessForIngestion": {
    "value": "Disabled"
},
"publicNetworkAccessForQuery": {
    "value": "Disabled"
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                            |
| :---------------------------| :------------------------------- |:-------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`     | `subscriptionId` output of `sub` module|

### 6. Configure Subscription

**Module (subConfig)** - This part of the Bicep code will create **Log Analytics Workspace** using `subRoleAssignments` and `diagSettingName` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| subConfig              | `./eslz/landingZones/wrapperModule/subconfig.bicep`                          |

Here's an example of specifying `subRoleAssignments` and `diagSettingName`:

**Important** 
- `roleDefinitionIdOrName` and `principalIds` must be configured with appropriate values.

<details>

<summary>Parameter JSON format</summary>

```json
"subRoleAssignments": {
    "value": [
    {
        "roleDefinitionIdOrName": "Contributor",
        "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        ]
    },
    {
        "description": "Subscription owner",
        "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        ]
    }
    ]
},
"diagSettingName": {
    "value": "logging-diagSetting-local"
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                               |
| :---------------------------| :------------------------------- |:----------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`     | `subscriptionId` output of `sub` module   |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`  | `logaResoruceId` output of `lzLoga` module|

### 7. Create Virtual Network

**Module (lzVnet)** - This part of the Bicep code will create **Virtual Network** using `vnetName`, `vnetAddressPrefixes`, `subnets`, `virtualNetworkPeerings`, `networkSecurityGroups` and `diagSettingName` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzVnet                 | `./eslz/landingZones/wrapperModule/virtualNetwork.bicep`                     |

Here's an example of specifying `vnetName`, `vnetAddressPrefixes`, `subnets`, `virtualNetworkPeerings`, `networkSecurityGroups` and `diagSettingName`:

**Important** 
- `vnetName` must be configured with appripriate value. 
- `vnetAddressPrefixes` & `addressPrefix` must be configured with appropriate Address Prefixes. 
- `remoteVirtualNetworkId` under `virtualNetworkPeerings` must be configured with `resourceId` of **Hub Virtual Network**. 

<details>

<summary>Parameter JSON format</summary>

```json
"networkSecurityGroups": {
    "value": [
    {
        "name": "nsg-css-prod-usva-vms",
        "securityRules": [
        {
            "name": "AllowInboundBastionHostTraffic",
            "description": "Controls inboud traffic from Bastion Host",
            "properties": {
            "access": "Allow",
            "direction": "Inbound",
            "priority": 120,
            "sourceAddressPrefix": "xx.xx.xx.xx/xx",
            "destinationAddressPrefix": "*",
            "protocol": "Tcp",
            "sourcePortRange": "*",
            "destinationPortRanges": [
                "3389",
                "22"
            ]
            }
        }
        ],
        "roleAssignments": []
    }
    ]
},
"vnetName": {
    "value": "vnet-ccs-prod-usva-lz01"
},
"vnetAddressPrefixes": {
    "value": [
    "xx.xx.xx.xx/xx"
    ]
},
"subnets": {
    "value": [
    {
        "name": "snet-ccs-prod-usva-app",
        "addressPrefix": "xx.xx.xx.xx/xx",
        "serviceEndpoints": [
        {
            "service": "Microsoft.EventHub"
        },
        {
            "service": "Microsoft.KeyVault"
        },
        {
            "service": "Microsoft.Storage"
        },
        {
            "service": "Microsoft.Sql"
        },
        {
            "service": "Microsoft.Web"
        }
        ],
        "privateEndpointNetworkPolicies": "Disabled",
        "privateLinkServiceNetworkPolicies": "Enabled"
    },
    {
        "name": "snet-ccs-prod-usva-data",
        "addressPrefix": "xx.xx.xx.xx/xx",
        "serviceEndpoints": [
        {
            "service": "Microsoft.EventHub"
        },
        {
            "service": "Microsoft.KeyVault"
        },
        {
            "service": "Microsoft.Storage"
        },
        {
            "service": "Microsoft.Sql"
        },
        {
            "service": "Microsoft.Web"
        }
        ],
        "privateEndpointNetworkPolicies": "Disabled",
        "privateLinkServiceNetworkPolicies": "Enabled"
    },
    {
        "name": "snet-ccs-prod-usva-mgmt",
        "addressPrefix": "xx.xx.xx.xx/xx",
        "serviceEndpoints": [
        {
            "service": "Microsoft.EventHub"
        },
        {
            "service": "Microsoft.KeyVault"
        },
        {
            "service": "Microsoft.Storage"
        },
        {
            "service": "Microsoft.Sql"
        },
        {
            "service": "Microsoft.Web"
        }
        ],
        "privateEndpointNetworkPolicies": "Disabled",
        "privateLinkServiceNetworkPolicies": "Enabled"
    },
    {
        "name": "snet-ccs-prod-usva-web",
        "addressPrefix": "xx.xx.xx.xx/xx",
        "serviceEndpoints": [
        {
            "service": "Microsoft.EventHub"
        },
        {
            "service": "Microsoft.KeyVault"
        },
        {
            "service": "Microsoft.Storage"
        },
        {
            "service": "Microsoft.Sql"
        },
        {
            "service": "Microsoft.Web"
        }
        ],
        "privateEndpointNetworkPolicies": "Disabled",
        "privateLinkServiceNetworkPolicies": "Enabled"
    }
    ]
},
"virtualNetworkPeerings": {
    "value": [
    {
        "remoteVirtualNetworkId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-prod-usva-vnet/providers/Microsoft.Network/virtualNetworks/vnet-ccs-prod-usva-conn",
        "allowForwardedTraffic": true,
        "allowGatewayTransit": false,
        "allowVirtualNetworkAccess": true,
        "useRemoteGateways": false,
        "remotePeeringEnabled": true,
        "remotePeeringAllowVirtualNetworkAccess": true,
        "remotePeeringAllowForwardedTraffic": true
    }
    ]
},
"diagSettingName": {
    "value": "logging-diagSetting-local"
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                               |
| :---------------------------| :------------------------------- |:----------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`     | `subscriptionId` output of `sub` module   |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`  | `logaResoruceId` output of `lzLoga` module|

### 8. Update Virtual Network Links on Private DNS Zones

### 9. Create Storage Account

**Module (lzSa)** - This part of the Bicep code will create **Storage Account** using `storageaccount_sku`, `stgGroupIds` and `diagSettingName` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzSa                 | `./eslz/landingZones/wrapperModule/storage.bicep`                              |

Here's an example of specifying `storageaccount_sku`, `stgGroupIds` and `diagSettingName` :

**Important** 
- `storageaccount_sku` must be configured with appripriate value. 
- `stgGroupIds` must be configured with appropriate Storage Account sub-resoruce names to create appropriate Private Endpoints. 

<details>

<summary>Parameter JSON format</summary>

```json
"storageaccount_sku": {
    "value": "Standard_LRS"
},
"stgGroupIds": {
    "value": [
    "blob",
    "table"
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                               |
| :---------------------------| :------------------------------- |:----------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`     | `subscriptionId` output of `sub` module   |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`  | `logaResoruceId` output of `lzLoga` module|


### 10. Create Azure Key Vault

**Module (lzAkv)** - This part of the Bicep code will create **Key Vault** using `networkAcls`parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzAkv                 | `./eslz/landingZones/wrapperModule/keyVault.bicep`                              |

Here's an example of specifying `networkAcls` :

<details>

<summary>Parameter JSON format</summary>

```json
"networkAcls": {
    "value": {
    "bypass": "AzureServices",
    "defaultAction": "Deny",
    "ipRules": [],
    "virtualNetworkRules": []
    }
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                               |
| :---------------------------| :------------------------------- |:----------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`     | `subscriptionId` output of `sub` module   |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`  | `logaResoruceId` output of `lzLoga` module|

### 11. Create SQL Server

**Module (lzSql)** - This part of the Bicep code will create **Key Vault** using `sqlAdministratorLogin`, `sqlAdministratorLoginPassword`, `administrators` and `databases` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzSql                  | `./eslz/landingZones/wrapperModule/sql.bicep`                                |

Here's an example of specifying `sqlAdministratorLogin`, `sqlAdministratorLoginPassword`, `administrators` and `databases` :

**Important** 
- `sid` and `tenantId` must be configured with appropriate values.

<details>

<summary>Parameter JSON format</summary>

```json
"sqlAdministratorLogin": {
    "value": "sqlAdministratorLogin"
},
"sqlAdministratorLoginPassword": {
    "value": "sqlAdministratorLoginPassword"
},
"administrators": {
    "value": {
    "administratorType": "ActiveDirectory",
    "azureADOnlyAuthentication": "false",
    "login": "IRAD01 SQL Server Admins",
    "principalType": "Group",
    "sid": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
    "tenantId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
    }
},
"databases": {
    "value": [
    {
        "name": "sqldb-ccs-prod-usva-lz01",
        "collation": "SQL_Latin1_General_CP1_CI_AS",
        "skuTier": "GeneralPurpose",
        "skuName": "GP_Gen5",
        "skuCapacity": 2,
        "skuFamily": "Gen5",
        "maxSizeBytes": 34359738368,
        "licenseType": "LicenseIncluded"
    }
    ]
}
```

</details>

We are fetching `sqlAdministratorLogin` and `sqlAdministratorLoginPassword` secret values using `getSecret` function.

**akv.getSecret(sqlAdministratorLogin)**
**akv.getSecret(sqlAdministratorLoginPassword)**

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                         | Description                                                 |
| :---------------------------| :-------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                  | `subscriptionId` output of `sub` module                     |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`               | `logaResoruceId` output of `lzLoga` module                  |
| `administratorLogin`        | `akv.getSecret(sqlAdministratorLogin)`        | Fetching `sqlAdministratorLogin` secret from `akv` resource |
| `administratorLoginPassword`| `akv.getSecret(sqlAdministratorLoginPassword)`| Fetching `sqlAdministratorLoginPassword` secret from `akv` resource | 

### 12. Create Virtual Machine(s)

**Module (lzVms)** - This part of the Bicep code will create **Virtual Machine** using `virtualMachines` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzVms                  | `./eslz/landingZones/wrapperModule/virtualMachine.bicep`                     |

Here's an example of specifying `virtualMachines` :

<details>

<summary>Parameter JSON format</summary>

```json
"virtualMachines": {
    "value": [
    {
        "osType": "Windows",
        "licenseType": "",
        "availabilityZone": 0,
        "operatingSystem": "Server2019",
        "virtualMachineSize": "Standard_DS2_v2",
        "vmAdmin": "vmAdmin",
        "vmAdminPassword": "vmAdminPassword",
        "dataDisks": [
        {
            "diskSizeGB": 64
        },
        {
            "diskSizeGB": 32
        }
        ],
        "extensionDependencyAgentConfig": {
        "value": {
            "enabled": true
        }
        },
        "extensionMonitoringAgentConfig": {
        "value": {
            "enabled": true
        }
        },
        "extensionAntiMalwareConfig": {
        "value": {
            "enabled": true,
            "settings": {
            "AntimalwareEnabled": "true",
            "Exclusions": {
                "Extensions": ".ext1;.ext2",
                "Paths": "c:\\excluded-path-1;c:\\excluded-path-2",
                "Processes": "excludedproc1.exe;excludedproc2.exe"
            },
            "RealtimeProtectionEnabled": "true",
            "ScheduledScanSettings": {
                "day": "7",
                "isEnabled": "true",
                "scanType": "Quick",
                "time": "120"
            }
            }
        }
        }
    },
    {
        "osType": "Linux",
        "licenseType": "",
        "availabilityZone": 1,
        "operatingSystem": "UbuntuServer1904",
        "virtualMachineSize": "Standard_DS2_v2",
        "vmAdmin": "vmAdmin",
        "vmAdminPassword": "vmAdminPassword",
        "dataDisks": [
        {
            "diskSizeGB": 64
        },
        {
            "diskSizeGB": 32
        }
        ],
        "extensionDependencyAgentConfig": {
        "value": {
            "enabled": true
        }
        },
        "extensionMonitoringAgentConfig": {
        "value": {
            "enabled": true
        }
        }
    }
    ]
}
```

</details>

We are fetching `vmAdmin` and `vmAdminPassword` secret values using `getSecret` function.

**akv.getSecret(virtualMachine.vmAdmin)**
**akv.getSecret(virtualMachine.vmAdminPassword)**

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                          | Description                                                 |
| :---------------------------| :--------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                   | `subscriptionId` output of `sub` module                     |
| `subnetResourceId`     | `resourceId(sub.outputs.subscriptionId, vnetRgName, 'Microsoft.Network/virtualNetworks/subnets', vnetName, lzVMsSubnetName)`                | `resourceId` of `lzVMsSubnetName` subnet                  |
| `vmAdmin`                   | `akv.getSecret(virtualMachine.vmAdmin)`        | Fetching `vmAdmin` secret from `akv` resource              |
| `vmAdminPassword`           | `akv.getSecret(virtualMachine.vmAdminPassword)`| Fetching `vmAdminPassword` secret from `akv` resource      | 

### 13. Create Recovery Services Vault

**Module (rsv)** - This part of the Bicep code will create **Recovery Services Vault**.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsv                    | `./eslz/landingZones/wrapperModule/recoveryServicesVault.bicep`              |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                         | Description                                                 |
| :---------------------------| :-------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                  | `subscriptionId` output of `sub` module                     |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`               | `logaResoruceId` output of `lzLoga` module                  |






### 14. Create Software Update Management Configuration

### 15. Create Disk Accesses Resource

### 16. Configure Defender for Cloud

### 17. Configure Sentinel Data Connectors - Subscription Level

### 18. Create Action Group(s)

### 19. Create Alerts

### 20. Update Firewall Policy Rule Collection Groups



### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **8 - landing zone**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.