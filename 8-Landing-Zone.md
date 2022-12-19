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
| `diagSettingName`                    | Diagnostic Settings Name                                                    |
| `routeTables`                        | Array of Route Tables                                                       |
| `networkSecurityGroups`              | Network Security Groups                                                     |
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
| `securityAlertPolicies`              | SQL Server Security Alert Policies                                          | 
| `vulnerabilityAssessmentsObj`        | SQL Server Vulnerability Assessment configuration                           |
| `virtualMachines`                    | Azure Virtual Machines configuration                                        |
| `softwareUpdateConfigurations`       | Deployment Schedules for Update Management                                  |
| `defenderSecurityContactProperties`  | Defender for Cloud Security Contact Properties                              |
| `dataConnectorsSubs`                 | Sentinel Data Connectors to be configred at Subscription scope level        |
| `actionGroups`                       | Action Groups to be utilized for Alert Notifications                        |
| `budgets`                            | Budgets                                                                     |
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
    - Create Subscription
    - Move Subscription to Management Group
4.  [Create Resoruce Groups](#4-create-resoruce-groups)
    - Create Resoruce Groups
    - Create Role Assignments for Resoruce Group
5.  [Create Log Analytics Workspace](#5-create-log-analytics-workspace)
    - Create Log Analytics Workspace
6.  [Configure Subscription](#6-configure-subscription)
    - Create Role Assignments for Subscription
    - Configure Diagnostics Settings for Subscriptions
    - Configure Tags for Subscription
7.  [Create Virtual Network](#7-create-virtual-network)
    - Create Route Table(s)
    - Create Network Security Group(s)
    - Create Virtual Network
    - Attach NSG & Route Table to Subnets
8.  [Update Virtual Network Links on Private DNS Zones](#8-update-virtual-network-links-on-private-dns-zones)
    - Update Virtual Network Links on Provate DNS Zones
9.  [Create Recovery Services Vault](#9-create-recovery-services-vault)
    - Create Recovery Services Vault
    - Create Recovery Services Vault's Backup Configuration
    - Create Role Assignment for Recovery Services Vault's System Managed Identity (PrivateDNSZones RG)
    - Create Role Assignment for Recovery Services Vault's System Managed Identity (VNet RG)
    - Create Role Assignment for Recovery Services Vault's System Managed Identity (MGMT RG)
    - Create Private Endpoint for Recovery Services Vault
10.  [Create Storage Account](#10-create-storage-account)
    - Create Storage Account
    - Create Private Endpoint for Storage Account
11. [Create Azure Key Vault](#11-create-azure-key-vault)
    - Create Azure Key Vault
    - Create Private Endpoint for Key Vault]()
12. [Create SQL Server(s)](#12-create-sql-server)
    - Create Primary Azure SQL Server
    - Create Secondary Azure SQL Server
    - Create Azure SQL Database
    - Create Azure SQL Server Failover Group
13. [Create Virtual Machine(s)](#13-create-virtual-machines)
    - Retrieve an exisiting Key Vault (From Management Subscription)]()
    - Create Virtual Machines
    - Configure Virtual Machine Backup
14. [Create Software Update Management Configuration](#14-create-software-update-management-configuration)
    - Create Automation Account Software Update Configuration
15. [Create Disk Accesses Resource](#15-create-disk-accesses-resource)
    - Create Disk Access Resoruce
    - Create Private Endpoint for Disk Access Resource
16. [Configure Defender for Cloud](#16-configure-defender-for-cloud)
    - Configure Defender for Cloud
17. [Configure Sentinel Data Connectors - Subscription Level](#17-configure-sentinel-data-connectors---subscription-level)
    - Create Sentinel Data Connetors at Subscription Level
18. [Create Action Group(s)](#18-create-action-groups)
    - Create Action Group(s)
19. [Create Alerts](#19-create-alerts)
    - Create Activity Log Alert Rules
    - Create Service Health Alert Rules
    - Create Metric Alert Rules - All Resources in Subscription
    - Create Alert Processing Rules (Add Action Groups)
    - Create Alert Processing Rules (Suppress Notifications)
20. [Create Budgets](#20-create-budgets)
    - Create Budget
21. [Update Firewall Policy Rule Collection Groups](#21-update-firewall-policy-rule-collection-groups)
    - Update Firewall Policy Rule Collection Groups


## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

## Each of the steps below describes parameter(s) that is/are relevant to that step. You must update each of the parameter(s) with appropriate values to reflect your deplyment needs before GitHub Workflow execution.

### 1. Retrieve an exisiting Key Vault (From Management Subscription)

**Resource (akv)** - This part of the code retrieves existing **Key Vault** created in **Management Subscription** in earlier steps. Key Vault contains several secrets that will be utilized by Azure resources during their creation/configuration.

### 2. Retrieve an existing Log Analytics Workspace (Sentinel - From Management Subscription)

**Resource (logaSentinel)** - This part of the code retrieves existing **Log Analytics Workspace** created in **Management Subscription** in earlier steps. 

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
        "description": "Subscription contributor",
        "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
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
    },
    {
        "description": "Backup Contributor",
        "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        ]
    },
    {
        "description": "Cost Management Contributor",
        "roleDefinitionIdOrName": "/providers/Microsoft.Authorization/roleDefinitions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        ]
    },
    {
        "description": "Cost Management Reader",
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

**Module (lzVnet)** - This part of the Bicep code will create **Virtual Network** using `vNets`, `routes`, `networkSecurityGroups` and `diagSettingName` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzVnet                 | `./eslz/landingZones/wrapperModule/virtualNetwork.bicep`                     |

Here's an example of specifying `vNets`, `routes`, `networkSecurityGroups` and `diagSettingName`:

<details>

<summary>Parameter JSON format</summary>

```json
"vNets": {
    "value": [
    {
        "name": "vnet-lz50-usva-01",
        "addressPrefixes": [
        "xx.xx.xx.xx/xx"
        ],
        "dnsServers": [
        "xx.xx.xx.xx"
        ],
        "subnets": [
        {
            "name": "snet-lz50-usva-app",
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
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableName": "rt-lz50-usva-0001",
            "networkSecurityGroupName": "nsg-lz50-usva-vms"
        },
        {
            "name": "snet-lz50-usva-data",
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
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableName": "rt-lz50-usva-0001",
            "networkSecurityGroupName": "nsg-lz50-usva-vms"
        },
        {
            "name": "snet-lz50-usva-mgmt",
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
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableName": "rt-lz50-usva-0001",
            "networkSecurityGroupName": "nsg-lz50-usva-vms"
        },
        {
            "name": "snet-lz50-usva-web",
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
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableName": "rt-lz50-usva-0001",
            "networkSecurityGroupName": "nsg-lz50-usva-vms"
        }
        ],
        "virtualNetworkPeerings": [
        {
            "remoteVirtualNetworkId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/virtualNetworks/vnet-ccs-test-usva-conn",
            "allowForwardedTraffic": true,
            "allowGatewayTransit": false,
            "allowVirtualNetworkAccess": true,
            "useRemoteGateways": false,
            "remotePeeringEnabled": true,
            "remotePeeringAllowVirtualNetworkAccess": true,
            "remotePeeringAllowForwardedTraffic": true
        }
        ]
    }
    ]
},
"routes": {
    "value": [
    {
        "name": "default",
        "properties": {
        "addressPrefix": "0.0.0.0/0",
        "nextHopIpAddress": "xx.xx.xx.xx",
        "nextHopType": "VirtualAppliance"
        }
    }
    ]
},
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

**Module (lzVnetLinks)** - This part of the Bicep code will create **Virtual Network Links** to each of the Private DNS Zones located in Connectivity Subscription by iterating over `privateDnsZones` parameter in 
`./eslz/platformVNets/.parameters/privateDNSZones.json`.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzVnetLinks            | `./eslz/landingZones/wrapperModule/virtualNetworkLinks.bicep`                |

### 9. Create Recovery Services Vault

**Module (lzRsv)** - This part of the Bicep code will create **Recovery Services Vault**.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzRsv                  | `./eslz/landingZones/wrapperModule/recoveryServicesVault.bicep`              |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                         | Description                                                 |
| :---------------------------| :-------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                  | `subscriptionId` output of `sub` module                     |
| `vnetName`                  | `lzVnet[0].outputs.vNetName`                  | `vNetName` output of `lzVnet` module                        |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`               | `logaResoruceId` output of `lzLoga` module                  |



### 10. Create Storage Account

**Module (lzSa)** - This part of the Bicep code will create **Storage Account** using `storageaccount_sku`, `blobServices`, `fileServices`, `tableServices`, `queueServices`, `stgGroupIds` and `diagSettingName` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzSa                 | `./eslz/landingZones/wrapperModule/storage.bicep`                              |

Here's an example of specifying `storageaccount_sku`, `blobServices`, `fileServices`, `tableServices`, `queueServices`, `stgGroupIds` and `diagSettingName`:

The `blobServices` parameter accepts a JSON Array containing the Containers (name, publicAccess & roleAssignments).

| Name                 | Description                          |
| :--------------------| :------------------------------------|
| `name`               | Name of the blob container           |
| `publicAccess`       | Blob Container public access config  |
| `roleAssignments`    | Blob Container Role assignments      |

The `fileServices` parameter accepts a JSON Array containing the Shares (name, shareQuota & roleAssignments).

| Name                 | Description                      |
| :--------------------| :--------------------------------|
| `name`               | Name of the file share           |
| `shareQuota`         | File share quota                 |
| `roleAssignments`    | File share Role assignments      |

The `tableServices` parameter accepts a JSON Array containing the tables (tables).

| Name                 | Description                  |
| :--------------------| :----------------------------|
| `tables`             | Name of the tables           |

The `queueServices` parameter accepts a JSON Array containing the queues (name, metadata & roleAssignments).

| Name                 | Description                 |
| :--------------------| :---------------------------|
| `name`               | Name of the queue           |
| `metadata`           | Queue metada                |
| `roleAssignments`    | Queue Role assignments      |


<details>

<summary>Parameter JSON format</summary>

```json
"storageaccount_sku": {
    "value": "Standard_LRS"
},
"blobServices": {
    "value": {
    "containers": [
        {
        "name": "test",
        "publicAccess": "None",
        "roleAssignments": []
        }
    ]
    }
},
"fileServices": {
    "value": {
    "shares": [
        {
        "name": "testfileshare",
        "shareQuota": "5120",
        "roleAssignments": []
        }
    ]
    }
},
"tableServices": {
    "value": {
    "tables": [
        "table1",
        "table2"
    ]
    }
},
"queueServices": {
    "value": {
    "queues": [
        {
        "name": "queue1",
        "metadata": {},
        "roleAssignments": []
        }
    ]
    }
},
"stgGroupIds": {
    "value": [
    "blob",
    "table"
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


### 11. Create Azure Key Vault

**Module (lzAkv)** - This part of the Bicep code will create **Key Vault** using `keyVaultNetworkAcls`parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzAkv                 | `./eslz/landingZones/wrapperModule/keyVault.bicep`                              |

Here's an example of specifying `keyVaultNetworkAcls` :

<details>

<summary>Parameter JSON format</summary>

```json
"keyVaultNetworkAcls": {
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
| `vnetName`                  | `lzVnet[0].outputs.vNetName`     | `vNetName` output of `lzVnet` module      |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`  | `logaResoruceId` output of `lzLoga` module|

### 12. Create SQL Server

**Module (lzSql)** - This part of the Bicep code will create **Key Vault** using `sqlAdministratorLogin`, `sqlAdministratorLoginPassword`, `administrators`, `databases`, `securityAlertPolicies` and `securityAlertPolicies` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzSql                  | `./eslz/landingZones/wrapperModule/sql.bicep`                                |

Here's an example of specifying `sqlAdministratorLogin`, `sqlAdministratorLoginPassword`, `administrators` and `databases` :

**Important** 
- `sid`, `tenantId` & `vulnerabilityAssessmentsStorageAccountId` must be configured with appropriate values.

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
},
"securityAlertPolicies": {
    "value": [
    {
        "emailAccountAdmins": true,
        "emailAddresses": [
          "your@email.com"
        ],
        "name": "Default",
        "state": "Enabled"
    }
    ]
},
"vulnerabilityAssessmentsObj": {
    "value": {
    "emailSubscriptionAdmins": true,
    "name": "default",
    "recurringScansEmails": [
          "your@email.com"
    ],
    "recurringScansIsEnabled": true,
    "vulnerabilityAssessmentsStorageAccountId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-prod-usva-siem/providers/Microsoft.Storage/storageAccounts/stccsprodplatusvalogs"
    }
}
```

</details>

We are fetching `sqlAdministratorLogin` and `sqlAdministratorLoginPassword` secret values using `getSecret` function.

**akv.getSecret(sqlAdministratorLogin)**
**akv.getSecret(sqlAdministratorLoginPassword)**

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                         | Description                                                         |
| :---------------------------| :-------------------------------------------- |:------------------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                  | `subscriptionId` output of `sub` module                             |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`               | `logaResoruceId` output of `lzLoga` module                          |
| `administratorLogin`        | `akv.getSecret(sqlAdministratorLogin)`        | Fetching `sqlAdministratorLogin` secret from `akv` resource         |
| `administratorLoginPassword`| `akv.getSecret(sqlAdministratorLoginPassword)`| Fetching `sqlAdministratorLoginPassword` secret from `akv` resource | 


### 13. Create Virtual Machine(s)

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
        ]
    },
    {
        "osType": "Linux",
        "licenseType": "",
        "availabilityZone": 1,
        "operatingSystem": "UbuntuServer1804LTS",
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
        ]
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
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`                | `logaResoruceId` output of `lzLoga` module                  |
| `monitoringWorkspaceId`     | `logaSentinel.id`                              | `resoruceId` property from `logaSentinel` resource          | 
| `subnetResourceId`          | `resourceId(subscriptionId, vnetRgName, 'Microsoft.Network/virtualNetworks/subnets', lzVnet[0].outputs.vNetName, lzVMsSubnetName)` | `resoruceId` of Virtual Network | 
| `vmAdmin`                   | `akv.getSecret(virtualMachine.vmAdmin)`        | Fetching `vmAdmin` secret from `akv` resource               |
| `vmAdminPassword`           | `akv.getSecret(virtualMachine.vmAdminPassword)`| Fetching `vmAdminPassword` secret from `akv` resource       | 


### 14. Create Software Update Management Configuration

**Module (lzUpdateMgmt)** - This part of the Bicep code will create **Deployment Schedules** for Update Management configuration in Automation Account by iterating over `softwareUpdateConfigurations` parameter.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzUpdateMgmt           | `./eslz/landingZones/wrapperModule/updateManagement.bicep`                   |

Here's an example of specifying `softwareUpdateConfigurations` :

<details>

<summary>Parameter JSON format</summary>

```json
"softwareUpdateConfigurations": {
    "value": [
    {
        "name": "Windows",
        "operatingSystem": "Windows",
        "rebootSetting": "IfRequired",
        "scopeByTags": {
        "ProjectID": [
            "lz50"
        ]
        },
        "interval": 1,
        "maintenanceWindow": "PT4H",
        "frequency": "Month",
        "monthlyOccurrences": [
        {
            "day": "Friday",
            "occurrence": 3
        }
        ],
        "startTime": "23:00",
        "timeZone": "America/New_York",
        "updateClassifications": [
        "Critical",
        "Definition",
        "FeaturePack",
        "Security",
        "ServicePack",
        "Tools",
        "UpdateRollup",
        "Updates"
        ],
        "excludeUpdates": [
        "123456"
        ],
        "includeUpdates": [
        "654321"
        ]
    },
    {
        "name": "Linux",
        "operatingSystem": "Linux",
        "rebootSetting": "IfRequired",
        "scopeByTags": {
        "ProjectID": [
            "lz50"
        ]
        },
        "interval": 1,
        "maintenanceWindow": "PT4H",
        "frequency": "Month",
        "monthlyOccurrences": [
        {
            "day": "Friday",
            "occurrence": 3
        }
        ],
        "startTime": "23:00",
        "timeZone": "America/New_York",
        "updateClassifications": [
        "Critical",
        "Other",
        "Security"
        ],
        "excludeUpdates": [
        "icacls"
        ],
        "includeUpdates": [
        "kernel"
        ]
    }
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                          | Description                                                 |
| :---------------------------| :--------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                   | `subscriptionId` output of `sub` module                     |


### 15. Create Disk Accesses Resource

**Module (lzDiskAccess)** - This part of the Bicep code will create **Disk Accesses** resource.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzDiskAccess           | `./eslz/landingZones/wrapperModule/diskAccesses.bicep`                       |


Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                               |
| :---------------------------| :------------------------------- |:----------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`     | `subscriptionId` output of `sub` module   |
| `vnetName`                  | `lzVnet[0].outputs.vNetName`     | `vNetName` output of `lzVnet` module      |


### 16. Configure Defender for Cloud

**Module (lzDefender)** - This part of the Bicep code will create **Defender for Cloud** Security Contact Properties for the subscription using `defenderSecurityContactProperties` parameter.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzDefender             | `./eslz/landingZones/wrapperModule/diskAccesses.bicep`                       |

Here's an example of specifying `defenderSecurityContactProperties` :

<details>

<summary>Parameter JSON format</summary>

```json
"defenderSecurityContactProperties": {
    "value": {
    "alertNotifications": {
        "minimalSeverity": "High",
        "state": "On"
    },
    "emails": "foo@contoso.com",
    "notificationsByRole": {
        "roles": [
        "AccountAdmin",
        "Contributor",
        "Owner",
        "ServiceAdmin"
        ],
        "state": "On"
    },
    "phone": "+12345678"
    }
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                          | Description                                                 |
| :---------------------------| :--------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                   | `subscriptionId` output of `sub` module                     |
| `monitoringWorkspaceId`     | `logaSentinel.id`                              | `resoruceId` property from `logaSentinel` resource          | 


### 17. Configure Sentinel Data Connectors - Subscription Level

**Module (lzDataConnectorsSubsScope)** - This part of the Bicep code will create **Data Connectors** for Sentinel at Subscription Level Scope using `dataConnectorsSubs` parameter.

| Module Symbolic Name                  |  Module Template File                                                        |
|:--------------------------------------|:-----------------------------------------------------------------------------|
| lzDataConnectorsSubsScope             | `./eslz/modules/securityInsights/dataConnectors/subscription.deploy.bicep`   |

Here's an example of specifying `dataConnectorsSubs` :

<details>

<summary>Parameter JSON format</summary>

```json
"dataConnectorsSubs": {
    "value": [
    "AzureSecurityCenter"
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                          | Description                                                 |
| :---------------------------| :--------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                   | `subscriptionId` output of `sub` module                     |



### 18. Create Action Group(s)

**Module (lzActionGroup)** - This part of the Bicep code will create **Action Groups** to be used for notifications using `actionGroups` parameter.

| Module Symbolic Name                  |  Module Template File                                                        |
|:--------------------------------------|:-----------------------------------------------------------------------------|
| lzActionGroup                         | `./eslz/landingZones/wrapperModule/actionGroup.bicep`                        |

#### Parameter Usage: `actionGroups`

The `actionGroups` parameter accepts a JSON Array containing the Gallery Solution(s) (name, groupShortName, emailReceivers, smsReceivers).

| Name                  | Description                                         |
| :---------------------| :-------------------------------------------------- |
| `name`                | Name of Action Group                                |
| `groupShortName`      | Short Name of Action Group                          |
| `emailReceivers`      | E:Mail Receivers                                    |
| `smsReceivers`        | SMS Receivers                                       |

Here's an example of specifying a `actionGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
"actionGroups": {
    "value": [
    {
        "name": "ag-lz50-usva-001",
        "groupShortName": "aglz50001",
        "emailReceivers": [
        {
            "name": "Administrators_email",
            "emailAddress": "foo@email.com",
            "useCommonAlertSchema": true
        }
        ],
        "smsReceivers": [
        {
            "name": "Administrators_sms",
            "countryCode": "1",
            "phoneNumber": "1234567890"
        }
        ]
    }
    ]
}
```

</details>


### 19. Create Alerts

**Module (lzAlerts)** - This part of the Bicep code will create **Alert Rules** using `actionGroups` parameter.

Folder called `.eslz\landingZones\wrapperModule\alerts` contains json definitions of Alert Rules for 3 categories (**Activity Log, alertProcessingRules, Metric, Service Health alerts**). This step utilizes those json definitions to create Alert Rules.

| Module Symbolic Name                  |  Module Template File                                                        |
|:--------------------------------------|:-----------------------------------------------------------------------------|
| lzAlerts                              | `./eslz/landingZones/wrapperModule/alerts.bicep`                             |

This step is using same  `actionGroups` parameter values as in step 18.

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                          | Description                                                 |
| :---------------------------| :--------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                   | `subscriptionId` output of `sub` module                     |

### 20. Create Budgets

**Module (lzBudgets)** - This part of the Bicep code will create **Budgets** using `budgets` parameters.

| Module Symbolic Name                  |  Module Template File                                                        |
|:--------------------------------------|:-----------------------------------------------------------------------------|
| lzBudgets                             | `./eslz/landingZones/wrapperModule/budgets.bicep`                             |

#### Parameter Usage: `budgets`

The `budgets` parameter accepts a JSON Array containing the Gallery Solution(s) (amount, category, resetPeriod, thresholds, contactEmails).

| Name                  | Description                                         |
| :---------------------| :-------------------------------------------------- |
| `amount`              | Budget amount                                       |
| `category`            | Budget category                                     |
| `resetPeriod`         | Budget reset period                                 |
| `thresholds`          | Thresholds at which to send notifications           |
| `contactEmails`       | Contact email for notifications                     |

Here's an example of specifying `budgets` :

<details>

<summary>Parameter JSON format</summary>

```json
"budgets": {
    "value": [
    {
        "amount": 1000,
        "category": "Cost",
        "resetPeriod": "Monthly",
        "thresholds": [
        "50",
        "75",
        "90",
        "100",
        "110"
        ],
        "contactEmails": {
        "value": [
            "foo@contoso.com"
        ]
        }
    }
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                          | Description                                                 |
| :---------------------------| :--------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                   | `subscriptionId` output of `sub` module                     |

### 21. Update Firewall Policy Rule Collection Groups

**Module (lzAfprcg)** - This part of the Bicep code will create **Azure Firewall Policy Rule Collection Groups** using `firewallPolicyRuleCollectionGroups` parameter defined in `fwpolicyRuleCollectionGroups.json` file.

**Note** - For each new landing zone subscriptions, you will have to add appropriate Firewall Policy Rule Collections and Rules to meet you business needs. Currently, we are utilizing two Rule Collection Groups called `DefaultNetworkRuleCollectionGroup` and `DefaultApplicationRuleCollectionGroup`.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| lzAfprcg               | `./eslz/modules/network/firewallPolicies/ruleCollectionGroups/deploy.bicep`  |

The `firewallPolicyRuleCollectionGroups` parameter accepts an array of Azure Firewall Policy Rule Collection Groups.

| Name                                                             | Description                                                     |
| :----------------------------------------------------------------| :-------------------------------------------------------------- |
| `name`                                                           | Name of the Rule Collection Group                               |
| `priority`                                                       | Priority for Rule Collection Group                              |
| `ruleCollections`                                                | Array of Rule Collections                                       |
| `ruleCollections` --> `name`                                     | Name of the Rule Collection                                     |
| `ruleCollections` --> `priority`                                 | Priority for Rule Collection                                    |
| `ruleCollections` --> `action` --> `type`                        | [Action type](https://docs.microsoft.com/en-us/azure/templates/microsoft.network/firewallpolicies/rulecollectiongroups?tabs=bicep#firewallpolicyfilterrulecollectionaction) (e.g. `Allow` or `Deny`)                                                        |
| `ruleCollections` --> `rules`                                    | Array of Rules                                                  |
| `ruleCollections` --> `rules` --> `name`                         | Name of the Rule                                                |
| `ruleCollections` --> `rules` --> `ipProtocols`                  | IP Protocols (e.g. `Any`, `ICMP`, `TCP`, `UDP`, )               |
| `ruleCollections` --> `rules` --> `destinationPorts`             | Destination ports (e.g. `80`, `123`, `12000`)                   |
| `ruleCollections` --> `rules` --> `sourceAddresses`              | Source Addresses                                                |
| `ruleCollections` --> `rules` --> `sourceIpGroups`               | Source IP Groups                                                |
| `ruleCollections` --> `rules` --> `ruleType`                     | [Rule type](https://docs.microsoft.com/en-us/azure/templates/microsoft.network/firewallpolicies/rulecollectiongroups?tabs=bicep#firewallpolicyrule) (e.g. [ApplicationRule](https://docs.microsoft.com/en-us/azure/templates/microsoft.network/firewallpolicies/rulecollectiongroups?tabs=bicep#applicationrule), [NatRule](https://docs.microsoft.com/en-us/azure/templates/microsoft.network/firewallpolicies/rulecollectiongroups?tabs=bicep#natrule), [NetworkRule](https://docs.microsoft.com/en-us/azure/templates/microsoft.network/firewallpolicies/rulecollectiongroups?tabs=bicep#networkrule))                                           |
| `ruleCollections` --> `rules` --> `destinationIpGroups`          | Destination IP Groups                                           |
| `ruleCollections` --> `rules` --> `destinationAddresses`         | Destination Addresses                                           |
| `ruleCollections` --> `rules` --> `destinationFqdns`             | Destination FQDNs                                               |
| `ruleCollections` --> `ruleCollectionType`                       | [Rule Collection Type](https://docs.microsoft.com/en-us/azure/templates/microsoft.network/firewallpolicies/rulecollectiongroups?tabs=bicep#firewallpolicyrulecollection) (e.g. `FirewallPolicyFilterRuleCollection`, `FirewallPolicyNatRuleCollection`) |
| `ruleCollections` --> `rules` --> `protocols`                    | Array of protocols                                              |
| `ruleCollections` --> `rules` --> `protocols` --> `protocolType` | Protocol type (e.g. `HTTP`, `HTTPS`, `Mssql`)                   |
| `ruleCollections` --> `rules` --> `protocols` --> `port`         | Port (e.g. `80`, `443`, `1433`)                                 |
| `ruleCollections` --> `rules` --> `targetFqdns`                  | Target FQDN object (e.g. `management.usgovcloudapi.net`, `*`)   |
| `ruleCollections` --> `rules` --> `fqdnTags`                     | FQDN Tags (e.g. `AppServiceEnvironment`, `WindowsUpdate`)       |
| `ruleCollections` --> `rules` --> `webCategories`                | Web Categories                                                  |
| `ruleCollections` --> `rules` --> `targetUrls`                   | Target URLs                                                     |
| `ruleCollections` --> `rules` --> `terminateTLS`                 | `true`, `false`                                                 |

Here's an example of specifying a `firewallPolicyRuleCollectionGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
"firewallPolicyRuleCollectionGroups": {
    "value": [
        {
            "name": "DefaultNetworkRuleCollectionGroup",
            "priority": 200,
            "ruleCollections": [
                {
                    "name": "allow-afwrc-ccs-test-usva-0001",
                    "priority": 100,
                    "action": {
                        "type": "Allow"
                    },
                    "rules": [
                        {
                            "name": "Allow-ntp",
                            "ipProtocols": [
                                "Any"
                            ],
                            "destinationPorts": [
                                "123",
                                "12000"
                            ],
                            "sourceAddresses": [
                                "*"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "*"
                            ],
                            "destinationFqdns": []
                        },
                        {
                            "name": "Allow-Management-To-Other-Platform-Subs",
                            "ipProtocols": [
                                "Any"
                            ],
                            "destinationPorts": [
                                "*"
                            ],
                            "sourceAddresses": [
                                "xx.xx.xx.xx/xx"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "xx.xx.xx.xx/xx",
                                "xx.xx.xx.xx/xx"
                            ],
                            "destinationFqdns": []
                        },
                        {
                            "name": "Allow-Identity-To-Other-Platform-Subs",
                            "ipProtocols": [
                                "Any"
                            ],
                            "destinationPorts": [
                                "*"
                            ],
                            "sourceAddresses": [
                                "xx.xx.xx.xx/xx"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "xx.xx.xx.xx/xx",
                                "xx.xx.xx.xx/xx"
                            ],
                            "destinationFqdns": []
                        },
                        {
                            "name": "Allow-SharedServices-To-Other-Platform-Subs",
                            "ipProtocols": [
                                "Any"
                            ],
                            "destinationPorts": [
                                "*"
                            ],
                            "sourceAddresses": [
                                "xx.xx.xx.xx/xx"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "xx.xx.xx.xx/xx",
                                "xx.xx.xx.xx/xx"
                            ],
                            "destinationFqdns": []
                        },
                        {
                            "name": "Allow-Sandbox-To-Other-Platform-Subs",
                            "ipProtocols": [
                                "Any"
                            ],
                            "destinationPorts": [
                                "*"
                            ],
                            "sourceAddresses": [
                                "xx.xx.xx.xx/xx"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "xx.xx.xx.xx/xx",
                                "xx.xx.xx.xx/xx"
                            ],
                            "destinationFqdns": []
                        }
                    ],
                    "ruleCollectionType": "FirewallPolicyFilterRuleCollection"
                },
                {
                    "name": "allow-afwrc-lz50-usva-0001",
                    "priority": 200,
                    "action": {
                        "type": "Allow"
                    },
                    "rules": [
                        {
                            "ruleType": "NetworkRule",
                            "name": "Allow-lz50-To-All-Platform-Subs",
                            "ipProtocols": [
                                "Any"
                            ],
                            "sourceAddresses": [
                                "xx.xx.xx.xx/xx"
                            ],
                            "sourceIpGroups": [],
                            "destinationAddresses": [
                                "xx.xx.xx.xx/xx",
                                "xx.xx.xx.xx/xx",
                                "xx.xx.xx.xx/xx",
                                "xx.xx.xx.xx/xx"
                            ],
                            "destinationIpGroups": [],
                            "destinationFqdns": [],
                            "destinationPorts": [
                                "*"
                            ]
                        },
                        {
                            "ruleType": "NetworkRule",
                            "name": "Allow-lz50-To-Azure-Service-Tags",
                            "ipProtocols": [
                                "Any"
                            ],
                            "sourceAddresses": [
                                "xx.xx.xx.xx/xx"
                            ],
                            "sourceIpGroups": [],
                            "destinationAddresses": [
                                "AzurePortal",
                                "ApiManagement",
                                "AzureActiveDirectory",
                                "AzureMonitor",
                                "BatchNodeManagement",
                                "AzureActiveDirectoryDomainServices",
                                "ServiceFabric",
                                "SqlManagement",
                                "AzureFrontDoor.Backend",
                                "AzurePlatformDNS",
                                "AzurePlatformIMDS",
                                "AzurePlatformLKM",
                                "Storage",
                                "Sql",
                                "AzureKeyVault",
                                "AzureCosmosDB",
                                "EventHub",
                                "ServiceBus",
                                "AzureCloud",
                                "AzureContainerRegistry",
                                "MicrosoftContainerRegistry",
                                "AppService",
                                "AzureConnectors",
                                "AzureMachineLearning",
                                "ActionGroup",
                                "ApplicationInsightsAvailability",
                                "AppConfiguration",
                                "AzureAdvancedThreatProtection",
                                "AzureCognitiveSearch",
                                "AzureEventGrid",
                                "AzureIoTHub",
                                "AzureResourceManager",
                                "AzureSiteRecovery",
                                "DataFactory",
                                "DataFactoryManagement",
                                "GuestAndHybridManagement",
                                "LogicApps",
                                "LogicAppsManagement",
                                "AzureSignalR",
                                "StorageSyncService"
                            ],
                            "destinationIpGroups": [],
                            "destinationFqdns": [],
                            "destinationPorts": [
                                "*"
                            ]
                        }
                    ],
                    "ruleCollectionType": "FirewallPolicyFilterRuleCollection"
                }
            ]
        },
        {
            "name": "DefaultApplicationRuleCollectionGroup",
            "priority": 300,
            "ruleCollections": [
                {
                    "name": "deny-afwrc-ccs-test-usva-0002",
                    "priority": 100,
                    "action": {
                        "type": "Deny"
                    },
                    "rules": [
                        {
                            "ruleType": "ApplicationRule",
                            "name": "Deny-Web-Categories",
                            "protocols": [
                                {
                                    "protocolType": "Http",
                                    "port": 80
                                },
                                {
                                    "protocolType": "Https",
                                    "port": 443
                                }
                            ],
                            "sourceAddresses": [
                                "*"
                            ],
                            "sourceIpGroups": [],
                            "destinationAddresses": [],
                            "fqdnTags": [],
                            "webCategories": [
                                "AlcoholAndTobacco",
                                "ChildAbuseImages",
                                "ChildInappropriate",
                                "CriminalActivity",
                                "DatingAndPersonals",
                                "Gambling",
                                "Hacking",
                                "HateAndIntolerance",
                                "IllegalDrug",
                                "IllegalSoftware",
                                "LingerieAndSwimsuits",
                                "Marijuana",
                                "Nudity",
                                "PornographyAndSexuallyExplicit",
                                "SchoolCheating",
                                "SelfHarm",
                                "SexEducation",
                                "Tasteless",
                                "Violence",
                                "Weapons",
                                "PeerToPeer",
                                "Chat",
                                "Cults",
                                "Games",
                                "InstantMessaging",
                                "SocialNetworking",
                                "Shopping",
                                "AdvertisementsAndPopUps",
                                "StreamingMediaAndDownloads"
                            ],
                            "targetFqdns": [],
                            "targetUrls": [],
                            "terminateTLS": false
                        }
                    ],
                    "ruleCollectionType": "FirewallPolicyFilterRuleCollection"
                },
                {
                    "name": "allow-afwrc-ccs-test-usva-0001",
                    "priority": 200,
                    "action": {
                        "type": "Allow"
                    },
                    "rules": [
                        {
                            "name": "Allow-sql",
                            "protocols": [
                                {
                                    "protocolType": "Mssql",
                                    "port": 1433
                                }
                            ],
                            "sourceAddresses": [
                                "*"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "ApplicationRule",
                            "destinationAddresses": [],
                            "targetFqdns": [
                                "*"
                            ],
                            "fqdnTags": [],
                            "webCategories": [],
                            "targetUrls": [],
                            "terminateTLS": false
                        },
                        {
                            "name": "allow-ase-tags",
                            "protocols": [
                                {
                                    "protocolType": "HTTP",
                                    "port": 80
                                },
                                {
                                    "protocolType": "HTTPS",
                                    "port": 443
                                }
                            ],
                            "sourceAddresses": [
                                "*"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "ApplicationRule",
                            "destinationAddresses": [],
                            "targetFqdns": [],
                            "fqdnTags": [
                                "AppServiceEnvironment",
                                "WindowsUpdate"
                            ],
                            "webCategories": [],
                            "targetUrls": [],
                            "terminateTLS": false
                        },
                        {
                            "name": "allow-ase-management",
                            "protocols": [
                                {
                                    "protocolType": "HTTP",
                                    "port": 80
                                },
                                {
                                    "protocolType": "HTTPS",
                                    "port": 443
                                }
                            ],
                            "sourceAddresses": [
                                "*"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "ApplicationRule",
                            "destinationAddresses": [],
                            "targetFqdns": [
                                "management.usgovcloudapi.net"
                            ],
                            "fqdnTags": [],
                            "webCategories": [],
                            "targetUrls": [],
                            "terminateTLS": false
                        },
                        {
                            "ruleType": "ApplicationRule",
                            "name": "allow-to-github",
                            "protocols": [
                                {
                                    "protocolType": "Http",
                                    "port": 80
                                },
                                {
                                    "protocolType": "Https",
                                    "port": 443
                                }
                            ],
                            "sourceAddresses": [
                                "*"
                            ],
                            "sourceIpGroups": [],
                            "destinationAddresses": [],
                            "fqdnTags": [],
                            "webCategories": [],
                            "targetFqdns": [],
                            "targetUrls": [
                                "github.githubassets.com/*",
                                "github.com/session",
                                "github.com/sessions/two-factor",
                                "github.com/login*",
                                "github.com/Azure*",
                                "raw.githubusercontent.com/Azure*",
                                "raw.githubusercontent.com/Microsoft*",
                                "github.com/ccs-az*"
                            ],
                            "terminateTLS": true
                        },
                        {
                            "ruleType": "ApplicationRule",
                            "name": "allow-to-azure-portal",
                            "protocols": [
                                {
                                    "protocolType": "Http",
                                    "port": 80
                                },
                                {
                                    "protocolType": "Https",
                                    "port": 443
                                }
                            ],
                            "sourceAddresses": [
                                "*"
                            ],
                            "sourceIpGroups": [],
                            "destinationAddresses": [],
                            "fqdnTags": [],
                            "webCategories": [],
                            "targetFqdns": [],
                            "targetUrls": [
                                "*.applicationinsights.us",
                                "*.azure.us",
                                "*.loganalytics.us",
                                "*.microsoft.us",
                                "*.microsoftonline.us",
                                "*.msauth.net",
                                "*.usgovcloudapi.net",
                                "*.usgovtrafficmanager.net",
                                "*.windowsazure.us",
                                "graph.microsoftazure.us"
                            ],
                            "terminateTLS": true
                        }
                    ],
                    "ruleCollectionType": "FirewallPolicyFilterRuleCollection"
                },
                {
                    "name": "allow-afwrc-lz50-usva-0001",
                    "priority": 300,
                    "action": {
                        "type": "Allow"
                    },
                    "rules": [
                        {
                            "ruleType": "ApplicationRule",
                            "name": "allow-lz50-to-internet",
                            "protocols": [
                                {
                                    "protocolType": "Http",
                                    "port": 80
                                },
                                {
                                    "protocolType": "Https",
                                    "port": 443
                                }
                            ],
                            "sourceAddresses": [
                                "xx.xx.xx.xx/xx"
                            ],
                            "sourceIpGroups": [],
                            "destinationAddresses": [],
                            "fqdnTags": [],
                            "webCategories": [],
                            "targetFqdns": [
                                "*"
                            ],
                            "targetUrls": [],
                            "terminateTLS": false
                        }
                    ],
                    "ruleCollectionType": "FirewallPolicyFilterRuleCollection"
                }
            ]
        }
    ]
}
```

</details>

### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **8 - landing zone**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.