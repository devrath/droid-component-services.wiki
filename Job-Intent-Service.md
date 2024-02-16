## `About the JobIntentService`
* The `JobIntentService` was introduced because the normal `IntentService` was deprecated.
* Basically post `OREO` there was a restriction on the services that could be canceled if the OS wanted to.
* We start it and leave it, and based on the OS version, The android decides whether to use `intent service` or `JobSchedular`
* It is stopped once the work gets done.
* Also remember when the intent service is tried to start once the app is in the background, it will result in `IllegalStateException` so this problem is not found in `JobIntentService`
* Same as `IntentService`, It was not designed to be canceled, So be careful on which scenarios to use this.
* It is deprecated, So we can use `WorkManager` or `ForeGroundService`.


## `Code`
```kotlin
class MyJobIntentService : JobIntentService() {

    companion object {
        const val SERVICE_DURATION = 4000L
        private const val JOB_ID = 1012
        fun startWork(context: Context, intent: Intent) {
            enqueueWork(context, MyJobIntentService::class.java, JOB_ID, intent)
        }
    }


    override fun onHandleWork(intent: Intent) {
        Thread.sleep(SERVICE_DURATION)
    }


    override fun onCreate() {
        super.onCreate()
        Log.d(TAG, "On Create is triggered")
    }


    override fun onDestroy() {
        super.onDestroy()
        Log.d(TAG, "On Destroy is triggered")
    }

}
```