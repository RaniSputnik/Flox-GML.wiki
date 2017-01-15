```
flox_player_login_key(key,scrOnComplete,scrOnError)
```
When you see a function like this, you must provide two scripts as arguments, scrOnComplete and scrOnError. You may wonder why? How do they work? This page attempts to explain the rationale behind using callbacks and why they are so effective.

### **The Basics** ###

The ```flox_player_login_key``` script is actually asynchronous because it relies on the http_request method. The real work is done on the server, another computer, so we have to wait until we receive a response. If the processing was successful, then the scrOnComplete callback is called with the details of the work. If the processing failed then scrOnError is called with details of the failure. **Only one of the callbacks will ever be called** and **it will only be called once**.

### **Understanding Docs** ###

If we look at the documentation for this method we can see the following;
```
flox_player_login_key(String key,
    Script(Entity player) onComplete,
    Script(String error, Real httpStatus) onError)
```
This is telling you what format the callbacks (scripts) are expected in. **onComplete** will be called with one argument supplied, that is the Entity that represents the player, while the **onError** callback will be called with two arguments supplied, error and httpStatus. Remember, only one of the callbacks will ever be called, onComplete if the request succeeds and onError if the request fails.

You might write callback scripts in the following format;
```
/// scrOnLoginKeyComplete(player)
var player = argument0;
show_debug_message("Player has been logged in");
```
And the error script;
```
/// scrOnLoginKeyError(error, httpStatus)
var error = argument0;
var httpStatus = argument1;
global.loginButton.error = error;
```
 
### **Context** ###

All callbacks are called in the same context that they were called in, so for instance if you did something like;
```
with objGame {
    someVariable = "foo";
    flox_player_login_key("bar",scrOnComplete,scrOnError);
}
```
then the callback scripts will have access to someVariable, because they will be called by objGame. Here's another example;
```
/// scrOnComplete(player)
if (object_index == objGame) {
    show_message_async("Yay, script was called in the correct context");
}
```

If an object is destroyed before a callback is called, eg;
```
with objGame {
    flox_player_login_key("bar",scrOnComplete,scrOnError);
    instance_destroy();
}
```
The callbacks will not be executed. This is to safeguard against scenarios where a script expects a given context but that context is no longer available. I am still working on determining the best course of action in these circumstances, in the future this scenario may throw an error. Feel free to make any suggestions in [this issue](https://github.com/RaniSputnik/Flox-GML/issues/8);

Currently Flox does not support calling async functions from the room creation code (see [this issue](https://github.com/RaniSputnik/Flox-GML/issues/7) for more information). In the future, calling async methods from the room creation code in this way will result in the scripts being called in the flox object's (objFlox) context.