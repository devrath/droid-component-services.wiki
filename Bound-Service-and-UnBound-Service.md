<div align="center">
  
![diagram](https://github.com/devrath/droid-component-services/assets/1456191/d55c4983-6740-4cab-a288-e4ab15b7ffe7)

</div>

| Feature                  | Bound Services                                   | Unbound Services                               |
|--------------------------|--------------------------------------------------|------------------------------------------------|
| **Interaction**          | - Provides a client-server interaction model.   | - No direct interaction with clients.          |
| **Communication**        | - Allows components to communicate with the service using an IBinder interface. | - Communication is done through Intents or callbacks. |
| **Lifecycle Dependency** | - Bound to the lifecycle of the client component. | - Operates independently of the client's lifecycle.|
| **Multiple Clients**      | - Supports multiple clients binding to it.      | - Supports multiple clients through broadcasts or callbacks. |
| **Instance Control**      | - Service instance is created and destroyed with the binding and unbinding of clients. | - Service instance is created when started and continues to run until explicitly stopped. |
| **Example**               | - Media playback service.                       | - Download service.                            |
| **Use Cases**             | - When multiple components need to interact with a common service. | - When background tasks need to run independently. |

