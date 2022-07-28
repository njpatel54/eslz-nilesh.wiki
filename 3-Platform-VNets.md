### Important Files and their locations for this step.

|  Type                  |  Location                                            |
|:-----------------------|:-----------------------------------------------------|
| GitHub Workflow file   | .github/workflows/3-platform-vnets.yml               |
| Bicep template file    | ./eslz/platformVNets/deploy.bicep                    |
| Bicep parameters file  | ./eslz/platformVNets/.parameters/parameters.json     |
| json file for Tags     | ./eslz/tags.json                                     |

### This workflow carries out following tasks.

1. [Create Hub Resoruce Group](#1-create-hub-resoruce-group)
2. [Create Hub Network Security Group(s)](#2-create-hub-network-security-groups)
3. [Create Hub Virtual Network](#3-create-hub-virtual-network)
4. [Create Spoke Resoruce Group(s)](#4-create-spoke-resoruce-groups)
5. [Create Spoke Virtual Network(s)](#5-create-spoke-virtual-networks)
6. [Create Public IP Address for Azure Firewall](#6-create-public-ip-address-for-azure-firewall)
7. [Create Fireall Policy and Firewall Policy Rule Collection Groups](#7-create-fireall-policy-and-firewall-policy-rule-collection-groups)
8. [Create Firewall](#8-create-firewall)
9. [Create Public IP Address for Azure Bastion Host](#9-create-public-ip-address-for-azure-bastion-host)
10. [Create Azure Bastion Host](#10-create-azure-bastion-host)

### The Bicep parameters file contains following parameters.

| Parameter Name                       | Description                                             |
| :------------------------------------| :-------------------------------------------------------|
| `hubNetworkSecurityGroups`           | Array of NSGs for Hub Virtual Network                   |
| `hubVnetName`                        | Hub Virtual Network Name                                |
| `hubVnetSubscriptionId`              | Subscription where Hub Virtual Network will be created  |
| `hubVnetAddressPrefixes`             | Array of Hub Virtual Network Address Prefixes           |
| `hubVnetSubnets`                     | Array of Hub Virtual Network Subnets                    |
| `spokeVnets`                         | Array of Spoke Virtual Network(s)                       |
| `publicIPSkuName`                    | Public IP SKU Name                                      |
| `publicIPAllocationMethod`           | Public IP allocation method                             |
| `publicIPzones`                      | Public IP availability zone(s)                          |
| `firewallPolicyTier`                 | Azure Firewall Policy Tier                              |
| `firewallPolicyRuleCollectionGroups` | Array of Azure Firewall Policy Rule Collection Groups   |
| `firewallSkuTier`                    | Azure Firewall SKU                                      |
| `firewallZones`                      | Azure Firewall availability zone(s)                     |
| `firewallRoleAssignments`            | Array of Azure Firewall Role Assignments                |
| `bastionHostSkuType`                 | Bastion Host SKU                                        |
| `bastionHostScaleUnits`              | Bastion Host Scale Units                                |
| `bastionHostRoleAssignments`         | Array of Bastion Host Role Assignments                  |
| `projowner`                          | Project Owner                                           |
| `opscope  `                          | Operations Scope                                        |
| `region`                             | Region (e.g. usva)                                      |

## 1. Create Hub Resoruce Group
## 2. Create Hub Network Security Group(s)
## 3. Create Hub Virtual Network
## 4. Create Spoke Resoruce Group(s)
## 5. Create Spoke Virtual Network(s)
## 6. Create Public IP Address for Azure Firewall
## 7. Create Fireall Policy and Firewall Policy Rule Collection Groups
## 8. Create Firewall
## 9. Create Public IP Address for Azure Bastion Host
## 10. Create Azure Bastion Host
