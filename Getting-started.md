Welcome to the IntuneAssignments wiki!

# Prerequisites
![](https://img.shields.io/badge/START%20HERE-red)


There are some requirements and prerequisites you will need to take care of before using the application. 

Please read through this section carefully.

## Azure tenant

You will need access to an Azure tenant.



## App registration


You will need to create an App Registration in your Azure tenant. 

This application will be granted the necessary permissions to complete the deployments in Microsoft Intune.

The application should look something like this:

- Name - Intune Bulk Assignments (or whatever you want)
- Supported account types - Accounts in this organization only
- Return URL - Mobile and desktop clients - use the default provided in the GUI
    - https://login.microsoftonline.com/common/oauth2/nativeclient
    - msal<YOUR TENANT ID>://auth
    - https://login.live.com/oauth20_desktop.srf




## API Permissions

The app registration requires the following permissions as type _Delegated_ (Not _Application_).

- DeviceManagementApps.ReadWrite.All
- DeviceManagementConfiguration.ReadWrite.All
- DeviceManagementManagedDevices.ReadWrite.All
- DeviceManagementServiceConfig.ReadWrite.All

These permissions are needed to both read and write in the Intune environment.


## Authentication

### Client secret 

_22/01/2024 - This method is no longer supported in the newest version (0.2.0) of the app. Please transition to using user based authentication_



### User based authentication

- Authenticate in the app with your Entra admin account. You will need to supply the tenant and application ID.


## .NET Desktop runtime

You will need to install the newest version of .NET Desktop runtime 8 on your device. 

This can be downloaded here:

https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.24-windows-x64-installer?cid=getdotnetcore

The installer provided with each release will automatically install this for you. If you prefer to clone the repo and run the application that way you must install the runtime on your own.







## Completed features

![](https://img.shields.io/badge/Completed-Stuff-green)

- All Users and All Devices for application deployment
- All Users and All Devices for policy deployment
- Update Description property for applications
- Update Description property for compliance policies
- View and delete assignments for applications
- 


