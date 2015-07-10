# **[Configuration](https://github.com/RaniSputnik/Flox-GML/wiki)** #

### **Setup** ###

```
flox_get() objFlox
```

Gets the flox singleton so that you can adjust flox settings. You should not add a flox object to the room yourself, this will be done automatically for you. Settings that can be adjusted are the following;

```
var flox = flox_get();
// Whether or not to use https
flox.secure = true; 
// The level of debug output flox will generate, none being the least 
// verbose and silly producing debug messages for most actions
flox.logLevel = fx_log_none | fx_log_error | fx_log_warn |
                fx_log_debug | fx_log_verbose | fx_log_silly; 
// Whether or not to report analytics to the server
flox.report_analytics = true; 
// Used to force all requests to fail (useful for testing)
flox.force_service_failure = false; 
// Used to prevent loading of data
flox.prevent_persistent_data_load = false;
// Used to prevent saving of data
flox.prevent_persistent_data_save = false; 
```

**flox.secure** is exposed for people still using older versions of GameMaker : Studio that do not support https requests, or for developers wishing to [support older versions of Android](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Attempting%20Secure%20Request%20on%20Android%20Version%20%3C%203.0). Setting this property to false is not recommended for production builds.

**flox.prevent_persistent_data_load / save** should be used if something goes seriously wrong. Flox persists data across sessions, and often when you are developing errors happen that cause code to stop in unexpected places. Most of the time Flox will be able to handle this itself, but sometimes these errors can cause flox to save data in an invalid state. If you are finding you are getting a recurring error, this could be the cause and you should set **prevent_persistent_data_load** to true so that a fresh version of the game is started.

***

### **Initialize** ###

```
flox_init(String gameID, String gameKey, String gameVersion) 
```

Initializes Flox, this function must be called before calling any other Flox function, with the single exception of **flox_get()**. GameID and GameKey are settings you can find in the Flox control panel for your game, you must use the correct id and key or all other requests will fail. GameVersion is used for your own records so that you can keep track of how many users are updating their app or to help track down where errors are coming from.

**Parameters:**

* **gameID** Your unique game id, found in the Flox control panel
* **gameKey** Your unique game key, found in the Flox control panel
* **gameVersion** A version number used to group analytics