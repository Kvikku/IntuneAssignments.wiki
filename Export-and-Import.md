_Work in progress_

# Introduction

Functionality is being worked on that allows you to copy content from tenant A to tenant B (source to destination). This will help streamline the setup process of a new tenant.

# Pre reqs

You will need to create an app registration in both tenants. In the source tenant you will need read rights, and in the destination tenant you will need read and write.

[Please see the pre reqs section for details ](https://github.com/Kvikku/IntuneAssignments/wiki/Getting-started#prerequisites).

# Content that can be migrated

Currently the following content can be migrated automatically:


* Settings catalog
* Device config
* Compliance policy
* Autopilot
* Powershell scripts
* Remediation scripts
* macOS shell scripts
* Feature Update ( [Requires Windows licensing in the tenant](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-10-expedite-updates#prerequisites) )
* Quality Update ( [Requires Windows licensing in the ](https://learn.microsoft.com/en-us/intune/intune-service/protect/windows-10-expedite-updates#prerequisites) )
* Windows Update Rings
* Apple BYOD profiles
* Filters
* Groups


# Known bugs and limitations

Below is a list of known bugs and limitations. These will be fixed in a coming patch (Soon TM).

* **Device compliance policies**

Scheduled actions for non compliance aren't being properly migrated. Will
