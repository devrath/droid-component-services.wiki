<img width="1091" alt="Screenshot 2024-02-16 at 2 04 04 PM" src="https://github.com/devrath/droid-component-services/assets/1456191/510496d1-fcf7-4ce9-bdb1-f96629c22508">

## `About Intent Service`
* This is called `on-off` service meaning launch and forget.
* `Intent service` is not attached to a component but instead it is attached to a work
* We can have one intent service and pass multiple works for it one by one, The intent service maintains it in a queue and executes it one after another.
* The `intent service` stops by itself when all the queued work is completed.
* We define by extending the class with `IntentService` and overriding `onHandleIntent()`.

### `How it stops`
* It automatically stops once all the work scheduled is completed, So explicitly we do not need to call `stopService()`.

### `Which thread it runs`
* It automatically runs on a separate thread.

### `Which thread can trigger Intent service`
* Normal service can be triggered by any thread. 
* But intent service can be triggered by only the main thread.

### `Can you stop intent service in the middle`
* `StopSelf()` or `stopService(intent)` will work only when `onHandleIntent()` has finished execution so better pick this in the right scenario

### `Intent service is deprecated, So can we use it `
* Intent service is deprecated from `API-30`, So alternative approaches are 
  * JobIntentService:
  * WorkManager
  * JobScheduler




 
