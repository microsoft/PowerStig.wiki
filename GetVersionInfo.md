# Working With Version in PowerStig

There are two versions you typically need to track: 
- The installed PowerSTIG module version 
- The DSC resource STIG version you are targeting


PowerSTIG includes multiple STIG versions for each supported DSC resource. For example, for Windows 11 you may see two versions of the STIG. By default, these processed resource files are located under `C:\Program Files\WindowsPowerShell\Modules\PowerSTIG\4.29.0\StigData\Processed`. In that directory, each supported product appears with its available STIG versions. In this example, Windows 11 includes v2.5 and v2.6.
<img src="images/DSCResourceVersion.png" alt="PowerStig DSC Resource Versions" />

This means that when you use that particular DSC resource in a configuraiton file, you can and should reference it's version.  Windows 11 example for PowerStig version 4.29.0

```powershell
Configuration Windows11
{
    Import-DscResource -ModuleName PowerStig -ModuleVersion 4.29.0

        WindowsClient Win11-Baseline
        {
            StigVersion = "2.5"
            OsVersion = "11"
        }
}
. Windows11 -OutputPath "c:\temp"
```

We are using version 4.29.0 of the PowerStig module and creating a configuration targeting version 2.5 of the DISA STIG for Windows 11.

How can we determine the version of PowerStig?

Run:
```powershell
Get-Module -Name PowerSTIG -ListAvailable
```

Output:
<img src="images/GetPowerStigVersion.png" alt="PowerStig DSC Resource Versions" />

PowerStig can have multiple versions side-by-side on a machine, so you may see more than one version listed in your output.

## Working with PowerStig versions from PowerShell ##

You can use cmdlets to interrogate the versions of PowerStig and the versions of DSC Resources (apps) supported by PowerStig.

Step 1 is to get the exact list of names for the DSC reources included with PowerSTIG
Run:
```powershell
Get-DscResource -Module PowerStig
```
Example Output:
<img src="images/GetPowerStigResources.png" alt="PowerStig DSC Resource Names" />

The above lists the NAMES of the DSC resources we can use to configure our endpoints.  To get the versions of each individual DSC resource, we can use a cmdlet that PowerStig exposes.  The below lists the Windows Client STIGs.
Run:
```powershell
Import-Module -Name PowerStig
Get-Stig -Technology WindowsClient
```
Output:
<img src="images/GetDSCResourceVersion.png" alt="PowerStig DSC Resource Versions" />

You can see above that we have STIGs for Windows 10 and 11.  The versions are also listed. 

Example configuration targeting the latest STIG version for Windows 10

```powershell
Configuration Windows11
{
    Import-DscResource -ModuleName PowerStig -ModuleVersion 4.29.0

        WindowsClient Win11Baseline
        {
            StigVersion = "2.5"
            OsVersion = "11"
        }
}
. Windows11 -OutputPath "c:\temp"
```
Configuration syntax reference:
- `Configuration` - Required PowerShell keyword.
- `Windows11` - Arbitrary configuration name. You invoke this name like a function to compile the MOF.
- `WindowsClient` - The PowerSTIG DSC resource name used in this example. You can include multiple DSC resources in one configuration (for example, Windows 11, Adobe Reader, and Edge). When a resource is included, all rules in the selected STIG version are processed.
- `Win11Baseline` - Arbitrary instance name for the `WindowsClient` resource block.
- `StigVersion` - The version of the WindowsClient STIG data located in PowerSTIG's processed directory. This version aligns with DISA releases; in this example, the configuration targets Windows 11 STIG v2.5.
- `OSVersion` - One of the properties of the WindowsClient DSC resource.
