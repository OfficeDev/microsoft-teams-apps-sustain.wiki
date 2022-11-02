# Prerequisites
You will need:
- Tools for Deployment
  - VS Code with Azure Tools extension
  - Visual Studio 2022

- An azure subscription where you can create the following kinds of resources
  - App Service
  - App Service (2)
  - App Service Plan (2)
  - Azure SQL Server
  - Azure SQL Database
  - Azure Storage Account
  - Azure Key Vault
  - App Registration

- A developer tenant with O365 subscription and Teams side-loading app enabled.

# Manual Deployment

## Deploy to Azure subscription
Please follow the steps below to deploy the app template:

- Download the whole solution folder from GitHub
- Unzip the files to a folder
- Navigate to the below path to open “azuredeploy.parameters.json” 
"<<Path of extracted project folder>>\Deployment\Azure\azuredeploy.parameters.json"
- Update the following parameters on azuredeploy.parameters.json
  - app_name – name of the application in lowercase. Please make sure to have app name in lowercase.
  - environment_suffix – (optional, eg. dev|int|prod)
  - tenant_id – id of the tenant/directory, can be retrieved from [Properties - Microsoft Azure](https://portal.azure.com/#view/Microsoft_AAD_IAM/TenantPropertiesBlade)
  - subscription_id - id of the subscription, can be retrieved from [azure subscription](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade)
- Open the windows PowerShell and navigate to the azure deployment folder by typing the following command below:
  - cd “<<Path of extracted project folder>>\deployment\azure”
- Authenticate an account on Azure Portal on PowerShell window by typing the following command below: 
  - Connect-AzureRmAccount
- Type and enter credential which is used to access the azure portal where the resources are to be deployed
- On successful authentication you should see Account, SubscriptionName, SubscriptionId, TenantId and Environment on the Window PowerShell.
![image](https://user-images.githubusercontent.com/116639881/199461618-0783c159-2ce9-4385-9aa9-415aef396505.png)
- Run the deployment by typing the following command below:
  - .\Deploy-AzureResourceGroup.ps1
- Type “R” to proceed further
- Note: - If an error occurs that document is not digitally signed please execute below command then proceed with deployment
  - Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
- Script will ask for inputs like ResourceGroupLocation and ResourceGroupName. Region options can be seen on this link [Create a resource group - Microsoft Azure](https://portal.azure.com/#create/Microsoft.ResourceGroup). Type region where the resource group should be located.
![image](https://user-images.githubusercontent.com/116639881/199461939-c2a0706e-0cbe-46f7-84e4-b995247c8dd7.png)
- Once all the resources are deployed the message below will be displayed in PowerShell console.
![image](https://user-images.githubusercontent.com/116639881/199462056-9b4a68aa-2b41-44df-ae78-5bd41e7fb064.png)
- A sign-in will prompt again for creation of app registration, after a successful sign-in, an app registration should be created.
![image](https://user-images.githubusercontent.com/116639881/199462117-71c4fede-63f9-43ef-8d27-d0276147e362.png)

## App Registration Configuration
- Navigate to the App Registration that was recently created.
- Go to Azure Portal=Azure Active Directory=App Registrations.

- ![Picture1](https://user-images.githubusercontent.com/116639881/199468908-85482c01-c00e-418a-af21-8330a3143b04.png)

- Select <App Name>-app-registration.
  - API Permissions
    - Add the following API delegated Permissions:
      - Microsoft.Graph
        - People.Read
        - User.Read
      - SharePoint
        - Sites.Search.All
        - ![image](https://user-images.githubusercontent.com/116639881/199472800-3bcf642d-9b3f-4a10-a32a-5236c175a22f.png)



    - Grant admin consent for all the added permissions.
  - Exposer an API 





# Prerequisites

You will need:
- Tools for Deployment
  - VS Code with Azure Tools extension
  - Visual Studio 2022

- An Azure subscription where you can create the following kinds of resources:
  - App Service (2)
  - App Service Plan (2)
  - Azure SQL Server 
  - Azure SQL Database
  - Azure Storage Account
  - Azure Key Vault
  - App Registration

- A developer tenant with O365 subscription and Teams side-loading app enabled.

- App Registration
  - To create an app registration, see this [link](https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-register-app) for instructions.

- API Permission in App Registration
  - Microsoft Graph
    - People.Read (Delegated)
    - User.Read (Delegated)
  - SharePoint
    - Sites.Search.All (Delegated, requires Admin Consent)

- Azure Key Vault Set Up
  - See the configured secrets [here](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Data-stores#azure-keyvault).
  - To access/view the secrets make sure to assign a key vault access policy, see this [link](https://docs.microsoft.com/en-us/azure/key-vault/general/assign-access-policy?tabs=azure-portal) for more info.


# Manual Deployment

## 1. Deploy to your Azure subscription

Please follow below steps to deploy app template:
- Download the whole solution folder from GitHub.
- Unzip the files to a folder.
- Open the solution file using Visual Studio 2022.
- Navigate to Deployment/Azure folder on solution explorer.
- Right click on ARM Template Project and click deploy.
  - ![image](images/181494986-b1392337-60e7-4b98-b33d-006fb058dc3d.png)
- Select the proper Subscription & Resource Group.
  - ![image](images/181495441-c3180ab1-36ce-459d-acec-8e770c164920.png)
- Click on "Edit Parameters" and Edit the parameter files as needed.
  - ![image](images/181495626-9e88fe4b-9e08-4c61-a505-a580bfbfda79.png)

**_Note: This should spin-up all the resources needed for the App._**
- ![image](images/181495805-1488aa6d-463b-4e21-ac27-7b63ae15d6f2.png)

---
## 2. Deploy the API
- Modify the AppSettings.json files as needed. 
  - ![image](images/181497159-8bbc3511-b184-48c5-821e-da2db699830d.png)
  - All the values inside { } (braces) needs to be changed based on the Azure Resources that was deployed.
- Right click on the WebAPI project and click "Publish" button.
  - ![image](images/181497430-e0a17691-de68-4407-80cf-ebea7d937c67.png)
  - Configure Target as Azure.
    - ![image](images/181497560-50e640e0-e9d0-42ee-92fb-bd0facbe69a2.png)
  - Select Specific Target as Azure App Service (Windows)
    - ![image](images/181497635-8827a3de-842c-4572-8a19-1bf3ed140dce.png)
  - Look for the proper App Service resource for the API
    - ![image](images/181497748-272b7b4e-bde9-4779-ac48-2e6f6e89c6bf.png)
  - Skip the step for API Management 
    - ![image](images/181497831-5d6e090f-6ede-4a9c-a831-d974170fd9a7.png)
  - Click on Finish

_**Note: A publish profile will be created upon following these steps.**_
- ![image](images/181497994-1db19b44-52bb-476d-9152-385f83c691c8.png)

---
## 3. Deploy the React App

- Open Visual Studio Code
- Navigate to the WebUI Project
  - ![image](images/181498272-90709a82-ef80-440e-8dc3-295c7fd590ee.png)
- Run `npm install` on the terminal of Visual Studio Code
  - ![image](images/181498408-be81a95e-6cba-484d-aec5-909b841c0e78.png)
- Run `npm run build`
  - ![image](images/181498526-b216530c-ab63-4dda-93a4-c3c62f977314.png)
- Navigate to Azure Tools on VS Code, when logged in as a User, you should be able to navigate to the App Service where the UI will be installed.
  - ![image](images/181498847-9b1d4be7-ede5-4cb2-80e8-2cf34c6f7457.png)
- Right click on the App Service for UI, click "Deploy to Web App.."
  - ![image](images/181499036-9c2bcc66-a2ea-47c3-a28e-0f92232d48c5.png)

---

## 4. Upload the file to Teams

- Go to [Microsoft Teams Admin Center](https://admin.teams.microsoft.com/policies/manage-apps) 
- Click on Manage Apps and then click on Upload new app button
  - ![image](images/181500135-5b4fefe1-e5c7-46c2-bf69-279ab0c9234a.png)
- Select the Manifest zip file and then upload the App
  - ![image](images/181500272-01be4d2d-99da-4465-b34e-298c3801ff48.png)

- Manifest Guide

```
{
    "$schema": "https://developer.microsoft.com/en-us/json-schemas/teams/v1.13/MicrosoftTeams.schema.json",
    "manifestVersion": "1.13",
    "version": "1.0.0",
    "id": "{Newly Generated GUID}",
    "packageName": "com.microsoft.teams.sustainability",
    "developer": {
      "name": "TeamsAppDEV",
      "websiteUrl": "{Client App URI}",
      "privacyUrl": "{Client App URI}/privacy/",
      "termsOfUseUrl": "{Client App URI}/termsofuse"
    },
    "icons": {
      "color": "color.png",
      "outline": "outline.png"
    },
    "name": {
      "short": "NECSUS Sandbox",
      "full": "NECSUS Sandbox"
    },
    "description": {
      "short": "A hub for all things sustainability.",
      "full": "A hub for all things sustainability."
    },
    "accentColor": "#FFFFFF",
    "staticTabs": [
      {
        "entityId": "7dce04e2-927b-496b-b15e-2991036d46d4",
        "scopes": [ "personal" ],
        "context": [ "personalTab" ],
        "name": "Home",
        "contentUrl": "{Client App URI}/"
      },
      {
        "entityId": "73980a9b-e0cf-4c3f-84c6-cd8f962f6402",
        "scopes": [ "personal" ],
        "context": [ "personalTab" ],
        "name": "Challenges",
        "contentUrl": "{Client App URI}/challenges"
      },
      {
        "entityId": "37273aeb-12bd-4c09-a8f4-a90a5a744b8f",
        "scopes": [ "personal" ],
        "context": [ "personalTab" ],
        "name": "Connect & Share",
        "contentUrl": "{Client App URI}/yammer"
      }
    ],
    "validDomains": [],
    "activities": {
      "activityTypes": [
        {
          "type": "userMention",
          "description": "Personal mention activity",
          "templateText": "{actor} mentioned you"
        }
      ]
    },
    "webApplicationInfo": {
      "id": "{Client Id}",
      "resource": "{Exposed API scope eg. api://client-app-uri}"
    },
    "authorization": {
      "permissions": {
        "resourceSpecific": [
          {
            "name": "TeamsActivity.Send.Group",
            "type": "Application"
          }
        ]
      }
    }
  }
```
- All the values inside { } (braces), needs to be changed based on the Azure Resources and App Registration.

--- 

## 5. Include Web UI (client) URL in CORS Allowed Origins of Web API

- Navigate to the App Service of the API in Azure Portal
- Look for the CORS under API section
- In the CORS page:
  - ![image](https://user-images.githubusercontent.com/23717904/181721171-9c27db7a-5a74-4501-ba28-24b326067b7a.png)
  - Check the "Enable Access-Control-Allow-Credentials"
  - Add the URL of the Web UI in the Allowed Origins
  - Click Save

---

# Further Reading
- Steps 1 to 3 can be automated using Azure Devops CI/CD Build & Release Pipelines, see this [link](https://docs.microsoft.com/en-us/azure/devops/pipelines/targets/webapp?view=azure-devops&tabs=windows%2Cclassic) for more info.
- ARM Template deployment requires resource provider, see this [link](https://docs.microsoft.com/en-us/azure/azure-resource-manager/management/resource-providers-and-types#register-resource-provider-1) for more info.
***
