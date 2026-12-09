## ⛔Never push sensitive information such as client id's, secrets or keys into repositories including in the README file⛔

# PAS (Provider Apprenticeship Service) Jobs

<img src="https://avatars.githubusercontent.com/u/9841374?s=200&v=4" align="right" alt="UK Government logo">

[![Build Status](https://sfa-gov-uk.visualstudio.com/Digital%20Apprenticeship%20Service/_apis/build/status%2Fdas-pas-jobs?repoName=SkillsFundingAgency%2Fdas-pas-jobs&branchName=main)](https://sfa-gov-uk.visualstudio.com/Digital%20Apprenticeship%20Service/_build/latest?definitionId=4492&repoName=SkillsFundingAgency%2Fdas-pas-jobs&branchName=main)
[![Quality gate status](https://sonarcloud.io/api/project_badges/measure?project=SkillsFundingAgency_das-pas-jobs&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=SkillsFundingAgency_das-pas-jobs)
[![License](https://img.shields.io/badge/license-MIT-lightgrey.svg?longCache=true&style=flat-square)](https://en.wikipedia.org/wiki/MIT_License)

## About
PAS Jobs keeps provider and users tables up to date with the latest information.

## Jobs

| Function Name | Trigger | Description |
|---------------|---------|-------------|
| SynchroniseProvidersFunction | Timer | Runs at midnight every day. It queries the Roatp service to get the list of providers and updates the `Provider` table with the latest information. This function does not delete any providers. It only updates the existing providers and adds new providers if they are not already present in the table. |
| SynchroniseUsersFunction | Timer | Runs every 15 minutes. Picks the first provider with oldest update date. Queries DfE Sign-in API to get the users for the selected provider. From the response, sets IsDeleted flag on the existing users and also updates the UserType. This function does not create any users |


## 🚀 Developer Setup

### Pre-Requisites

You will need following on your local:
* A clone of this repository
* Visual studio or similar IDE 
* .Net 10.0 SDK
* Azure Functions Core Tools
* Azurite or similar local storage emulator
* SQL Database

### Dependencies
* Requires an instance of das-roatp-service running locally or accessible in an Azure tenancy.

### Config
#### DfE Sign-in config
- Obtain the [SFA.DAS.Provider.DfeSignIn.json](https://github.com/SkillsFundingAgency/das-employer-config/blob/master/das-shared-config/SFA.DAS.Provider.DfeSignIn.json) from the das-employer-config. The secrets can be picked up from one of the environments config storage account.
- Add a row to the Configuration table with fields: 
  - PartitionKey: LOCAL
  - RowKey: SFA.DAS.Provider.DfeSignIn_1.0
  - Data: {The contents of the `SFA.DAS.Provider.DfeSignIn.json` file}

#### Jobs Config
- Obtain the [SFA.DAS.Roatp.Jobs.json](https://github.com/SkillsFundingAgency/das-employer-config/blob/master/das-pas-jobs/SFA.DAS.PAS.Jobs.json) from the das-employer-config.
- Add a row to the Configuration table with fields: 
  - PartitionKey: LOCAL
  - RowKey: SFA.DAS.Roatp.Jobs_1.0
  - Data: {The contents of the `SFA.DAS.PAS.Jobs.json` file}
- In the `SFA.DAS.PAS.Jobs` project, add `local.settings.json` file with following content:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Information",
      "Microsoft": "Warning",
      "Microsoft.Hosting.Lifetime": "Information"
    }
  },
  "IsEncrypted": false,
  "Values": {
    "AzureWebJobsStorage": "UseDevelopmentStorage=true;",
    "FUNCTIONS_WORKER_RUNTIME": "dotnet-isolated",
    "ConfigurationStorageConnectionString": "UseDevelopmentStorage=true;",
    "ConfigNames": "SFA.DAS.PAS.Jobs,SFA.DAS.Provider.DfeSignIn",
    "Version": "1.0",
    "EnvironmentName": "LOCAL",
    "SynchroniseProvidersFunctionSchedule": "0 0 0 * * *",
    "SynchroniseUsersFunctionSchedule": "0 */15 * * * *",
    "AzureWebJobs.SynchroniseProvidersFunction.Disabled": "true",
    "AzureWebJobs.SynchroniseUsersFunction.Disabled": "true"
  }
}
```

## 🔗 External Dependencies

- DfE Sign-in API


## Technologies

* .NetCore 10
* Azure Functions V4
* Azure Table Storage
* Azure SQL Database
* NUnit
* Moq
* 