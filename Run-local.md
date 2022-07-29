# Teams Sustain App

## Prerequisites

- Visual Studio 2022
- VS Code
- OpenSSL
- Node JS
- Teams Account with side-loading enabled, please see this [link](https://docs.microsoft.com/en-us/microsoftteams/platform/concepts/deploy-and-publish/apps-upload) more information about side-loading an application. 
- App Registration
- A developer tenant with O365 subscription and Teams side-loading app enabled

## To try this sample
### API
1. Checkout latest codes from the repository
2. Modify configuration files (if needed), below are the common configurations that needs changes:
- AzureAd
- BlobStorage
- PnPCore
- ConnectionStrings.Sustainability
3. Sign in to Azure CLI using PowerShell with the "az login" command
4. Run API

![image](https://user-images.githubusercontent.com/84971522/181466139-82086545-5484-4ac7-8fdd-2700e4cda1a4.png)



### React App
1. Download and Install OpenSSL
2. Run the following commands

`openssl req -x509 -sha256 -nodes -days 365 -newkey rsa:2048 -keyout TeamsAppDev.key -out TeamsAppDev.crt -subj "/CN=TeamsAppDev" -addext "subjectAltName = DNS:dev.teamsapps.local"`

3. Create ".certs" folder in webui project

4. Move certificates to that directory

5. Modify hosts files located at: "C:\Windows\System32\drivers\etc"
* Run notepad as administrator
* Navigate to the directory and open the hosts file
* Add needed items to hosts file
* Add "127.0.0.1    dev.teamsapps.local" to hosts file

6. Import certificates to "ctrmgr"
* Type certmgr on cmd
* Go to Trusted Root Certification Authorities/Certificates
* Right to Certificates folder, select all tasks -> import

7. navigate to WebUI project
* npm install
* npm start

8. navigate to manifest on "dev-dturley" folder and edit manifest.json
* Change client Id
* Add :3000 to resource
* Drag manifest.json to zip file

9. Sideload to teams
* Upload custom app and select the latest zip file
* Go to .../About/Developer Preview

10. Switch to developer view (Optional)
* On the top right corner of Teams App.
* Navigate to About > Developer View

![image](https://user-images.githubusercontent.com/84971522/181492371-a7b394c1-54e6-422e-9ddc-d544b376194e.png)

* After switching to Developer View, right click to Teams App Icon and open dev tools

![image](https://user-images.githubusercontent.com/84971522/181492733-33f50980-b7df-4f78-9014-48fccd85f968.png)

## Further reading

- [Create Personal Tab App](https://docs.microsoft.com/en-us/microsoftteams/platform/tabs/how-to/create-personal-tab?pivots=node-java-script)

