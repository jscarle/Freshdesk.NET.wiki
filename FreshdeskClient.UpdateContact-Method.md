# UpdateContact(Contact)
Updates a contact and returns the updated contact.

```csharp
public (Response, Contact) UpdateContact(Contact contact);
```

## Parameters
| Name | Type | Description |
| --- | --- | --- |
| contact | Contact | The contact's information to update. |

## Returns
*This method is returned as a [Tuple](https://docs.microsoft.com/en-us/dotnet/csharp/tuples).*

| Type | Description |
| --- | --- |
| Response | The server response that was returned by the request. |
| Contact | The updated contact. Is _null_ if the contact was not updated. |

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
            Contact contact = new Contact();
            contact.ID = 28000000002;
            contact.Name = "John Wick";
            contact.Email = "john.wick@hightable.org";
            (Response response, Contact contact) = freshdesk.UpdateContact(contact);
            if (response.StatusCode == HttpStatusCode.OK)
                Console.WriteLine(contact.Name);
        }
    }
}
```

## Remarks
:warning: The contact's ID field must be supplied for the update to succeed.

:information_source: The Response StatusCode will return HttpStatusCode.OK if the contact was successfully updated.