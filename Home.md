
# What is PowerStig?

**PowerSTIG** is a PowerShell module, updated on a quarterly cadence and published to the PowerShell Gallery, that provides a collection of **PowerShell DSC (v2) composite resources** for applying **DISA STIG security baselines**.

As a consumer of PowerSTIG, you only need to understand how to **use these composite DSC resources** within your configuration files to enforce the desired security settings. PowerSTIG abstracts the complexity of individual STIG rules, allowing you to apply comprehensive security baselines declaratively and consistently.

For readers who are interested in how PowerSTIG works under the hood, the **implementation and structure of PowerShell DSC composite resources** are covered in this text.



For more information:
- [What is a PowerShell Module](https://learn.microsoft.com/en-us/powershell/scripting/developer/module/understanding-a-windows-powershell-module?view=powershell-7.5).
- [What is a PowerShell DSC Resource (v2)](https://learn.microsoft.com/en-us/powershell/dsc/concepts/resources/overview?view=dsc-3.0).
- [What is a Composite Resource](https://learn.microsoft.com/en-us/powershell/dsc/resources/authoringresourcecomposite?view=dsc-1.1).

## How to use PowerStig?


1. **Install PowerStig** - PowerStig is a PowerShell module hosted on [PowershellGallery.com](https://www.powershellgallery.com).  You can install the PowerStig module with an internet connected Windows machine and following the steps below.
   <ol type="a">
     <li>Open PowerShell ISE or a PowerShell cmd prompt as an administrator (PowerShell v5)</li>
     <li>In the script pane (top) in the ISE, or the cmd prompt, type "Install-Module -Name PowerStig" and run the script (F5).  This will install the PowerStig module in the default location.
    <ol type="a">
      <li><img src="images/InstallPowerStigISE.png" alt="Install PowerStig" /></li>
    </ol>
     </li>
    <li>You may receive a warning about installing from an untrusted repository (PowerShellGallery.com).  Select Yes to continue.
    <ol type="a">
      <li><img src="images/UntrustedRepo.png" alt="Untrusted Repo" /></li>
    </ol>
     </li>
     <li>Testing the install
    <ol type="a">
      <li>Using the PowerShell ISE or a PowerShell command prompt as administrator, type "Get-DscResource -Module PowerStig".  Run the command.  The output is a list DSC Resources included in that module, which equates to the actual products PowerStig supports.  T </li>
      <li><img src="images/Get-DscResource.png" alt="Get-DscResource" /></li>
    </ol>
  </li>
   
   </ol>

   
2. Build the project
   <ol type="a">
     <li>Restore packages</li>
     <li>Compile solution</li>
     <li>Review build output</li>
   </ol>


## PowerSTIG DSC Composite Resources

Each supported **product** in PowerSTIG is implemented as its own **DSC composite resource**.  
For example, because PowerSTIG supports the **Windows 11 Client STIG** (created by DISA), the PowerSTIG module includes a corresponding **`WindowsClient`** composite resource.

When you create DSC configuration files for your devices, you reference these composite resources to apply the associated security settings. Each composite resource internally references **compiled STIG data** stored in PowerSTIG’s *processed* data directory.  This is the data that is updated quarterly.

As a result, this simple DSC configuration: 
```powershell
Configuration PowerStig
{
    Import-DscResource -ModuleName PowerStig -ModuleVersion 4.28.0

        WindowsClient 11-Baseline
        {
            StigVersion = "2.5"
            OsVersion = "11"
        }
}
. PowerStig -OutputPath "c:\class\mof"
```

Produces a **MOF file** (the line . PowerStig -OutputPath "c:\class\mof" runs the configuration and produces a .mof file in the OutputPath.  The .mof file is the file that can be applied to target devices to enforce **hundreds of security settings** defined by the **DISA STIG**.
A typical configuration file can contain hundreds of settings, from Files must exist/not exist, to registry settings, to adding Windows features, and so on.  
The generated MOF file is **human‑readable**, allowing you to open it with a text editor (such as Notepad) to inspect exactly which settings will be applied **before enforcement**.
There is a .Net utility (Mof Inspector)for viewing the contents of the .mof files created by PowerStig.  The x64 executable is located [here on github.com]https://github.com/MrasmussenGit/MofInspector/releases/download/v-1.0.0.9/MofInspector.zip  


### Version Alignment Requirements

The PowerSTIG module version referenced by `-ModuleVersion` (for example, **PowerSTIG 4.28.0**) **must be installed** on the machine running the configuration. If that version is not present, either install it or update the configuration to reference the version currently installed on your system.


```powershell
Import-DscResource -ModuleName PowerSTIG -ModuleVersion 4.28.0
```

## Selecting the Correct `StigVersion`

The `StigVersion` specified for the **`WindowsClient`** DSC resource must correspond to a **STIG version that exists within the installed PowerSTIG module**.

For example, in **PowerSTIG version 4.28.0**, the latest supported **Windows 11 Client STIG** version is **2.5**. This can be verified by inspecting the *Processed* STIG data directory:

```text
C:\Program Files\WindowsPowerShell\Modules\PowerSTIG\4.28.0\StigData\Processed\
```

PowerStig version 4.28.0 also contains WindowsClient 11 v2.4, as you can see if you navigate to the Processed directory, but in most cases you want to use the latest (highest version), of a particular STIG


---

## How Composite Resources Are Used

Each composite resource included with PowerSTIG—such as **`WindowsClient`** or **`DotNetFramework`**—exposes a **small, focused set of properties** that you populate in your configuration file.

For example, the `WindowsClient` composite resource requires the `OSVersion` property. Once you include the resource and supply the required properties, you invoke the configuration **just like a PowerShell function**.  You do have to have the proper values populated.  You can query a machine with PowerStig installed for a set of values
```powershell
Import-Module PowerStig
Get-Stig -ListAvailable
```
Here are the values for WindowsClient (just grabbing Windows 11 here, not Windows 10)
```powershell
Technology        : WindowsClient
TechnologyVersion : 11
TechnologyRole    : 
Version           : 2.4
RuleList          : {}

Technology        : WindowsClient
TechnologyVersion : 11
TechnologyRole    : 
Version           : 2.5
RuleList          : {}
```

When the configuration is invoked:

1. PowerShell **compiles** the configuration.
2. A **MOF file** is generated:
   - `localhost.mof` if no `Node {}` block is specified
   - Or `<NodeName>.mof` if a `Node {}` block is present
3. The MOF file contains **all DSC resources generated from the processed STIG data** for the selected composite resource.

---

## Example Configuration
```powershell
Configuration PowerStig
{
    Import-DscResource -ModuleName PowerStig -ModuleVersion 4.27.0
    Import-DscResource -ModuleName PSDscResources -ModuleVersion 2.12.0.0

    Node localhost
    {
        WindowsClient 11-Baseline
        {
            StigVersion = "2.4"
            OsVersion = "11"
        }
    }
}

. PowerStig -OutputPath "c:\someFolder"
```



## Processed STIG Data and MOF Generation

The PowerSTIG module ships with pre‑processed STIG data in XML format, one compiled xml file for each PowerStig DSC Resource and version. For example, with PowerSTIG version **4.28.0**, the Windows 11 Client STIG (v2.5) data is located at:

```text
C:\Program Files\WindowsPowerShell\Modules\PowerSTIG\4.28.0\StigData\Processed\WindowsClient-11-2.5.xml
```
Below is an example of a **single rule** from the processed STIG XML file.

Notice the attribute **`dscresource="RegistryPolicyFile"`** on the `<Rule>` element.  
This attribute indicates **which DSC resource implementation** PowerSTIG will ultimately use to enforce the setting when the configuration is compiled into a MOF file and applied by DSC.

In this case, the rule is implemented using a **registry-based DSC resource**, meaning the enforcement of this STIG requirement is accomplished by configuring a specific registry value on the target system.


```xml
<Rule id="V-253358" severity="medium" conversionstatus="pass" title="SRG-OS-000095-GPOS-00049" dscresource="RegistryPolicyFile">
  <Description>
    <VulnDiscussion>
      When the WDigest Authentication protocol is enabled, plain text passwords are stored in the
      Local Security Authority Subsystem Service (LSASS) exposing them to theft. WDigest is disabled
      by default in Windows 11. This setting ensures this is enforced.
    </VulnDiscussion>
    <FalsePositives></FalsePositives>
    <FalseNegatives></FalseNegatives>
    <Documentable>false</Documentable>
    <Mitigations></Mitigations>
    <SeverityOverrideGuidance></SeverityOverrideGuidance>
    <PotentialImpacts></PotentialImpacts>
    <ThirdPartyTools></ThirdPartyTools>
    <MitigationControl></MitigationControl>
    <Responsibility></Responsibility>
    <IAControls></IAControls>
  </Description>
  <DuplicateOf/>
  <Ensure>Present</Ensure>
  <IsNullOrEmpty>False</IsNullOrEmpty>
  <Key>HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\SecurityProviders\Wdigest</Key>
  <LegacyId></LegacyId>
  <OrganizationValueRequired>False</OrganizationValueRequired>
  <OrganizationValueTestString/>
  <RawString>
    If the following registry value does not exist or is not configured as specified, this is a finding:
    Registry Hive: HKEY_LOCAL_MACHINE
    Registry Path: \SYSTEM\CurrentControlSet\Control\SecurityProviders\Wdigest\
    Value Name: UseLogonCredential
    Type: REG_DWORD
    Value: 0x00000000 (0)
  </RawString>
  <ValueData>0</ValueData>
  <ValueName>UseLogonCredential</ValueName>
  <ValueType>Dword</ValueType>
</Rule>
```
The above is one rule (surrounded by the <Rule></Rule> block).    As an example, the WindowsClient PowerStig DSC resource contains


For a full list of supported products see [Supported STIGs](SupportedStigs)

## Windows 11 with DotNet Configuration Example
```powershell
Configuration PowerStig
{
    Import-DscResource -ModuleName PowerStig -ModuleVersion 4.27.0
    Import-DscResource -ModuleName PSDscResources -ModuleVersion 2.12.0.0

    Node localhost
    {
        WindowsClient 11-Baseline
        {
            StigVersion = "2.4"
            OsVersion = "11"
            SkipRule = 'V-253261', 'V-253445'
        }

        DotNetFramework 4-Baseline
        {
            StigVersion = "2.7"
            FrameworkVersion = "4"
        }
    }
}

. PowerStig -OutputPath "c:\someFolder"
```
The above configuration (when run) will output a file named localhost.mof (localhost is from the Node localhost).  This mof will contain hundreds of security settings for a Windows 11 client with dotnet

