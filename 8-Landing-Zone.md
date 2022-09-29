### Important Files and their locations for this step.

|  Type                  |  Location                                                                                                        |
|:-----------------------|:-----------------------------------------------------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/8-landing-zone.yml`                                                                           |
| Bicep template file    | `./eslz/landingZones/deploy.bicep`                                                                               |
| Bicep parameters file  | `./eslz/landingZones/lzParameterFiles/.parameters/<lzxx>.parameters.json` <br> `./eslz/landingZones/.parameters/parameters.json` <br> `./eslz/platformVNets/.parameters/privateDNSZones.json` |
| json file for Tags     | `./eslz/landingZones/lzTags.json`                                                                                |

**Note** - Parameter file `<lzxx>.parameters.json` represents input parameters for the landing zone. For example, `lz01.parameters.json` represent configuration for **lz01** Landing Zone.


### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/platformVNets/.parameters/parameters.json`

| Parameter Name                       | Description                                                             |
| :------------------------------------| :-----------------------------------------------------------------------|
| `billingAccount`                     | Billing Account Number                                                  |
| `enrollmentAccount`                  | Enrollment Account Number                                               |
| `subscriptionAlias`                  | Subscription Alias                                                      |
| `subscriptionDisplayName`            | Subscription Display Name                                               |
| `subscriptionWorkload`               | Subscription Workload                                                   |
| `managementGroupId`                  | Management Group ID under which newly created Subscription will be moved|
| `subscriptionOwnerId`                | Subscription Owner ID - UPN                                             |
| `suffix`                             | Suffix                                                                  |
| `lzSqlDeploy`                        | To deploy "lzSql" module or not                                         |
| `lzVmsDeploy`                        | To deploy "lzVms" module or not                                         |
| `lzSaDeploy`                         | To deploy "lzSa" module or not                                          |
| `lzAkvDeploy`                        | To deploy "lzAkv" module or not                                         |
| `subRoleAssignments`                 | Subscription Role Assignments                                           |
| `rgRoleAssignments`                  | Resource Group Role Assignments                                         |
| `diagSettingName`                    | Diagnostic Settings Name                                                |
| `networkSecurityGroups`              | Network Security Groups                                                 |
| `vnetName`                           | Virtual Network Name                                                    |
| `vnetAddressPrefixes`                | Virtual Network Address Prefixes                                        |
| `subnets`                            | Subnets                                                                 |
| `virtualNetworkPeerings`             | Virtual Network Peerings                                                |
| `storageaccount_sku`                 | Storage Account SKU                                                     |
| `stgGroupIds`                        | Storage Account sub-resource IDs for Private Endpoint creation          |
| `publicNetworkAccessForIngestion`    | Public Network Access setting for Ingestion (LAW)                       |
| `publicNetworkAccessForQuery`        | Public Network Access setting for Query (LAW)                           |
| `networkAcls`                        | Key Vault Network ACLs                                                  |
| `sqlAdministratorLogin`              | Azure SQL Adminstrator Login ID                                         |
| `sqlAdministratorLoginPassword`      | Azure SQL Adminstrator Password                                         |
| `administrators`                     | Azure SQL Administrators Configuration                                  |
| `databases`                          | Azure SQL Databases configuration                                       |
| `virtualMachines`                    | Azure Virtual Machines configuration                                    |
| `projowner`                          | Project Owner (e.g. `ccs`, `proj`)                                      |
| `region`                             | Region (e.g. `usva`, `ustx`, `usaz`)                                    |
| `platformProjOwner`                  | Parameter to be used to reference resource names deployed at platform level |
| `platformOpScope`                    | Parameter to be used to reference resource names deployed at platform level |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/platformVNets/.parameters/privateDNSZones.json`

<details>

<summary>Parameter JSON format</summary>

```json
{
    "$schema": "https://schema.management.azure.com/schemas/2019-04-01/deploymentParameters.json#",
    "contentVersion": "1.0.0.0",
    "parameters": {
        "privateDnsZones": {
            "value": [
                "privatelink.adx.monitor.azure.us",
                "privatelink.afs.azure.net",
                "privatelink.agentsvc.azure-automation.us",
                "privatelink.api.ml.azure.us",
                "privatelink.azconfig.azure.us",
                "privatelink.azure-automation.us",
                "privatelink.azurecr.us",
                "privatelink.azure-devices.net",
                "privatelink.azure-devices.us",
                "privatelink.azurehdinsight.us",
                "privatelink.azuresynapse.usgovcloudapi.net",
                "privatelink.azurewebsites.us",
                "privatelink.batch.usgovcloudapi.net",
                "privatelink.blob.core.usgovcloudapi.net",
                "privatelink.cassandra.cosmos.azure.us",
                "privatelink.cognitiveservices.azure.us",
                "privatelink.database.usgovcloudapi.net",
                "privatelink.dev.azuresynapse.usgovcloudapi.net",
                "privatelink.dfs.core.usgovcloudapi.net",
                "privatelink.documents.azure.us",
                "privatelink.eventgrid.windows.net",
                "privatelink.file.core.usgovcloudapi.net",
                "privatelink.gremlin.cosmos.azure.us",
                "privatelink.mariadb.database.usgovcloudapi.net",
                "privatelink.mongo.cosmos.azure.us",
                "privatelink.monitor.azure.us",
                "privatelink.mysql.database.usgovcloudapi.net",
                "privatelink.notebooks.usgovcloudapi.net",
                "privatelink.ods.opinsights.azure.us",
                "privatelink.oms.opinsights.azure.us",
                "privatelink.postgres.database.usgovcloudapi.net",
                "privatelink.prod.migration.windowsazure.us",
                "privatelink.queue.core.usgovcloudapi.net",
                "privatelink.redis.cache.usgovcloudapi.net",
                "privatelink.search.windows.us",
                "privatelink.servicebus.usgovcloudapi.net",
                "privatelink.servicebus.windows.us",
                "privatelink.signalr.azure.us",
                "privatelink.siterecovery.windowsazure.us",
                "privatelink.sql.azuresynapse.usgovcloudapi.net",
                "privatelink.table.core.usgovcloudapi.net",
                "privatelink.table.cosmos.azure.us",
                "privatelink.udc.backup.windowsazure.us",
                "privatelink.ude.backup.windowsazure.us",
                "privatelink.uga.backup.windowsazure.us",
                "privatelink.ugi.backup.windowsazure.us",
                "privatelink.ugt.backup.windowsazure.us",
                "privatelink.ugv.backup.windowsazure.us",
                "privatelink.vaultcore.usgovcloudapi.net",
                "privatelink.web.core.usgovcloudapi.net"
            ]
        }
    }
}
```
</details>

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
3.  [Update `lzTags.json` file](#3-update-lztagsjson-file)

### 1. Create AAD Security Groups & Retrieve `objectId` for RBAC Role Assignments

If you are deploying Landing Zone called **lzxx** then create following AAD Security Groups for Role Assignments purpose.

**Important** - Make sure to replace **xx** with appropriate values before running the commands.

```powershell
az ad group create --display-name "lzxx Sub Contributor" --mail-nickname "lzxxSubContributor"
az ad group create --display-name "lzxx Sub Owner" --mail-nickname "lzxxSubOwner"
az ad group create --display-name "lzxx Backup Contributor" --mail-nickname "lzxxBackupContributor"
az ad group create --display-name "lzxx Private Endpoint Creators" --mail-nickname "lzxxPrivateEndpointCreators"
az ad group create --display-name "lzxx SQL Server Admins" --mail-nickname "lzxxSQLServerAdmins"
az ad group member add --group "Private Endpoint Creators" --member-id $(az ad group list --display-name "lzxx Private Endpoint Creators" --query "[].{ID:id}" -o tsv)
```

Once above groups are created then retrieve their `objectId` by running following commands. 

```powerhell 
az ad group list --display-name "lzxx Sub Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Sub Owner" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Backup Contributor" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx Private Endpoint Creators" --query "[].{ID:id}" -o tsv
az ad group list --display-name "lzxx SQL Server Admins" --query "[].{ID:id}" -o tsv
```


### 2. Create & Update Landing Zone Parameter file

**Important** - You must create and update Landing Zone paramete file in `./eslz/landingZones/lzParameterFiles` folder. 

1. Create Landing Zone parameters file. (Note - If you have created Landing Zone Subscription called **lzxx** then your parameter file needs to named as `lzxx.parameters.json`.)

2. Once `lzxx.parameters.json` file is created, copy all the content from `./eslz/landingZones/.parameters/parameters.json` file into your newly created file.

3. Make necessary parameters updates in `lzxx.parameters.json` and save the file. 

4. Now, copy all the updated content from `lzxx.parameters.json` file and then overwrite content into `./eslz/landingZones/.parameters/parameters.json` file.

### 3. Update `lzTags.json` file

**Important** - You must create and update Landing Zone tags file in `./eslz/landingZones/lzParameterFiles` folder. 

1. Create Landing Zone tags file. (Note - If you have created Landing Zone Subscription called **lzxx** then your parameter file needs to named as `lzxx.lzTags.json`.)

2. Once `lzxx.lzTags.json` file is created, copy all the content from `./eslz/landingZones/lzTags.json` file into your newly created file.

3. Make necessary updates in `lzxx.lzTags.json` file with appropriate key/pair tag values and save the file.

4. Now, copy all the updated content from `lzxx.lzTags.json` file and then overwrite content into `./eslz/landingZones/lzTags.json` file.

**Important** - One of the tag called "projectID" is being also used in one of the Policy Assigment so keep the value format consistent as shown below. Make sure to replace **XX** with appropriate values before running the commands.

```json
"ProjectID": "lzxx"
```

## This workflow carries out following tasks

**Important** - Make sure that you have completed [Post Deplpoyment Task - Create Key Vault Secrets](https://github.com/njpatel54/eslz-nilesh/wiki/2-Management-Services#2-post-deplpoyment-task---create-key-vault-secrets) step before moving forward. This is the required pre-reuisite for this workflow.


1.  [Retrieve exisiting Key Vault (From Management Subscription)](#1-retrieve-exisiting-key-vault-from-management-subscription)
2.  [Create Subscription](#2-create-subscription)
3.  [Create Resoruce Groups](#3-create-resoruce-groups)
4.  [Create Log Analytics Workspace](#4-create-log-analytics-workspace)
5.  [Configure Subscription](#5-configure-subscription)
6.  [Create Virtual Network](#6-create-virtual-network)
7.  [Create Storage Account](#7-create-storage-account)
8.  [Create Azure Key Vault](#8-create-azure-key-vault)
9.  [Create SQL Server(s)](#9-create-sql-server)
10. [Create Virtual Machine(s)](#10-create-virtual-machines)
11. [Create Recovery Services Vault](#11-create-recovery-services-vault)
12. [Create Policy Assignment](#12-create-policy-assignment)


## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

## Each of the steps below describes parameter(s) that is/are relevant to that step. You must update each of the parameter(s) with appropriate values to reflect your deplyment needs before GitHub Workflow execution.

### 1. Retrieve exisiting Key Vault (From Management Subscription)

**Resource (akv)** - This part of the code retrieves existing **Key Vault** created in **Management Subscription** in earlier step. Key Vault contains several secrets that will be utilized by Azure resources during their creation/configuration.

### 2. Create Subscription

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

### 3. Create Resoruce Groups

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

### 4. Create Log Analytics Workspace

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

### 5. Configure Subscription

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

### 6. Create Virtual Network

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

### 7. Create Storage Account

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


### 8. Create Azure Key Vault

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

### 9. Create SQL Server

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

### 10. Create Virtual Machine(s)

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

### 11. Create Recovery Services Vault

**Module (rsv)** - This part of the Bicep code will create **Recovery Services Vault**.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsv                    | `./eslz/landingZones/wrapperModule/recoveryServicesVault.bicep`              |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                         | Description                                                 |
| :---------------------------| :-------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                  | `subscriptionId` output of `sub` module                     |
| `diagnosticWorkspaceId`     | `lzLoga.outputs.logaResoruceId`               | `logaResoruceId` output of `lzLoga` module                  |

### 12. Create Policy Assignment

**Module (policyAssignment)** - This part of the Bicep code will create **Policy Assignment** at Subscription level using `subPolicyAssignments` defined in `policy.assignment.parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| policyAssignment       | `./eslz/landingZones/wrapperModule/policyAssignment.bicep`                   |

