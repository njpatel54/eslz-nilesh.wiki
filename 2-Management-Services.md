### Important Files and their locations for this step.

|  Type                  |  Location                                                                                                      |
|:-----------------------|:---------------------------------------------------------------------------------------------------------------|
| GitHub Workflow file   | .github/workflows/2-management-services.yml                                                                    |
| Bicep deployment file  | ./eslz/managementServices/deploy.bicep                                                                         |
| Bicep parameters file  | ./eslz/managementGroups/.parameters/parameters.json <br> ./eslz/managementServices/.parameters/parameters.json |
| json file for Tags     | ./eslz/tags.json                                                                                               |

 
### This workflow carries out following tasks.

1. [Create Resoruce Group](#1-create-resoruce-group)
2. [Create Log Analytics Workspace for Azure Sentinel](#2-create-log-analytics-workspace-for-azure-sentinel)
3. [Create Log Analytics Workspace for resource Diagnostics Settings - Log Collection](#3-create-log-analytics-workspace-for-resource-diagnostics-settings---log-collection)
4. [Create Storage Account](#4-create-storage-account)
5. [Create Event Hub Namespace and Event Hub](#5-create-event-hub-namespace-and-event-hub)
6. [Create Automation Account and link it to Log Analytics Workspace](#6-create-automation-account-and-link-it-to-log-analytics-workspace)
7. [Configure Diagnostics Settings for Subscriptions](#7-configure-diagnostics-settings-for-subscriptions)

### The Bicep parameters file contains following parameters.

| Parameter Name                | Description                                                                                |
| :-----------------------------| :------------------------------------------------------------------------------------------|
| `logaSentinelGallerySolution` | Array of Gallery Solutions for LAW (For Azure Sentinel)                                    |
| `logaGallerySolutions`        | Array of Gallery Solutions for LAW (For resource Diagnostics Settings - Log LogCollection) |
| `storageaccount_sku`          | Storage Account SKU                                                                        |
| `authorizationRules`          | Array of Authorization Rules for Event Hub Namespce                                        |
| `eventHubs`                   | Azure of Event Hubs                                                                        |
| `diagSettingName`             | Diagnostic Settings Name                                                                   |  
| `projowner`                   | Project Owner                                                                              |
| `opscope  `                   | Operations Scope                                                                           |
| `region`                      | Region                                                                                     |


##  1. Create Resoruce Group
##  2. Create Log Analytics Workspace for Azure Sentinel
##  3. Create Log Analytics Workspace for resource Diagnostics Settings - Log Collection
##  4. Create Storage Account
##  5. Create Event Hub Namespace and Event Hub
##  6. Create Automation Account and link it to Log Analytics Workspace
##  7. Configure Diagnostics Settings for Subscriptions