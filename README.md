# Salesforce Unlocked Packages and Permission Sets

## Project Summary

This repository contains a Salesforce DX project built to demonstrate the complete development and release lifecycle of a Second-Generation Unlocked Package (salesApps). It packages custom object metadata, a custom tab, a list view, and a permission set (Sales_Manager) using the Salesforce CLI (sf) and a scratch org workflow.

## Package Details

| Property | Value |
| :--- | :--- |
| *Package Name / Alias* | salesApps |
| *Package Type* | Unlocked (No Namespace) |
| *Package Version* | 1.0.0-1 (Version 1.0) |
| *Package ID* | 0Hoaj0000007nIXCAY |
| *Source API Version* | 61.0 |
| *Default Path* | force-app |

## Included Components

- *Custom Objects:* Services__c and SKU__c, stored under force-app/main/default/objects/.
- *Custom Tab & List View:* Tab configuration and All list view for Services__c.
- *Permission Set:* Sales_Manager (force-app/main/default/permissionsets/Sales_Manager.permissionset-meta.xml), granting:
  - Available and Visible tab settings for Services__c.
  - View All Records and View All Fields object permissions on both Services__c and SKU__c.
- *Configuration Files:*
  - sfdx-project.json — Defines package directories, versioning, and package aliases.
  - config/project-scratch-def.json — Scratch org definition file used for isolated development and testing.

## Prerequisites

- Visual Studio Code with the Salesforce Extension Pack
- Salesforce CLI (sf)
- Git
- A Salesforce Dev Hub org with Unlocked Packages and Second-Generation Managed Packages enabled

## Workflow & CLI Reference

1. **Authorize Dev Hub**
   ```powershell
   sf org login web --set-default-dev-hub --alias DevHub
   ```
   ## Verification
   Open setup > Installed Packages in the target org and confirm salesApps (Version 1.0) is listed.