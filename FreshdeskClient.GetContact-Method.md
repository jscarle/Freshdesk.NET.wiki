# GetContact(Int64)
Retrieves a contact.

```csharp
public (Response, Contact) GetContact(long contactID);
```

## Parameters
| Name | Type | Description |
| --- | --- | --- |
| contactID | [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64) | The ID of the contact to retrieve. |

## Returns
*This method is returned as a [Tuple](https://docs.microsoft.com/en-us/dotnet/csharp/tuples).*

| Type | Description |
| --- | --- |
| Response | The server response that was returned by the request. |
| Contact | The requested contact. Is _null_ if the contact was not retrieved. |

## Examples
The following code example demonstrates this method.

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
            (Response response, Contact contact) = freshdesk.GetContact(28000000000);
            if (response.StatusCode == HttpStatusCode.OK)
                Console.WriteLine(contact.Name);
        }
    }
}
```

## Remarks
:information_source: The Response StatusCode will return HttpStatusCode.OK if the contact was successfully retrieved.
