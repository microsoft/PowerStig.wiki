# Adobe

A composite DSC resource to manage Adobe STIG settings

## Requirements
An Adobe product installed.  

## Syntax
```powershell
Adobe [String] #ResourceName
{
    [DependsOn               = [String[]]]
    [PsDscRunAsCredential    = [PSCredential]]
    AdobeApp                 = [String]
    [StigVersion             = [Version]]
    [Exception               = [Hashtable]]
    [OrgSettings             = [Object]]
    [SkipRule                = [String[]]]
    [SkipRuleType            = [String[]]]
    [SkipRuleSeverity        = [String[]]]
}

```
We can see above the AdobeApp parameter is REQUIRED (not surrounded by []) while all other parameters are optional.  Here is the minimal configuration given the above syntax

``` powershell

Adobe AdobeBaseline
{
    AdobeApp = 'AcrobatReader'
}

```

Adding the PowerStig version assists in determining if/when upgrades are needed
```powershell

Adobe AdobeBaseline
{
    AdobeApp    = 'AcrobatReader'
    StigVersion = [Version]'3.2.0'
}

```

A more complete example
```powershell

    Adobe AdobeBaseline {
        AdobeApp    = 'AcrobatReader'
        StigVersion = [Version]'3.2.0'
        OrgSettings = $MyOrgAdobeSettings
        SkipRule    = @('ADOBE-00-000001')
    }

```
To get a list of applicable values for the AdobeApp paremter run the following:
```powershell
Import-Module PowerSTIG
Get-Stig -ListAvailable | Where-Object Technology -like '*Adobe*'
```
example output
``` powershell
Technology        : Adobe
TechnologyVersion : AcrobatPro
TechnologyRole    : 
Version           : 2.1
RuleList          : {}

Technology        : Adobe
TechnologyVersion : AcrobatReader
TechnologyRole    : 
Version           : 1.6
RuleList          : {}

Technology        : Adobe
TechnologyVersion : AcrobatReader
TechnologyRole    : 
Version           : 2.1
RuleList          : {}
```

## Examples

### Example 1

In this example, the FireFox STIG is processed by the composite resource

```powershell

Configuration Example
{
    param
    (
        [parameter()]
        [string]
        $NodeName = 'localhost'
    )

    Import-DscResource -ModuleName PowerStig

    Node $NodeName
    {
        FireFox FireFoxSettings
        {
            StigVersion = '4.29'
            InstallDirectory = 'C:\Program Files\Mozilla Firefox'
        }
    }
}

Example

```