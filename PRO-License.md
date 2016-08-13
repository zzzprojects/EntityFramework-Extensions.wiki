Every month, a new monthly trial of the PRO Version is available to let you evaluate all its features without limitations.

Learn more about the **[PRO Version](http://entityframework-extensions.net/#pro)**

## Setup License
Upon purchase completion, an email will be sent with your license key information.
```csharp
string licenseName = //... PRO license name
string licenseKey = //... PRO license key

Z.EntityFramework.Extensions.LicenseManager.AddLicense("[LicenseName]", "[LicenseKey]");
```

## Recommendation
- Use the config file to store your license name and license key.
- **Web App:** Use Application_Start in global.asax to activate your license.
- **WinForm App:** Use the main thread method to activate your license.
- **Win Service:** Use the OnStart method to activate your license

> The AddLicense must always be set before the first call to the library. Otherwise, the monthly trial will start.

## How can I check if my license is valid?
The validate method allow you to know whether your license is valid or not.
```csharp
// CHECK for default provider (SQL Server)
if(!Z.EntityFramework.Extensions.LicenseManager.ValidateLicense())
{
   throw new Exception("Invalid License!");
}

// CHECK for a specific provider
if (!Z.EntityFramework.Extensions.LicenseManager.ValidateLicense(ProviderType.MySql))
{
   throw new Exception("Invalid License!");
}
```