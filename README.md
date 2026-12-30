# Microsoft.Extensions.Logging.Log4Net.AspNetCore

Allows to configure Log4net as Microsoft Extensions Logging handler on any ASP.NET Core application.

Thanks to [@anuraj](https://github.com/anuraj) for this [original blog post](https://dotnetthoughts.net/how-to-use-log4net-with-aspnetcore-for-logging/).

[![Release Build](https://github.com/huorswords/Microsoft.Extensions.Logging.Log4Net.AspNetCore/actions/workflows/deploy.yml/badge.svg)](https://github.com/huorswords/Microsoft.Extensions.Logging.Log4Net.AspNetCore/actions/workflows/deploy.yml)
[![NuGet](https://img.shields.io/nuget/dt/Microsoft.Extensions.Logging.Log4net.AspNetCore.svg)](https://www.nuget.org/packages/Microsoft.Extensions.Logging.Log4Net.AspNetCore/)

## Supported target frameworks

The library ships framework-specific assets for `netcoreapp3.1`, `net5.0`, `net6.0`, `net7.0`, `net8.0`, `net9.0`, `net10.0` and `net11.0`, plus `netstandard2.0` and `netstandard2.1` for any other .NET implementation (including .NET Framework 4.6.2 and later and Mono). Applications on a runtime without an explicit target, such as .NET Core 2.x, consume the `netstandard2.0` asset.

Adding a new target framework never removes the previous ones, so upgrade to the latest package version is safe for applications that still run on an older runtime.

## Getting started

* Install the package or reference the project into your asp.net core application.

* Add the `AddLog4Net()` call into your `Configure` method of the `Startup` class.

```csharp
using Microsoft.Extensions.Logging;

public class Startup
{
    //...

    public void Configure(IApplicationBuilder app, IHostingEnvironment env, ILoggerFactory loggerFactory)
    {
        //...

        loggerFactory.AddLog4Net(); // << Add this line
        app.UseMvc();

        //...
    }
}
```
* For dotnet 6.0 and later add `builder.Logging.AddLog4Net();` call in your `Program.cs` file.


* Add a `log4net.config` file with the content:

```xml
<?xml version="1.0" encoding="utf-8" ?>
<log4net>
  <appender name="DebugAppender" type="log4net.Appender.DebugAppender" >
    <layout type="log4net.Layout.PatternLayout">
      <conversionPattern value="%date [%thread] %-5level %logger - %message%newline" />
    </layout>
  </appender>
  <root>
    <level value="ALL"/>
    <appender-ref ref="DebugAppender" />
  </root>
</log4net>
```

You can found more configuration examples on [configuration documentation](https://github.com/huorswords/Microsoft.Extensions.Logging.Log4Net.AspNetCore/blob/develop/doc/CONFIG.md).

## FAQ

### Using BeginScope

> Associated issues #45

From version 2.2.7, this nuget allow to use the `BeginScope` method from `Log4NetLogger`.

```csharp
var dictionary = new Dictionary<string, string>() { { "test", "SCOPED_VALUE" } };
using (var scope = logger.BeginScope(dictionary))
{
    logger.LogCritical(message);
}
```

The `BeginScope` method allow any object, but only some of types are handled in an special way. Those types are:

* `string`
* `IEnumerable<KeyValuePair<string, string>>`
* `IEnumerable<KeyValuePair<string, object>>`
* `ValueTuple<string, T>` where `T` is `string`, any numeric type or `object`   

By default, any other type will be managed as a conventional `object`.

#### How it works

When you use any of the `IEnumerable<KeyValuePair<,>>` allowed types, the collection will be processed and every item from this collection should be introduced to the `LogicalThreadContext` managed by the log4net library using the `Key` as the property name and the `Value` as the value to replace the placeholder on the Pattern Layout defined.

This example shows how the log4net.config pattern layout could include a `%property{}` placeholder that will be matched within the corresponding scoped value from the collection argument.

```xml
<layout type="log4net.Layout.PatternLayout">
    <!-- Print the date in ISO 8601 format -->
    <conversionPattern value="%date [%thread] %-5level %logger %ndc - scope=%property{scope} - %property{custom_name} - %message%newline" />
</layout>
```

When you use the `BeginScope` method passing a collection that contains a KeyValuePair within the key `custom_name`, the logged message will contain the `SCOPED_VALUE` text on it.

```csharp
var dictionary = new Dictionary<string, string>() { { "custom_name", "SCOPED_VALUE" } };
using (var scope = logger.BeginScope(dictionary))
{
    logger.LogCritical(message); // SCOPED_VALUE will replace the %property{custom_name} placeholder
}
```

At the other hand, if the argument is not from the given `IEnumerable<KeyValuePair<,>>`, the value will be logged on the default `scope` property.

```csharp
using (var scope = logger.BeginScope("SCOPED_VALUE"))
{
    logger.LogCritical(message); // SCOPED_VALUE will replace the %property{scope} placeholder
}

using (var scope = logger.BeginScope(Guid.NewGuid()))
{
    logger.LogCritical(message); // Guid value will replace the %property{scope} placeholder
}
```

And, when you use two chained `BeginScope` calls...

```csharp
using (var scope = logger.BeginScope("SCOPED_VALUE"))
{
    using (var scope = logger.BeginScope(Guid.NewGuid()))
    {
        logger.LogCritical(message); // SCOPED_VALUE and Guid value (both) will replace the %property{scope} placeholder
    }
}
```

For additional information about how the `LogicalThreadContext` works, please visit the [official documentation](https://logging.apache.org/log4net/release/manual/contexts.html)

### .NET Core 2.0 - Logging debug level messages

> Associated issues #34 & #41

In order to be able to register Debug level messages in any of your configured log4net appenders, you should change the ASP .NET Core 2 configuration when you build your `IWebHost` instance as follows.

```csharp
public static IWebHost BuildWebHost(string[] args) =>
    WebHost.CreateDefaultBuilder(args)
           .UseStartup<Startup>()
           .ConfigureLogging((hostingContext, logging) =>
            {
              // The ILoggingBuilder minimum level determines the
              // the lowest possible level for logging. The log4net
              // level then sets the level that we actually log at.
              logging.AddLog4Net();
              logging.SetMinimumLevel(LogLevel.Debug);
            })
            .Build();
```
### Logging lower than the Information Level

> Associated issues #85

Also note that when trying to allow for levels messages below the Information level for a development build you must make allowances for it in the `appsettings.Development.json` as specified in the [documentation](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-3.1#configure-logging "Microsoft's Information on Logging providers' Configuration") and illustrated below:
```json
{
  "Logging": {
    "LogLevel": {
      "Default": "Debug",
	  "...":"..."
    }
  }
}
```

### Modifying logging behaviour
In many cases you can modfiy the logging behaviour of the provider to fit your own needs. See [modifying logging behaviour](https://github.com/huorswords/Microsoft.Extensions.Logging.Log4Net.AspNetCore/blob/develop/doc/ModifyingLoggingBehaviour.md) for more information.

## Security status of sample applications

The NuGet audit run on 2026-10-28 found vulnerable dependencies in sample applications targeting end-of-support .NET versions. These are sample application dependency findings; the library project has no vulnerable packages after its SourceLink dependency update. Do not use the affected samples as production applications without upgrading their dependencies and target framework.

Findings by target framework:

| Target framework | Support status | Vulnerable package versions by severity |
| --- | --- | --- |
| .NET Core 2.0 | Out of support | **Critical:** `log4net 2.0.8`, `System.Text.Encodings.Web 4.4.0`<br>**High:** `Microsoft.NETCore.App 2.0.0`, `Microsoft.AspNetCore.Http 2.0.3`, `Microsoft.AspNetCore.Identity 2.0.4`, `Microsoft.AspNetCore.Server.Kestrel.Core 2.0.4`, `Microsoft.AspNetCore.Server.Kestrel.Transport.Libuv 2.0.4`, `Microsoft.Data.OData 5.8.2`, `Newtonsoft.Json 10.0.1`, `System.Net.Http 4.3.0`, `System.Text.RegularExpressions 4.3.0`<br>**Moderate:** `Microsoft.Rest.ClientRuntime 2.3.8`, `System.Data.SqlClient 4.4.3`, `System.IdentityModel.Tokens.Jwt 5.1.4`, `System.Net.Security 4.3.0`, `System.Security.Cryptography.Xml 4.4.2` |
| .NET Core 2.2 | Out of support | **Critical:** `log4net 2.0.8`, `Microsoft.AspNetCore.Server.Kestrel.Core 2.2.0`, `System.Text.Encodings.Web 4.5.0`<br>**High:** `Microsoft.NETCore.App 2.2.0`, `Newtonsoft.Json 11.0.2`, `System.Net.Http 4.3.0`, `System.Text.RegularExpressions 4.3.0`<br>**Moderate:** `MessagePack 1.7.3.7`, `Microsoft.IdentityModel.JsonWebTokens 5.3.0`, `Microsoft.Rest.ClientRuntime 2.3.8`, `System.Data.SqlClient 4.6.1`, `System.IdentityModel.Tokens.Jwt 5.3.0`, `System.Net.Security 4.3.0`, `System.Security.Cryptography.Xml 4.5.0` |
| .NET Core 3.1 | Out of support | **Critical:** `log4net 2.0.8`<br>**High:** `System.Net.Http 4.1.0`, `System.Security.Cryptography.X509Certificates 4.1.0`, `System.Text.RegularExpressions 4.3.0` |
| .NET 5 | Out of support | **High:** `System.Text.RegularExpressions 4.3.0`<br>**Moderate:** `log4net 2.0.11` |
| .NET 6 | Out of support | **Moderate:** `log4net 2.0.13`, `Swashbuckle.AspNetCore.SwaggerUI 6.2.3` |
| .NET 7 | Out of support | **Moderate:** `log4net 2.0.15` |
| .NET 8 | In support at audit date | **High:** `System.Text.Json 8.0.0` (Windows Service sample)<br>**Moderate:** `log4net 2.0.15` |

The .NET 8 findings are dependency issues, not an end-of-support framework finding. The next major version of this library will remove target frameworks that are out of support at that release, including `netcoreapp3.1`, `net5.0`, `net6.0`, `net7.0`, and `net9.0`. The .NET Core 2.0 and 2.2 applications are legacy samples; they consume the library's `netstandard2.0` asset rather than an explicit `netcoreapp2.0` or `netcoreapp2.2` target.

## GitHub Actions deployment

The release workflow builds, tests, and packs the NuGet package on `main`, on version tags, and on manual dispatch. A version tag publishes the `.nupkg` and `.snupkg` to NuGet.org after verifying that the tag name matches the package version.

Publishing uses [NuGet.org Trusted Publishing](https://www.nuget.org/account/trustedpublishing), so no long-lived NuGet API key is stored in GitHub. Configure one trusted publishing policy for this repository with these values:

* Repository owner: `huorswords`
* Repository: `Microsoft.Extensions.Logging.Log4Net.AspNetCore`
* Workflow file: `deploy.yml`
* Environment: leave empty unless the workflow is changed to use a GitHub environment
* Policy owner: `HuorSwords` or the NuGet.org organization that owns the package
* Package ID glob: `Microsoft.Extensions.Logging.Log4Net.AspNetCore`

If you want assembly signing to remain enabled in GitHub, add these repository secrets:

* `SIGNING_SNK_BASE64` for `Microsoft.Extensions.Logging.Log4Net.AspNetCoreKey.snk`
* `SIGNING_PFX_BASE64` for the companion private certificate file, if you want to keep that asset available privately
* `SIGNING_PUBLIC_KEY_BASE64` for the public key file, if you want to keep that asset available privately

The workflow restores any configured signing assets into the runner at runtime; none of the signing files need to be committed to the repository.

## Special thanks

Thank you very much to all contributors & users by its collaboration, and specially to:

* [@twenzel](https://github.com/twenzel) by his great job on adapting the library to the new logging recomendations for .NET Core 2.
* [@sBoff](https://github.com/sBoff) by the fix of the mutiple calls to XmlConfigurator.Configure issue.
* [@kastwey](https://github.com/kastwey) by the feature to allow to replace values of log4net.config using the *Microsoft.Extensions.Configuration*.
* [@willwolfram18](https://github.com/willwolfram18) by bugfixing `Log4NetScopeFactory` usage when provided in `Log4NetProviderOptions`.
* [@lscorcia](https://github.com/lscorcia) by the fix of incorrect call stack when logging.
* [@JustusGreiberORGADATA](https://github.com/JustusGreiberORGADATA) by the inclusion of a configurable logging event factory, and `IExternalScope` provider implementation.
* [@Radim Holek](https://github.com/rholek) for enabling `ValueTuple` mapping in scopes.
