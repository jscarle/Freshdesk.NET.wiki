# CreateContact(NewContact)
Creates a new contact and returns the created contact.

```csharp
public (Response, Contact) CreateContact(NewContact contact);
```

## Parameters
| Name | Type | Description |
| --- | --- | --- |
| contact | NewContact | The information used to create the new contact. |

## Returns
*This method is returned as a [Tuple](https://docs.microsoft.com/en-us/dotnet/csharp/tuples).*

| Type | Description |
| --- | --- |
| Response | The server response that was returned by the request. |
| Contact | The created contact. Is _null_ if the contact was not created. |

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
            NewContact newContact = new NewContact();
            newContact.Name = "Iosef Tarasov";
            newContact.Email = "iosef tarasov@mafia.ru";
            (Response response, Contact contact) = freshdesk.CreateContact(newContact);
            if (response.StatusCode == HttpStatusCode.Created)
                Console.WriteLine(contact.ID);
        }
    }
}
```

## Remarks
:information_source: The Response StatusCode will return HttpStatusCode.Created if the contact was successfully created.