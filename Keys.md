Keys for any data structure support the following commands.

#### DEL
Deletes a key.

    del <key>

#### EXPIRE
Sets the key expiration time in milliseconds from the current time.

    expire <key> <millis>

#### EXPIREAT
Sets the key expiration time in milliseconds since the epoch.

    expireat <key> <time>

#### TOE
Returns the expiration time of the given key.  If the key does not exist, or an expiration time is not set, -1 is returned.

    toe <key>

#### TYPE
Returns the type of a given key.

    type <key>