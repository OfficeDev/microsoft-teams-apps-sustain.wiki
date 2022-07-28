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

# Manual Deployment

## 1. Deploy to your Azure subscription

Please follow below steps to deploy app template:
- Download the whole solution folder from GitHub.
- Unzip the files to a folder.
- Open the solution file using Visual Studio 2022.
- Navigate to Deployment/Azure folder on solution explorer.
- Right click on ARM Template Project and click deploy.
  - ![image](https://user-images.githubusercontent.com/84971522/181494986-b1392337-60e7-4b98-b33d-006fb058dc3d.png)
- Select the proper Subscription & Resource Group.
  - ![image](https://user-images.githubusercontent.com/84971522/181495441-c3180ab1-36ce-459d-acec-8e770c164920.png)
- Click on "Edit Parameters" and Edit the parameter files as needed.
  - ![image](https://user-images.githubusercontent.com/84971522/181495626-9e88fe4b-9e08-4c61-a505-a580bfbfda79.png)

**_Note: This should spin-up all the resources needed for the App._**
- ![image](https://user-images.githubusercontent.com/84971522/181495805-1488aa6d-463b-4e21-ac27-7b63ae15d6f2.png)

---
## 2. Deploy the API
- Modify the AppSettings.json files as needed. 
  - ![image](https://user-images.githubusercontent.com/84971522/181497159-8bbc3511-b184-48c5-821e-da2db699830d.png)
  - All the values inside { } (braces) needs to be changed based on the Azure Resources that was deployed.
- Right click on the WebAPI project and click "Publish" button.
  - ![image](https://user-images.githubusercontent.com/84971522/181497430-e0a17691-de68-4407-80cf-ebea7d937c67.png)
  - Configure Target as Azure.
    - ![image](https://user-images.githubusercontent.com/84971522/181497560-50e640e0-e9d0-42ee-92fb-bd0facbe69a2.png)
  - Select Specific Target as Azure App Service (Windows)
    - ![image](https://user-images.githubusercontent.com/84971522/181497635-8827a3de-842c-4572-8a19-1bf3ed140dce.png)
  - Look for the proper App Service resource for the API
    - ![image](https://user-images.githubusercontent.com/84971522/181497748-272b7b4e-bde9-4779-ac48-2e6f6e89c6bf.png)
  - Skip the step for API Management 
    - ![image](https://user-images.githubusercontent.com/84971522/181497831-5d6e090f-6ede-4a9c-a831-d974170fd9a7.png)
  - Click on Finish

_**Note: A publish profile will be created upon following these steps.**_
- ![image](https://user-images.githubusercontent.com/84971522/181497994-1db19b44-52bb-476d-9152-385f83c691c8.png)

---
## 3. Deploy the React App

- Open Visual Studio Code
- Navigate to the WebUI Project
  - ![image](https://user-images.githubusercontent.com/84971522/181498272-90709a82-ef80-440e-8dc3-295c7fd590ee.png)
- Run `npm install` on the terminal of Visual Studio Code
  - ![image](https://user-images.githubusercontent.com/84971522/181498408-be81a95e-6cba-484d-aec5-909b841c0e78.png)
- Run `npm run build`
  - ![image](https://user-images.githubusercontent.com/84971522/181498526-b216530c-ab63-4dda-93a4-c3c62f977314.png)
- Navigate to Azure Tools on VS Code, when logged in as a User, you should be able to navigate to the App Service where the UI will be installed.
  - ![image](https://user-images.githubusercontent.com/84971522/181498847-9b1d4be7-ede5-4cb2-80e8-2cf34c6f7457.png)
- Right click on the App Service for UI, click "Deploy to Web App.."
  - ![image](https://user-images.githubusercontent.com/84971522/181499036-9c2bcc66-a2ea-47c3-a28e-0f92232d48c5.png)

---

## 4. Upload the file to Teams

- Go to 

