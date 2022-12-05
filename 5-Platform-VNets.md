### Important Files and their locations for this step.

|  Type                  |  Location                                                                                                        |
|:-----------------------|:-----------------------------------------------------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/5-platform-vnets.yml`                                                                         |
| Bicep template file    | `./eslz/platformVNets/deploy.bicep`                                                                              |
| Bicep parameters file  | `./eslz/platformVNets/.parameters/parameters.json` <br> `./eslz/platformVNets/.parameters/privateDNSZones.json` <br> `./eslz/platformVNets/.parameters/fwpolicyRuleCollectionGroups.json` |
| json file for Tags     | `./eslz/tags.json`                                                                                               |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/platformVNets/.parameters/parameters.json`

| Parameter Name                       | Description                                                                                  |
| :------------------------------------| :--------------------------------------------------------------------------------------------|
| `routeTables`                        | Array of Route Tables                                                                        |
| `hubNetworkSecurityGroups`           | Array of NSGs for Hub Virtual Network Subnets                                                |
| `spokeNetworkSecurityGroups`         | Array of NSGs for Spoke Virtual Network Subnets                                              |
| `hubVnetName`                        | Hub Virtual Network Name                                                                     |
| `hubVnetAddressPrefixes`             | Array of Hub Virtual Network Address Prefixes                                                |
| `hubVnetSubnets`                     | Array of Hub Virtual Network Subnets                                                         |
| `spokeVnets`                         | Array of Spoke Virtual Network(s)                                                            |
| `publicIPSkuName`                    | Public IP SKU Name                                                                           |
| `publicIPAllocationMethod`           | Public IP allocation method                                                                  |
| `publicIPzones`                      | Public IP availability zone(s)                                                               |
| `firewallPolicies`                   | Azure Firewall Policy Configuration except Rule Collection Groups                            |
| `firewallSkuTier`                    | Azure Firewall SKU                                                                           |
| `firewallZones`                      | Azure Firewall availability zone(s)                                                          |
| `firewallRoleAssignments`            | Array of Azure Firewall Role Assignments                                                     |
| `bastionHostSkuType`                 | Bastion Host SKU                                                                             |
| `bastionHostScaleUnits`              | Bastion Host Scale Units                                                                     |
| `bastionHostRoleAssignments`         | Array of Bastion Host Role Assignments                                                       |
| `stgGroupIds`                        | Array of Storage Account sub-resources to be configured in Private Endpoint                  |
| `diagSettingName`                    | Diagnostics Settings Name                                                                    |
| `projowner`                          | Project Owner (e.g. `ccs`, `proj`)                                                           |
| `opscope  `                          | Operational Scope  (e.g. `prod`, `dev`, `qa`, `stage`, `test`, `sand`)                       |
| `region`                             | Region (e.g. `usva`, `ustx`, `usaz`)                                                         |


### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/platformVNets/.parameters/fwpolicyRuleCollectionGroups.json`

| Parameter Name                       | Description                                                                                  |
| :------------------------------------| :--------------------------------------------------------------------------------------------|
| `firewallPolicyRuleCollectionGroups` | Array of Azure Firewall Policy Rule Collection Groups                                        |


### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/platformVNets/.parameters/privateDNSZones.json`

This file contains list of Private DNS Zones to be used when Private Endpoint is configured for several Azure PaaS Services.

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
GitHub Workflow file - `.github/workflows/3-platform-vnets.yml`

| Parameter Name                          | GitHub Secret Name                |
| :---------------------------------------| :-------------------------------- |
| `location`                              | `AZURE_LOCATION`                  |
| `hubVnetSubscriptionId`                 | `AZURE_CONNSUBSCRIPTIONID`        |
| `mgmtsubid`                             | `AZURE_MGMTSUBSCRIPTIONID`        |
| `ssvcsubid`                             | `AZURE_SSVCSUBSCRIPTIONID`        |
| `idensubid`                             | `AZURE_IDENSUBSCRIPTIONID`        |
| `sandsubid`                             | `AZURE_SANDSUBSCRIPTIONID`        |
| `diagnosticWorkspaceId`                 | `AZURE_LAWORKSPACEID`             |
| `diagnosticStorageAccountId`            | `AZURE_DIAGSTORAGEACCTID`         |
| `diagnosticEventHubName`                | `AZURE_DIAGEHNAME`                |
| `diagnosticEventHubAuthorizationRuleId` | `AZURE_DIAGEHAUTHRULEID`          |
| `enrollmentID`                          | `AZURE_ENROLLMENTID`              |


### Tags

`tags.json` is located at **./eslz/tags.json** and contains all the tags that will be utilized for different Azure resoruces. Currently, we have tags grouped under parameter called `ccsTags` for all platform resoruces/deployments. Aditional parameter can be created to group tags for additional needs.

**Important** 
- `SecurityContactEmail` & `TechContactEmail` must be replaced with appropriate e:mail address.

Here's an example of `tags.json` file:

<details>

<summary>Parameter JSON format</summary>

```json
"ccsTags": {
    "value": {
        "Customer": "CCS Azure",
        "ProjectID": "A2g-0",
        "ProjectName": "A2g Platform",
        "SecurityContactEmail": "your@email.com",
        "TechContactEmail": "your@email.com"
    }
}
```
</details>

**Action** Update `tags.json` file with appropriate names/values to reflect your deplyment needs.

### Variables

1. `tags` variable is created using contnet from `tag.json` file.

    **var tags = json(loadTextContent('../tags.json'))**

2. `ccsCombinedTags` variable is created by combining two values (`dynamictags` & `tags.ccsTags.value`) using `union` function. This varibale will be used to assign tags to all Azure Resoruces created in this step.

    **var ccsCombinedTags = union(dynamictags, tags.ccsTags.value)**

3. `groupIds` variable is created as a map object to map Storage Account Subresource (groupId) to appropriate Private DNS Zone to private endpont creation purpose.

    <details>

    <summary>Parameter JSON format</summary>

    ```s
    var groupIds = {
      blob: 'privatelink.blob.core.usgovcloudapi.net'
      blob_secondary: 'privatelink.blob.core.usgovcloudapi.net'
      table: 'privatelink.table.core.usgovcloudapi.net'
      table_secondary: 'privatelink.table.core.usgovcloudapi.net'
      queue: 'privatelink.queue.core.usgovcloudapi.net'
      queue_secondary: 'privatelink.queue.core.usgovcloudapi.net'
      file: 'privatelink.file.core.usgovcloudapi.net'
      web: 'privatelink.web.core.usgovcloudapi.net'
      web_secondary: 'privatelink.web.core.usgovcloudapi.net'
      dfs: 'privatelink.dfs.core.usgovcloudapi.net'
      dfs_secondary: 'privatelink.dfs.core.usgovcloudapi.net'
    }
    ```

    </details>
