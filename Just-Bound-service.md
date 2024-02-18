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
@AndroidEntryPoint
class MainActivity : ComponentActivity() {

    private val viewModel: MainViewModel by viewModels()


    private val serviceConnection = object : ServiceConnection {
        override fun onServiceConnected(componentName: ComponentName?, iBinder: IBinder?) {
            // Handle the connection to the service
            viewModel.onEvent(MainViewEvent.PlayServiceStatus(isConnected = true))
            iBinder?.let {
                // Get the binder instance from the service
                val localBinder = iBinder as LocalBinder
                viewModel.playerService = localBinder.service

                viewModel.playerService?.let {
                    if(it.isPlaying()){
                        viewModel.onEvent(MainViewEvent.IsPlayerPlaying(true))
                    }
                }
            }
        }

        /**
         * Note:- On calling the UnBind Service, onServiceDisconnected is not called
         */
        override fun onServiceDisconnected(componentName: ComponentName?) {
            // Handle the disconnection from the service
            viewModel.onEvent(MainViewEvent.PlayServiceStatus(isConnected = false))
        }
    }


    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContent {
            
        }

        bindServiceForComponent(isBind = true)
    }

    override fun onDestroy() {
        super.onDestroy()
        // Unbind service
        if(viewModel.viewState.value.isPlayServiceConnected){
            // unbind the service
            bindServiceForComponent(isBind = false)
            // Set the flag that service is not connected
            viewModel.onEvent(MainViewEvent.PlayServiceStatus(isConnected = false))
        }
    }


    /**
     * Bind and Unbind from one place
     */
    private fun bindServiceForComponent(isBind:Boolean) {
        if(isBind){
            // Bind to the service
            bindService(Intent(this, PlayerService::class.java), serviceConnection, Context.BIND_AUTO_CREATE)
        }else{
            // Unbind the service
            unbindService(serviceConnection)
        }
    }
}
```