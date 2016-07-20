Entities are objects that can be saved to the Flox database. You can use them represent anything! A game save, a new map, etc. You can set and get properties on entities, but make sure to save the Entity after modifications, otherwise the entity will not be updated on the server.

Entities have a number of useful built in properties.
```gml
// The following properties are all READ ONLY.
String fx_id: The unique id of the Entity.
String fx_type: The type of Entity, used to group similar entities.
String fx_created_at: The date the Entity was created.
String fx_updated_at: The last date the Entity was updated on the server.
// The following properties can be modified at will.
String fx_public_access: Can other players modify this entity
String fx_owner_id: The id of the player that owns this entity.
```

**Note:** **fx_public_access** must be set to one of **fx_no_access**, **fx_read_only** or **fx_read_write**.

As previously mentioned, players are in fact entities and are used in the exact same way with a couple of exceptions. The owner of a player is always themselves, ownerId can not be modified. The publicAccess of a player is always flox_read_only, this too can not be modified. The following functions can be used to create, modify and save entities, more info can be found in the [Flox documentation](https://www.flox.cc/docs/entities).

### **Create Entities** ###

```gml
flox_entity_create(String type)
```

Creates an entity of the given type.

### **Check Existence** ###

```gml
flox_entity_exists(Entity entity)
```

Returns whether or not the given entity exists.

### **Modify Properties** ###

```gml
flox_entity_has(Entity entity, String prop)
```

Used to find out whether or not an entity has a specified property.

```gml
flox_entity_get(Entity entity, String prop)
```

Gets the value of a specified property on a given entity. This function will throw an error if the entity does not have the property so make sure to use the flox_entity_has function to avoid this error.

```gml
flox_entity_set(Entity entity, String prop, Real | String value)
flox_entity_set_map(Entity entity, String prop, Map value)
flox_entity_set_list(Entity entity,String prop,List value)
```

Sets a property on an entity. You can set one of the built in properties or any other property that you want. If you are adding a map or list make sure to use set_map and set_list respectively otherwise the data structures will not serialize correctly.

### **Loading Entities** ###

```gml
flox_entity_load_type(String entityType, String entityId, 
    Script(Entity entity) onComplete,
    Script(String error, Real httpStatus, Entity cachedEntity) onError)
```

Loads an entity of the given type with the specified id and calls back with the entity when loaded. If an error occurs during the request then the function will attempt to return a cached version of the entity. Beware though that this cached entity may also be set to noone if the entity has not previously been fetched from the server.

**Parameters:**

* **entityType** The type of entity to load.
* **entityId** The id of the entity to load.
* **onComplete** The script to call when the entity is loaded successfully.
* **onError** The script to call if loading the entity fails.

```gml
flox_entity_refresh(Entity entity,
    Script(Entity entity, Boolean wasModified) onComplete,
    Script(String error, Real httpStatus) onError)
```

Refreshes a given entity with the copy from the server, also includes whether or not the entity was modified. Be careful when refreshing, this action is destructive. If local changes haven't been saved to the server, they will be overwritten. **Note** the entity returned in onComplete is a copy and you should free the existing entity.

### **Saving Entities** ###

```gml
flox_entity_save(Entity entity, 
    Script(Entity entity) onComplete, 
    Script(String error, Real httpStatus) onError)
```

Updates the server with the given entity. **Note** the entity returned in onComplete is a copy and you should free the existing entity.

```gml
flox_entity_save_queued(Entity entity)
```

Queues an entity to be saved to the Flox server. The server will be updated with changes to the entity the next time that the service is available.

### **Destroying Entities** ###

```gml
flox_entity_free(Entity entity)
```

Frees the memory used by an entity without destroying it on the server. You will not be able to use this entity anymore, do this when you are done with the entity. Note that the destroy functions call this method automatically.

```gml
flox_entity_destroy_type(String entityType, String entityId,
    Script() onComplete,
    Script(String error, Real httpStatus, Entity cachedEntity) onError)
```

Used to destroy an entity that you might not have a reference to by simply specifying an entity type and id.

```gml
flox_entity_destroy(Entity entity,
    Script() onComplete, 
    Script(String error, Real httpStatus, Entity cachedEntity) onError)
```

Destroys the given entity both freeing it locally and removing it from the server.

```gml
flox_entity_destroy_queued(Entity entity)
```

Queues an entity to be destroyed. The local copy of the entity is freed immediately, while the copy on the server will be destroyed when the service is next available.