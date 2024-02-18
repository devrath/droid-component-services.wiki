<div align="center">
  
| **`𝙲𝚘𝚗𝚝𝚎𝚗𝚝𝚜`** |
| ---------- |
| [`Defining Bound class`](https://github.com/devrath/droid-component-services/wiki/Bound-Service:-Using-media-player#defining-bound-class) |
| [`Where the bound service is useful`](https://github.com/devrath/droid-component-services/wiki/Bound-Service:-Using-media-player#where-the-bound-service-is-useful) |
| [`Establishing the connection between Bound service and the view`](https://github.com/devrath/droid-component-services/wiki/Bound-Service:-Using-media-player#establishing-the-connection-between-bound-service-and-the-view) |

</div>


### `Defining Bound class`
* `Bound service` is a service that helps communicate between different Android components with a background service.
* We use this usually when we want to communicate with the service, Send a request to the service, and receive a response from it. 

### `Where the bound service is useful`
* The bound service is used to perform the long-running operation and during this course needs to maintain the communication between the service and the component it is bound to.
* Bound services are especially useful in scenarios where the lifecycle of the service is tied to a component.
* Also the bound service is a good and better way to communicate between different processes when compared with tarted services.

### `Establishing the connection between Bound service and the view`
![Untitled Diagram drawio](https://github.com/devrath/droid-component-services/assets/1456191/ce5b5a0b-0dc0-4cbf-a028-ce51921e58e7)
#### `1`. Define our `CustomService` class that extends the `service` class.
  * In-class we can use `onCreate()`,`onBind()` and `onDestroy()` overridden methods.
  * Now instead of returning null in the `onBind()` method like how we do in the `started` service, Instead we shall return an implementation of `Binder`.
    * Inside the Binder definition, We shall return the instance of our service class.
#### `2`. Define our view of class
  * In the view class we can bind and unbind the service.
  * In our player example, we bind in `onStart()` method.
```kotlin
bindService(
    Intent(this, PlayerService::class.java), 
    serviceConnection, 
    Context.BIND_AUTO_CREATE
)
```
  * We unBind in the `onDestroy()`
```kotlin
unbindService(serviceConnection)
```
#### `3`. Define our service connection
* The service connection is responsible for establishing the connection between the `service` and the `view` that is bound to the service.
* We pass this service connection reference while binding to the service and unbinding from the service.
* When we `bind` the service to the view, `onCreate()` and `onBind()` is triggered in the service class.
* Once the above methods are triggered `onServiceConnected()` is notified in the service connection object.
* When we do `unBindService()` then the `onServiceDisconnected()` is triggered.
  