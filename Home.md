# What Is PowerSTIG?

**PowerSTIG** is a PowerShell module published to the PowerShell Gallery and updated on a quarterly cadence. It provides a collection of **PowerShell DSC (v2) composite resources** for applying **DISA STIG security baselines**.

As a PowerSTIG consumer, your primary task is to use these composite resources in your PowerShell DSC configuration files. You do not need to manage individual STIG rules directly—PowerSTIG abstracts that complexity so you can apply security baselines declaratively and consistently.

If you want to go deeper, here are links to explain the implementation and structure of the composite resources that PowerSTIG uses under the hood.

For more information:
- [What is a PowerShell Module](https://learn.microsoft.com/en-us/powershell/scripting/developer/module/understanding-a-windows-powershell-module?view=powershell-7.5).
- [What is a PowerShell DSC Resource (v2)](https://learn.microsoft.com/en-us/powershell/dsc/concepts/resources/overview?view=dsc-3.0).
- [What is a Composite Resource](https://learn.microsoft.com/en-us/powershell/dsc/resources/authoringresourcecomposite?view=dsc-1.1).

## How to Install PowerSTIG

PowerSTIG is published on [PowerShell Gallery](https://www.powershellgallery.com). To install it on an internet-connected Windows machine:

1. Open PowerShell ISE or a PowerShell command prompt **as Administrator** (PowerShell v5).
2. Run the install command:

    ```powershell
    Install-Module -Name PowerStig
    ```

3. If prompted about an untrusted repository, select **Yes** to continue.
4. Confirm the module was installed under:

    ```text
    C:\Program Files\WindowsPowerShell\Modules\PowerSTIG
    ```

5. Validate the installation by running:

    ```powershell
    Get-DscResource -Module PowerStig
    ```

    This command lists the DSC resources included in the module (the products PowerSTIG supports).
    - Once PowerSTIG is installed, you can compile PowerShell DSC configurations referencing PowerSTIG DSC resources (Windows 11, MS Edge, etc.) on **The machine that has PowerSTIG installed**.  PowerSTIG must be installed to compile configurations (create MOF files).

Install command example:
<img src="images/InstallPowerStigISE.png" alt="Install PowerStig" />

Untrusted repository prompt:
<img src="images/UntrustedRepo.png" alt="Untrusted Repo" />

Installed module location example:
<img src="images/ModuleLocation.png" alt="Module Location" />

Validation command output example:
<img src="images/Get-DscResource.png" alt="Get-DscResource" />

## PowerSTIG DSC Composite Resources

Each supported **product** in PowerSTIG is represented by its own **DSC composite resource**.
For example, because PowerSTIG supports the **Windows 11 Client STIG** (published by DISA), the PowerSTIG module includes a corresponding **`WindowsClient`** composite resource.

When you author a DSC configuration, you reference these composite resources directly. Internally, each resource uses **compiled STIG data** from PowerSTIG’s *processed* data directory, updated on a quarterly cadence.

In practice, a simple configuration looks like this:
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

This generates a **MOF file**. The line `. PowerStig -OutputPath "c:\class\mof"` compiles the configuration and writes the `.mof` file to the specified output path.

That MOF can then be applied to target devices to enforce **hundreds of security settings** defined by the **DISA STIG (Windows 11 Client)**. Typical settings include file state, registry configuration, and Windows feature configuration.

You can then add additional DSC Resources such as Adobe, Edge, etc into a single configuration.

The MOF is **human-readable**, so you can review it in a text editor (for example, Notepad) before enforcement.

There is also a .NET UI utility for viewing MOF files created with PowerSTIG.

- GitHub Page: [Mof Inspector](https://github.com/MrasmussenGit/PowerStigConverterUI)
- Download: [Mof Inspector x64](https://github.com/MrasmussenGit/PowerStigConverterUI/releases/download/NewRelease/PowerStigConverterUIx64.exe.zip)

The executable is not code signed, so it will carry the Mark of the Web. This is a Windows security feature that flags files downloaded from the internet, and you may see a warning when launching the executable.

If you want to avoid this warning, compile and publish the solution yourself.

You can view DISA STIGs, for example the Microsoft Windows 11 STIG (v2.6 as of this writing) at the location below. 
- [DISA STIG Library](https://www.cyber.mil/stigs/downloads)


### Version Alignment Requirements

The PowerSTIG module version referenced by `-ModuleVersion` (for example, **PowerSTIG 4.28.0**) **must be installed** on the machine running the configuration. If that version is not present, either install it or update the configuration to reference the version currently installed on your system.

```powershell
Import-DscResource -ModuleName PowerSTIG -ModuleVersion 4.28.0
```

## Selecting the Correct `StigVersion`

The `StigVersion` you specify for the **`WindowsClient`** DSC resource must match a **STIG version available in the installed PowerSTIG module**.

For example, in **PowerSTIG version 4.28.0**, the latest supported **Windows 11 Client STIG** version is **2.5**. You can verify this by inspecting the *Processed* STIG data directory:

```text
C:\Program Files\WindowsPowerShell\Modules\PowerSTIG\4.28.0\StigData\Processed\
```

PowerSTIG version 4.28.0 also contains WindowsClient 11 v2.4. In most cases, you should use the latest (highest) available version for a given STIG.

---

## How Composite Resources Are Used

Each composite resource included with PowerSTIG—such as **`WindowsClient`** or **`DotNetFramework`**—exposes a **small, focused set of properties** that you populate in your configuration file.

For example, the `WindowsClient` composite resource requires the `OSVersion` property. After you include the resource and provide the required properties, you invoke the configuration **just like a PowerShell function**.

To discover valid values, query a machine with PowerSTIG installed:
```powershell
Import-Module PowerStig
Get-Stig -ListAvailable
```
Example output for WindowsClient (Windows 11 shown):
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

When the configuration runs:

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
Two additional items in the example are `PSDscResources` and the `Node {}` block.

- `PSDscResources` - A Microsoft-supported PowerShell module that provides standard DSC resources. Importing it is optional and only needed when your configuration uses resources from that module.
- `Node {}` block - Defines the target node for compilation. This is usually `localhost`, but it can also be a remote computer name. The generated MOF file is named after the node (for example, `localhost.mof` or `<NodeName>.mof`). Using a node name other than `localhost` is a common way to prepare configurations for remote devices.
## Processed STIG Data and MOF Generation

The PowerSTIG module ships with pre‑processed STIG data in XML format, one compiled xml file for each PowerSTIG DSC Resource and version. For example, with PowerSTIG version **4.28.0**, the Windows 11 Client STIG (v2.5) data is located at:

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
The example above shows one rule (the full `<Rule>...</Rule>` block) from the processed XML.

Current process:
- DISA releases updated versions of the STIGs we support.
- We convert the XCCDF source into PowerShell DSC-friendly XML.
- We add the converted `.xml` file to the `Processed` folder, where it is referenced during MOF compilation.

For a full list of supported products see [Supported STIGs](SupportedStigs)

## Windows 11 with .NET Configuration Example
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
When run, the configuration above outputs `localhost.mof` (from `Node localhost`). This MOF contains hundreds of security settings for a Windows 11 client with .NET.
        {

