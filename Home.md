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

You will need to install .NET Desktop runtime 6.0 on your device. 

This can be downloaded here:

https://dotnet.microsoft.com/en-us/download/dotnet/thank-you/runtime-desktop-6.0.24-windows-x64-installer?cid=getdotnetcore







# Planned features

## Functionality
![](https://img.shields.io/badge/Upcoming-Stuff-orange)


- Assignment options
    - Filters
    - End user notifications
    - Deadline
    - Availability
- Bulk delete
    - Assignments
    - Policies
    - Applications
- View and delete assignments for policies
- Conditional Access
- Windows Autopilot
  
  

- Applications
    - Hide managed store apps from view (description property of store apps for iOS and Android are read only)

## Security related

- Authentication with work account login
- Logging to log file
- Verify API permissions when authenticating





## Completed features

![](https://img.shields.io/badge/Completed-Stuff-green)

- All Users and All Devices for application deployment
- All Users and All Devices for policy deployment
- Update Description property for applications
- Update Description property for compliance policies
- View and delete assignments for applications
- 

## Community feature requests

If you have other feature request, please post or comment in the discussion tab, and explain to the best of your abilities the desired feature. I appreciate a challenge!

# Acknowledgments
![](https://img.shields.io/badge/Thanks-green)
- ChatGPT and Copilot Chat
- Reddit
- Stack overflow


# About the author

I am a system administrator working primarly with Microsoft 365 services, such as Microsoft Intune and Microsoft 365 Defender. I have a bachelor's degree within system and network administration, and several infrastructure related IT certifications.

When it comes to the art of software development I am entirely self taught with no formal education. As such, the experienced developers among you will probably discover ineffecient, subpar and non optimized code. If that is the case, feel free to provide constructive criticism and feedback. I am always interested in learning more!
