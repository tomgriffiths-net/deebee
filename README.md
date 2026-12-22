# deebee
A system for storing values similarly to the settings class in PHP-CLI, but in memory. It runs inside communicator2_server, and changes are saved to a SQLite database every 10 seconds and when the server stops.

# Using it
Every call takes the bee first, then the function's own arguments:

```php
communicator2::call("deebee.set", ["default", "users/tom/coins", 10]);
$coins = communicator2::call("deebee.get", ["default", "users/tom/coins"], error: $error);

// Several at once: one round trip for all of them.
$results = communicator2::callMany([
    'coins' => ["deebee.get", ["default", "users/tom/coins"]],
    'level' => ["deebee.get", ["default", "users/tom/level"]],
]);

// From the website, website_communicator2::call() and callMany() work the same way.
```

The calls are deebee.get, set, remove, update, increment, isset, count, inArray, addToList, removeFromList, listItems, newItem, top, search, getSet, getSets, getSetsFromList, getFromList, getFromKey and doThings. Their arguments are those of the matching function in main.php, without the bee (which always comes first). Arguments can also be given by name, such as `['bee' => "default", 'key' => "users/tom/coins"]`.

A call fails with an error, rather than returning null, if:
- the bee doesn't exist
- the bee has a whitelist and the caller's communicator2 name isn't on it
- an argument has the wrong type

Through `communicator2::call()`, failures still return null, with the reason in `$error`.

# Settings
- **hive**: The folder the databases are kept in. Default `thehive`.
- **bees**: Each bee's `whitelist` (lower-case communicator2 names allowed to use it, empty for anyone with the password) and `seperator` (the character between parts of a key, default `/`).
