The Bucket structure for the [`current_bucket`](https://github.com/andrea1diaz/Project1/wiki/Extendible-Hashing#dbbucket-current_bucket). It works as bucket manager, handling all operations to it, such as its overflow, combination, delete and insertion.
This is a friend class of [Hashing](https://github.com/andrea1diaz/Project1/wiki/Extendible-Hashing)

## Hashing [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/bucket.h)
### Protected auxiliar variable
```
int max_keys; // number of maximum keys the bucket can hold
int num_keys; // counter of keys in the bucket
char **keys; // array of keys in the bucket
int *rec_addr; // address of the keys
int unique; // control variable to not have duplicated buckets
int levels; // number of levels
int bucket_addr; // current bucket_addr
```

### Protected functions
* [`bucket (db::Hashing &, int size = 100)`](#bucket-dbhashing--int-size--100)
* [`int insert (char *key, int addr)`](#int-insert-char-key-int-addr)
* [`int simple_insert (const char *key, int addr)`](#int-simple_insert-const-char-key-int-addr)
* [`int remove (const char *key)`](#int-remove-const-char-key)
* [`int simple_remove (const char *key)`](#int-simple_remove-const-char-key)
* [`int search (const char *key)`](#int-search-const-char-key)
* [`int redistribute (bucket &new_bucket)`](#int-redistribute-bucket-new_bucket)
* [`db::bucket* split ()`](#dbbucket-split-)
* [`int find_buddy ()`](#int-find_buddy-)
* [`int find (const char * key)`](#int-find-const-char--key)
* [`int combine (bucket *buddy, int buddy_ind)`](#int-combine-bucket-buddy-int-buddy_ind)
* [`int check_combine ()`](#int-check_combine-)
* [`int make_addr (char *key, int levels)`](#int-make_addr-char-key-int-levels)
* [`int hash (char *key)`](#int-hash-char-key)
* [`std::ostream &print (std::ostream &stream)`](#stdostream-print-stdostream-stream)

### Protected data structures
* [`Hashing &dir`](#hashing-dir)

***

### Protected functions
#### `bucket (db::Hashing &, int size = 100)`
Default constructor for the class. It is always linked to a Hashing object and initialises all the auxiliar data.

#### `int insert (char *key, int addr)`
Inserts the key and its address calling [`simple_insert`](#int-simple_insert-const-char-key-int-addr) to the `keys` and `rec_addr` arrays. It too handles the overflow of `num_keys`.

#### `int simple_insert (const char *key, int addr)`
Inserts the key and its address to the `keys` and `rec_addr` arrays.

#### `int remove (const char *key)`
Calls [`simple_remove`](#int-simple_remove-const-char-key), checks if we can combine the buckets ([`check_combine`](#int-check_combine-)) and then calls the [`store_bucket`](https://github.com/andrea1diaz/Project1/wiki/Extendible-Hashing#int-store_bucket-dbbucket-bkt) for the `dir`.

#### `int simple_remove (const char *key)`
Removes the key from `keys` and `rec_addr` by finding its index ([`find`](#int-find-const-char--key)) and then replacing its following values by index + 1.

#### `int search (const char *key)`
Returns the address of the key by using [`find`](#int-find-const-char--key).

#### `int redistribute (bucket &new_bucket)`
Used by [`split`](#dbbucket-split-) inserts the `keys` and `rec_addr` into `new_bucket` ignoring the ones with the current `bucket_addr`.

#### `db::bucket* split ()`
Used every time the `num_keys` is greater than `max_keys` to create and redistribute a new bucket with the old keys.

#### `int find_buddy ()`
Used by [`check_combine`](#int-check_combine-) to find another valid bucket address in the Hash.

#### `int find (const char * key)`
Returns the index of the key to find.

#### `int combine (bucket *buddy, int buddy_ind)`
Used in [`check_combine`](#int-check_combine-). As it name says, it combines the `buddy` bucket into the current, it also decreases a level.

#### `int check_combine ()`
It checks if there is enough space in the current bucket to combine a `buddy` bucket into it, if there is it _combines_ them.

#### `int make_addr (char *key, int levels)`
Auxiliar function to create the addresses for the buckets.

#### `int hash (char *key)`
Hashes the key. Used by [`make_addr`](#int-make_addr-char-key-int-levels)

#### `std::ostream &print (std::ostream &stream)`
Prints the current data inside the bucket.

***

### Protected data structures
#### `Hashing &dir`
Hashing object.
