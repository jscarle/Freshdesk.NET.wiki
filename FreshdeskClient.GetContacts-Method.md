# Overloads
| Method | Description |
| --- | --- |
| [GetContacts()](https://github.com/jscarle/Freshdesk.NET/wiki/FreshdeskClient.GetContacts-Method#getcontacts) | Retrieves all contacts and returns them as a single list object. |
| [GetContacts(NameValueCollection)](https://github.com/jscarle/Freshdesk.NET/wiki/FreshdeskClient.GetContacts-Method#getcontactsnamevaluecollection) | Retrieves contacts according to the filters specified and returns them as a single list object. |

***

# GetContacts()
Retrieves all contacts and returns them as a single list object.

```csharp
public (Response, List<Contact>) GetContacts();
```

## Returns
*This method is returned as a [Tuple](https://docs.microsoft.com/en-us/dotnet/csharp/tuples).*

| Type | Description |
| --- | --- |
| Response | The server response that was returned by the request. |
| [List](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)\<Contact\> | A list of contacts. |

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
            (Response response, List<Contact> contacts) = freshdesk.GetContacts();
            if (response.StatusCode == HttpStatusCode.OK)
                Console.WriteLine(contacts.Count);
        }
    }
}
```

## Remarks
:information_source: The Response StatusCode will return HttpStatusCode.OK if the contact was successfully retrieved.

:warning: Caution should be used with this method. As long as the server returns a next page, results will continue to be aggregated to the list until there are no more pages. If the account contains a large number of contacts, this method may take a very long time to complete.

***

# GetContacts(NameValueCollection)
Retrieves contacts according to the filters specified and returns them as a single list object.

```csharp
public (Response, List<Contact>) GetContacts(NameValueCollection filter);
```

## Parameters
| Name | Type | Description |
| --- | --- | --- |
| filter | [NameValueCollection](https://docs.microsoft.com/en-us/dotnet/api/system.collections.specialized.namevaluecollection) | A NameValueCollection of [filters](https://developers.freshdesk.com/api/#list_all_contacts) to apply to the request. |

## Returns
*This method is returned as a [Tuple](https://docs.microsoft.com/en-us/dotnet/csharp/tuples).*

| Type | Description |
| --- | --- |
| Response | The server response that was returned by the request. |
| [List](https://docs.microsoft.com/en-us/dotnet/api/system.collections.generic.list-1)\<Contact\> | A list of contacts. |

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
            NameValueCollection filters = new NameValueCollection();
            filters.Add("email", "john.wick@hightable.org");
            (Response response, List<Contact> contacts) = freshdesk.GetContacts(filters);
            if (response.StatusCode == HttpStatusCode.OK)
                Console.WriteLine(contacts.Count);
        }
    }
}
```

## Remarks
:information_source: The Response StatusCode will return HttpStatusCode.OK if the contact was successfully retrieved.

:warning: Caution should be used with this method. As long as the server returns a next page, results will continue to be aggregated to the list until there are no more pages. If the account contains a large number of contacts, this method may take a very long time to complete.