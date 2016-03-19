Blobs are essentially Redis Strings, but renamed to avoid confusion with Java Strings.  Blobs are used to store UTF-8 encoded Strings, binary data or 64-bit integers.  Blobs are not compressed when stored in memory.

#### GET
Returns the value for a given key.

    get <key>

#### MGET
Returns values for multiple keys using an Array response.  If a key does not exist, or a key is not a Blob value, nil is returned.

    mget <key1 key2...>

#### SET
Sets the value for a given key

    set [options] <key> <value>
    Options:
      -x <millis>   Sets the ttl in milliseconds

#### INCR
Increments a 64-bit integer.  If the key does not exist, a current value of 0 is used.  If the key is not a integer blob, an error is returned.

    incr [options] <key>
    Options:
      -x <millis>   Sets the ttl in milliseconds
      -xn           Only set the ttl if the key did not previously exist

#### INCRBY
Increments a 64-bit integer by a given amount.  If the key does not exist, a current value of 0 is used.  If the key is not a integer blob, an error is returned.

    incrby [options] <key> <amount>
    Options:
      -x <millis>   Sets the ttl in milliseconds
      -xn           Only set the ttl if the key did not previously exist

#### DECR
Decrements a 64-bit integer.  If the key does not exist, a current value of 0 is used.  If the key is not a integer blob, an error is returned.

    decr [options] <key>
    Options:
      -x <millis>   Sets the ttl in milliseconds
      -xn           Only set the ttl if the key did not previously exist

#### DECRBY
Decrements a 64-bit integer by a given amount.  If the key does not exist, a current value of 0 is used.  If the key is not a integer blob, an error is returned.

    decrby [options] <key> <amount>
    Options:
      -x <millis>   Sets the ttl in milliseconds
      -xn           Only set the ttl if the key did not previously exist

#### STRLEN
Returns the size of the Blob in bytes.  For UTF-8 encoded Strings, the size of the Blob may be greater than the number of characters.

    strlen <key>