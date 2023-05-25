# Prerequisites
To begin, you will need:
- Tools for Deployment
  - AzureRM module
    ##### Open a PowerShell window and type below command
    > Install-Module AzureRm -Scope CurrentUser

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
- A SharePoint online site collection that is accessible to all users in the tenant

# Manual Deployment

## 1. Update parameters file
- Download the whole solution folder from GitHub
- Unzip the files to a folder
- Navigate to the below path to open “azuredeploy.parameters.json”. Please update the parameters in the file.
  - `<<Path of extracted project folder>>\Deployment\Azure\azuredeploy.parameters.json`
<img width="278" alt="image" src="https://user-images.githubusercontent.com/116639881/199654906-19248d00-cde3-48ad-a207-ee6488468993.png">

- Replace `<<value>>` with appropriate value for all the required fields. Make sure you review the default values for optional fields.
- Refer to the following:
  - app_name – Name of the application in lowercase. **Make sure to have app name in lowercase**.
  - environment_suffix – It can be optional, e.g., dev|int|prod.
  - tenant_id – Tenant Id of the Azure subscription. Copy tenant id from [Properties - Microsoft Azure](https://portal.azure.com/#view/Microsoft_AAD_IAM/TenantPropertiesBlade)
  - subscription_id - Azure subscription to deploy the solution to (MUST be associated with the Azure AD of the Office 365 tenant that you wish to deploy this solution to.) e.g., 22f602c4-1b8f-46df-8b73-45d7bdfbf58e.It can be retrieved from [azure subscription](https://portal.azure.com/#view/Microsoft_Azure_Billing/SubscriptionsBlade)


## 2. Execute Scripts
### a. Deploy Resources to Azure subscription
Please follow the steps below to deploy the app template:
- Open the windows PowerShell - run as administrator and navigate to the azure deployment folder by typing the following command below:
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
- Script will ask for inputs like ResourceGroupLocation and ResourceGroupName (Name should be text only). Region options can be seen on this link [Create a resource group - Microsoft Azure](https://portal.azure.com/#create/Microsoft.ResourceGroup). Type region where the resource group should be located.
![image](https://user-images.githubusercontent.com/116639881/199461939-c2a0706e-0cbe-46f7-84e4-b995247c8dd7.png)
- Once all the resources are deployed the message below will be displayed in PowerShell console.
![image](https://user-images.githubusercontent.com/116639881/199462056-9b4a68aa-2b41-44df-ae78-5bd41e7fb064.png)
- A sign-in will prompt again for creation of app registration, after a successful sign-in, an app registration should be created.
![image](https://user-images.githubusercontent.com/116639881/199462117-71c4fede-63f9-43ef-8d27-d0276147e362.png)

## 3. App Registration Configuration
- Navigate to the App Registration that was recently created.
- Go to Azure Portal/Azure Active Directory/App Registrations
> ![image](https://user-images.githubusercontent.com/116639881/199468908-85482c01-c00e-418a-af21-8330a3143b04.png)
- Select `<<App Name>>-app-registration`
  - API Permissions
    - Add the following API delegated Permissions:
      - Microsoft.Graph
        - GroupMember.ReadWrite.All
        - People.Read
        - User.Read.All
      - SharePoint
        - Sites.Search.All
    - Grant admin consent for all the added permissions.
     <img width="713" alt="image" src="https://user-images.githubusercontent.com/126137619/221143600-c73c6ace-c4d1-4ff4-ae38-8942dc480a57.png">

    - Granting GroupMember.ReadWrite.All in the app registration will allow the application to auto add users to the Yammer group.
    - If need be this permission can be skipped and admin can add all required users to Yammer group manually.
    - Application will add users to group only if it is a public group, if it is a private Yammer group, admin has to manually add users to ensure sufficient privileges for users.

  - Expose an API 
    - Go to Expose an API from side nav
    > ![image](https://user-images.githubusercontent.com/116639881/199479501-e89ece11-c174-437a-87b2-2dd7328e6e22.png)
    - Set the Wep App URI to `api://<<azure-appservice-web-domain>>/client-id`
      - App registration client ID
      - Web app URI
      > ![image](https://user-images.githubusercontent.com/116639881/199482168-0bf901b7-9be9-4920-911e-67d7ea916138.png)
      - Sample
      > ![image](https://user-images.githubusercontent.com/116639881/199482584-07d8f81b-c35c-4dd1-b308-b2eb88fe1989.png)
    - Click Save.
    - Add a scope
      - Click on “Add a scope” button.
      > ![image](https://user-images.githubusercontent.com/116639881/199482881-458af6a5-bfa7-4ae6-9c1b-bc82d2aa6100.png)
      - Fill up the form with “default” values and click add scope.
      > ![image](https://user-images.githubusercontent.com/116639881/199482956-a3439c9a-f9aa-4e23-bee3-bc01fe081cc1.png)
    - Add a client Application
      - Click on add a client application
      > ![image](https://user-images.githubusercontent.com/116639881/199483158-d57c006f-fe5e-41ee-8d8b-99e7a4fd08b6.png)
      - Fill-up the form with this GUID "5e3ce6c0-2b1f-4285-8d4b-75ee78787346".
      - Select the recently created scope and then click add application.
      > ![image](https://user-images.githubusercontent.com/116639881/199483340-b0f0447d-6120-4903-9059-a6eaf007fa45.png)
    - Properly configured app registration should look like this
    > ![image](https://user-images.githubusercontent.com/116639881/199483911-bda69122-365c-48a4-a412-4bd9613e2940.png)

## 4. Key Vault Configuration
 - Add access policies to your Key Vault
   ### User
     - Go to Azure Key Vault from the resource group that was recently created.
     - On the side navigation, click on “Access Policies”.
     - Click on “Create” button.
     > ![image](https://user-images.githubusercontent.com/116639881/199484374-01224422-28a9-499c-8833-b6904f5cab20.png)
     - Click on **Select All** from the **Secret Permissions** segment.
     > ![image](https://user-images.githubusercontent.com/116639881/199484500-5b2a265b-2227-4799-b32b-3c9cf1a32457.png)
     - Click next and then on principal, select your own email address.
     > ![image](https://user-images.githubusercontent.com/116639881/199721184-36a8fc9d-607c-403f-9c3f-0da4d420d2bf.png)
     - Click next, important: skip the Application (Optional) part, do not select any application, and then click next.
     > ![image](https://user-images.githubusercontent.com/116639881/199484688-2cac9e68-51ef-4c0e-8418-08ddd1292587.png)
     - Click on create.
   ### API
     - To get the Principal ID, go to the Azure App Service of your API.
     - On the side navigation, click on identity.
     > ![image](https://user-images.githubusercontent.com/116639881/199485360-588a94c2-6318-4a5b-be51-036be7478884.png)
     - Copy the Object (Principal) Id.
     > ![image](https://user-images.githubusercontent.com/116639881/199485473-22a99915-cd0c-40ef-a41b-4c99dc6840ef.png)
     - Follow the steps mentioned in [User Section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide#user) to add API Principal. 
     - In step 5 of [User Section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide#user) we need to add Principal ID which we get in third steps.

## 5. Create 4 Secret entries to Key Vault
### Steps to add Secrets
Below are the steps to add secrets which will be required later -  
 - Navigate to your Key Vault from the Resource Group that was recently created and select 'Secrets' then click on 'Generate/Import' as shown in below image – 
 > ![image](https://user-images.githubusercontent.com/116639881/199488382-b64159b9-9d92-4cbf-ad9b-a30960322d07.png)
 - After clicking on "Generate/Import", update "Name" and "Secret Value" and click on create to add a secret.
 > ![image](https://user-images.githubusercontent.com/116639881/199488693-7449b5d6-bc5a-4744-935d-93559d4e9689.png)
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
      - Follow the steps as mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide#steps-to-add-secrets) and update Name "**necsus-appreg-secret**" and secret Value as value generated in above step.

   - **necsus-blob-connectionstring** - This is the second secret that needs to be added. This is the connection string of your blob storage/storage account.
     - Go to resource group that was created.
     - Navigate to blob storage/storage account.
     - On the side navigation, go to Access Keys.
     - Click on Show button beside the Connection String on key1.
     > ![image](https://user-images.githubusercontent.com/116639881/199489717-dba77fe3-c80b-4393-8c86-dbddd9138466.png)
     - To create new secret, follow steps mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide#steps-to-add-secrets), update Name as "**necsus-blob-connectionstring**" and Secret Value as generated in above steps i.e., connection string value of "Key1".

   - **necsus-blob-key** - This is the third secret that needs to be added. This is the access key of your blob storage/storage account.
     - Go to a resource group that was created.
     - Navigate to blob storage/storage account.
     - On the side navigation, go to Access Keys.
     - Click on Show button beside the Key on key1.
     > ![image](https://user-images.githubusercontent.com/116639881/199495933-112dd3a9-f9b4-463c-ab9b-5f9de05b7eb7.png)
     - To create a new secret, follow steps mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide#steps-to-add-secrets), update Name as "**necsus-blob-key**" and Secret Value as generated in above steps i.e., Key value of ‘Key 1’

   - **necsus-sql-connection-string** - This is the fourth secret that needs to be added.
     - Go to the resource group that was created.
     - Navigate to SQL Server resource.
     - Click on the Reset Password button.
     > ![image](https://user-images.githubusercontent.com/116639881/199496290-78097516-312c-4b05-a9e5-1c4c389b9510.png)
     - Set a new password and click save.
     > ![image](https://user-images.githubusercontent.com/116639881/199496384-5413be89-022a-4b6b-bbf9-4e568a329182.png)
     - After resetting it, navigate to the resource group again and go to SQL Database resource.
     - On the side nav, there should be a "Connection Strings" menu.
     > ![image](https://user-images.githubusercontent.com/116639881/199496571-fc106da9-5842-467d-a0f7-c420bbc397ab.png)
     - Copy the ADO.NET SQL Connection String.
     - `Note: make sure to replace the {your_password} string with the recently updated password.`
     > ![image](https://user-images.githubusercontent.com/116639881/199496731-14996d9e-9ceb-44fe-956d-f462c2435674.png)
     - To create a new secret, follow the steps as mentioned in [section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide#steps-to-add-secrets), update Name as "**necsus-sql-connection-string**" and Secret Value as generated in above steps i.e., SQL connection string.

- There should be a total of 4 secrets to the Key Vault.
> ![image](https://user-images.githubusercontent.com/116639881/199497695-eaf3196e-40f8-40de-bdcb-17802729c1ec.png)

## 6. Web & API Configuration
### a. WEB
 - Navigate to the below path to open “config.json” and update 'REACT_APP_BASE_URL' parameter.
   - `<<Path of extracted project folder>>\WebUI\build\config.json`
<img width="373" alt="image" src="https://user-images.githubusercontent.com/116639881/204501175-3a0154d9-f0fd-49da-9643-66230afab06e.png">

 - Replace `<<Web API URL>>` with appropriate value for 'REACT_APP_BASE_URL' fields. Refer the below for updating parameter -
   - `"REACT_APP_BASE_URL": https://{App service API url}`
 
### b. API
 - Navigate to the below path to open "appsettings.json" and update 'TenantID' parameter.
   - `<<Path of extracted project folder>>\WebAPI\appsettings.json`
<img width="284" alt="image" src="https://user-images.githubusercontent.com/116639881/204501857-7b17680f-332c-47b5-bf68-8fd2b1290029.png">


 - Replace `<<Tenant Id>>` with appropriate value for 'Tenant Id' field. Refer the below for updating parameter -
   - `"Tenant Id": Tenant Id of the Azure subscription` 
   - Copy tenant id from [Properties - Microsoft Azure](https://portal.azure.com/#view/Microsoft_AAD_IAM/TenantPropertiesBlade)

 - Navigate to the below path to open "appsettings.Production.json" and update all parameters -
   - `"<<Path of extracted project folder>>\WebAPI\appsettings.production.json`
<img width="443" alt="image" src="https://user-images.githubusercontent.com/116639881/204502299-534fbdab-c602-47ef-9f03-a6181e9e3dce.png">

 - Refer the below for updating parameter - 
   - `Audiences: "api://{App Registration Application ID URI} {App  Registration Client ID}"`
- `Note – There should be a space between App Registration Client ID and App Registration Client ID.`
   - `ClientId: "{App Registration Client ID}"`
   - `ClientSecret: "{App Registration Client secret value}"`
   - `KeyVaultName: "{Azure Key valult name)"`
   - `SharePointDomain: "{Tenant Domain}.sharepoint.com"`
   - `Uri: "https://{Name of Blob Storage}.blob.core.windows.net/"`
   - `AccountName: "{Name of Blob Storage}"`
   - `UserAgent: "ISV|{App Name}|Sustainability"`
- `Note – In “User Agent”, App Name can be anything, but it is recommended to update the same app name which we provided in “azuredeploy.parameters.json” in path "<<Path of extracted project folder>>\Deployment\Azure\azuredeploy.parameters.json”.`

## 7. Deploy Web & API
- Open PowerShell (if PowerShell window is already open, make sure to close and open it) and navigate to Deployment folder by typing the command below
  - `cd <<Path of extract project folder>>\Deployment\Azure`
- Run the deployment by typing the following command below - 
  - `.\Deploy-Application`
- Supply the following parameters as mentioned below –
  - `$tenantId = '<<GUID - Id of tenant>>'`
  - `$subscriptionId = '<<GUID - Id of subscription>>'`
  - `$resource_group_name = '<<Name of resource group eg. sustain-app-demo>>'`
  - `$app_service_web_name = '<<Name of Azure App Service of Web eg. sustain-app-web>>'`
  - `$app_service_api_name = '<<Name of Azure App Service for API eg. sustain-app-api>>'`
  - `$project_path = '<<Local path of project eg. C:\Users\<UserName>\Desktop\SUSTAINABILITY SUPPORT\microsoft-teams-apps-sustain-main_updated\microsoft-teams-apps-sustain-main\>>'`

  > ![image](https://user-images.githubusercontent.com/116639881/199502930-b09e64b2-0846-4ba8-ae5b-55baff21d9fa.png)
- You will be prompted to sign-in, type the credentials of the user account that connects to Azure Portal.
- Press "Y" to confirm deployment to API.
- Press "Y" to confirm deployment to Web.
- Successful deployment should look like this:
> ![image](https://user-images.githubusercontent.com/116639881/199503523-46d9b7f1-f201-41fc-90f4-a44a63a5a39c.png)`

## 8. Upload the file to Teams
 - Go to the below path to open "manifest.json" and update parameters mentioned in below point.
   - `<<Path of extracted project folder>>/Deployment/Teams/prod`
<img width="512" alt="image" src="https://user-images.githubusercontent.com/116639881/204505077-f756f597-a6fd-403b-a16d-0827c8654976.png">

 - Refer the following to update the parameters -
   - `name: {Company Name}` 
   - `websiteUrl: {Web App URL}`
   - `privacyUrl: {Web App URL}/privacy/`
   - `termsOfUseUrl: {Web App URL}/termsofuse`
   - `contentUrl: {Web App URL}`
   - `id: {App registration Client Id},`
   - `resource: {app registration Application ID URI e.g., api://client-app-uri}`

 - Select "color.png","manifest.json","outline.png" and send to "compressed folder" and rename the compressed folder to "Sustainability".
 > ![image](https://user-images.githubusercontent.com/116639881/199505629-d01b75f0-a9d4-47a2-b97d-9ba2b94036f4.png)
 - Go to [Microsoft Teams Admin Center](https://admin.teams.microsoft.com/policies/manage-apps)
 - Click on Manage Apps and then click on Upload new app button.
 > ![image](https://user-images.githubusercontent.com/116639881/199505768-57ec17c6-cfc4-43d9-9be9-0551d8d9cfbd.png)
 - Select the Manifest zip file and then upload the compressed folder “Sustainability.zip” created in above step.
 > ![image](https://user-images.githubusercontent.com/116639881/199505876-aca28dc0-9c67-42c7-b3c4-cc2fd846a0bb.png)

## 7. Include Web UI (client) URL in CORS Allowed Origins of Web API
 - Navigate to the App Service of the API in Azure Portal
 - Look for the CORS under API section
 - In the CORS page:
 > ![image](https://user-images.githubusercontent.com/116639881/199506064-693a2c7e-5655-4e2a-a200-018ac71e157e.png)
   - Check the "Enable Access-Control-Allow-Credentials".
   - Add the URL of the Web UI e.g., https://{Web App URL} in the Allowed Origins.
   - Click Save.

**Note** - If different versions of the same app needs to be installed in the same tenant, please update the GUID in manifest file and update the same in [Web Section](https://github.com/OfficeDev/microsoft-teams-apps-sustain/wiki/Deployment-guide#a-web).


































