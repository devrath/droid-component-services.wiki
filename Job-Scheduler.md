* In Android, We use job-Schedular to schedular to execute tasks in the background
* Here we can Pass the parameters like when the tasks need to be executed, battery condition, etc..
* Job Scheduler is not deprecated in android


**`Code: View`**
```kotlin
const val TAG = "Job scheduler"

@Composable
fun JobSchedularScreen(navController: NavHostController) {

    val cxt = LocalContext.current

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(10.dp),
        horizontalAlignment = Alignment.CenterHorizontally,
        verticalArrangement = Arrangement.Center,
    ) {

        val cxt = LocalContext.current

        AppButton(text = "Start", onClick = {

            val jobScheduler = cxt.getSystemService(Context.JOB_SCHEDULER_SERVICE) as JobScheduler?
            val componentName = ComponentName(cxt, MyJobScheduler::class.java)
            val jobId = 111

            val jobInfo = JobInfo.Builder(jobId, componentName)
                .setRequiredNetworkType(JobInfo.NETWORK_TYPE_ANY) // Set network requirements if needed
                .setRequiresCharging(false) // Set charging requirements if needed
                .setPeriodic((1000 * 60 * 15).toLong()) // Set the interval in milliseconds (e.g., 15 minutes)
                .build()

            val resultCode = jobScheduler?.schedule(jobInfo)

            if (resultCode == JobScheduler.RESULT_SUCCESS) {
                Log.d(TAG, "Job scheduled successfully")
                toast(msg = "Job scheduled successfully",isShort = false, context = cxt)
            } else {
                Log.e(TAG, "Job scheduling failed")
                toast(msg = "Job scheduling failed",isShort = false, context = cxt)
            }

        })

    }
}
```

**`Code: Job Scheduler service`**
```kotlin
const val TAG = "Job scheduler"
class MyJobScheduler : JobService() {
    companion object {
        const val SERVICE_DURATION = 4000L
    }

    override fun onStartJob(params: JobParameters?): Boolean {
        Thread.sleep(SERVICE_DURATION)
        // Remember to call jobFinished() when the task is complete
        jobFinished(params, false);
        return true; // Return true if there is still work to be done in the background
    }

    override fun onStopJob(params: JobParameters?): Boolean {
        // Called when the job is stopped before completion
        // Return true to reschedule the job
        return false;
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d(TAG, "On Destroy is triggered")
    }
}
```