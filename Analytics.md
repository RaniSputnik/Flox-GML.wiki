One of Flox's most powerful tools is the ability to log messages and events that are grouped by Player and session. You can see the result of these functions output in the logs section of the Flox control panel. Logs are submitted alongside other server requests and then extracted from sessions, so don't be surprised if you don't see them appear immediately (expected wait is anywhere from 5-30mins).

What follows are the functions that you can use in the GameMaker SDK, for more information about using Flox Analytics, check out the official Flox documentation.

### **Log Messages** ###

```gml
flox_log_info(String message)
```

Logs a given message to the current session.

```gml
flox_log_warning(String message)
```

Logs a warning to the current session. Warnings should be errors that don't require the developers attention.


### **Log Errors** ###

```gml
flox_log_error(String error, String message)
```

Add a log of type 'error'.

**Parameters;**

* **error** should be a short string (e.g. 'FileNotFound'). Used to classify the error in the online interface.
* **message** additional information about the error.

### **Log Events** ###

```gml
flox_log_event(String name, Map properties)
```

Add a log of type 'event'. Events are displayed separately in the online interface, grouped by name. Limit yourself to a predefined set of names, it'll make it easier to make sense of the analytics.

**Parameters;**

* **name** The primary identifier of the event.
* **properties** A ds map containing additional information about the event. Again, use only a small set of different values, otherwise the visualization of the data will become useless quickly.