
# What is PowerStig?

**PowerSTIG** is a PowerShell module updated quarterly and hosted on PowerShellGallery.com, that provides a collection of PowerShell DSC (v2) composite resources used to apply DISA STIG security baselines.
<br>For more information, see:<br>
[what is a PowerShell Module](WhatIsAPowerShellModule.md).<br>
[what is a composite resource](WhatIsACompositeResource.md).<br>

Each supported “product” is implemented as its own DSC composite resource. For example, since PowerSTIG supports the Windows 11 Client STIG, the PowerSTIG module includes a corresponding Windows 11 Client composite resource.

When you create DSC configuration files for your devices, you reference these composite resources to apply the associated security settings.  The composite resources reference compiled data located in PowerStig's processed directory.  This means that by just referencing the Windows 11 Client Partial Configuration, you can set hundreds of security settings with little code.

For a full list of supported products see [Supported STIGs](SupportedStigs.md)

## Windows 11 with DotNet configuration example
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

It's common to have the configuration definted, as you see above, and also have a call to the configuration in the same file.  When you run the configuration, the line . PowerStig -OutputPath "c:\someFolder" actually calls the configuration itself, which then creates the MOF file in the location specified. Since we have a node name in our configuration file, the output file is named localhost.mof.  Opening the MOF file with a text editor you will see all of the rules configured.  In the case above, with just two products, we have a MOF file that contains 245 rules that will be applied to any system that applies the configuration.



  A PowerShell DSC composite resource is a resource that uses other PowerShell DSC resources.  A composite resource is not a new resource (get/set/test) but rather a wrapper of sorts for actual DSC resources.

For example, if I have a configuration that requires a registry setting and a file, every one of my configurations would be similar to:
```powershell
Configuration MyConfig
{
    Registry regSection
    {
        xx = xx
    }

    File fileSection
    {
        yy = yy
    }
}
```

PowerStig is a utility used to generate MOF files that state how a device should be configured.  To create a MOF file, you first create a configuration file, which declares the configuration of the device.  For example, what registry values should be set, what ACLs are set, etc.

Once this configuration file is written, you generate a MOF file from the configuration file.  The MOF file is what actually is applied to the device to configure it.

Getting Started

1. You need to have PowerShell 5.1 installed, PowerStig doesn't support PowerShell 7. 
<img src="images/PowerShellVersion.png" alt="Overview diagram" width="400">

2. The PowerShell 5.x installation comes with PowerShell DSC (Desired State Configuration).  You can see this by 