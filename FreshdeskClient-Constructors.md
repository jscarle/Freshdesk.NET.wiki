# FreshdeskClient(String, String, String)
Initializes a new instance of the [FreshdeskClient](https://github.com/jscarle/Freshdesk.NET/wiki/FreshdeskClient-Class) class for the specified domain name and credentials.

```csharp
public FreshdeskClient(string domainName, string username, string password)
```

## Parameters
| Name | Type | Description |
| --- | --- | --- |
| domainName | [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) | The specific Freshdesk domain name to connect with. |
| username | [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) | The username used to authenticate with Freshdesk. |
| password | [String](https://docs.microsoft.com/en-us/dotnet/api/system.string) | The password used to authenticate with Freshdesk. |

## Examples
The following code example demonstrates this constructor.

```csharp
using Freshdesk;

namespace ConsoleApplication
{
    class Program
    {
        static void Main(string[] args)
        {
            string freshdeskDomain = "yourcompany.freshdesk.com";
            string apiKey = "yourapikey";
            FreshdeskClient freshdesk = new FreshdeskClient(freshdeskDomain, apiKey, "X");
        }
    }
}
```

## Remarks
:information_source: Credentials can either be in the form of the username and password of an authorised Freshdesk Agent or simply the API key. If using the API key, the API key must be passed as the _username_ and X as the _password_.