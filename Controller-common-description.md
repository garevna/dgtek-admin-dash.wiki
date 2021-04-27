# dgtek-admin-dash

## App controller description

You can use inherited methods to send requests for the workers

Worker's response will be returned by event

| Method                    | params                                   | event                     | returned        | comment |
|-|-|-|-|-|
| **Auth**                  |                                          |                             |                 |  |
| `__auth`                  | **`login`**, **`password`**              | _`auth-success`_            |                 |  |
| `__changePassword`        | **{ `login`, `userPhone`, `password` }** | _`password-change`_         |                 |  |
| `__resetPassword`         | <sup>no params</sup>                     | _`reset-password`_          |                 |  |
| `__sendPasswordResetCode` | <sup>no params</sup>                     | _`verification-code`_       |                 |  |
| **Buildings**             |                                          |                             |                 |  |
| `__getBuildingByAddress`  | **`address`**                            | _`building-data-received`_  | **`details`**   |  |
| `__getBuildingById`       | **`id`**                                 | _`building-data-received`_  | **`details`**   |  |
| `__getBuildingsByStatus`  | **`status`**                             | _`building-list-received`_  | **`list`**      |  |
| `__postBuildingDetails`   | **`details`**                            | _`new-building-created`_    | **`id`**        | <sup>**Create**</sup>  |
| `__putBuildingDetails`    | **`id`**, **`details`**                  | _`buildings-data-saved`_    |                 | <sup>**Update**</sup>       |
| **Services**              |                                          |                             |                 |                       |
| `__createNewService`      | **`data`**                               | _`new-service-created`_     | **`id`**        | <sup>**Create**</sup> |
| `__getListOfServices`     | <sup>no params</sup>                     | _`services-list-received`_  | **`list`**      | <sup>**Get**</sup> |
| `__getServiceDetails`     | **`id`**                                 | _`service-data-received`_   | **`details`**   | <sup></sup> |
| `__refreshServices`       | <sup>no params</sup>                     | _`services-list-refreshed`_ |                 | <sup>**Refresh*</sup> |
| `__updateServiceDetails`  | **`id`**, **`data`**                     | _`service-data-updated`_    |                 | <sup>**Update**</sup> |
| **Tickets**               |                                          |                             |                 |  |
| `__getCategories`         | <sup>no params</sup>                     | _`categories-received`_     | **`list`**      | <sup>Get categories list</sup> |
| `__putCategories`         | **`data`**                               | _`categories-updated`_      |                 | <sup>**Update**</sup>  |
| `__refreshTickets`        | <sup>no params</sup>                     | _`tickets-list-refreshed`_  |                 | <sup></sup> |
| `__saveTicketData`        | **`id`**, **`data`**                     | _`ticket-updated`_          |                 | <sup></sup> |
| `__getTicketById`         | **`id`**                                 | _`ticket-data-received`_    | **`details`**   | <sup></sup> |
| `__getTickets`            | <sup>no params</sup>                     | _`tickets-list-received`_   | **`list`**      | <sup></sup> |
| `__postNewTicket`         | **`data`**                               | _`ticket-created`_          | **`id`**        | <sup></sup> |
| **Customers**             |                                          |                             |                 |             |
| `__refreshCustomers`      | <sup>no params</sup>                     | _`customers-list-refreshed`_|                 | <sup></sup> |
| `__getCustomers`          | <sup>no params</sup>                     | _`customers-list-received`_ | **`list`**      | <sup></sup> |
| `__getCustomerData`       | **`id`**                                 | _`customer-data-received`_  | **`details`**   | <sup></sup> |
| `__postCustomer`          | **`id`**, **`details`**                  | _`customer-created`_        | **`id`**        | <sup></sup> |
| `__putCustomer`           | **`details`**                            | _`customer-updated`_        |                 | <sup></sup> |

* **Refresh** - Get data from remote server and refresh the local DB
* **Get** - get the data from local DB
* **Update** - Save details to remote server and refresh the local DB
* **Create** - save the data to remote server and return the **id** of created resource
* **available building status values**: `lit`, `footprint`, `build`, `soon`, `other`