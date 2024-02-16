![android-service-featured-image-760x330](https://github.com/devrath/droid-component-services/assets/1456191/7361ab8f-c0a9-4291-b2d8-ef6f9f41ed0b)


# `What is a service`
* An android service is an `android component` that performs tasks that do not need a UI to perform it.
* Android service explicitly runs in the main thread.
* If you want to support threading, specifically user has to create a separate thread.
* Since the service is specifically not bound to the activity life-cycle, You can run it even if the user is not interacting with the UI.

# `Categories of services`
* `Foreground` --> Visible to the user
* `Background` --> Not visible to the user
* `Bound to a android component` --> Special sub-type

# `Restriction on the services` - `Oreo`
* From `Oreo` version services can be killed by the operating system if needed.
* Only a few handful services can run in background whenthe application is inactive.
