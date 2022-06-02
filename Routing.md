The router creates maps to parts of the application.

## Creating a Map with `Router->map()`

Creates a map with route information to a part of the application.

### Parameters

1. `String $path` The path. (e.g. /something)
2. `callable $callback` The callable callback code.
3. `String $method` (Optional) The request method. (Defaults to GET, POST also supported)
4. `String $host` (Optional) The hostname/domain. (Defaults to empty)

### Returns

`null` Nothing returned.

## Resolving a Map with `Router->resolve()`

Resolves given info to a map previously created with `Router->map()` based on provided info.

###  Parameters

1. `String $path` The path. (e.g. /something)
2. `String $method` (Optional) The request method. (Defaults to GET, POST also supported)
3. `String $host` (Optional) The hostname/domain. (Defaults to empty)

### Returns

`array`|`null` Array containing resolved map into (if resolved), otherwise null.

## Executing Callback for Map with `Router->route()`

Resolves and executes the callback for a map previously created with `Router->map` based on provided info.

Outputs `Route Not Found` upon resolution failure.

### Parameters

1. `String $path` The path. (e.g. /something)
2. `String $method` (Optional) The request method. (Defaults to GET, POST also supported)
3. `String $host` (Optional) The hostname/domain. (Defaults to empty)

### Returns

`null` Nothing returned.