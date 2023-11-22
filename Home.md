__TOC__

=Overview=

The Order Proxy API is a sample application designed for demonstration purposes.

The order proxy API is responsible for receiving orders from the order management API and sending them to the providers.
While the order management API manages the order and sub-orders to the different providers that are involved, 
the order proxy manages the different interfaces that those providers expose.

==Order platform architecture==

The `order-proxy-api` service is part of an online shopping platform.
The order management domain contains multiple services to create an order, 
split order to sub-orders for each provider who is involved, return the order operation status to the other APIs,
track an order with their sub-orders and request other API information to build this order.

<alt img="Architecture overview of order-proxy-api" src="https://github.com/mathieu-clnk/order-proxy-api/blob/main/doc/diagrams/order-proxy-api-overview.png">

The `order-management-api` communicates with the order-proxy-api to submit, get the status, update the status and cancel an order.

The `order-proxy-api` communicates with following providers:
- Mira: an organic food provider who mainly works with farmers in Asia.
- Otto: a Japanese art supplier who works with local artists.

To prevent orders that are submitted by the customers to fail when a provider is not available, a fallback mechanism has been implemented as followed:
- `storage-queue-api`: this API queues the messages under an `Azure Storage account queue`.
- `mira-reprocessor`: this is a scheduled `Kubernetes` job that will consume messages from the `Azure Storage account queue` and will try to submit them back to the `mira-order-api`.
- `storage-blob-api`: this API store messages to a `Azure Blob storage account`.
- `otto-order-ui`: this UI helps an operator processing orders that have been missed.

===Order Management===

All orders are managed by the `order-management-api`. Operations are exclusively submitted from this `API`.

===Order Proxy===

The `order-proxy-api` is used to improve the fault tolerence of services by using multiple development patterns:
* [Circuit breaker](https://en.wikipedia.org/wiki/Circuit_breaker_design_pattern): This is used to fail fast on the `read` operations.
To avoid end-users waiting bad experience couple of seconds when an API is not available, the circuit breaker is failing fast
and send a failure to its caller. The caller will then be able to take a remediation action to avoid displaying an error to the customer.
* [Automatic retry](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry): When a backend is not available during a `write` operation, 
automatic retries are performed. 
* [Rate limiter](https://learn.microsoft.com/en-us/azure/architecture/patterns/rate-limiting-pattern): is used to limit the number of operations that a service is going to handle in the same time.
* [Fallback mechanisms](https://badia-kharroubi.gitbooks.io/microservices-architecture/content/patterns/communication-patterns/fallback-pattern.html):
When a `read` operation is failing dues to the backend which is not available, the backend will be marked as `stopped` for a short period, before returning the operation by the fallback method.
This will avoid the following `read` operations to wait as the backend is down.
When a `write` operation has failed, a fallback method is sending the operation to another `API`. If the fallback is also failing, then an error is returned.
* [Command and Query Responsibility Segregation (CQRS)](https://learn.microsoft.com/en-us/azure/architecture/patterns/cqrs): `read` and `update` operations are using different `API` endpoint.
While this can be the same, if the provider doesn't support seperate operations, it can be used by the provider to ensure better scalibility and resiliency.
Operations that do not alterate the data can easily use a database replica. When a replica faces performance spike, a new replica can be used to offload the first one.
The operations that alterate the data cannot use a replica. However `write` operations do not have all the same constraints:
  * `create`: This operation creates a new order. This operation can be achieved asynchronously.
  * `update`: This operation updates an existing order. This operation must take into account that the order already exists and ensure the latest operation performed by the end user is written.
  * `cancel`: This operation cancels an oder. This operation must take into account that the order already exists. This operation takes predecense on any `update`.

===Providers===

The platform is working with two providers: `Mira` and `Otto` 
They have their own `API` to manage orders:
* The `mira-order-api` is used to submit order to `Mira` provider. `Mira` hasn't a fallback mechanism. If the `API` is not available, orders must be resent later.
* The `otto-order-api` is used to submit order to `Otto` provider. The `otto-order-ui` is a Web application that allows `Otto`'s employees to view orders that were not sent in the system.

===Fallback===

Two different `API` have been implemented for the fallback as the providers do not have the same way to recover missed orders.
* `storage-queue-api`: This `API` provide a unified interface to publish and consume messages into a `queue`. 
The `API` is used to publish the orders when the `Mira` backend is not available, and to consume orders when they can be reprocessed.
This `API` avoid other application to load unnecessary `SDK` and manage a third-party authentication.
* `storage-blob-api`: This `API` provide a unified interface to persist file into a `Blob storage`. 
As the previous `API`, this avoids other application to load unnecessary `SDK` and manage a third-party authentication.

==Infrastructure==

The order management platform is running in Kubernetes to levarage the scalability and elasticity that such business is requiring.
It also uses public cloud provider resources such as Azure Storage account or Azure Key Vault.

===Security===

While the frontend services are requesting an authentication, the backend services that are not directly accessible by the end-users are designed differently.

`order-proxy-api` is not requiring client to connect, however the service is only accessible from the Kubernetes cluster.
Also `Network policies` are deployed to allow only the `order-management-api` to call the `Kubernetes service` of `order-proxy-api`.
