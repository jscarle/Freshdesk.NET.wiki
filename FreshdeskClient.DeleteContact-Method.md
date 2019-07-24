# Overloads
| Method | Description |
| --- | --- |
| [DeleteContact(Int64)](https://github.com/jscarle/Freshdesk.NET/wiki/FreshdeskClient.DeleteContact-Method#deletecontactint64) | Deletes a contact. |
| [DeleteContact(Int64, Boolean)](https://github.com/jscarle/Freshdesk.NET/wiki/FreshdeskClient.DeleteContact-Method#deletecontactint64-boolean) | Deletes a contact permanently. |

***

# DeleteContact(Int64)
Deletes a contact.

```csharp
public Response DeleteContact(long contactID);
```

## Parameters
| Name | Type | Description |
| --- | --- | --- |
| contactID | [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64) | The ID of the contact to delete. |

## Returns
| Type | Description |
| --- | --- |
| Response | The server response that was returned by the request. |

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
            Response response = freshdesk.DeleteContact(28000000001);
            if (response.StatusCode == HttpStatusCode.NoContent)
                Console.WriteLine("Iosef didn't make it.");
        }
    }
}
```

## Remarks
:information_source: The Response StatusCode will return HttpStatusCode.NoContent if the contact was successfully deleted.

***

# DeleteContact(Int64, Boolean)
Deletes a contact permanently.

```csharp
public Response DeleteContact(long contactID, bool permanently);
```

## Parameters
| Name | Type | Description |
| --- | --- | --- |
| contactID | [Int64](https://docs.microsoft.com/en-us/dotnet/api/system.int64) | The ID of the contact to delete. |
| permanently | [Boolean](https://docs.microsoft.com/en-us/dotnet/api/system.boolean) | If _true_ the deletion is permanent, otherwise a soft-delete is performed. |

## Returns
| Type | Description |
| --- | --- |
| Response | The server response that was returned by the request. |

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
            Response response = freshdesk.DeleteContact(28000000001, true);
            if (response.StatusCode == HttpStatusCode.NoContent)
                Console.WriteLine("Iosef didn't make it.");
        }
    }
}
```

## Remarks
:information_source: The Response StatusCode will return HttpStatusCode.NoContent if the contact was successfully deleted.