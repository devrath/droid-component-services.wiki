* `Contents`
  * [Pictorial Representation](https://github.com/devrath/droid-component-services/wiki/Bound-Service-and-UnBound-Service#pictorial-representation)
  * [How both services work](https://github.com/devrath/droid-component-services/wiki/Bound-Service-and-UnBound-Service#how-both-services-work)
  * [Services can be started + Bound in combination](https://github.com/devrath/droid-component-services/wiki/Bound-Service-and-UnBound-Service#services-can-be-started--bound-in-combination)
  * [Differences](https://github.com/devrath/droid-component-services/wiki/Bound-Service-and-UnBound-Service#differences)


## `Pictorial Representation`

<div align="center">
  
![diagram](https://github.com/devrath/droid-component-services/assets/1456191/d55c4983-6740-4cab-a288-e4ab15b7ffe7)

</div>

## `How both services work`
#### `Started Service`
* We start the service by calling `startService()` and passing a intent for it.
* If a service is not started, Then `onCreate()` is called from the lifecycle and then `onStartCommand()` is triggered.
* If the service is already running, Then the `onCreate()` is not triggered and just the `onStartCommand()` is triggered.
* Now at this moment the service is running
* When the started service is stopped, the `onDestroy()` method is called. Now the service gets shut down.

#### `Bound Service`
* We start the service by calling `bindService()`.
* If a service is not started, Then `onCreate()` is called from the lifecycle and then `onBind()` is triggered.
* If the service is already running, Then the `onCreate()` is not triggered and just the `onBind()` is triggered.
* At this moment `Client is bound to the service`.
* Then to stop the service `unBind()` method will be called. Finally `onDestroy()` is called. 

## `Services can be started + Bound in combination`

<div align="center">
  
<img width="386" alt="Screenshot 2024-02-23 at 8 13 58 PM" src="https://github.com/devrath/droid-component-services/assets/1456191/3053649f-8ea4-4b48-833e-1a214e5ea3aa">

</div>

* Services can be `started` and `bounded` in combination
* Say we have started the service by calling `startservice()`, We can call `bindService()` on the same service and thus make a UI component bound to it.

<div align="center">
  
<img width="433" alt="Screenshot 2024-02-23 at 8 25 56 PM" src="https://github.com/devrath/droid-component-services/assets/1456191/cbbad7f0-7ce8-41d6-87e9-dc28d4e079fd">

</div>

* Stopping a service of this type involves calling `unBind()` so all the clients are unbound to the UI component.
* Only then the `onDestroy` is called.


## `Differences`

| Feature                  | Unbound Services                               | Bound Services                                   |
|--------------------------|------------------------------------------------|--------------------------------------------------|
| **Interaction**          | - No direct interaction with clients.          | - Provides a client-server interaction model.   |
| **Communication**        | - Communication is done through Intents or callbacks. | - Allows components to communicate with the service using an IBinder interface. |
| **Lifecycle Dependency** | - Operates independently of the client's lifecycle. | - Bound to the lifecycle of the client component. |
| **Multiple Clients**      | - Supports multiple clients through broadcasts or callbacks. | - Supports multiple clients binding to it.      |
| **Instance Control**      | - Service instance is created when started and continues to run until explicitly stopped. | - Service instance is created and destroyed with the binding and unbinding of clients. |
| **Example**               | - Download service.                            | - Media playback service.                       |
| **Use Cases**             | - When background tasks need to run independently. | - When multiple components need to interact with a common service. |