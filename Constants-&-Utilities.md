The following general purpose constants are available;

```gml
fx_sdk_version // The current version of the Flox SDK
fx_null = "null"; // Special constant similar to noone but for strings
```

And the following utility functions;

```gml
flox_create_uid() String
```

Creates a unique id string

```gml
flox_date_encode(Real datetime) String 
```

Encodes a datetime to a date string for saving to the server.

```gml
flox_date_decode(String datestr) Real
```

Decodes a date received from the server, returns a datetime.

```gml
flox_flush_local_data()
```

Persists all flox data to disk. You usually won't need to do this, it is called automatically, but it is exposed in case you wish to use it in development.

### **Get Current Time** 

```gml
flox_get_time(Script(Real datetime) onComplete, 
              Script(String error, Real httpStatus) onError)
```

Retrieves the current time from the Flox server. If the request is successful, returns a UTC datetime. If the request fails, the ```onError``` script will be called with an error message and http status.

### **Entities** ###

The following constants can be used to access built in entity properties;

```gml
fx_id = "id"; // The unique id of the entity
fx_type = "type"; // The type of the entity
fx_created_at = "createdAt"; // Datetime when the entity was created
fx_updated_at = "updatedAt"; // Datetime when the entity was updated
fx_public_access = "publicAccess"; // How much access other players have to this entity
fx_owner_id = "ownerId"; // The id of the player that owns this entity
```

You can use them like so;

```gml
var createdAt = flox_entity_get(entity,fx_created_at);
flox_entity_set(entity,fx_public_access,fx_read_write);
```

The **fx_public_access** property must be set to one of the following constants;

```gml
fx_no_access = ""; // Entity is not visible to other players
fx_read_only = "r"; // Entity can be read but not modified by other players
fx_read_write = "rw"; // Entity can be read and written by anyone
```

Players have an additional property;

```gml
fx_auth_type = "authType"; // The authentication method used to login the player
```

It will be set to one of the following constants, depending on the method used to login;

```gml
fx_guest = "guest"; // The player is authorised as a guest
fx_key = "key"; // The player has logged in with a key
fx_email = "email"; // The player has logged in via email
fx_email_password = "emailPwd"; // The player has logged in via email and password
```

### **HTTP** ###

```gml
flox_httpstatus_is_success(Real httpStatus) Boolean 
```

Returns whether or not the given httpStatus indicates a success.

---

The following http method constants are provided by the Flox library;

```gml
http_method_get = 'GET';
http_method_post = 'POST';
http_method_put = 'PUT';
http_method_delete = 'DELETE';
```
And the following status constants;
```
http_status_unknown = 0;
http_status_ok = 200;
http_status_accepted = 202;
http_status_no_content = 204;
http_status_not_modified = 304;
http_status_bad_request = 400;
http_status_unauthorized = 401;
http_status_forbidden = 403;
http_status_not_found = 404;
http_status_precondition_failed = 412;
http_status_too_many_requests = 429;
http_status_internal_server_error = 500;
http_status_not_implemented = 501;
http_status_service_unavailable = 503;
```