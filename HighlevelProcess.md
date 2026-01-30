
## What Does It Mean That PowerSTIG Is Updated Quarterly?

**PowerSTIG** is updated on a **quarterly cadence**, but what does that actually mean?

PowerSTIG automates the application of security settings defined in **DISA Security Technical Implementation Guides (STIGs)** for a set of supported technologies. DISA publishes updates to these STIGs periodically—often on a quarterly cycle—and PowerSTIG follows that cadence to ensure its automation reflects the **latest approved guidance**.

A quarterly PowerSTIG update may include:
- New or updated STIG rule data
- Support for new STIG versions
- Corrections or refinements to existing rule implementations
- Updates to composite resources to align with revised STIG guidance

Because PowerSTIG is **data‑driven**, these updates are primarily delivered as changes to the processed STIG data that PowerSTIG uses to generate DSC resources at compile time.

---

## Supported Products

PowerSTIG supports automating DISA STIG security baselines for the following products and technologies:


- [Adobe](adobe)
- [Chrome](chrome)
- [DotnetFramework](dotnetFramework)
- [Edge](edge)
- [Firefox](firefox)
- [IisServer](iisServer)
- [IisSite](iisSite)
- [InternetExplorer](internetExplorer)
- [McAfee](mcAfee)
- [Office](office)
- [OracleJRE](oracleJRE)
- [RHEL](rhel)
- [SqlServer](sqlserver)
- [Ubuntu](ubuntu)
- [Vsphere](vsphere)
- [WindowsClient](windowsClient)
- [WindowsDefender](windowsDefender)
- [WindowsDnsServer](windowsdnsserver)
- [WindowsFirewall](windowsfirewall)
- [WindowsServer](windowsserver)


Each supported product is implemented as a **PowerShell DSC composite resource**, allowing you to apply the corresponding STIG baseline by referencing that resource in your configuration.

---

## Why This Matters

By aligning PowerSTIG releases with DISA’s update cadence, you can:
- Lock configurations to a specific, audit‑approved STIG version
- Predict when new or updated baselines will become available
- Upgrade your automation in a controlled and repeatable way
- Maintain compliance without rewriting DSC configurations

In short, **quarterly updates ensure PowerSTIG remains current with DISA guidance while preserving stability and reproducibility for automation**.

## Process:
To update the processed directory's data.  This is something the PowerStig team does prior to each release.  We take the DISA document, run it through the PowerStig conversion process and place the converted data into the processed folder for PowerStig resources to consme.
### Conversion Process
this is just for your awareness, you do not have to do this to secure your devices.

- Download STIG document from https://www.cyber.mil/stigs/downloads that correspond to products we support.  As an example, DISA recently updated the Windows 11 Client STIG to version 2.6.  
- Unzip the downloaded file
- located the xccdf xml file within the zip, with the instructions on how to secure this particular product.  In this case, windows 11 version 2.6 the file is named U_MS_Windows_11_STIG_V2R6_Manual-xccdf.xml.  This is the file that contains tens to hundreds of security settings that need to be applied to your machines, depending on the product.
- Extract the xccdf file and run the conversion below - example conversion script for the Windows 11 v2.6 xccdf file just downloaded
```powershell
# Path to the PowerStig convert module.  This is the default location after installing via Install-Module
$path = "C:\Program Files\WindowsPowerShell\Modules\PowerSTIG\4.28.0\PowerStig.Convert.psm1"

# Path to the XCCDF file.  This is a file that DISA authored that contains the rules for securing a particualr product.
# We've downloaded the Windows 11 v2.6 STIG zip from disa, extracted the xccdf and placed it on the filesystem 
$disaDoc = "C:\Class\DSC\U_MS_Windows_11_STIG_V2R6_Manual-xccdf.xml"

# Destination (folder) for the output files
$dest = "C:\Class\DSC"

# Import the module with the convert cmdlet into this session
$mod = Import-Module $path -PassThru -Force

#optionally get a list of commands contained within the module imported above
#$mod.ExportedCommands

# This call passes in the DISA authored document and exports a PowerStig DSC resource ready xml document.  The call below adds the options -CreateOrgSettingsFile
ConvertTo-PowerStigXml -Path $disaDoc -Destination $dest -CreateOrgSettingsFile
```