4. `varAzBackupGeoCodes` variable is created to store geo-codes mapped with the respective regions. Use these geo-codes to create private DNS zones (region specific) for Azure Backup private endpoints.

    **Note** - For more information about Azure Backup Geo-Codes, refer to [Geo-code mapping](https://learn.microsoft.com/en-us/azure/backup/scripts/geo-code-list).


    <details>

    <summary>Parameter JSON format</summary>

    ```s
    var varAzBackupGeoCodes = {
        australiacentral: 'acl'
        australiacentral2: 'acl2'
        australiaeast: 'ae'
        australiasoutheast: 'ase'
        brazilsouth: 'brs'
        brazilsoutheast: 'bse'
        centraluseuap: 'ccy'
        canadacentral: 'cnc'
        canadaeast: 'cne'
        centralus: 'cus'
        eastasia: 'ea'
        eastus2euap: 'ecy'
        eastus: 'eus'
        eastus2: 'eus2'
        francecentral: 'frc'
        francesouth: 'frs'
        germanynorth: 'gn'
        germanywestcentral: 'gwc'
        centralindia: 'inc'
        southindia: 'ins'
        westindia: 'inw'
        japaneast: 'jpe'
        japanwest: 'jpw'
        jioindiacentral: 'jic'
        jioindiawest: 'jiw'
        koreacentral: 'krc'
        koreasouth: 'krs'
        northcentralus: 'ncus'
        northeurope: 'ne'
        norwayeast: 'nwe'
        norwaywest: 'nww'
        qatarcentral: 'qac'
        southafricanorth: 'san'
        southafricawest: 'saw'
        southcentralus: 'scus'
        swedencentral: 'sdc'
        swedensouth: 'sds'
        southeastasia: 'sea'
        switzerlandnorth: 'szn'
        switzerlandwest: 'szw'
        uaecentral: 'uac'
        uaenorth: 'uan'
        uksouth: 'uks'
        ukwest: 'ukw'
        westcentralus: 'wcus'
        westeurope: 'we'
        westus: 'wus'
        westus2: 'wus2'
        westus3: 'wus3'
        usdodcentral: 'udc'
        usdodeast: 'ude'
        usgovarizona: 'uga'
        usgoviowa: 'ugi'
        usgovtexas: 'ugt'
        usgovvirginia: 'ugv'
        usnateast: 'exe'
        usnatwest: 'exw'
        usseceast: 'rxe'
        ussecwest: 'rxw'
        chinanorth: 'bjb'
        chinanorth2: 'bjb2'
        chinanorth3: 'bjb3'
        chinaeast: 'sha'
        chinaeast2: 'sha2'
        chinaeast3: 'sha3'
        germanycentral: 'gec'
        germanynortheast: 'gne'
    }
    ```
    
    </details>


5. `privatelinkBackup` variable is created to replatce region entered in `location` and if it matches a lookup to `varAzBackupGeoCodes` then it inserts Azure Backup Private DNS Zone with appropriate geo code alongside zones in parPrivateDnsZones. If not just return parPrivateDnsZones.

    ```s
        var privatelinkBackup = replace('privatelink.<geoCode>.backup.windowsazure.us', '<geoCode>', '${varAzBackupGeoCodes[toLower(location)]}')
    ```

## This workflow carries out following tasks

**Important** - Make sure that you have completed [Post Deplpoyment Task - Create GitHub Repository Secrets](https://github.com/njpatel54/eslz-nilesh/wiki/2-Management-Services#1-post-deplpoyment-task---create-github-repository-secrets) step before moving forward. This is the required pre-reuisite for this workflow.


1.  [Create Hub Resoruce Group](#1-create-hub-resoruce-group)
2.  [Create Spoke Resoruce Group(s)](#2-create-spoke-resoruce-groups)
3.  [Create Route Tables (Connectivity Subscription)](#3-create-route-tables-connectivity-subscription)
4.  [Create Route Tables (Management Subscription)](#4-create-route-tables-management-subscription)
5.  [Create Route Tables (Shared Services Subscription)](#5-create-route-tables-shared-services-subscription)
6.  [Create Route Tables (Identity Subscription)](#6-create-route-tables-identity-subscription)
7.  [Create Route Tables (Sandbox Subscription)](#7-create-route-tables-sandbox-subscription)
8.  [Create Network Security Group(s) (Connectivity Subscription)](#8-create-network-security-groups-connectivity-subscription)
9.  [Create Network Security Group(s) (Management Subscription)](#9-create-network-security-groups-management-subscription)
10. [Create Network Security Group(s) (Shared Services Subscription)](#10-create-network-security-groups-shared-services-subscription)
11. [Create Network Security Group(s) (Identity Subscription)](#11-create-network-security-groups-identity-subscription)
12. [Create Network Security Group(s) (Sandbox Subscription)](#12-create-network-security-groups-sandbox-subscription)
13. [Create Hub Virtual Network](#13-create-hub-virtual-network)
14. [Create Spoke Virtual Network(s)](#14-create-spoke-virtual-networks)
15. [Create Resource Group for Private DNS Zones](#15-create-resource-group-for-private-dns-zones)
16. [Create Private DNS Zones](#16-create-private-dns-zones)
17. [Create Public IP Address for Azure Firewall](#17-create-public-ip-address-for-azure-firewall)
18. [Create User Assigned Managed Identity (Firewall Policy - TLS Inspection/KeyVault Secret)](#18-create-user-assigned-managed-identity-firewall-policy---tls-inspectionkeyvault-secret)
19. [Retrieve an existing Key Vault resource (Management Subscription)](#19-retrieve-an-existing-key-vault-resource-management-subscription)
20. [Create Private Endpoint for Key Vault (Management Subscription)](#20-create-private-endpoint-for-key-vault-management-subscription)
21. [Create Role Assignment for User Assignment Managed Identity to Key Vault (Management Subscription)](#21-create-role-assignment-for-user-assignment-managed-identity-to-key-vault-management-subscription)
22. [Create Fireall Policy](#22-create-fireall-policy)
23. [Create Firewall Policy Rule Collection Groups](#23-create-firewall-policy-rule-collection-groups)
24. [Create Firewall](#24-create-firewall)
25. [Create Public IP Address for Azure Bastion Host](#25-create-public-ip-address-for-azure-bastion-host)
26. [Create Azure Bastion Host](#26-create-azure-bastion-host)
27. [Retrieve an existing Storage Account resource (Management Subscription)](#27-retrieve-an-existing-storage-account-resource-management-subscription)
28. [Create Private Endpoint for Storage Account (Management Subscription)](#28-create-private-endpoint-for-storage-account-management-subscription)
29. [Retrieve an existing Storage Account resource (Shared Services Subscription))](#29-retrieve-an-existing-storage-account-resource-shared-services-subscription)
30. [Create Private Endpoint for Storage Account (Shared Services Subscription)](#30-create-private-endpoint-for-storage-account-shared-services-subscription)
31. [Retrieve an existing Automation Account resource (LAW - Logs Collection)](#31-retrieve-an-existing-automation-account-resource-law---logs-collection)
32. [Create Private Endpoint for Automation Account (LAW - Logs Collection)](#32-create-private-endpoint-for-automation-account-law---logs-collection)
33. [Retrieve an existing Automation Account resource (LAW - Sentinel)](#33-retrieve-an-existing-automation-account-resource-law---sentinel)
34. [Create Private Endpoint for Automation Account (LAW - Sentinel)](#34-create-private-endpoint-for-automation-account-law---sentinel)
35. [Retrieve an existing Recovery Services Vault Resource (Management Subscription)](#35-retrieve-an-existing-recovery-services-vault-resource-management-subscription)
36. [Create Role Assignment for Recovery Services Vault's System Managed Identity (Connectivity - PrivateDNSZones RG)](#36-create-role-assignment-for-recovery-services-vaults-system-managed-identity-connectivity---privatednszones-rg)
37. [Create Role Assignment for Recovery Services Vault's System Managed Identity (Management - VNet RG)](#37-create-role-assignment-for-recovery-services-vaults-system-managed-identity-management---vnet-rg)
38. [Create Role Assignment for Recovery Services Vault's System Managed Identity (Management - MGMT RG)](#38-create-role-assignment-for-recovery-services-vaults-system-managed-identity-management---mgmt-rg)
39. [Create Private Endpoint for Recovery Services Vault (Management Subscription)](#39-create-private-endpoint-for-recovery-services-vault-management-subscription)
40. [Retrieve an existing Recovery Services Vault Resource (Shared Services Subscription)](#40-retrieve-an-existing-recovery-services-vault-resource-shared-services-subscription)
41. [Create Role Assignment for Recovery Services Vault's System Managed Identity (Connectivity - PrivateDNSZones RG)](#41-create-role-assignment-for-recovery-services-vaults-system-managed-identity-connectivity---privatednszones-rg)
42. [Create Role Assignment for Recovery Services Vault's System Managed Identity (Shared Services - VNet RG)](#42-create-role-assignment-for-recovery-services-vaults-system-managed-identity-shared-services---vnet-rg)
43. [Create Role Assignment for Recovery Services Vault's System Managed Identity (Shared Services - MGMT RG)](#43-create-role-assignment-for-recovery-services-vaults-system-managed-identity-shared-services---mgmt-rg)
44. [Create Private Endpoint for Recovery Services Vault (Shared Services Subscription)](#44-create-private-endpoint-for-recovery-services-vault-shared-services-subscription)


<!--20. [Create Azure Monitor Private Link Scope](#20-create-azure-monitor-private-link-scope)
21. [Create Private Endpoint for Azure Monitor Private Link Scope](#21-create-private-endpoint-for-azure-monitor-private-link-scope)-->

## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

## Each of the steps below describes parameter(s) that is/are relevant to that step. You must update each of the parameter(s) with appropriate values to reflect your deplyment needs before GitHub Workflow execution.

### 1. Create Hub Resoruce Group

**Module (hubRg)** - This part of the Bicep code will create **Resrouce Group** in **Connectivity Subscription** to host following resoruces.

- **Virtual Network** for Hub
- **Network Security Groups** for Hub Virtual Network Subnets
- **Route Table** for Subnets
- **Public IP** for Azure Fireawall
- **User Assigned Managed Identity** to be used by Azure Firewall Policy 
- **Fireall Policy**
- **Firewall Policy Rule Collection Groups**
- **Azure Firewall**
- **Public IP** for Azure Bastion Host
- **Azure Bastion Host**

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| hubRg                  | `./eslz/modules/resourceGroups/deploy.bicep`                                 |

### 2. Create Spoke Resoruce Group(s)

**Module (spokeRg)** - This part of the Bicep code will create **Resrouce Group** in each of the spoke Subscription (`subscriptionId`) provided as part of `spokeVnets` parameter defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| spokeRg                | `./eslz/modules/resourceGroups/deploy.bicep`                                 |


#### Parameter Usage: `spokeVnets`

The `spokeVnets` parameter accepts an array of Spoke Virtual Networks.

| Name             | Description                                |
| :----------------| :------------------------------------------|
| `subscriptionId` | `subscriptionId` of the spoke subscription |

### 3. Create Route Tables (Connectivity Subscription)

**Module (connRouteTables)** - This part of the Bicep code will create **Route Tables** for Hub Virtual Network Subnets in Connectivity Subscription. It iterates over `routeTables` parameter defined in `parameters.json` to create Route Table.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| connRouteTables        | `./eslz/modules/network/routeTables/deploy.bicep`                            |

#### Parameter Usage: `routeTables`

The `routes` parameter accepts a JSON Array containing the Routes (name, properties).

| Name                                                            | Description                                      |
| :---------------------------------------------------------------| :------------------------------------------------|
| `name`                                                          | Name of the route table                          |
| `routes` --> `properties` --> `addressPrefix`                   | Address prefix                                   |
| `routes` --> `properties` --> `nextHopIpAddress`                | Next Hop IP Address (e.g. Firewall Private IP)   |
| `routes` --> `properties` --> `nextHopType`                     | Next Hope Type (e.g. VirtualAppliance)           |

Here's an example of specifying a `routeTables`:

<details>

<summary>Parameter JSON format</summary>

```json
"routeTables": {
    "value": [
        {
            "name": "rt-ccs-test-usva-0001",
            "routes": [
                {
                    "name": "default",
                    "properties": {
                        "addressPrefix": "0.0.0.0/0",
                        "nextHopIpAddress": "xx.xx.xx.xx",
                        "nextHopType": "VirtualAppliance"
                    }
                }
            ]
        }
    ]
}
```

</details>

### 4. Create Route Tables (Management Subscription)

**Module (mgmtRouteTables)** - This part of the Bicep code will create **Route Tables** for Spoke Virtual Network Subnets in Management Subscription. It iterates over `routeTables` parameter defined in `parameters.json` to create Route Table.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| mgmtRouteTables        | `./eslz/modules/network/routeTables/deploy.bicep`                            |

This module utilizes the same `routeTables` parameter values used in spte 3.

### 5. Create Route Tables (Shared Services Subscription)

**Module (ssvcRouteTables)** - This part of the Bicep code will create **Route Tables** for Spoke Virtual Network Subnets in Shared Services Subscription. It iterates over `routeTables` parameter defined in `parameters.json` to create Route Table.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| ssvcRouteTables        | `./eslz/modules/network/routeTables/deploy.bicep`                            |

This module utilizes the same `routeTables` parameter values used in spte 3.

### 6. Create Route Tables (Identity Subscription)

**Module (idenRouteTables)** - This part of the Bicep code will create **Route Tables** for Spoke Virtual Network Subnets in Identity Subscription. It iterates over `routeTables` parameter defined in `parameters.json` to create Route Table.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| idenRouteTables        | `./eslz/modules/network/routeTables/deploy.bicep`                            |

This module utilizes the same `routeTables` parameter values used in spte 3.

### 7. Create Route Tables (Sandbox Subscription)

**Module (sandRouteTables)** - This part of the Bicep code will create **Route Tables** for Spoke Virtual Network Subnets in Sandbox Subscription. It iterates over `routeTables` parameter defined in `parameters.json` to create Route Table.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| sandRouteTables        | `./eslz/modules/network/routeTables/deploy.bicep`                            |

This module utilizes the same `routeTables` parameter values used in spte 3.

### 8. Create Network Security Group(s) (Connectivity Subscription)

**Module (connNsgs)** - This part of the Bicep code will create **Network Security Group(s)** for Hub Virtual Network Subnets in Connectivity Subscription. It iterates over `hubNetworkSecurityGroups` parameter defined in `parameters.json` to create Network Security Groups. One of the NSG will be used to associate with `AzureBastionSubnet` subnet in Hub Virtual Network. It contains all the required security rules to control Inbound/Outbound traffic related to Azure Bastion Host. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| connNsgs               | `./eslz/modules/network/networkSecurityGroups/deploy.bicep`                  |

#### Parameter Usage: `hubNetworkSecurityGroups`

The `hubNetworkSecurityGroups` parameter accepts a JSON Array containing the Network Security Groups (name, securityRules, roleAssignments).

| Name                                                            | Description                                      |
| :---------------------------------------------------------------| :------------------------------------------------|
| `name`                                                          | Name of Network Security Group                   |
| `securityRules` --> `name`                                      | Name of Network Security Rule                    |
| `securityRules` --> `properties` --> `access`                   | Access type                                      |
| `securityRules` --> `properties` --> `direction`                | Direction                                        |
| `securityRules` --> `properties` --> `priority`                 | Priority                                         |
| `securityRules` --> `properties` --> `sourceAddressPrefix`      | Source Address Prefix                            |
| `securityRules` --> `properties` --> `destinationAddressPrefix` | Destination Address Prefix                       |
| `securityRules` --> `properties` --> `protocol`                 | Protocol                                         |
| `securityRules` --> `properties` --> `sourcePortRange`          | Source Port Range                                |
| `securityRules` --> `properties` --> `destinationPortRange`     | Destination Port Range                           |
| `securityRules` --> `properties` --> `destinationPortRanges`    | Destination Port Ranges                          |
| `roleAssignments`                                               | Array of Role Assignments                        |
| `roleAssignments` --> `roleDefinitionIdOrName`                  | Azure Role Definition Name                       |
| `roleAssignments` --> `principalIds`                            | `objectId`'s of user, group or service principal |

**Important** 
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

Here's an example of specifying a `hubNetworkSecurityGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
"hubNetworkSecurityGroups": {
    "value": [
        {
            "name": "nsg-css-prod-usva-abh",
            "securityRules": [
                {                                
                    "name": "AllowHttpsInbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 120,
                        "sourceAddressPrefix": "Internet",
                        "destinationAddressPrefix": "*",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }                                
                },
                {
                    "name": "AllowGatewayManagerInbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 130,
                        "sourceAddressPrefix": "GatewayManager",
                        "destinationAddressPrefix": "*",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }
                },
                {
                    "name": "AllowAzureLoadBalancerInbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 140,
                        "sourceAddressPrefix": "AzureLoadBalancer",
                        "destinationAddressPrefix": "*",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }
                },
                {
                    "name": "AllowBastionHostCommunication",
                    "properties": {
                        "access": "Allow",
                        "direction": "Inbound",
                        "priority": 150,
                        "sourceAddressPrefix": "VirtualNetwork",
                        "destinationAddressPrefix": "VirtualNetwork",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRanges": [
                            "8080",
                            "5701"
                        ]
                    }
                },
                {
                    "name": "AllowSshRDPOutbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 100,
                        "sourceAddressPrefix": "*",
                        "destinationAddressPrefix": "VirtualNetwork",
                        "protocol": "*",
                        "sourcePortRange": "*",
                        "destinationPortRanges": [
                            "22",
                            "3389"
                        ]
                    }
                },
                {
                    "name": "AllowAzureCloudOutbound",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 110,
                        "sourceAddressPrefix": "*",
                        "destinationAddressPrefix": "AzureCloud",
                        "protocol": "Tcp",
                        "sourcePortRange": "*",
                        "destinationPortRange": "443"
                    }
                },
                {
                    "name": "AllowBastionCommunication",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 120,
                        "sourceAddressPrefix": "VirtualNetwork",
                        "destinationAddressPrefix": "VirtualNetwork",
                        "protocol": "*",
                        "sourcePortRange": "*",
                        "destinationPortRanges": [
                            "8080",
                            "5701"
                        ]
                    }
                },
                {
                    "name": "AllowGetSessionInformation",
                    "properties": {
                        "access": "Allow",
                        "direction": "Outbound",
                        "priority": 130,
                        "sourceAddressPrefix": "*",
                        "destinationAddressPrefix": "Internet",
                        "protocol": "*",
                        "sourcePortRange": "*",
                        "destinationPortRange": "80"
                    }
                }
            ],
            "roleAssignments": [
                {
                    "roleDefinitionIdOrName": "Contributor",
                    "principalIds": [
                        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
                    ]
                }
            ]
        }
    ]
}
```

</details>


### 9. Create Network Security Group(s) (Management Subscription) 

**Module (mgmtNsgs)** - This part of the Bicep code will create **Network Security Group(s)** for Spoke Virtual Network Subnets in Management Subscription. It iterates over `spokeNetworkSecurityGroups` parameter defined in `parameters.json` to create Network Security Groups. One of the NSG will be used to associate with subnets in Spoke Virtual Network. It contains all the required security rules to control Inbound traffic from Azure Bastion Subnet to spoke subnet hosting virtual machines to facilitate RDP/SSH connections. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| mgmtNsgs               | `./eslz/modules/network/networkSecurityGroups/deploy.bicep`                  |

#### Parameter Usage: `spokeNetworkSecurityGroups`

The `spokeNetworkSecurityGroups` parameter accepts a JSON Array containing the Network Security Groups (name, securityRules, roleAssignments).

| Name                                                            | Description                                      |
| :---------------------------------------------------------------| :------------------------------------------------|
| `name`                                                          | Name of Network Security Group                   |
| `securityRules` --> `name`                                      | Name of Network Security Rule                    |
| `securityRules` --> `properties` --> `access`                   | Access type                                      |
| `securityRules` --> `properties` --> `direction`                | Direction                                        |
| `securityRules` --> `properties` --> `priority`                 | Priority                                         |
| `securityRules` --> `properties` --> `sourceAddressPrefix`      | Source Address Prefix                            |
| `securityRules` --> `properties` --> `destinationAddressPrefix` | Destination Address Prefix                       |
| `securityRules` --> `properties` --> `protocol`                 | Protocol                                         |
| `securityRules` --> `properties` --> `sourcePortRange`          | Source Port Range                                |
| `securityRules` --> `properties` --> `destinationPortRange`     | Destination Port Range                           |
| `securityRules` --> `properties` --> `destinationPortRanges`    | Destination Port Ranges                          |
| `roleAssignments`                                               | Array of Role Assignments                        |
| `roleAssignments` --> `roleDefinitionIdOrName`                  | Azure Role Definition Name                       |
| `roleAssignments` --> `principalIds`                            | `objectId`'s of user, group or service principal |

**Important** 
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

Here's an example of specifying a `spokeNetworkSecurityGroups`:

<details>

<summary>Parameter JSON format</summary>

```json
"spokeNetworkSecurityGroups": {
    "value": [
        {
            "name": "nsg-ccs-test-usva-vms",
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
}
```

</details>

### 10. Create Network Security Group(s) (Shared Services Subscription)

**Module (ssvcNsgs)** - This part of the Bicep code will create **Network Security Group(s)** for Spoke Virtual Network Subnets in Shared Services Subscription. It iterates over `spokeNetworkSecurityGroups` parameter defined in `parameters.json` to create Network Security Groups. One of the NSG will be used to associate with subnets in Spoke Virtual Network. It contains all the required security rules to control Inbound traffic from Azure Bastion Subnet to spoke subnet hosting virtual machines to facilitate RDP/SSH connections. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| ssvcNsgs               | `./eslz/modules/network/networkSecurityGroups/deploy.bicep`                  |

This module utilizes the same `spokeNetworkSecurityGroups` parameter values as step 9.


### 11. Create Network Security Group(s) (Identity Subscription)

**Module (idenNsgs)** - This part of the Bicep code will create **Network Security Group(s)** for Spoke Virtual Network Subnets in Identity Subscription. It iterates over `spokeNetworkSecurityGroups` parameter defined in `parameters.json` to create Network Security Groups. One of the NSG will be used to associate with subnets in Spoke Virtual Network. It contains all the required security rules to control Inbound traffic from Azure Bastion Subnet to spoke subnet hosting virtual machines to facilitate RDP/SSH connections. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| idenNsgs               | `./eslz/modules/network/networkSecurityGroups/deploy.bicep`                  |

This module utilizes the same `spokeNetworkSecurityGroups` parameter values as step 9.

### 12. Create Network Security Group(s) (Sandbox Subscription)

**Module (sandNsgs)** - This part of the Bicep code will create **Network Security Group(s)** for Spoke Virtual Network Subnets in Sandbox Subscription. It iterates over `spokeNetworkSecurityGroups` parameter defined in `parameters.json` to create Network Security Groups. One of the NSG will be used to associate with subnets in Spoke Virtual Network. It contains all the required security rules to control Inbound traffic from Azure Bastion Subnet to spoke subnet hosting virtual machines to facilitate RDP/SSH connections. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| sandNsgs               | `./eslz/modules/network/networkSecurityGroups/deploy.bicep`                  |

This module utilizes the same `spokeNetworkSecurityGroups` parameter values as step 9.


### 13. Create Hub Virtual Network

**Module (hubVnet)** - This part of the Bicep code will create **Hub Virtual Network**. It iterates over `hubVnetName`, `hubVnetAddressPrefixes`, and `hubVnetSubnets` parameters defined in `parameters.json` to create Hub Virtual Network.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| hubVnet                | `./eslz/modules/network/virtualNetworks/deploy.bicep`                        |

#### Parameter Usage: `hubVnetName`, `hubVnetAddressPrefixes`, & `hubVnetSubnets`

The `hubVnetName` parameter accepts a string value containing Hub Virtual Network Name.

| Name           | Description                     |
| :--------------| :-------------------------------|
| `hubVnetName`  | Name of the Hub Virtual Network |

The `hubVnetAddressPrefixes` parameter accepts an array of Hub Virtual Network Address Prefixes.

| Name                      | Description                              |
| :-------------------------| :----------------------------------------|
| `hubVnetAddressPrefixes`  | Hub Virtual Network Address Prefixes     |

The `hubVnetSubnets` parameter accepts an array of Subnets.

| Name                                | Description                                                     |
| :-----------------------------------| :-------------------------------------------------------------- |
| `name`                              | Name of the Subnet                                              |
| `addressPrefix`                     | Subnet AddressPrefix                                            |
| `networkSecurityGroupId`            | `resourceId` of Network Security Group                          |
| `serviceEndpoints`                  | Array of Service Endpoints                                      |
| `serviceEndpoints` --> `service`    | Azure Service (e.g. `Microsoft.Sql`)                            |
| `privateEndpointNetworkPolicies`    | `Enabled` or `Disabled` - Private Endpoint Network Policies     |
| `privateLinkServiceNetworkPolicies` | `Enabled` or `Disabled` - Private Link Service Network Policies |

Here's an example of specifying a `hubVnetName`:

<details>

<summary>Parameter JSON format</summary>

```json
"hubVnetName": {
    "value": "vnet-ccs-prod-usva-conn"
}
```

</details>


Here's an example of specifying a `hubVnetAddressPrefixes`:

**Important** - `hubVnetAddressPrefixes` must be configured with appropriate Address Prefix for the Subnet.

<details>

<summary>Parameter JSON format</summary>

```json
"hubVnetAddressPrefixes": {
    "value": [
    "xx.xx.xx.xx/xx"
    ]
}
```

</details>


Here's an example of specifying a `hubVnetSubnets`:

**Important** 
- `addressPrefix` must be configured with appropriate Address Prefix for the Subnet.

<details>

<summary>Parameter JSON format</summary>

```json
"hubVnetSubnets": {
    "value": [
        {
            "name": "GatewaySubnet",
            "addressPrefix": "xx.xx.xx.xx/xx"
        },
        {
            "name": "AzureFirewallSubnet",
            "addressPrefix": "xx.xx.xx.xx/xx"
        },
        {
            "name": "AzureFirewallManagementSubnet",
            "addressPrefix": "xx.xx.xx.xx/xx"
        },
        {
            "name": "AzureBastionSubnet",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-abh"
        },
        {
            "name": "snet-ccs-prod-usva-app",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
                {
                    "service": "Microsoft.Storage"
                },
                {
                    "service": "Microsoft.Sql"
                }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001"
        },
        {
            "name": "snet-ccs-prod-usva-data",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
                {
                    "service": "Microsoft.Storage"
                },
                {
                    "service": "Microsoft.Sql"
                }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001"
        },
        {
            "name": "snet-ccs-prod-usva-mgmt",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
                {
                    "service": "Microsoft.Storage"
                },
                {
                    "service": "Microsoft.Sql"
                }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001"
        },
        {
            "name": "snet-ccs-prod-usva-web",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
                {
                    "service": "Microsoft.Storage"
                },
                {
                    "service": "Microsoft.Sql"
                }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001"
        }
    ]
}
```

</details>


### 14. Create Spoke Virtual Network(s)

**Module (spokeVnet)** - This part of the Bicep code will create **Spoke Virtual Networks** in each of the spoke Subscription (`subscriptionId`) provided as part of `spokeVnets` parameter defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| spokeVnet              | `./eslz/modules/network/virtualNetworks/deploy.bicep`                        |

#### Parameter Usage: `spokeVnets`

The `spokeVnets` parameter accepts an array of Spoke Virtual Networks.

| Name                                                                  | Description                                                     |
| :-------------------------------------------------------------------- | :-------------------------------------------------------------- |
| `name`                                                                | Name of the Spoke Virtual Network                               |
| `subscriptionId`                                                      | `subscriptionId` of the spoke subscription                      |
| `addressPrefix`                                                       | Spoke Virtual Network Address Prefixes                          |
| `subnets`                                                             | Array of Subnets                                                |
| `subnets`--> `name`                                                   | Name of the Subnet                                              |
| `subnets`--> `addressPrefix`                                          | Subnet AddressPrefix                                            |
| `subnets`--> `networkSecurityGroupId`                                 | `resourceId` of Network Security Group                          |
| `subnets`--> `serviceEndpoints`                                       | Array of Service Endpoints                                      |
| `subnets`--> `serviceEndpoints` --> `service`                         | Azure Service (e.g. `Microsoft.Sql`)                            |
| `subnets`--> `privateEndpointNetworkPolicies`                         | `Enabled` or `Disabled` - Private Endpoint Network Policies     |
| `subnets`--> `privateLinkServiceNetworkPolicies`                      | `Enabled` or `Disabled` - Private Link Service Network Policies |
| `virtualNetworkPeerings`                                              | Array of Virtual Network Peerings                               |
| `virtualNetworkPeerings` --> `remoteVirtualNetworkId`                 | `resourceId` of Hub Virtual Network                             |
| `virtualNetworkPeerings` --> `allowForwardedTraffic`                  | `True` or `False`                                               |
| `virtualNetworkPeerings` --> `allowGatewayTransit`                    | `True` or `False`                                               |      
| `virtualNetworkPeerings` --> `allowVirtualNetworkAccess`              | `True` or `False`                                               |
| `virtualNetworkPeerings` --> `useRemoteGateways`                      | `True` or `False`                                               |
| `virtualNetworkPeerings` --> `remotePeeringEnabled`                   | `True` or `False`                                               |
| `virtualNetworkPeerings` --> `remotePeeringAllowVirtualNetworkAccess` | `True` or `False`                                               |
| `virtualNetworkPeerings` --> `remotePeeringAllowForwardedTraffic`     | `True` or `False`                                               |


Here's an example of specifying a `spokeVnets`:

**Important** 
- `subscriptionId` must be configured with `subscriptionId` value of respective **Spoke Subscription**. 
- `addressPrefixes` must be configured with appropriate Address Prefix for the **Spoke Virtual Network**. 
- `remoteVirtualNetworkId` under `virtualNetworkPeerings` must be configured with `resourceId` of **Hub Virtual Network**. 

<details>

<summary>Parameter JSON format</summary>

```json
"spokeVnets": {
    "value": [
    {
        "name": "vnet-ccs-prod-usva-mgmt",
        "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "addressPrefixes": [
        "xx.xx.xx.xx/xx"
        ],
        "dnsServers": [
        "xx.xx.xx.xx"
        ],
        "subnets": [
        {
            "name": "snet-ccs-prod-usva-app",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-prod-usva-data",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-prod-usva-mgmt",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-prod-usva-web",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        }
        ],
        "virtualNetworkPeerings": [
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
    {
        "name": "vnet-ccs-prod-usva-iden",
        "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "addressPrefixes": [
        "xx.xx.xx.xx/xx"
        ],
        "dnsServers": [
        "xx.xx.xx.xx"
        ],
        "subnets": [
        {
            "name": "snet-ccs-prod-usva-iden",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-prod-usva-mgmt",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        }
        ],
        "virtualNetworkPeerings": [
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
    {
        "name": "vnet-ccs-prod-usva-ssvc",
        "subscriptionId": "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx",
        "addressPrefixes": [
        "xx.xx.xx.xx/xx"
        ],
        "dnsServers": [
        "xx.xx.xx.xx"
        ],
        "subnets": [
        {
            "name": "snet-ccs-prod-usva-app",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-prod-usva-data",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-prod-usva-mgmt",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-prod-usva-web",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        }
        ],
        "virtualNetworkPeerings": [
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
    {
        "name": "vnet-ccs-test-usva-sand",
        "subscriptionId": "fa8dcb2f-02cf-4138-b887-e19132b7857b",
        "addressPrefixes": [
        "xx.xx.xx.xx/xx"
        ],
        "dnsServers": [
        "xx.xx.xx.xx"
        ],
        "subnets": [
        {
            "name": "snet-ccs-test-usva-app",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-test-usva-data",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-test-usva-mgmt",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
        },
        {
            "name": "snet-ccs-test-usva-web",
            "addressPrefix": "xx.xx.xx.xx/xx",
            "serviceEndpoints": [
            {
                "service": "Microsoft.Storage"
            },
            {
                "service": "Microsoft.Sql"
            }
            ],
            "privateEndpointNetworkPolicies": "Disabled",
            "privateLinkServiceNetworkPolicies": "Enabled",
            "routeTableId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/routeTables/rt-ccs-test-usva-0001",
            "networkSecurityGroupId": "/subscriptions/xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx/resourceGroups/rg-ccs-test-usva-vnet/providers/Microsoft.Network/networkSecurityGroups/nsg-ccs-test-usva-vms"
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
}
```

</details>


### 15. Create Resource Group for Private DNS Zones

**Module (priDNSZonesRg)** - This part of the Bicep code will create **Resrouce Group** in **Connectivity Subscription** to host following resoruces.

- **Private DNS Zones**

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| priDNSZonesRg          | `./eslz//modules/resourceGroups/deploy.bicep`                                |

### 16. Create Private DNS Zones

**Module (priDNSZones)** - This part of the Bicep code will create **Private DNS Zones** to be used as centralized resource by each subscription when private endpoints gets created. It iterates over `privateDnsZones` parameter defined in `privateDNSZones.json` to create Private DNS Zones.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| priDNSZones            | `./eslz/modules/network/privateDnsZones/deploy.bicep`                        |

#### Parameter Usage: `privateDnsZones`

The `privateDnsZones` parameter accepts a JSON Array containing the Private DNS Zones. Review json format of the `privateDNSZones.json` file at the top of this document. 

#### Variables

1. `params` variable is created using contnet from `'.parameters/parameters.json'` file.

    `var params = json(loadTextContent('.parameters/parameters.json'))`

2. `spokeVNetsResourceIds` varibale is created iterating over `spokeVnets` parameter and building `resourceId` of each spoke Virtual Networks using `subscriptionId`, `vnetRgName` and `vNet.name`.

    `var spokeVNetsResourceIds = [for vNet in params.parameters.spokeVnets.value: resourceId(vNet.subscriptionId, vnetRgName, 'Microsoft.Network/virtualNetworks', vNet.name)]`

3. `hubVNetResourceId` varibale is created by building `resourceId` of Hub Virtual Network using `hubVnetSubscriptionId`, `vnetRgName` and `hubVnetName`.

    `var hubVNetResourceId = [ resourceId(hubVnetSubscriptionId, vnetRgName, 'Microsoft.Network/virtualNetworks', params.parameters.hubVnetName.value) ]`

4. `vNetResourceIds` varibale is created by combining two varibales using `union` function - This will be input for `virtualNetworkLinks` configuration for each Private DNS Zones.

    `var vNetResourceIds = union(hubVNetResourceId, spokeVNetsResourceIds)`



### 17. Create Public IP Address for Azure Firewall

**Module (afwPip)** - This part of the Bicep code will create **Public IP** for **Azure Firewall** using `publicIPSkuName`, `publicIPAllocationMethod` and `publicIPzones` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| afwPip                 | `./eslz/modules/network/publicIPAddresses/deploy.bicep`                      |

#### Parameter Usage: `publicIPSkuName`, `publicIPAllocationMethod` and `publicIPzones`

The `publicIPSkuName` parameter accepts an array of Spoke Virtual Networks.

| Name               | Description                          |
| :------------------| :------------------------------------|
| `publicIPSkuName`  | Public IP SKU Name (e.g. `Standard`) |

The `publicIPAllocationMethod` parameter accepts an array of Spoke Virtual Networks.

| Name                        | Description                                 |
| :---------------------------| :-------------------------------------------|
| `publicIPAllocationMethod`  | Public IP allocation method (e.g. `Static`) |

The `publicIPzones` parameter accepts an array of Spoke Virtual Networks.

| Name             | Description                    |
| :----------------| :------------------------------|
| `publicIPzones`  | Public IP availability zone(s) |

Here's an example of specifying a `publicIPSkuName`:

<details>

<summary>Parameter JSON format</summary>

```json
"publicIPSkuName": {
    "value": "Standard"
}
```

</details>

Here's an example of specifying a `publicIPAllocationMethod`:

<details>

<summary>Parameter JSON format</summary>

```json
"publicIPAllocationMethod": {
    "value": "Static"
}
```

</details>

Here's an example of specifying a `publicIPzones`:

<details>

<summary>Parameter JSON format</summary>

```json
"publicIPzones": {
    "value": [
        "1",
        "2",
        "3"
    ]
}
```

</details>

### 18. Create User Assigned Managed Identity (Firewall Policy - TLS Inspection/KeyVault Secret)

**Module (userMiAfwp)** - This part of the Bicep code will create **User Assigned Managed Identity** to be used by **Azure Firewall Policy**. This identity will be given appropriate permissions to access Azure key Vault Secrets so firewall policy can utilize the secrect in its TLS Inspection configuration.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| userMiAfwp             | `./eslz/modules/managedIdentity/userAssignedIdentities/deploy.bicep`         |


### 19. Retrieve an existing Key Vault resource (Management Subscription)

**Resource (akv)** - This part of the code retrieves existing **Key Vault** created in **Management Subscription** in previous step. This will be used in next step to create private endpoint.

### 20. Create Private Endpoint for Key Vault (Management Subscription)

**Module (akvPe)** - This part of the Bicep code will create **Private Endpoint** for Key Vault (groupIds = `vault`). 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| akvPe                  | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Management Subscription** utilizing local **Subnet** there while utilizing **Private DNS Zones** located in **Connectivity Subscription (`hubVnetSubscriptionId`)** to store its DNS records.

| Property Name           |  Property Value                                                                                                                        |
|:------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| `groupIds`              | `vault`                                                                                                                                |
| `subnetResourceId`      | `resourceId(mgmtsubid, vnetRgName, 'Microsoft.Network/virtualNetworks/subnets', mgmtVnetName, peSubnetName)`                           |
| `privateDNSResourceIds` | `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.vaultcore.usgovcloudapi.net')` |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value          | Description                           |
| :-------------------------------| :--------------|:------------------------------------- |
| `serviceResourceId`             | `akv.id`       | `resourceId` of `akv` resoruce        |




### 21. Create Role Assignment for User Assignment Managed Identity to Key Vault (Management Subscription)

**Module (roleAssignmentKeyVault)** - This part of the Bicep code creates an Role Assignments at Resoruce Group scope in Management Subscription. This role assignment will provide User Assigned Managed Identity permissions to access Key Vault Secrets.

| Module Symbolic Name                                 |  Module Template File                                                        |
|:-----------------------------------------------------|:-----------------------------------------------------------------------------|
| roleAssignmentKeyVault                               | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`    |

The parameters used for this role assignment are as listed below.

| Name                      | Description                                                                           |
| :-------------------------| :------------------------------------------------------------------------------------ |
| `scope`                   | Resource Group `rg-ccs-prod-usva-siem` in **Management Subscription**                 |
| `roleDefinitionIdOrName`  | Built-in role - `Key Vault Secrets User`                                              |
| `principalIds`            | `User Assigned Managed Identity` in **Connectivity Subscription**                     |

### 22. Create Fireall Policy

**Module (afwp)** - This part of the Bicep code will create **Azure Firewall Policy** using `firewallPolicies` parameter defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| afwp                   | `./eslz/modules/network/firewallPolicies/deploy.bicep`                       |

#### Parameter Usage: `firewallPolicies`

The `firewallPolicies` parameter accepts an array of Firewall Policy configurations.

| Name                                      | Description                                   |
| :-----------------------------------------| :---------------------------------------------|
| `insightsIsEnabled`                       | Bool to enable/disable insights               |
| `tier`                                    | Firewall Policy Tier                          |
| `enableDnsProxy`                          | Bool to enable/disable DNS Proxy              |
| `customDnsServers`                        | List of Custom DNS Servers - DNS Proxy        |
| `transportSecurityCertificateName`        | Certificate Name to be used in TLS Inspection |
| `intrusionDetectionMode`                  | Intrusion Detection Mode                      |
| `intrusionDetectionBypassTrafficSettings` | Intrusion Detection Bypass Traffic setting    |
| `intrusionDetectionSignatureOverrides`    | Intrusion Detection Signature Overrides       |
| `threatIntelMode`                         | Threat Intel Mode                             |
| `threatIntelFqdns`                        | Threat Intel FDNs                             |
| `threatIntelIpAddresses`                  | Threat Intel IP Addresses                     |

Here's an example of specifying a `firewallPolicies`:

<details>

<summary>Parameter JSON format</summary>

```json
"firewallPolicies": {
    "value": [
        {
            "insightsIsEnabled": true,
            "tier": "Premium",
            "enableDnsProxy": true,
            "customDnsServers": [],
            "transportSecurityCertificateName": "tlsInspection",
            "intrusionDetectionMode": "Deny",
            "intrusionDetectionBypassTrafficSettings": [],
            "intrusionDetectionSignatureOverrides": [],
            "threatIntelMode": "Deny",
            "threatIntelFqdns": [],
            "threatIntelIpAddresses": []
        }
    ]
}
```

</details>


### 23. Create Firewall Policy Rule Collection Groups

**Module (afwprcg)** - This part of the Bicep code will create **Azure Firewall Policy Rule Collection Groups** using `firewallPolicyRuleCollectionGroups` parameter defined in `fwpolicyRuleCollectionGroups.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| afwprcg                | `./eslz/modules/network/firewallPolicies/ruleCollectionGroups/deploy.bicep`  |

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
                                "10.30.8.0/21"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "10.20.11.0/24",
                                "10.30.16.0/21"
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
                                "10.20.11.0/24"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "10.30.8.0/21",
                                "10.30.16.0/21"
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
                                "10.30.16.0/21"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "10.30.8.0/21",
                                "10.20.11.0/24"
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
                                "10.30.16.0/21"
                            ],
                            "sourceIpGroups": [],
                            "ruleType": "NetworkRule",
                            "destinationIpGroups": [],
                            "destinationAddresses": [
                                "10.30.8.0/21",
                                "10.20.11.0/24"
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
                                "10.30.64.0/24"
                            ],
                            "sourceIpGroups": [],
                            "destinationAddresses": [
                                "10.30.0.0/21",
                                "10.30.8.0/21",
                                "10.20.11.0/24",
                                "10.30.16.0/21"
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
                                "10.30.64.0/24"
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
                                "10.30.64.0/24"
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

### 24. Create Firewall

**Module (afw)** - This part of the Bicep code will create **Azure Firewall** using `firewallSkuTier`, `firewallZones` and `firewallRoleAssignments` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| afw                    | `./eslz/modules/network/azureFirewalls/deploy.bicep`                         |

#### Parameter Usage: `firewallSkuTier`, `firewallZones` and `firewallRoleAssignments`

The `firewallSkuTier` parameter accepts a string value for Azure Firewall SKU Tier.

| Name               | Description                              |
| :------------------| :----------------------------------------|
| `firewallSkuTier`  | Azure Firewall SKU Tier (e.g. `Premium`) |

The `firewallZones` parameter accepts a string value for Azure Firewall Availability Zones.

| Name             | Description                         |
| :----------------| :-----------------------------------|
| `firewallZones`  | Azure Firewall availability zone(s) |

The `firewallRoleAssignments` parameter accepts an array value for Azure Firewall Role Assignments.

| Name                      | Description                                      |
| :-------------------------| :------------------------------------------------|
| `roleDefinitionIdOrName`  | Azure Role Definition Name                       |
| `principalIds`            | `objectId`'s of user, group or service principal |


Here's an example of specifying a `firewallSkuTier`:

<details>

<summary>Parameter JSON format</summary>

```json
"firewallSkuTier": {
    "value": "Premium"
}
```

</details>


Here's an example of specifying a `firewallZones`:

<details>

<summary>Parameter JSON format</summary>

```json
"firewallZones": {
    "value": [
        "1",
        "2",
        "3"
    ]
}
```

</details>


Here's an example of specifying a `firewallRoleAssignments`:

**Important** 
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

<details>

<summary>Parameter JSON format</summary>

```json
"firewallRoleAssignments": {
    "value": [
        {
            "roleDefinitionIdOrName": "Contributor",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        }
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                | Value                            | Description                           |
| :---------------------------| :------------------------------- |:------------------------------------- |
| `publicIPAddressResourceId` | `afwPip.outputs.resourceId`      | `resourceId` output of `afwPip` module|
| `subnetResourceId`          | `resourceId(hubVnetSubscriptionId, resourceGroupName, 'Microsoft.Network/virtualNetworks/subnets', hubVnetName, 'AzureFirewallSubnet')` | Retrieving **AzureFirewallSubnet** resourceId using `resourceId` function   |
| `firewallPolicyId`          | `afwp.outputs.resourceId`        | `resourceId` output of `afwp` module  |


### 25. Create Public IP Address for Azure Bastion Host

**Module (bhPip)** - This part of the Bicep code will create **Public IP** for **Azure Bastion Host** using `publicIPSkuName`, `publicIPAllocationMethod` and `publicIPzones` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| bhPip                  | `./eslz/modules/network/publicIPAddresses/deploy.bicep`                      |

For **Parameter Usage** and **Parameter JSON format**, refer to step [6. Create Public IP Address for Azure Firewall](https://github.com/njpatel54/eslz-nilesh/wiki/3-Platform-VNets#6-create-public-ip-address-for-azure-firewall).

### 26. Create Azure Bastion Host

**Module (bas)** - This part of the Bicep code will create **Azure Bastion Host** using `bastionHostSkuType`, `bastionHostScaleUnits` and `bastionHostRoleAssignments` parameters defined in `parameters.json` file.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| bas                    | `./eslz/modules/network/bastionHosts/deploy.bicep`                           |

#### Parameter Usage: `bastionHostSkuType`, `bastionHostScaleUnits` and `bastionHostRoleAssignments`

The `bastionHostSkuType` parameter accepts a string value for Azure Bastion Host SKU Type.

| Name                  | Description                                  |
| :---------------------| :--------------------------------------------|
| `bastionHostSkuType`  | Azure Bastion Host SKU Tier (e.g. `Premium`) |

The `bastionHostScaleUnits` parameter accepts a string value for Azure Bastion Host Scale Units.

| Name                     | Description                    |
| :------------------------| :------------------------------|
| `bastionHostScaleUnits`  | Azure Bastion Host Scale Units |

The `bastionHostRoleAssignments` parameter accepts an array value for Azure Bastion Host Role Assignments.

| Name                      | Description                                      |
| :-------------------------| :------------------------------------------------|
| `roleDefinitionIdOrName`  | Azure Role Definition Name                       |
| `principalIds`            | `objectId`'s of user, group or service principal |

Here's an example of specifying a `bastionHostSkuType`:

<details>

<summary>Parameter JSON format</summary>

```json
"bastionHostSkuType": {
    "value": "Standard"
}
```

</details>


Here's an example of specifying a `bastionHostScaleUnits`:

<details>

<summary>Parameter JSON format</summary>

```json
"bastionHostScaleUnits": {
    "value": 4
}
```

</details>


Here's an example of specifying a `bastionHostRoleAssignments`:

**Important** 
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role.

<details>

<summary>Parameter JSON format</summary>

```json
"bastionHostRoleAssignments": {
    "value": [
        {
            "roleDefinitionIdOrName": "Contributor",
            "principalIds": [
                "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
            ]
        }
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                   | Value                        | Description                             |
| :------------------------------| :----------------------------|:--------------------------------------- |
| `vNetId`                       | `hubVnet.outputs.resourceId` | `resourceId` output of `hubVnet` module |
| `azureBastionSubnetPublicIpId` | `bhPip.outputs.resourceId`   | `resourceId` output of `bhPip` module   |



### 27. Retrieve an existing Storage Account resource (Management Subscription)

**Resource (saMgmt)** - This part of the code retrieves existing **Storage Account** created in **Management Subscription** in previous step. This will be used in next step to create private endpoint.

### 28. Create Private Endpoint for Storage Account (Management Subscription)

**Module (saMgmtPe)** - This part of the Bicep code will create **Private Endpoint** for Storage Account by iterating over sub-resource(s) defined in `stgGroupIds` parameter. This code also uses variable map object called `groupIds` to appropriately map correct Private DNS Zone to a given sub-resource.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| saMgmtPe               | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Management Subscription** using local **Subnet** while utilizing **Private DNS Zones** located in **Connectivity Subscription (`hubVnetSubscriptionId`)** to store its DNS records.

Here's an example of specifying a `stgGroupIds` parameter:

<details>

<summary>Parameter JSON format</summary>

```json
"stgGroupIds": {
    "value": [
        "blob",
        "file"
    ]
}
```
</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value          | Description                           |
| :-------------------------------| :--------------|:------------------------------------- |
| `serviceResourceId`             | `saMgmt.id`    | `resourceId` of `saMgmt` resoruce     |

### 29. Retrieve an existing Storage Account resource (Shared Services Subscription)

**Resource (saSsvc)** - This part of the code retrieves existing **Storage Account** created in **Shared Services Subscription** in previous step. This will be used in next step to create private endpoint.

### 30. Create Private Endpoint for Storage Account (Shared Services Subscription)

**Module (saSsvcPe)** - This part of the Bicep code will create **Private Endpoint** for Storage Account by iterating over sub-resource(s) defined in `stgGroupIds` parameter. This code also uses variable map object called `groupIds` to appropriately map correct Private DNS Zone to a given sub-resource.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| saSsvcPe               | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Management Subscription** using local **Subnet** while utilizing **Private DNS Zones** located in **Connectivity Subscription (`hubVnetSubscriptionId`)** to store its DNS records.

Here's an example of specifying a `stgGroupIds` parameter:

<details>

<summary>Parameter JSON format</summary>

```json
"stgGroupIds": {
    "value": [
        "blob",
        "file"
    ]
}
```
</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value          | Description                           |
| :-------------------------------| :--------------|:------------------------------------- |
| `serviceResourceId`             | `saMgmtPe.id`  |`resourceId` of `saMgmtPe` resoruce    |

### 31. Retrieve an existing Automation Account resource (LAW - Logs Collection)

**Resource (aaLoga)** - This part of the code retrieves existing **Automation Account** created in **Management Subscription** in previous step. This will be used in next step to create private endpoint.

### 32. Create Private Endpoint for Automation Account (LAW - Logs Collection)

**Module (aaLogaPe)** - This part of the Bicep code will create **Private Endpoint** for Automation Account by iterating over sub-resource(s) defined in `aaGroupIds` variable.. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| aaLogaPe               | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Management Subscription** utilizing local **Subnet** there while utilizing **Private DNS Zones** located in **Connectivity Subscription (`hubVnetSubscriptionId`)** to store its DNS records.

Here's an example of specifying a `aaGroupIds` parameter:

<details>

<summary>Parameter JSON format</summary>

```s
aaGroupIds = [
  'Webhook'
  'DSCAndHybridWorker'
]
```
</details>


Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value          | Description                           |
| :-------------------------------| :--------------|:------------------------------------- |
| `serviceResourceId`             | `aaLoga.id`    | `resourceId` of `aaLoga` resoruce     |

### 33. Retrieve an existing Automation Account resource (LAW - Sentinel)

**Resource (aaLogaSentinel)** - This part of the code retrieves existing **Automation Account** created in **Management Subscription** in previous step. This will be used in next step to create private endpoint.

### 34. Create Private Endpoint for Automation Account (LAW - Sentinel) 

**Module (aaLogaSentinelPe)** - This part of the Bicep code will create **Private Endpoint** for Automation Account by iterating over sub-resource(s) defined in `aaGroupIds` variable.. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| aaLogaSentinelPe       | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Management Subscription** utilizing local **Subnet** there while utilizing **Private DNS Zones** located in **Connectivity Subscription (`hubVnetSubscriptionId`)** to store its DNS records.

Here's an example of specifying a `aaGroupIds` parameter:

<details>

<summary>Parameter JSON format</summary>

```s
aaGroupIds = [
  'Webhook'
  'DSCAndHybridWorker'
]
```
</details>


Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                  | Description                                   |
| :-------------------------------| :----------------------|:--------------------------------------------- |
| `serviceResourceId`             | `aaLogaSentinel.id`    | `resourceId` of `aaLogaSentinel` resoruce     |

### 35. Retrieve an existing Recovery Services Vault Resource (Management Subscription)

**Resource (rsvMgmt)** - This part of the code an existing **Recovery Services Vault** resource **Management Subscription** in previous step. This will be used later on to create private endpoint.


### 36. Create Role Assignment for Recovery Services Vault's System Managed Identity (Connectivity - PrivateDNSZones RG)

**Module (roleAssignmentPriDNSAContributorMgmt)** - This part of the Bicep code creates an Role Assignments at Resoruce Group scope in Management Subscription.

| Module Symbolic Name                                 |  Module Template File                                                        |
|:-----------------------------------------------------|:-----------------------------------------------------------------------------|
| roleAssignmentPriDNSAContributorMgmt                 | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`    |

The parameters used for this role assignment are as listed below.

| Name                      | Description                                                                           |
| :-------------------------| :------------------------------------------------------------------------------------ |
| `scope`                   | Resource Group `rg-ccs-prod-usva-dnsz` in **Management Subscription**                 |
| `roleDefinitionIdOrName`  | Custom role - `Deploy Private Endpoint - Private DNS A Contributor`                   |
| `principalIds`            | Recovery Services Vault's `System Managed Identity` in **Management Subscription**    |


### 37. Create Role Assignment for Recovery Services Vault's System Managed Identity (Management - VNet RG)

**Module (roleAssignmentNetworkingPermsMgmt)** - This part of the Bicep code creates an Role Assignments at Resoruce Group scope in Management Subscription.

| Module Symbolic Name                                 |  Module Template File                                                        |
|:-----------------------------------------------------|:-----------------------------------------------------------------------------|
| roleAssignmentNetworkingPermsMgmt                    | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`    |

The parameters used for this role assignment are as listed below.

| Name                      | Description                                                                           |
| :-------------------------| :------------------------------------------------------------------------------------ |
| `scope`                   | Resource Group `rg-ccs-prod-usva-vnet` in **Management Subscription**                 |
| `roleDefinitionIdOrName`  | Custom role - `Deploy Private Endpoint - Networking Permissions`                      |
| `principalIds`            | Recovery Services Vault's `System Managed Identity` in **Management Subscription**    |

### 38. Create Role Assignment for Recovery Services Vault's System Managed Identity (Management - MGMT RG)

**Module (roleAssignmentContributorMgmt)** - This part of the Bicep code creates an Role Assignments at Resoruce Group scope in Management Subscription.

| Module Symbolic Name                                 |  Module Template File                                                        |
|:-----------------------------------------------------|:-----------------------------------------------------------------------------|
| roleAssignmentContributorMgmt                        | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`    |

The parameters used for this role assignment are as listed below.

| Name                      | Description                                                                           |
| :-------------------------| :------------------------------------------------------------------------------------ |
| `scope`                   | Resource Group `rg-ccs-prod-usva-mgmt` in **Management Subscription**                 |
| `roleDefinitionIdOrName`  | Builtin role - `Contributor`                                                          |
| `principalIds`            | Recovery Services Vault's `System Managed Identity` in **Management Subscription**    |



### 39. Create Private Endpoint for Recovery Services Vault (Management Subscription)

**Module (rsvPeMgmt)** - This part of the Bicep code will create **Private Endpoint** for Recovery Service Vault in Management Subscription (groupIds = `AzureBackup`). 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsvPeMgmt              | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Management Subscription** utilizing local **Subnet** there while utilizing **Private DNS Zones** located in **Connectivity Subscription (`hubVnetSubscriptionId`)** to store its DNS records.

| Property Name           |  Property Value                                                                                                                        |
|:------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| `groupIds`              | `AzureBackup`                                                                                                                          |
| `subnetResourceId`      | `resourceId(mgmtsubid, vnetRgName, 'Microsoft.Network/virtualNetworks/subnets', mgmtVnetName, mgmtSubnetName)`                         |
| `privateDNSResourceIds` | `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', privatelinkBackup)` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.queue.core.usgovcloudapi.net')` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.blob.core.usgovcloudapi.net')` |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value          | Description                           |
| :-------------------------------| :--------------|:------------------------------------- |
| `serviceResourceId`             | `rsv_mgmt.id`  | `resourceId` of `rsv_mgmt` resoruce   |

### 40. Retrieve an existing Recovery Services Vault Resource (Shared Services Subscription)

**Resource (rsvSsvc)** - This part of the code an existing **Recovery Services Vault** resource **Shared Services Subscription** in previous step. This will be used later on to create private endpoint.

### 41. Create Role Assignment for Recovery Services Vault's System Managed Identity (Connectivity - PrivateDNSZones RG)

**Module (roleAssignmentPriDNSAContributorSsvc)** - This part of the Bicep code creates an Role Assignments at Resoruce Group scope in Shared Services Subscription.

| Module Symbolic Name                                 |  Module Template File                                                        |
|:-----------------------------------------------------|:-----------------------------------------------------------------------------|
| roleAssignmentPriDNSAContributorSsvc                 | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`    |

The parameters used for this role assignment are as listed below.

| Name                      | Description                                                                             |
| :-------------------------| :-------------------------------------------------------------------------------------- |
| `scope`                   | Resource Group `rg-ccs-prod-usva-dnsz` in **Shared Services Subscription**              |
| `roleDefinitionIdOrName`  | Custom role - `Deploy Private Endpoint - Private DNS A Contributor`                     |
| `principalIds`            | Recovery Services Vault's `System Managed Identity` in **Shared Services Subscription** |

### 42. Create Role Assignment for Recovery Services Vault's System Managed Identity (Shared Services - VNet RG)

**Module (roleAssignmentNetworkingPermsSsvc)** - This part of the Bicep code creates an Role Assignments at Resoruce Group scope in Shared Services Subscription.

| Module Symbolic Name                                 |  Module Template File                                                        |
|:-----------------------------------------------------|:-----------------------------------------------------------------------------|
| roleAssignmentNetworkingPermsSsvc                   | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`    |

The parameters used for this role assignment are as listed below.

| Name                      | Description                                                                             |
| :-------------------------| :-------------------------------------------------------------------------------------- |
| `scope`                   | Resource Group `rg-ccs-prod-usva-vnet` in **Shared Services Subscription**              |
| `roleDefinitionIdOrName`  | Custom role - `Deploy Private Endpoint - Networking Permissions`                        |
| `principalIds`            | Recovery Services Vault's `System Managed Identity` in **Shared Services Subscription** |

### 43. Create Role Assignment for Recovery Services Vault's System Managed Identity (Shared Services - MGMT RG)

**Module (roleAssignmentContributorSsvc)** - This part of the Bicep code creates an Role Assignments at Resoruce Group scope in Shared Services Subscription.

| Module Symbolic Name                                 |  Module Template File                                                        |
|:-----------------------------------------------------|:-----------------------------------------------------------------------------|
| roleAssignmentContributorSsvc                        | `./eslz/modules/authorization/roleAssignments/resourceGroup/deploy.bicep`    |

The parameters used for this role assignment are as listed below.

| Name                      | Description                                                                             |
| :-------------------------| :-------------------------------------------------------------------------------------- |
| `scope`                   | Resource Group `rg-ccs-prod-usva-mgmt` in **Shared Services Subscription**              |
| `roleDefinitionIdOrName`  | Builtin role - `Contributor`                                                            |
| `principalIds`            | Recovery Services Vault's `System Managed Identity` in **Shared Services Subscription** |

### 44. Create Private Endpoint for Recovery Services Vault (Shared Services Subscription)

**Module (rsvPeSsvc)** - This part of the Bicep code will create **Private Endpoint** for Recovery Service Vault in Shared Services Subscription (groupIds = `AzureBackup`). 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsvPeSsvc              | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Shared Services Subscription** utilizing local **Subnet** there while utilizing **Private DNS Zones** located in **Connectivity Subscription (`hubVnetSubscriptionId`)** to store its DNS records.

| Property Name           |  Property Value                                                                                                                        |
|:------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| `groupIds`              | `AzureBackup`                                                                                                                          |
| `subnetResourceId`      | `resourceId(ssvcsubid, vnetRgName, 'Microsoft.Network/virtualNetworks/subnets', ssvcVnetName, mgmtSubnetName)`                         |
| `privateDNSResourceIds` | `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', privatelinkBackup)` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.queue.core.usgovcloudapi.net')` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.blob.core.usgovcloudapi.net')` |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value          | Description                           |
| :-------------------------------| :--------------|:------------------------------------- |
| `serviceResourceId`             | `rsv_ssvc.id`  | `resourceId` of `rsv_ssvc` resoruce   |




<!--
### 20. Create Azure Monitor Private Link Scope

**Module (ampls)** - This part of the Bicep code will create **Azure Monitor Private Link Scope** resource so set of Azure Monitor resources can be configured to be accessed through private endpoint.

An Azure Monitor Private Link connects a private endpoint to a set of Azure Monitor resources (Log Analytics Workspace, App Insights, Data Collection Endpoints) through an [Azure Monitor Private Link Scope (AMPLS)](https://docs.microsoft.com/en-us/azure/azure-monitor/logs/private-link-security).

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| ampls                  | `./eslz/modules/insights/privateLinkScopes/deploy.bicep`                     |



### 21. Create Private Endpoint for Azure Monitor Private Link Scope

**Module (amplsPe)** - This part of the Bicep code will create **Private Endpoint** for Azure Monitor Private Link Scope (groupIds = `azuremonitor`). 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| amplsPe                | `./eslz/modules/network/privateEndpoints/deploy.bicep`                       |

#### Private Endpoint details

Key thing to note here is that we are creating **Priate Endpoint** in **Connectivity Subscription** utilizing local **Subnet** and **Private DNS Zones**.

| Property Name           |  Property Value                                                                                                                        |
|:------------------------|:---------------------------------------------------------------------------------------------------------------------------------------|
| `groupIds`              | `azuremonitor`                                                                                                                         |
| `subnetResourceId`      | `resourceId(hubVnetSubscriptionId, vnetRgName, 'Microsoft.Network/virtualNetworks/subnets', hubVnetName, peSubnetName)`                |
| `privateDNSResourceIds` | `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.monitor.azure.us')` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.oms.opinsights.azure.us')` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.ods.opinsights.azure.us')` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.agentsvc.azure-automation.us')` <br> `resourceId(hubVnetSubscriptionId, priDNSZonesRgName, 'Microsoft.Network/privateDnsZones', 'privatelink.blob.core.usgovcloudapi.net')`         |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                             | Description                           |
| :-------------------------------| :---------------------------------|:------------------------------------- |
| `serviceResourceId`             | `ampls.outputs.resourceId`        | `resourceId` output of `ampls` module |
-->


### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **5 - platform vnets**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.