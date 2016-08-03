Queries can be used to load groups of entities given a set of parameters. You use SQL like syntax to select an entity group from the database, those entities are then loaded. I highly recommend checking out the [Flox documentation](https://www.flox.cc/docs/queries) for these, if you are unfamiliar with SQL syntax then it will provide a starting point, if you know what you're doing then it will fill you in on the limitations.

Queries are performed using a series of commands, they always start with **flox_query_begin** and end with **flox_query_find**. The following example loads all Tracks created by Team Extreme.

```gml
flox_query_begin("Tracks");
flox_query_where("team == ?","Team Extreme");
flox_query_order_by("createdAt DESC");
flox_query_find(scrOnTracksLoaded,scrOnTracksFailedToLoad);
```

If you use the with clause, you will need to index any properties you filter your search with. In order to set this up, jump over to the Flox control panel and select the indices section. If you want to find all entities with a variable in a given set, you can do the following.

```gml
// Create a list of friends
var friends = ds_list_create();
ds_list_add("Ryan","Joe","Mandy","Bob");
// Select all matches where opponent == one of my friends
flox_query_begin("Matches");
flox_query_where("opponent IN ?",friends);
flox_query_find(scrOnMatchLoadComplete,scrOnMatchLoadError);
```

Queries are super powerful, but remember that it is always cheaper and more efficient to load entities rather than query them, so only use them when necessary.

### **Start Query** ###

```gml
flox_query_begin(String entityType)
```

Call to begin configuring a query on the specified entityType

### **Configure** ###

```gml
flox_query_where(String constraints, ...params)
```

Sets the where clause of the query use ? to represent parameters in your constraints string.

```gml
flox_query_limit(Real limit)
```

Limit the number of results returned by the query.

```gml
flox_query_offset(Real offset)
```

Offset the results of the query, when used with limit the results can be paginated.

```gml
flox_query_order_by(String property)
```

A clause for ordering the results eg. 'price ASC', 'name DESC'

### **Request Results** ###

```gml
flox_query_find(Script(List entities) onComplete,
    Script(String error, Real httpStatus) onError)
```

Call once the query has completed configuration to execute the query, the function will load all the entities and callback once completed. If any entity fails to load, it will callback as having failed.

**Parameters:**

* **onComplete** The script to call when the query completes.
* **onError** The script to call when the query fails.

```gml
flox_query_ids_only()
```

When a query is run, a list of entity ids are returned then each entity is loaded from the server (or fetched from the cache), one by one. This is fine for smaller queries but if you want a quick response, you may want to be smarter about the way the resulting entities are loaded. In this case, you can query "ids only" to ensure that the results are returned as soon as the query is completed. 

_**Note:** The resulting list of entities will instead be a list of entity ids._