Blobs are essentially Redis Strings, but renamed to avoid confusion with Java Strings.  Blobs are used to store UTF-8 encoded Strings, binary data or 64-bit integers.  Blobs are not compressed when stored in memory.

#### GET
Returns the value for a given key.

    get <key>


#### SET
Sets the value for a given key

    set [-nx] [-ex] <key> <value>
    Options:
      -nx     Set only if the key does not exist.
      -ex     Set only if the key exists.

#### INCR
Increments a 64-bit integer.  If the key does not exist, a current value of 0 is used.  If the key is not a integer blob, an error is returned.

    incr <key>

#### INCRBY
Increments a 64-bit integer by a given amount.  If the key does not exist, a current value of 0 is used.  If the key is not a integer blob, an error is returned.

    incrby <key> <amount>