Here's an example of `mgPolicyAssignments` parameter to **assign Custom Policy Definition(s)**:

<details>

<summary>Parameter JSON format</summary>

```json
"subPolicyAssignments": {
    "value": [
        {                    
            "name": "Deploy-VM-Backup",
            "description": "Enforce backup for all virtual machines by backing them up to an existing central recovery services vault in the same location and subscription as the virtual machine. Doing this is useful when there is a central team in your organization managing backups for all resources in a subscription. You can optionally include virtual machines containing a specified tag to control the scope of assignment. See https://aka.ms/AzureVMCentralBackupIncludeTag.",
            "displayName": "Configure backup on virtual machines with a given tag to an existing recovery services vault in the same location",
            "policyDefinitionId": "/providers/Microsoft.Management/managementGroups/mg-A2g/providers/Microsoft.Authorization/policyDefinitions/Deploy-VM-Backup",
            "parameters": {
                "effect": {
                    "value": "DeployIfNotExists"
                },
                "vaultLocation": {
                    "value": "usgovvirginia"
                },
                "inclusionTagName": {
                    "value": "ProjectID"
                },
                "inclusionTagValue": {
                    "value": [
                        "LZ01"
                    ]
                },
                "backupPolicyId": {
                    "value": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourcegroups/rg-ccs-sand-usva-wl01/providers/microsoft.recoveryservices/vaults/rsv-ccs-sand-usva-lz01/backuppolicies/lz01vmbackuppolicy"
                }
            },
            "nonComplianceMessage": "Virutal Machines must be backed up to Recovery Services Vault in the same location.",                    
            "enforcementMode": "Default",
            "metadata": {},                    
            "scope": null,
            "notScopes": [],
            "location": "usgovvirginia",
            "identity": "SystemAssigned",                    
            "roleDefinitionIds": [
                "/providers/microsoft.authorization/roleDefinitions/9980e02c-c2be-4d73-94e8-173b1dc7cf3c",
                "/providers/microsoft.authorization/roleDefinitions/5e467623-bb1f-42f4-a55d-6e525e11384b"
                ]
        }    
    ]      
}
```
</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                                         | Description                                                 |
| :---------------------------| :-------------------------------------------- |:----------------------------------------------------------- |
| `subscriptionId`            | `sub.outputs.subscriptionId`                  | `subscriptionId` output of `sub` module                     |

### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **8 - landing zone**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.