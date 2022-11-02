# Prerequisites
To begin, you will need:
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

## 1. Update parameters file
- Download the whole solution folder from GitHub
- Unzip the files to a folder
- Navigate to the below path to open “azuredeploy.parameters.json” 
  - `<<Path of extracted project folder>>\Deployment\Azure\azuredeploy.parameters.json`
- Update the following parameters on azuredeploy.parameters.json
  - app_name – name of the application in lowercase. Please make sure to have app name in lowercase.
  - environment_suffix – (optional, eg. dev|int|prod)
  - tenant_id – id of the tenant/directory, can be retrieved from [Properties - Microsoft Azure](https://portal.azure.com/#view/Microsoft_AAD_IAM/TenantPropertiesBlade)
  - subscription_id - id of the subscription, can be retrieved from [azure subscription](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade)


## 2. Deploy to Azure subscription
### Execute Scripts
Please follow the steps below to deploy the app template:
- Open the windows PowerShell and navigate to the azure deployment folder by typing the following command below:
  - `cd “<<Path of extracted project folder>>\deployment\azure”`
- Authenticate an account on Azure Portal on PowerShell window by typing the following command below: 
  - `Connect-AzureRmAccount`
- Type and enter credential which is used to access the azure portal where the resources are to be deployed
- On successful authentication you should see Account, SubscriptionName, SubscriptionId, TenantId and Environment on the Window PowerShell.
![image](https://user-images.githubusercontent.com/116639881/199461618-0783c159-2ce9-4385-9aa9-415aef396505.png)
- Run the deployment by typing the following command below:
  - `.\Deploy-AzureResourceGroup.ps1`
- Type “R” to proceed further.
- Note: - If an error occurs that document is not digitally signed please execute below command then proceed with deployment
  - `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass`
- Script will ask for inputs like ResourceGroupLocation and ResourceGroupName. Region options can be seen on this link [Create a resource group - Microsoft Azure](https://portal.azure.com/#create/Microsoft.ResourceGroup). Type region where the resource group should be located.
![image](https://user-images.githubusercontent.com/116639881/199461939-c2a0706e-0cbe-46f7-84e4-b995247c8dd7.png)
- Once all the resources are deployed the message below will be displayed in PowerShell console.
![image](https://user-images.githubusercontent.com/116639881/199462056-9b4a68aa-2b41-44df-ae78-5bd41e7fb064.png)
- A sign-in will prompt again for creation of app registration, after a successful sign-in, an app registration should be created.
![image](https://user-images.githubusercontent.com/116639881/199462117-71c4fede-63f9-43ef-8d27-d0276147e362.png)

## 3. App Registration Configuration
- Navigate to the App Registration that was recently created.
- Go to `Azure Portal/Azure Active Directory/App Registrations`.
- ![Picture1](https://user-images.githubusercontent.com/116639881/199468908-85482c01-c00e-418a-af21-8330a3143b04.png)

- Select `<<App Name>>-app-registration`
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
    - Go to Expose an API from side nav
    - ![image](https://user-images.githubusercontent.com/116639881/199479501-e89ece11-c174-437a-87b2-2dd7328e6e22.png)
    - Set the Wep App URI to `api://<<azure-appservice-web-domain>>/client-id`
      - App registration client ID
      - Web app URI
      - ![image](https://user-images.githubusercontent.com/116639881/199482168-0bf901b7-9be9-4920-911e-67d7ea916138.png)
      - Sample
      - ![image](https://user-images.githubusercontent.com/116639881/199482584-07d8f81b-c35c-4dd1-b308-b2eb88fe1989.png)
    - Click Save.
    - Add a scope
      - Click on “Add a scope” button.
      - ![image](https://user-images.githubusercontent.com/116639881/199482881-458af6a5-bfa7-4ae6-9c1b-bc82d2aa6100.png)
      - Fill up the form with “default” values and click add scope.
      - ![image](https://user-images.githubusercontent.com/116639881/199482956-a3439c9a-f9aa-4e23-bee3-bc01fe081cc1.png)
    - Add a client Application
      - Click on add a client application
      - ![image](https://user-images.githubusercontent.com/116639881/199483158-d57c006f-fe5e-41ee-8d8b-99e7a4fd08b6.png)
      - Fill-up the form with this GUID "5e3ce6c0-2b1f-4285-8d4b-75ee78787346".
      - Select the recently created scope and then click add application.
      - ![image](https://user-images.githubusercontent.com/116639881/199483340-b0f0447d-6120-4903-9059-a6eaf007fa45.png)
    - Properly configured app registration should look like this
    - ![image](https://user-images.githubusercontent.com/116639881/199483911-bda69122-365c-48a4-a412-4bd9613e2940.png)

## 4. Key Vault Configuration
 - Add access policies to your Key Vault
   - **User**
     - Go to Azure Key Vault from the resource group that was recently created.
     - On the side navigation, click on “Access Policies”.
     - Click on “Create” button.
     - ![image](https://user-images.githubusercontent.com/116639881/199484374-01224422-28a9-499c-8833-b6904f5cab20.png)
     - Click on **Select All** from the **Secret Permissions** segment.
     - ![image](https://user-images.githubusercontent.com/116639881/199484500-5b2a265b-2227-4799-b32b-3c9cf1a32457.png)
     - Click next and then on principal, select your own email address.
     - ![image](https://user-images.githubusercontent.com/116639881/199484591-46b31e30-cc37-4261-a2e8-0cd3b85f34cd.png)
     - Click next, important: skip the Application (Optional) part, do not select any application, and then click next.
     - ![image](https://user-images.githubusercontent.com/116639881/199484688-2cac9e68-51ef-4c0e-8418-08ddd1292587.png)
     - Click on create.
   - **API**
     - Follow the above steps to add API Principal. 
     - In step 5 we need to add Principal ID. Here are steps to find Principal ID.
     - To get the principal, go to the Azure App Service of your API.
     - On the side navigation, click on identity.
     - ![image](https://user-images.githubusercontent.com/116639881/199485360-588a94c2-6318-4a5b-be51-036be7478884.png)
     - Copy the Object (Principal) Id.
     - ![image](https://user-images.githubusercontent.com/116639881/199485473-22a99915-cd0c-40ef-a41b-4c99dc6840ef.png)

## 5. Create 4 Secret entries to Key Vault
### Steps to add Secrets
Below are the steps to add secrets which will be required later -  
 - Navigate to your Key Vault from the Resource Group that was recently created and select 'Secrets' then click on 'Generate/Import' as shown in below image – 
 - ![image](https://user-images.githubusercontent.com/116639881/199488382-b64159b9-9d92-4cbf-ad9b-a30960322d07.png)
 - After clicking on "Generate/Import", update "Name" and "Secret Value" and click on create to add a secret.
 - ![image](https://user-images.githubusercontent.com/116639881/199488693-7449b5d6-bc5a-4744-935d-93559d4e9689.png)
### Add four Secrets - 
   - **necsus-appreg-secret** - This is the first secret which needs to be added. This is the app registration secret that needs to get generated.
      - In the Azure portal, in App registrations, select your application.
      - Select Certificates & secrets > Client secrets > New client secret.
      - Add a description for your client secret.
      - Select an expiration for the secret or specify a custom lifetime.
      - A client’s secret lifetime is limited to two years (24 months) or less. You can't specify a custom lifetime longer than 24 months.
      - Microsoft recommends that you set an expiration value of less than 12 months.
      - Select Add.
      - Record the secret's value for use in your client application code. This secret value is never displayed again after you leave this page.
      - Follow the steps as mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide/_edit#steps-to-add-secrets) and update Name "**necsus-appreg-secret**" and secret Value as value generated in above step.

   - **necsus-blob-connectionstring ** - This is the second secret that needs to be added. This is the connection string of your blob storage/storage account.
     - Go to resource group that was created.
     - Navigate to blob storage/storage account.
     - On the side navigation, go to Access Keys.
     - Click on Show button beside the Connection String on key1.
     - ![image](https://user-images.githubusercontent.com/116639881/199489717-dba77fe3-c80b-4393-8c86-dbddd9138466.png)
     - To create new secret, follow steps mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide/_edit#steps-to-add-secrets), update Name as "**necsus-blob-connectionstring**" and Secret Value as generated in above steps i.e., connection string value of "Key1".

   - **necsus-blob-key** - This is the third secret that needs to be added. This is the access key of your blob storage/storage account.
     - Go to a resource group that was created.
     - Navigate to blob storage/storage account.
     - On the side navigation, go to Access Keys.
     - Click on Show button beside the Key on key1.
     - ![image](https://user-images.githubusercontent.com/116639881/199495933-112dd3a9-f9b4-463c-ab9b-5f9de05b7eb7.png)
     - To create a new secret, follow steps mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide/_edit#steps-to-add-secrets), update Name as "**necsus-blob-key**" and Secret Value as generated in above steps i.e., Key value of ‘Key 1’

   - **necsus-sql-connection-string** - This is the fourth secret that needs to be added.
     - Go to the resource group that was created.
     - Navigate to SQL Server resource.
     - Click on the Reset Password button.
     - ![image](https://user-images.githubusercontent.com/116639881/199496290-78097516-312c-4b05-a9e5-1c4c389b9510.png)
     - Set a new password and click save.
     - ![image](https://user-images.githubusercontent.com/116639881/199496384-5413be89-022a-4b6b-bbf9-4e568a329182.png)
     - After resetting it, navigate to the resource group again and go to SQL Database resource.
     - On the side nav, there should be a "Connection Strings" menu.
     - ![image](https://user-images.githubusercontent.com/116639881/199496571-fc106da9-5842-467d-a0f7-c420bbc397ab.png)
     - Copy the ADO.NET SQL Connection String.
     - `Note: make sure to replace the {your_password} string with the recently updated password.`
     - ![image](https://user-images.githubusercontent.com/116639881/199496731-14996d9e-9ceb-44fe-956d-f462c2435674.png)
     - To create a new secret, follow the steps as mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide/_edit#steps-to-add-secrets), update Name as "**necsus-sql-connection-string**" and Secret Value as generated in above steps i.e., SQL connection string.

- There should be a total of 4 secrets to the Key Vault.
- ![image](https://user-images.githubusercontent.com/116639881/199497695-eaf3196e-40f8-40de-bdcb-17802729c1ec.png)

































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
