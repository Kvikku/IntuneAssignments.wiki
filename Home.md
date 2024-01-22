Welcome to the IntuneAssignments wiki!

# Prerequisites
![](https://img.shields.io/badge/START%20HERE-red)


There are some requirements and prerequisites you will need to take care of before using the application. 

Please read through this section carefully.

## 1 - Azure tenant

You will need access to an Azure tenant.



## 2 - App registration


You will need to create an App Registration in your Azure tenant. 

This application will be granted the necessary permissions to complete the deployments in Microsoft Intune.

Authentication is handled through the use of Client ID and Client Secret (Other authentication methods will be implemented in the future).

The application should look something like this:

- Name - Intune Bulk Assignments (or whatever you want)
- Supported account types - Accounts in this organization only
- Return URL - Mobile and desktop clients - use the default provided in the GUI
    - https://login.microsoftonline.com/common/oauth2/nativeclient
    - msal<YOUR TENANT ID>://auth
    - https://login.live.com/oauth20_desktop.srf




## 3 - API Permissions

The app registration requires the following permissions as type Application (not Delegated).

- DeviceManagementApps.ReadWrite.All
- DeviceManagementConfiguration.ReadWrite.All
- DeviceManagementManagedDevices.ReadWrite.All
- DeviceManagementServiceConfig.ReadWrite.All

These permissions are needed to both read and write in the Intune environment.
