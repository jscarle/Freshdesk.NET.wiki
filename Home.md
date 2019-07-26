## Documentation
This Wiki serves as the complete documentation for the Freshdesk.NET project.

## Dependencies
Both [RestSharp](https://github.com/restsharp/RestSharp) and [Newtonsoft.Json](https://github.com/JamesNK/Newtonsoft.Json) are required dependencies.

## Asynchronous Methods
This library uses the [Task-based asynchronous pattern (TAP)](https://docs.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/task-based-asynchronous-pattern-tap) approach. Simply add Async to the end of any method name for the asynchronous Task based version of the method. All methods will accept and propogate down a CancellationToken.

## Progress of Development
| Category | List | Search | Get | Create | Update | Delete |
| --- | --- | --- | --- | --- | --- | --- |
| Agents | :x: | :x: | :x: | :x: | :x: | :x: |
| Business Hours | :x: | :x: | :x: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
| Companies | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Contacts | :page_facing_up: | :heavy_check_mark: | :page_facing_up: | :page_facing_up: | :page_facing_up: | :page_facing_up: |
| Conversations | :x: | :x: | :heavy_minus_sign: | :x: | :x: | :x: |
| Discussion Categories | :x: | :x: | :x: | :x: | :x: | :x: |
| Discussion Comments | :x: | :x: | :heavy_minus_sign: | :x: | :x: | :x: |
| Discussion Forums | :x: | :x: | :x: | :x: | :x: | :x: |
| Discussion Topics | :x: | :x: | :x: | :x: | :x: | :x: |
| Email configs | :x: | :x: | :x: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
| Groups | :x: | :x: | :x: | :x: | :x: | :x: |
| Helpdesk Settings | :heavy_minus_sign: | :heavy_minus_sign: | :x: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
| Products | :x: | :x: | :x: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
| Roles | :x: | :x: | :x: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
| Satisfaction Ratings | :x: | :x: | :heavy_minus_sign: | :x: | :heavy_minus_sign: | :heavy_minus_sign: |
| Solution Articles | :x: | :x: | :x: | :x: | :x: | :x: |
| Solution Categories | :x: | :x: | :x: | :x: | :x: | :x: |
| Solution Folders | :x: | :x: | :x: | :x: | :x: | :x: |
| Surveys | :x: | :x: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: | :heavy_minus_sign: |
| Tickets | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: | :heavy_check_mark: |
| Time Entries | :x: | :x: | :heavy_minus_sign: | :x: | :x: | :x: |

### Legend
| Icon | Description |
| --- | --- |
| :page_facing_up: | Implemented and documented. |
| :heavy_check_mark: | Implemented but not documented. |
| :x: | Not implemented. |
| :heavy_minus_sign: | Not supported. |