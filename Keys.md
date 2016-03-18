Keys for any data structure support the following commands.

#### DEL
Deletes a key.

    del <key>

#### EXPIRE
Sets the key time to live in milliseconds.

    expire <key> <ttl>

#### EXPIREAT
Sets the key expiration time in milliseconds since the epoch.

    expireat <key> <time>

#### TOE
Returns the expiration time of the given key.  If the key does not exist, or an expiration time is not set, -1 is returned.

    toe <key>

#### PERSIST
Removes the expiration time for a given key.  Returns 1 (true) if persisted, or 0 (false) if the key did not exist.

    persist <key>

#### TYPE
Returns the type of a given key.

    type <key>