<div align="center">
  
![diagram](https://github.com/devrath/droid-component-services/assets/1456191/d55c4983-6740-4cab-a288-e4ab15b7ffe7)

</div>

| Feature                  | Unbound Services                               | Bound Services                                   |
|--------------------------|------------------------------------------------|--------------------------------------------------|
| **Interaction**          | - No direct interaction with clients.          | - Provides a client-server interaction model.   |
| **Communication**        | - Communication is done through Intents or callbacks. | - Allows components to communicate with the service using an IBinder interface. |
| **Lifecycle Dependency** | - Operates independently of the client's lifecycle. | - Bound to the lifecycle of the client component. |
| **Multiple Clients**      | - Supports multiple clients through broadcasts or callbacks. | - Supports multiple clients binding to it.      |
| **Instance Control**      | - Service instance is created when started and continues to run until explicitly stopped. | - Service instance is created and destroyed with the binding and unbinding of clients. |
| **Example**               | - Download service.                            | - Media playback service.                       |
| **Use Cases**             | - When background tasks need to run independently. | - When multiple components need to interact with a common service. |
