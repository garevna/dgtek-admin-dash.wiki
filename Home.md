# dgtek-admin-dash

[**demo**](https://vue-command.github.io/dgtek-admin-dash/)

## app controller description

You can use inherited methods to send requests for the workers

Worker's response will be returned by event

| Method                    | params                                   | event                     | returned        | comment |
|-|-|-|-|-|
| **Auth**                  |                                          |                           |                 |  |
| `__auth`                  | **`login`**, **`password`**              | `auth-success`            |                 |  |
| `__changePassword`        | **{ `login`, `userPhone`, `password` }** | `password-change`         |                 |  |
| `__resetPassword`         | <sup>no params</sup>                     | `reset-password`          |                 |  |
| `__sendPasswordResetCode` | <sup>no params</sup>                     | `verification-code`       |                 |  |
| **Buildings**             |                                          |                           |                 |  |
| `__getBuildingByAddress`  | **`address`**                            | `building-data-received`  | **`details`**   |  |
| `__getBuildingById`       | **`id`**                                 | `building-data-received`  | **`details`**   |  |
| `__getBuildingsByStatus`  | **`status`**                             | `building-list-received`  | **`list`**      |  |
| `__postBuildingDetails`   | **`details`**                            | `new-building-created`    | **`id`**        | <sup>**Create**</sup>  |
| `__putBuildingDetails`    | **`id`**, **`details`**                  | `buildings-data-saved`    |                 | <sup>**Update**</sup>       |
| **Services**              |                                          |                           |                 |                       |
| `__createNewService`      | **`data`**                               | `new-service-created`     |                 | <sup>**Create**</sup> |
| `__getListOfServices`     | <sup>no params</sup>                     | `services-list-received`  |                 | <sup>**Get**</sup> |
| `__getServiceDetails`     | **`id`**                                 | `service-data-received`   |                 | <sup></sup> |
| `__refreshServices`       | <sup>no params</sup>                     | `services-list-refreshed` |                 | <sup>**Refresh*</sup> |
| `__updateServiceDetails`  | **`id`**, **`data`**                     | `service-data-updated`    |                 | <sup>**Update**</sup> |
| **Tickets**               |                                          |                           |                 |  |
| `__getCategories`         | <sup>no params</sup>                     | `categories-received`     |                 | <sup>Get categories list</sup> |
| `__putCategories`         | **`data`**                               | `categories-updated`      |                 | <sup>**Update**</sup>  |
| `__refreshTickets`        | <sup>no params</sup>                     | `tickets-list-refreshed`  |                 | <sup></sup> |
| `__saveTicketData`        | **`id`**, **`data`**                     | `ticket-updated`          |                 | <sup></sup> |
| `__getTicketById`         | **`id`**                                 | `ticket-data-received`    |                 | <sup></sup> |
| `__getTickets`            | <sup>no params</sup>                     | `tickets-list-received`   | **`list`**      | <sup></sup> |
| `__postNewTicket`         | **`data`**                               | `ticket-created`          |                 | <sup></sup> |
| **Customers**             |                                          |                           |                 |             |
| `__refreshCustomers`      | <sup>no params</sup>                     | `customers-list-refreshed`|                 | <sup></sup> |
| `__getCustomers`          | <sup>no params</sup>                     | `customers-list-received` | **`list`**      | <sup></sup> |
| `__getCustomerData`       | **`id`**                                 | `customer-data-received`  | **`details`**   | <sup></sup> |
| `__postCustomer`          | **`id`**, **`details`**                  | `customer-created`        | **`id`**        | <sup></sup> |
| `__putCustomer`           | **`details`**                            | `customer-updated`        |                 | <sup></sup> |

* **Refresh** - Get data from remote server and refresh the local DB
* **Get** - get the data from local DB
* **Update** - Save details to remote server and refresh the local DB
* **Create** - save the data to remote server and return the **id** of created resource
* **available building status values**: `lit`, `footprint`, `build`, `soon`, `other`