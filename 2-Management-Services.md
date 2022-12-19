### Important Files and their locations for this step.

|  Type                  |  Location                                                                                                          |
|:-----------------------|:-------------------------------------------------------------------------------------------------------------------|
| GitHub Workflow file   | `.github/workflows/2-management-services.yml`                                                                      |
| Bicep template file    | `./eslz/managementServices/deploy.bicep`                                                                           |
| Bicep parameters file  | `./eslz/managementGroups/.parameters/parameters.json` <br> `./eslz/managementServices/.parameters/parameters.json` |
| json file for Tags     | `./eslz/tags.json`                                                                                                 |

### The Bicep parameters file contains following parameters 
Bicep parameters file - `./eslz/managementServices/.parameters/parameters.json`

| Parameter Name                     | Description                                                                                |
| :----------------------------------| :------------------------------------------------------------------------------------------|
| `logaSentinelGallerySolution`      | Array of Gallery Solutions for LAW (For Azure Sentinel)                                    |
| `logaGallerySolutions`             | Array of Gallery Solutions for LAW (For resource Diagnostics Settings Logs)                |
| `dataSources`                      | Array of Datasources & its configuration for Log Analytics to collect data                 |
| `dataConnectorsTenant`             | Sentinel Data Connectors to be configred at Tenant scope level                             |
| `dataConnectorsSubs`               | Sentinel Data Connectors to be configred at Subscription scope level                       |
| `softwareUpdateConfigurations`     | Deployment Schedules for Update Management                                                 |
| `publicNetworkAccessForIngestion`  | The network access type for accessing Log Analytics ingestion.                             |
| `publicNetworkAccessForQuery`      | The network access type for accessing Log Analytics query.                                 |
| `storageaccount_sku`               | Storage Account SKU                                                                        |
| `blobServices`                     | Storage Account blob services configuration                                                |
| `fileServices`                     | Storage Account file services configuration                                                |
| `tableServices`                    | Storage Account table services configuration                                               |
| `queueServices`                    | Storage Account queue services configuration                                               |
| `authorizationRules`               | Array of Authorization Rules for Event Hub Namespce                                        |
| `eventHubs`                        | Azure of Event Hubs                                                                        |
| `kvRoleAssignments`                | Key Vault Role Assignments                                                                 |
| `diagSettingName`                  | Diagnostics Settings Name                                                                  |
| `defenderSecurityContactProperties`| Defender for Cloud Security Contact Properties                                             |
| `actionGroups`                     | Action Groups to be utilized for Alert Notifications                                       |
| `budgets`                          | Budgets                                                                                    |
| `projowner`                        | Project Owner (e.g. `ccs`, `proj`)                                                         |
| `opscope`                          | Operational Scope  (e.g. `prod`, `dev`, `qa`, `stage`, `test`, `sand`)                     |
| `region`                           | Region (e.g. `usva`, `ustx`, `usaz`)                                                       |

**Note** - The second Bicep parameter file that we will utilize (`./eslz/managementGroups/.parameters/parameters.json`) is to provide input through `Subscriptions` array.

### Parameter values provided through GitHub Secrets in Workflow
GitHub Workflow file - `.github/workflows/2-management-services.yml`

| Parameter Name          | GitHub Secret Name                |
| :-----------------------| :-------------------------------- |
| `location`              | `AZURE_LOCATION`                  |
| `mgmtsubid`             | `AZURE_MGMTSUBSCRIPTIONID`        |
| `ssvcsubid`             | `AZURE_SSVCSUBSCRIPTIONID`        |
| `tenantid`              | `AZURE_TENANTID`                  |

### Tags

`tags.json` is located at `./eslz/tags.json` and contains all the tags that will be utilized for different Azure resources. Currently, we have tags grouped under parameter called `ccsTags` for all platform resources/deployments. Aditional parameter can be created to group tags for additional needs.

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

2. `ccsCombinedTags` variable is created by combining two values (`dynamictags` & `tags.ccsTags.value`) using `union` function. This varibale will be used to assign tags to all Azure resources created in this step.

    **var ccsCombinedTags = union(dynamictags, tags.ccsTags.value)**

 
## This workflow carries out following tasks

