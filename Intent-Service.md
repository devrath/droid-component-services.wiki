<img width="1091" alt="Screenshot 2024-02-16 at 2 04 04 PM" src="https://github.com/devrath/droid-component-services/assets/1456191/510496d1-fcf7-4ce9-bdb1-f96629c22508">

## `About Intent Service`
* This is called `on-off` service meaning launch and forget.
* `Intent service` is not attached to a component but instead it is attached to a work
* We can have one intent service and pass multiple works for it one by one, The intent service maintains it in a queue and executes it one after another.
* THe `intent service` stops by itself when all the queued work is completed.