# **Flox-GML** #

### **Installation** ###

Get the extension from the marketplace [here](https://marketplace.yoyogames.com/assets/574/flox-gm). Install it as though you would install any other extension. 

Alternatively you can get the library for free from the [downloads page](https://bitbucket.org/RaniSputnik/flox-gml/downloads). Examples are not included in the library but can also be accessed through the [downloads page](https://bitbucket.org/RaniSputnik/flox-gml/downloads).

***

### **Understanding Docs** ###

Below are links to all the functionality exposed by the Flox library. Scripts are documented as follows
```
script_name(Type argument_name, Type argument_name) // A function with two arguments
```
The Types correspond to the following values

* Real - pass a real number (3, 5.6, -99999 etc)
* String - provide a word e.g. "Something"
* Map - pass the id of a ds_map
* List - give the id of ds_list
* Entity - pass the handle for a Flox entity
* objExample - an instance of objExample

In the case where multiple types are supported, they are listed with an | symbol, eg:
```
example_script(Real | String a_value)
```
If any number of arguments can be provided for a given parameter, a ... will precede the parameter name, eg:
```
example_script(Real ...multiple_args)
```
If a function returns a value, another type will be appended to the end of the function, eg:
```
example_script(Real arg) String
```
Asynchronous functions will require that you pass callback scripts to your functions. this will be documented as follows:
```
example_script(Script(Real wasSuccessful, String error) onComplete)
```
In the above example, example_script takes a single argument (onComplete). This argument is a script that will have two values passed (wasSuccessful and error). You would use this function as follows.
```
example_script(scrOnComplete)
```
Then you would create a script called **scrOnComplete** like so;
```
/// scrOnComplete( wasSuccessful, error)
var wasSuccessful = argument0;
var error = argument1;
if (wasSuccessful) {
    // Do something
} else {
    show_message( error );
}
```
For more information, read the section on callbacks;

TODO add page about callbacks

***

### **Complete API** ###

Links to the API topics are provided below;

* [Configuration](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Configuration)
* [Authentication](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Authentication)
* [Analytics](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Analytics)
* [Entities](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Entities)
* [Queries](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Queries)
* [Leaderboards](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Leaderboards)
* [Constants & Utilities](https://bitbucket.org/RaniSputnik/flox-gml/wiki/Constants%20and%20Utilities)