1.  [Create Resoruce Group (siem - Management Subscription)](#1-create-resoruce-group-siem---management-subscription)
2.  [Create Resoruce Groups (mgmt - All Platform Subscriptions)](#2-create-resoruce-groups-mgmt---all-platform-subscriptions)
3.  [Create Log Analytics Workspace for Azure Sentinel](#3-create-log-analytics-workspace-for-azure-sentinel)
4.  [Create Log Analytics Workspace for resource Diagnostics Settings - Log Collection](#4-create-log-analytics-workspace-for-resource-diagnostics-settings---log-collection)
5.  [Create Storage Account (Management Subscription)](#5-create-storage-account-management-subscription)
6.  [Create Storage Account (Shared Services Subscription)](#6-create-storage-account-shared-services-subscription)
7.  [Create Event Hub Namespace and Event Hub](#7-create-event-hub-namespace-and-event-hub)
8.  [Create Automation Account and link it to Log Analytics Workspace (LAW - Log Collection)](#8-create-automation-account-and-link-it-to-log-analytics-workspace-law---log-collection)
9.  [Create Automation Account and link it to Log Analytics Workspace (LAW - Sentinel)](#9-create-automation-account-and-link-it-to-log-analytics-workspace-law---sentinel)
10. [Create Software Update Management Configuration](#10-create-software-update-management-configuration)
11. [Create Azure Key Vault (Management Subscription)](#11-create-azure-key-vault-management-subscription)
12. [Configure Diagnostics Settings for Subscriptions](#12-configure-diagnostics-settings-for-subscriptions)
13. [Configure Tags for Subscriptions](#13-configure-tags-for-subscriptions)
14. [Configure Defender for Cloud](#14-configure-defender-for-cloud)
15. [Configure Sentinel Data Connectors - Tenent Level](#15-configure-sentinel-data-connectors---tenent-levell)
16. [Configure Sentinel Data Connectors - Subscription Level](#16-configure-sentinel-data-connectors---subscription-level)
17. [Create Recovery Services Vault (Management Subscription)](#17-create-recovery-services-vault-management-subscription)
18. [Create Recovery Services Vault's Backup Configuration (Management Subscription)](#18-create-recovery-services-vaults-backup-configuration-management-subscription)
19. [Create Recovery Services Vault (Shared Services Subscription)](#19-create-recovery-services-vault-shared-services-subscription)
20. [Create Recovery Services Vault's Backup Configuration (Shared Services Subscription)](#20-create-recovery-services-vaults-backup-configuration-shared-services-subscription)
21. [Create Action Group(s)](#21-create-action-groups)
22. [Create Alert Rules](#22-create-alert-rules)
23. [Create Budgets](#23-create-budgets)

## Steps to Run a GitHub Workflow 

1. [Steps to Run a GitHub Workflow](#steps-to-run-a-github-workflow-1)

## Critical Post deployment tasks.

1. [Post Deplpoyment Task - Create GitHub Repository Secrets](#1-post-deplpoyment-task---create-github-repository-secrets)
2. [Post Deplpoyment Task - Create Key Vault Secrets](#2-post-deplpoyment-task---create-key-vault-secrets)


### Important -If any steps below describes parameter(s) that is/are relevant to that step then you must update each of the parameter(s) with appropriate values to reflect your deplyment needs before GitHub Workflow execution.


### 1. Create Resoruce Group (siem - Management Subscription)

**Module (siemRg)** - This part of the Bicep code will create **Resrouce Group** in **Management Subscription** to host following resources.

- **Log Analytics Workspace** for Azure Sentinel
- **Log Analytics Workspace** for resource Diagnostics Settings Logs
- **Solutions**
- **Storage Account** for resource Diagnostics Settings - Log LogCollection
- **Event Hub Namespace** and **Event Hub** to stream logs
- **Automation Account**

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| siemRg                 | `./eslz/modules/resourceGroups/deploy.bicep`                                 |


### 2. Create Resoruce Groups (mgmt - All Platform Subscriptions)

**Module (mgmtRg)** - This part of the Bicep code will create **Resrouce Group** in **all platform Subscriptions** to host following resources.

- **Recovery Services Vault** for backup purpose. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| mgmtRg                 | `./eslz/modules/resourceGroups/deploy.bicep`                                 |


### 3. Create Log Analytics Workspace for Azure Sentinel

**Module (logaSentinel)** - This part of the Bicep code will create Log Analytics Workspace for Azure Sentinel. It iterates over `logaSentinelGallerySolution` and `dataSources` parameters defined in `parameters.json` to create Gallery Solution for this Log Analytics Workspace.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| logaSentinel           | `./eslz/modules/operationalInsights/workspaces/deploy.bicep`                 |

#### Parameter Usage: `logaSentinelGallerySolution`

The `logaSentinelGallerySolution` parameter accepts a JSON Array containing the Gallery Solution(s) (name, product, publisher).

| Name           | Description                                         |
| :--------------| :-------------------------------------------------- |
| `name`         | Name of Gallery Solution                            |
| `product`      | Name of the Product                                 |
| `publisher`    | Name of the Publisher                               |

Here's an example of specifying a `logaSentinelGallerySolution`:

<details>

<summary>Parameter JSON format</summary>

```json
"logaSentinelGallerySolution": {
    "value": [
    {
        "name": "SecurityInsights",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "SecurityCenterFree",
        "product": "OMSGallery/SecurityCenterFree",
        "publisher": "Microsoft"
    },
    {
        "name": "AgentHealthAssessment",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "AntiMalware",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "AzureActivity",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "ChangeTracking",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "DnsAnalytics",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "Security",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "ServiceMap",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "SQLAdvancedThreatProtection",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "SQLAssessment",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "SQLVulnerabilityAssessment",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "Updates",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "VMInsights",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    },
    {
        "name": "WindowsFirewall",
        "product": "OMSGallery",
        "publisher": "Microsoft"
    }
    ]
}
```

</details>

#### Parameter Usage: `dataSources`

The `dataSources` parameter accepts a JSON Array containing the Windows/Linux OS logs and Performace Counters configuration.
Here's an example of specifying a `dataSources`:

<details>

<summary>Parameter JSON format</summary>

```json
"dataSources": {
    "value": [

    // Sample of Windows Appliction Event Log Config
    {
        "name": "applicationEvent",
        "kind": "WindowsEvent",
        "eventLogName": "Application",
        "eventTypes": [
        {
            "eventType": "Error"
        },
        {
            "eventType": "Warning"
        },
        {
            "eventType": "Information"
        }
        ]
    },
    // Sample of Windows Perf Counter Config
    {
        "name": "windowsPerfCounter11",
        "kind": "WindowsPerformanceCounter",
        "objectName": "Memory",
        "instanceName": "*",
        "intervalSeconds": 60,
        "counterName": "% Committed Bytes In Use"
    },
    // Sample of Linux Syslog (daemon) config
    {
        "name": "sampleSyslog5",
        "kind": "LinuxSyslog",
        "syslogName": "daemon",
        "syslogSeverities": [
        {
            "severity": "emerg"
        },
        {
            "severity": "alert"
        },
        {
            "severity": "crit"
        },
        {
            "severity": "err"
        },
        {
            "severity": "warning"
        }
        ]
    },
    // Sample of Linux Perf Counter Config
    {
        "name": "sampleLinuxPerf4",
        "kind": "LinuxPerformanceObject",
        "performanceCounters": [
        {
            "counterName": "Total Bytes Transmitted"
        },
        {
            "counterName": "Total Bytes Received"
        },
        {
            "counterName": "Total Bytes"
        },
        {
            "counterName": "Total Packets Transmitted"
        },
        {
            "counterName": "Total Packets Received"
        },
        {
            "counterName": "Total Rx Errors"
        },
        {
            "counterName": "Total Tx Errors"
        },
        {
            "counterName": "Total Collisions"
        }
        ],
        "objectName": "Network",
        "instanceName": "*",
        "intervalSeconds": 60
    }
  ]
}
```

</details>

### 4. Create Log Analytics Workspace for resource Diagnostics Settings - Log Collection

**Module (loga)** - This part of the Bicep code will create Log Analytics Workspace for resource Diagnostics Settings Logs. It iterates over `logaGallerySolutions` parameter defined in `parameters.json` to create Gallery Solution for this Log Analytics Workspace.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| loga                   | `./eslz/modules/operationalInsights/workspaces/deploy.bicep`                 |

#### Parameter Usage: `logaGallerySolutions`

The `logaGallerySolutions` parameter accepts a JSON Array containing the Management Groups (name, displayName, parentId).

| Name           | Description                                         |
| :--------------| :-------------------------------------------------- |
| `name`         | Name of Gallery Solution                            |
| `product`      | Name of the Product                                 |
| `publisher`    | Name of the Publisher                               |

Here's an example of specifying a `logaGallerySolutions`:

<details>

<summary>Parameter JSON format</summary>

```json
"logaGallerySolutions": {
    "value": [
        {
        "name": "AgentHealthAssessment",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "AntiMalware",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "AzureActivity",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "ChangeTracking",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "Security",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "ServiceMap",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "SQLAdvancedThreatProtection",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "SQLAssessment",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "SQLVulnerabilityAssessment",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "Updates",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        },
        {
        "name": "VMInsights",
        "product": "OMSGallery",
        "publisher": "Microsoft"
        }
    ]
}
```

</details>

#### Parameter Usage: `dataSources`

The `dataSources` parameter accepts a JSON Array containing the Windows/Linux OS logs and Performace Counters configuration.
Here's an example of specifying a `dataSources`:

<details>

<summary>Parameter JSON format</summary>

```json
"dataSources": {
    "value": [

    // Sample of Windows Appliction Event Log Config
    {
        "name": "applicationEvent",
        "kind": "WindowsEvent",
        "eventLogName": "Application",
        "eventTypes": [
        {
            "eventType": "Error"
        },
        {
            "eventType": "Warning"
        },
        {
            "eventType": "Information"
        }
        ]
    },
    // Sample of Windows Perf Counter Config
    {
        "name": "windowsPerfCounter11",
        "kind": "WindowsPerformanceCounter",
        "objectName": "Memory",
        "instanceName": "*",
        "intervalSeconds": 60,
        "counterName": "% Committed Bytes In Use"
    },
    // Sample of Linux Syslog (daemon) config
    {
        "name": "sampleSyslog5",
        "kind": "LinuxSyslog",
        "syslogName": "daemon",
        "syslogSeverities": [
        {
            "severity": "emerg"
        },
        {
            "severity": "alert"
        },
        {
            "severity": "crit"
        },
        {
            "severity": "err"
        },
        {
            "severity": "warning"
        }
        ]
    },
    // Sample of Linux Perf Counter Config
    {
        "name": "sampleLinuxPerf4",
        "kind": "LinuxPerformanceObject",
        "performanceCounters": [
        {
            "counterName": "Total Bytes Transmitted"
        },
        {
            "counterName": "Total Bytes Received"
        },
        {
            "counterName": "Total Bytes"
        },
        {
            "counterName": "Total Packets Transmitted"
        },
        {
            "counterName": "Total Packets Received"
        },
        {
            "counterName": "Total Rx Errors"
        },
        {
            "counterName": "Total Tx Errors"
        },
        {
            "counterName": "Total Collisions"
        }
        ],
        "objectName": "Network",
        "instanceName": "*",
        "intervalSeconds": 60
    }
  ]
}
```
</details>

### 5. Create Storage Account (Management Subscription)

**Module (saMgmt)** - This part of the Bicep code will create Storage Account for resource Diagnostics Settings Logs. It iterates over `storageaccount_sku`, `blobServices`, `fileServices`, `tableServices` and `queueServices` parameter defined in `parameters.json` to create Storage Account.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| saMgmt                 | `./eslz/modules/storageAccounts/deploy.bicep`                                |

#### Parameter Usage: `storageaccount_sku`, `blobServices`, `fileServices`, `tableServices` & `queueServices`

The `storageaccount_sku` parameter accepts a string value containing the Storage Account SKU.

The `blobServices` parameter accepts a JSON Array containing (name, publicAccess & roleAssignments).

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

#### Parameter Usage: `storageaccount_sku`

The `storageaccount_sku` parameter accepts a string value containing the Storage Account SKU.

**Important** 
- Value `storageaccount_sku` must be replaced with appropriate Storage Account SKU.

Here's an example of specifying a `storageaccount_sku`:

<details>

<summary>Parameter JSON format</summary>

```json
"storageaccount_sku": {
    "value":"Standard_LRS"
}
```

</details>

The `blobServices` parameter accepts a string value containing the blob services configuration.

**Important** 
- Value `blobServices` must be replaced with appropriate blob services configuration.

Here's an example of specifying a `blobServices`:

<details>

<summary>Parameter JSON format</summary>

```json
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
}
```

</details>

The `fileServices` parameter accepts a string value containing the file services configuration.

**Important** 
- Value `fileServices` must be replaced with appropriate file services configuration.

Here's an example of specifying a `fileServices`:

<details>

<summary>Parameter JSON format</summary>

```json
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
}
```

</details>

The `tableServices` parameter accepts a string value containing the table services configuration.

**Important** 
- Value `tableServices` must be replaced with appropriate table services configuration.

Here's an example of specifying a `tableServices`:

<details>

<summary>Parameter JSON format</summary>

```json
"tableServices": {
    "value": {
    "tables": [
        "table1",
        "table2"
    ]
    }
}
```

</details>


The `queueServices` parameter accepts a string value containing the queue services configuration.

**Important** 
- Value `queueServices` must be replaced with appropriate queue services configuration.

Here's an example of specifying a `queueServices`:

<details>

<summary>Parameter JSON format</summary>

```json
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
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                            | Description                           |
| :-------------------------------| :------------------------------- |:------------------------------------- |
| `diagnosticWorkspaceId`         | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |


### 6. Create Storage Account (Shared Services Subscription)

**Module (saSsvc)** - This part of the Bicep code will create Storage Account for centralized fileshares. It iterates over `storageaccount_sku`, `blobServices`, `fileServices`, `tableServices` and `queueServices` parameter defined in `parameters.json` to create Storage Account.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| saSsvc                 | `./eslz/modules/storageAccounts/deploy.bicep`                                |

This module uses the same parameter values as defined in step 5.

### 7. Create Event Hub Namespace and Event Hub

**Module (eh)** - This part of the Bicep code will create Event Hub Namespace and Event Hub to stream resource Diagnostics Settings Logs. It iterates over `authorizationRules` & `eventHubs` parameters defined in `parameters.json` to create Event Hub Namespace and Event Hub.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| eh                     | `./eslz/modules/namespaces/deploy.bicep`                                     |

#### Parameter Usage: `authorizationRules` & `eventHubs`

The `authorizationRules` parameter accepts a JSON Array containing the Authorization Rules (name, rights).

| Name           | Description                    |
| :--------------| :------------------------------|
| `name`         | Name of the Authorization Rule |
| `rights`       | Rights for Authorization Rule  |

The `eventHubs` parameter accepts a JSON Array containing the Event Hub(s) & Authorization Rules (name, partitionCount, authorizationRules (name, rights)).

| Name                             | Description                     |
| :--------------------------------| :-------------------------------|
| `name`                           | Name of the Event Hub           |
| `rights`                         | Partition Count for Event Hub   |
| `authorizationRules`-->`name`    | Name of the Authorization Rule  |
| `authorizationRules`-->`rights`  | Rights for Authorization Rule   |

Here's an example of specifying a `authorizationRules`:

<details>

<summary>Parameter JSON format</summary>

```json
"authorizationRules": {
    "value": [
        {
            "name": "RootManageSharedAccessKey",
            "rights": [
                "Listen",
                "Manage",
                "Send"
            ]
        },
        {
            "name": "SendListenAccess",
            "rights": [
                "Listen",
                "Send"
            ]
        }
    ]
}
```

</details>


Here's an example of specifying a `eventHubs`:

<details>

<summary>Parameter JSON format</summary>

```json
"eventHubs": {
    "value": [
        {
            "name": "evh-ccs-prod-usva-001",
            "partitionCount": 1,
            "authorizationRules": [
                {
                    "name": "RootManageSharedAccessKey",
                    "rights": [
                        "Listen",
                        "Manage",
                        "Send"
                    ]
                },
                {
                    "name": "SendListenAccess",
                    "rights": [
                        "Listen",
                        "Send"
                    ]
                }
            ]
        }
    ]
}
```

</details>


Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                            | Description                           |
| :-------------------------------| :------------------------------- |:------------------------------------- |
| `diagnosticStorageAccountId`    | `saMgmt.outputs.resourceId`          | `resourceId` output of `saMgmt` module    |
| `diagnosticWorkspaceId`         | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |

### 8. Create Automation Account and link it to Log Analytics Workspace (LAW - Log Collection)

**Module (aaLoga)** - This part of the Bicep code will create Automation Account and link it to link it to Log Analytics Workspace (Log Collection)

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| aaLoga                 | `./eslz/modules/automation/automationAccounts/deploy.bicep`                  |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                            | Value                            | Description                           |
| :-------------------------------------- | :------------------------------- |:------------------------------------- |
| `linkedWorkspaceResourceId`             | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |
| `diagnosticStorageAccountId`            | `saMgmt.outputs.resourceId`      | `resourceId` output of `saMgmt` module|
| `diagnosticWorkspaceId`                 | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |
| `diagnosticEventHubName`                | `eventHubs[0].name`              | First Event Hub name from `eventHubs` object in parameter file  |
| `diagnosticEventHubAuthorizationRuleId` | `resourceId(mgmtsubid, rgName, 'Microsoft.EventHub/namespaces/AuthorizationRules', eventhubNamespaceName, 'RootManageSharedAccessKey')` | Retrieving resourceId using `resourceId` function    |


### 9. Create Automation Account and link it to Log Analytics Workspace (LAW - Sentinel)

**Module (aaLogaSentinel)** - This part of the Bicep code will create Automation Account and link it to link it to Log Analytics Workspace (Sentinel). 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| aaLogaSentinel         | `./eslz/modules/automation/automationAccounts/deploy.bicep`                  |

This module uses the same parameter values as defined in step 8 except below.

#### Parameter Usage: `softwareUpdateConfigurations`

The `softwareUpdateConfigurations` parameter accepts values for **Deployment Schedules** for **Update Management**.

Here's an example of specifying a `softwareUpdateConfigurations`:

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
            "A2g-0"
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
        "timeZone": "EST",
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
            "A2g-0"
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
        "timeZone": "EST",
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

### 10. Create Software Update Management Configuration

**Module (updateMgmt)** - This part of the Bicep code will create **Deployment Schedules** for Update Management configuration in Automation Account by iterating over `softwareUpdateConfigurations` parameter.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| updateMgmt             | `./eslz/landingZones/wrapperModule/updateManagement.bicep`                   |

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
            "A2g-0"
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
            "A2g-0"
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

### 11. Create Azure Key Vault (Management Subscription)

**Module (akvManagement)** - This part of the Bicep code will create Key Vault to store secrets to be used by differernt Azure Services. It iterates over `kvRoleAssignments` parameter defined in `parameters.json` to create Key Vault.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| akvManagement          | `./eslz/modules/keyVault/vaults/deploy.bicep`                                |

#### Parameter Usage: `kvRoleAssignments`

The `kvRoleAssignments` parameter accepts a JSON Array containing (principalType, principalIds & roleDefinitionIdOrName).

| Name                      | Description                                      |
| :-------------------------| :------------------------------------------------|
| `principalType`           | Principal type                                   |
| `roleDefinitionIdOrName`  | Azure Role Definition Name                       |
| `principalIds`            | `objectId`'s of user, group or service principal |     

The `kvRoleAssignments` parameter accepts a string value containing the Role Assignments for Key Vault.

**Important** 
- Value `kvRoleAssignments` must be replaced with appropriate Role Assignments for Key Vault.

Here's an example of specifying a `kvRoleAssignments`:

**Important** 
- `principalIds` must be configured with `objectId` value of the appropriate user, group or service principal to be assigned the defiend role. In this case, we are using `servicePrincipal` of **`azure-eslz-deployer`** Azure AD App.

<details>

<summary>Parameter JSON format</summary>

```json
"kvRoleAssignments": {
    "value": [
    {
        "principalType": "ServicePrincipal",
        "principalIds": [
        "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
        ],
        "roleDefinitionIdOrName": "Key Vault Administrator"
    }
    ]
}
```

</details>

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                            | Description                           |
| :-------------------------------| :------------------------------- |:------------------------------------- |
| `diagnosticStorageAccountId`    | `saMgmt.outputs.resourceId`      | `resourceId` output of `saMgmt` module|
| `diagnosticWorkspaceId`         | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |



### 12. Configure Diagnostics Settings for Subscriptions

**Module (subDiagSettings)** - This part of the Bicep code will create Diagnostics Settings for Subscription(s). It iterates over `subscriptions` parameter defined in `parameters.json` to create Diagnostics Settings.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| subDiagSettings        | `./eslz/modules/insights/diagnosticSettings/sub.deploy.bicep`                |

**Note** - Parameter file located at **./eslz/managementGroups/.parameters/parameters.json** is being utilized here to iterate over `subscriptions` parameter.

Refer to [1 - Management Groups](https://github.com/njpatel54/eslz-nilesh/wiki/1-Management-Groups#3-move-subscriptions-to-management-groups) for more info.

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                            | Value                            | Description                           |
| :-------------------------------------- | :------------------------------- |:------------------------------------- |
| `diagnosticStorageAccountId`            | `saMgmt.outputs.resourceId`      | `resourceId` output of `saMgmt` module|
| `diagnosticWorkspaceId`                 | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |
| `diagnosticEventHubName`                | `eventHubs[0].name`              | First Event Hub name from `eventHubs` object in parameter file  |
| `diagnosticEventHubAuthorizationRuleId` | `resourceId(mgmtsubid, rgName, 'Microsoft.EventHub/namespaces/AuthorizationRules', eventhubNamespaceName, 'RootManageSharedAccessKey')`          | Retrieving resourceId using `resourceId` function    |


### 123 Configure Tags for Subscriptions

**Module (subTags)** - This part of the Bicep code will create Tags for Subscription(s). It iterates over `subscriptions` parameter defined in `parameters.json` to create Tags.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| subTags                | `./eslz/modules/resources/tags/subscriptions/deploy.bicep`                   |

**Note** - Parameter file located at **./eslz/managementGroups/.parameters/parameters.json** is being utilized here to iterate over `subscriptions` parameter.

Refer to [1 - Management Groups](https://github.com/njpatel54/eslz-nilesh/wiki/1-Management-Groups#3-move-subscriptions-to-management-groups) for more info.

### 14. Configure Defender for Cloud

**Module (defender)** - This part of the Bicep code will configure Microsoft Defender for Cloud for each Subscription(s). It iterates over `subscriptions` parameter defined in `parameters.json` to configure Microsoft Defender for Cloud. 

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| defender               | `./eslz/modules/security/azureSecurityCenter/deploy.bicep`                   |

**Note** - Parameter file located at **./eslz/managementGroups/.parameters/parameters.json** is being utilized here to iterate over `subscriptions` parameter.

Refer to [1 - Management Groups](https://github.com/njpatel54/eslz-nilesh/wiki/1-Management-Groups#3-move-subscriptions-to-management-groups) for more info.

#### Parameter Usage: `defenderSecurityContactProperties`

The `defenderSecurityContactProperties` parameter accepts a JSON Array containing the Management Groups (alertNotifications, emails, notificationsByRole, phone).

| Name                  | Description                                         |
| :---------------------| :-------------------------------------------------- |
| `alertNotifications`  | Configuration for alert notifications               |
| `emails`              | Email address for notifications                     |
| `notificationsByRole` | Roles to be notified                                |
| `phone`               | Phone mnumber for notifications                     |

Here's an example of specifying a `defenderSecurityContactProperties`:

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

| Parameter(s)                            | Value                            | Description                                   |
| :-------------------------------------- | :------------------------------- |:--------------------------------------------- |
| `workspaceId`                           | `logaSentinel.outputs.resourceId`| `resourceId` output of `logaSentinel` module  |

### 15. Configure Sentinel Data Connectors - Tenent Level

**Module (dataConnectorsTenantScope)** - This part of the Bicep code will configure Sentinel Data Connectors at tenant scope level. It iterates over `dataConnectorsTenant` parameter defined in `parameters.json` to create configuration for Sentinel Data Connectors at tenant scope level.

| Module Symbolic Name       |  Module Template File                                                        |
|:---------------------------|:-----------------------------------------------------------------------------|
| dataConnectorsTenantScope  | `./eslz/modules/securityInsights/dataConnectors/tenant.deploy.bicep`         |

#### Parameter Usage: `dataConnectorsTenant`

Here's an example of specifying a `dataConnectorsTenant`:

<details>

<summary>Parameter JSON format</summary>

```json
"dataConnectorsTenant": {
  "value": [
    "Office365"
   ]
}
```

</details>



### 16. Configure Sentinel Data Connectors - Subscription Level

**Module (dataConnectorsSubsScope)** - This part of the Bicep code will configure Sentinel Data Connectors at tenant scope level. It iterates over `subscriptions` parameter defined in `parameters.json` to configure Microsoft Defender for Cloud. 

| Module Symbolic Name       |  Module Template File                                                        |
|:---------------------------|:-----------------------------------------------------------------------------|
| dataConnectorsSubsScope    | `./eslz/modules/securityInsights/dataConnectors/subscription.deploy.bicep`   |

#### Parameter Usage: `dataConnectorsSubs`

Here's an example of specifying a `dataConnectorsSubs`:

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

### 17. Create Recovery Services Vault (Management Subscription)

**Module (rsvMgmt)** - This part of the Bicep code will create **Recovery Services Vault** in **Management** subscription.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsvMgmt                | `./eslz/modules/recoveryServices/vaults/deploy.bicep`                        |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                            | Description                           |
| :-------------------------------| :------------------------------- |:------------------------------------- |
| `diagnosticStorageAccountId`    | `saMgmt.outputs.resourceId`      | `resourceId` output of `saMgmt` module|
| `diagnosticWorkspaceId`         | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |



### 18. Create Recovery Services Vault's Backup Configuration (Management Subscription)

**Module (rsvBackupConfigMgmt)** - This part of the Bicep code will create **Recovery Services Vault's Backup Configuration** in **Management** subscription.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsvBackupConfigMgmt    | `./eslz/modules/recoveryServices/vaults/backupConfig/deploy.bicep`           |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                            | Description                           |
| :-------------------------------| :------------------------------- |:------------------------------------- |
| `recoveryVaultName`             | `rsvMgmt.outputs.name `          | `name` output of `rsvMgmt` module     |


### 19. Create Recovery Services Vault (Shared Services Subscription)

**Module (rsvSsvc)** - This part of the Bicep code will create **Recovery Services Vault** in **Shared Services** subscription.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsvSsvc                | `./eslz/modules/recoveryServices/vaults/deploy.bicep`                        |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                            | Description                           |
| :-------------------------------| :------------------------------- |:------------------------------------- |
| `diagnosticStorageAccountId`    | `saMgmt.outputs.resourceId`      | `resourceId` output of `saMgmt` module    |
| `diagnosticWorkspaceId`         | `loga.outputs.resourceId`        | `resourceId` output of `loga` module  |

### 20. Create Recovery Services Vault's Backup Configuration (Shared Services Subscription)

**Module (rsvBackupConfigSsvc)** - This part of the Bicep code will create **Recovery Services Vault's Backup Configuration** in **Shared Services** subscription.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| rsvBackupConfigSsvc    | `./eslz/modules/recoveryServices/vaults/backupConfig/deploy.bicep`           |

Following input parameters are using values from resource/module properties, module output(s) or `resourceId` function.

| Parameter(s)                    | Value                            | Description                           |
| :-------------------------------| :------------------------------- |:------------------------------------- |
| `recoveryVaultName`             | `rsvSsvc.outputs.name `          | `name` output of `rsvSsvc` module     |

### 21. Create Action Group(s)

**Module (actionGroup)** - This part of the Bicep code will create **Action Group** in **All Platforms subscription** by using `actionGroups` parameter.

| Module Symbolic Name   |  Module Template File                                                        |
|:-----------------------|:-----------------------------------------------------------------------------|
| actionGroup            | `./eslz/landingZones/wrapperModule/actionGroup.bicep`                        |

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

### 22. Create Alert Rules

**Module (alerts)** - This part of the Bicep code will create **Alert Rules** in **All Platforms subscription** using `actionGroups`and `subscriptions` parameters.

Folder called `.eslz\landingZones\wrapperModule\alerts` contains json definitions of Alert Rules for 3 categories (**Activity Log, alertProcessingRules, Metric, Service Health alerts**). This step utilizes those json definitions to create Alert Rules.

| Module Symbolic Name                  |  Module Template File                                                        |
|:--------------------------------------|:-----------------------------------------------------------------------------|
| lzAlerts                              | `./eslz/landingZones/wrapperModule/alerts.bicep`                             |

### 23. Create Budgets

**Module (budget)** - This part of the Bicep code will create **Budgets** using `budgets` parameters.

| Module Symbolic Name                  |  Module Template File                                                        |
|:--------------------------------------|:-----------------------------------------------------------------------------|
| budget                                | `./eslz/landingZones/wrapperModule/budgets.bicep`                             |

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


### Steps to Run a GitHub Workflow 

**Important** - Before running this workflow, make sure you have made all relevant parameters updates. 

1. On GitHub.com, navigate to the main page of the repository.

2. Under your repository name, click **Actions**.

3. In the left sidebar, click on the workflow **2 - management services**.

4. Above the list of workflow runs, select **Run workflow**.

5. Use the Branch dropdown to select the workflow's branch, and click **Run workflow**.



### 1. Post Deplpoyment Task - Create GitHub Repository Secrets

We have created several Azure Resources to create foundation for centralized logging purpose. These resources are required for all the other Azure resources to configure their Diagnostics Settings to send logs for centralized logging. Below are the Azure resources for which we need to collect either `name` or `resourceId` to create GitHub repository secrets.

- Log Analytics Workspace
- Storage Account
- Event Hub
- Event Hub Namespace Authorization Rule

To achieve this, we need to carry out two tasks.

1. [Retrieve relevant information](#1-retrieve-relevant-information)
2. [Create GitHub Repository Secrets](#2-create-github-repository-secrets)

#### 1. Retrieve relevant information

1. Log in to Azure Portal at https://portal.azure.us.

2. Launch **Cloud Shell** (`Bash`).

3. First we need to store `subscriptionId` of **Management Subscription** & resource Group Name into variable. Run following command to achieve that.

    **Important** - `rgName` must be configured with **resource Group Name** where are all resources are created in this step.

```powershell
mgmtsubid=$(az account list --query "[?name=='Management'].{SubscriptionId:id}" --all -o tsv)
rgName="<resource_Group_Name>"
```

4. To retrieve `resourceId` of **Log Analytics Workspace**, run following command.

```powershell
az monitor log-analytics workspace list --subscription $mgmtsubid --resource-group $rgName --query "[?contains(name,'log-ccs-prod-usva-logs')].{ID:id}" -o tsv
```

5. To retrieve `resourceId` of **Storage Account**, run following command.

```powershell
az storage account list --subscription $mgmtsubid --resource-group $rgName --query "[].{ID:id}" -o tsv
```

6. To retrieve `name` of **Event Hub**, run following command.

```powershell
az eventhubs eventhub list --subscription $mgmtsubid --resource-group $rgName --namespace-name $(az eventhubs namespace list --subscription $mgmtsubid --resource-group $rgName --query "[].{Name:name}" -o tsv) --query "[].{Name:name}" -o tsv 
```

7. To retrieve `resourceId` of **Event Hub Namespace Authorization Rule**, run following command.

```powershell
az eventhubs namespace authorization-rule list --subscription $mgmtsubid --namespace-name $(az eventhubs namespace list --subscription $mgmtsubid --resource-group $rgName --query "[].{Name:name}" -o tsv) --subscription $mgmtsubid --resource-group $rgName --query "[?name=='RootManageSharedAccessKey'].{Id:id}" -o tsv
```

#### 2. Create GitHub Repository Secrets

Create following GitHub repository secrets using values retrieved in previouse step.

|  Secret Name              |  Value                              | Notes                                                  |
|:--------------------------|:------------------------------------| :------------------------------------------------------|
| `AZURE_LAWORKSPACEID`     | Value retrieved from step 2 above   | `resourceId` of Log Analytics Workspace                |
| `AZURE_DIAGSTORAGEACCTID` | Value retrieved from step 3 above   | `resourceId` of Storage Account                        |
| `AZURE_DIAGEHNAME`        | Value retrieved from step 4 above   | `name` of Event Hub                                    |
| `AZURE_DIAGEHAUTHRULEID`  | Value retrieved from step 5 above   | `resourceId` of Event Hub Namespace Authorization Rule |


To create GitHub Repository Secrets, refer to [Steps to create GitHub Repository Secrets](https://github.com/njpatel54/eslz-nilesh/wiki/Pre-requisites#5-create-github-repository-secrets)

### 2. Post Deplpoyment Task - Create Key Vault Secrets

Key Vault that we created earlier will be used to store some secrets that will be utilized by other Azure Services when they are deployed. For example, when you create Virtual Machine you will need to provide `administrator` account and `password` for that account. Another example would be when you create Azure SQL Server, you will need to provide `administrator` account and `password`.

So we will create following secrets manually in our key vault for future use. This will allow us to reference these secrets in our code rather than hard coding the values.

| Key Vault Secret Name           | Notes                                                                     |
| :-------------------------------| :------------------------------------------------------------------------ |
| `vmAdmin`                       | Stores the value of Administrator account loginId for Virtual Machine     |
| `vmAdminPassword`               | Stores the value of Administrator account password for Virtual Machine    |
| `sqlAdministratorLogin`         | Stores the value of Administrator account loginId for Azure SQL Server    |
| `sqlAdministratorLoginPassword` | Stores the value of Administrator account password for Azure SQL Server   | 
| `tlsInspection`                 | Stores the PFX file of the Intermediate Certificate Authority             |

**Note** - To properly configure Azure Firewall Premium TLS inspection setting ...(For information refer to [Azure Firewall Premium certificates](https://learn.microsoft.com/en-us/azure/firewall/premium-certificates))

- You must provide a valid intermediate CA certificate and deposit it in Azure Key vault. 
- End-user browser and client applications (IaaS, PaaS and other workloads) must trust your organization Root CA certificate or intermediate CA certificate for this TLS Inspection to work. 
    


To achieve this, we need to carry out these steps.

1. Log in to Azure Portal at https://portal.azure.us. Account must have `Owner` permission on the key vault.

2. Launch **Cloud Shell** (`Bash`).

3. Run follwoing command to `Key Vault Administrator` role assignment to `signed-in-user` at `Management` subscription scope.

```powershell
mgmtsubid=$(az account list --query "[?name=='Management'].{SubscriptionId:id}" --all -o tsv)
az role assignment create --assignee $(az ad signed-in-user show --query "{Id:id}" -o tsv) --role "Key Vault Administrator" --scope /subscriptions/$mgmtsubid
```

4. Create key vault secrets by running following commands.

    **Important** - `<administrator_account_loginId>` must be configured with appropriate administrator account name. <br>
    **Important** - `<administrator_account_password>` must be configured with appropriate administrator account password.

```powershell
kvname="kv-ccs-prod-usva-siem"
az keyvault secret set --subscription $mgmtsubid --vault-name $kvname --name vmAdmin --value <administrator_account_loginId>
az keyvault secret set --subscription $mgmtsubid --vault-name $kvname --name vmAdminPassword --value <administrator_account_password>
az keyvault secret set --subscription $mgmtsubid --vault-name $kvname --name sqlAdministratorLogin --value <administrator_account_loginId>
az keyvault secret set --subscription $mgmtsubid --vault-name $kvname --name sqlAdministratorLoginPassword --value <administrator_account_password>
az keyvault certificate import --subscription $mgmtsubid --vault-name $kvname --file <File_Location_To_IntermediateCA_PFX_File> --name tlsInspection
```

5. Update key vault settings by running following command.

```powershewll
az keyvault update --subscription $mgmtsubid --name $kvname --public-network-access Disabled --bypass AzureServices --default-action Deny
```