#### `Service class`
```kotlin
class PlayerService : Service() {

    val TAG = PlayerService::class.java.name

    private val mBinder : IBinder = LocalBinder()

    private lateinit var mediaPlayer : MediaPlayer

    override fun onCreate() {
        super.onCreate()
        Log.d(TAG,"OnCreate called")
        start()
    }

    override fun onBind(intent: Intent?): IBinder {
        Log.d(TAG,"onBind called")
        return mBinder
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        mediaPlayer.setOnCompletionListener {
            // When the song is complete --> Stop the service itself
            stopSelf()
        }
        return START_NOT_STICKY
    }

    override fun onDestroy() {
        super.onDestroy()
        Log.d(TAG,"onDestroy called")
        stop()
    }

    /**
     * <*********************>Class communicates between view and the service<*********************>
     */
    inner class LocalBinder : Binder() {
        // Return this instance of MyService so clients can call public methods
        val service: PlayerService
            get() = this@PlayerService
    }
    /**
     * <*********************>Class communicates between view and the service<*********************>
     */


    /**
     * <*********************>Client methods bound to service<*********************>
     */
    private fun start() {
        mediaPlayer = MediaPlayer.create(this, R.raw.pikachu)
    }
    fun play() {
        try {
            mediaPlayer.start()
        }catch (ex:IllegalStateException){
            ex.printStackTrace()
        }
    }
    fun pause() { mediaPlayer.pause() }
    fun stop() {
        mediaPlayer.stop()
        mediaPlayer.release()
    }
    fun isPlaying() =  mediaPlayer.isPlaying
    /**
     * <*********************>Client methods bound to service<*********************>
     */

}
```

#### `View class`
```kotlin
@Composable
fun MediaPlayerScreen(
    navController: NavHostController
) {

    val cxt = LocalContext.current
    val activity = cxt.getActivity<MainActivity>()

    activity?.let {
        val viewModel = viewModel<MainViewModel>(viewModelStoreOwner = activity)

        Column(
            modifier = Modifier
                .fillMaxSize()
                .padding(10.dp),
            horizontalAlignment = Alignment.CenterHorizontally,
            verticalArrangement = Arrangement.Center,
        ) {

            AppButton(
                text = if (viewModel.viewState.value.isPlaying) { "Pause" } else { "Play" },
                onClick = {

                    viewModel.apply {
                        if (viewState.value.isPlayServiceConnected) {
                            if (viewState.value.isPlaying) {
                                playerService?.pause()
                                onEvent(MainViewEvent.IsPlayerPlaying(isPlaying = false))
                            } else {
                                // Start the service
                                val playerIntent = Intent(cxt,PlayerService::class.java)
                                cxt.startService(playerIntent)
                                // Initiate play of service
                                playerService?.play()
                                onEvent(MainViewEvent.IsPlayerPlaying(isPlaying = true))
                            }
                        }
                    }
                })
            AppButton(text = "Stop", onClick = {

                viewModel.apply {
                    // Stop the song
                    playerService?.stop()
                    // Indicate that player is not playing now
                    onEvent(MainViewEvent.IsPlayerPlaying(isPlaying = false))
                    // Set the flag as stopped service
                    onEvent(MainViewEvent.StopService)
                }
            })

        }
    }

}
```