<div align="center">
  
| **`𝙲𝚘𝚗𝚝𝚎𝚗𝚝𝚜`** |
| ---------- |
| [`Defining Service class`](https://github.com/devrath/droid-component-services/wiki/Normal-Service#defining-service-class) |
| [`Determining how the service should function`](https://github.com/devrath/droid-component-services/wiki/Normal-Service#determining-how-the-service-should-function) |
| [`Stating service`](https://github.com/devrath/droid-component-services/wiki/Normal-Service#stating-service) |
| [`Stopping service`](https://github.com/devrath/droid-component-services/wiki/Normal-Service#stopping-service) |

</div>


## `Defining Service class`
```kotlin
class NormalDownloadService : Service() {

    companion object {
        const val SERVICE_DURATION = 8000L // 8-Seconds
        var isServiceRunning = false
    }


    override fun onBind(intent: Intent?): IBinder? {
        // Since it is not a binding service, We return null
        return null
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        initOnStartCommand()
        return super.onStartCommand(intent, flags, startId)
    }

    override fun onDestroy() {
        initOnDestroy()
        super.onDestroy()
    }


    /**
     * <*********************> INIT functions <*********************>
     */
    private fun initOnStartCommand() {
        // Set the flag that service is running
        isServiceRunning = true
        displayToast("Service is started")
        // <--> Long running operation <-->
        lonRunningThread?.start()
    }

    private fun initOnDestroy() {
        interuptTask()
        displayToast("Service is destroyed")
        // Set the flag that service has stopped
        isServiceRunning = false
    }
    /**
     * <*********************> INIT functions <*********************>
     */

    /**
     * <*********************> User defined functions <*********************>
     */
    private fun interuptTask() {
        if (lonRunningThread != null && lonRunningThread?.isAlive == true) {
            lonRunningThread?.let {
                it.interrupt()
            }
        }
    }

    private var lonRunningThread: Thread? = object : Thread() {
        override fun run() {
            while (!currentThread().isInterrupted) {
                try {
                    if (Looper.myLooper()==null){ Looper.prepare(); }
                    sleep(SERVICE_DURATION)
                    displayToast("Task is Completed")
                    interuptTask()
                } catch (e: InterruptedException) {
                    currentThread().interrupt() // propagate interrupt
                }
            }
        }
    }
    private fun displayToast(message: String) {
        applicationContext?.let { it -> toast(msg = message,isShort = false, context = it) }
    }
    /**
     * <*********************> User defined functions <*********************>
     */

}
```
## `Determining how the service should function`
_In the `onStartCommand` basically we try to return a flag of the below types instead of calling `super.onStartCommand(intent, flags, startId)`_
#### `START_STICKY`
* This type of service are priority service.
* Here we can ensure that the service is completed even if the activity that has started is destroyed.
* Sometimes the system kills the service on its own because the `oreo` and `post-oreo` only limited number of services can run in the background. When the service is killed, This flag restarts the service, and `onStartCommand` is invoked again. All the calculated data stored is lost since it is a fresh copy and the `intent` is `null` on subsequent starting of the service.

#### `START_REDELIVER_INTENT`
* This is the same as `START_STICKY` but here if the service is abruptly stopped before completion, It will be restarted.
* In addition it will give the previous `intent` here instead as `null`

#### `START_NOT_STICKY`
* This type of service are non-priority service.
* Here if the service is somehow killed before completion, It is not restarted again


## `Stating service`
```kotlin
val intent = Intent(cxt, NormalDownloadService::class.java)
cxt.startService(intent)
```

## `Stopping service`
```kotlin
val intent = Intent(cxt,NormalDownloadService::class.java)
cxt.stopService(intent)
```