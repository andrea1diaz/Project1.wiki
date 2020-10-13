The Bucket structure 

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
* [`bucket (db::Hashing &, int size = 100)`]()
* [`db::bucket* split ()`]()
* [`int insert (char *key, int addr)`]()
* [`int simple_insert (const char *key, int addr)`]()
* [`int remove (const char *key)`]()
* [`int simple_remove (const char *key)`]()
* [`int search (const char *key)`]()
* [`int redistribute (bucket &new_bucket)`]()
* [`int find_buddy ()`]()
* [`int find (const char * key)`]()
* [`int combine (bucket *buddy, int buddy_ind)`]()
* [`int check_combine ()`]()
* [`int make_addr (char *key, int levels)`]()
* [`int hash (char *key)`]()
* [`std::ostream &print (std::ostream &stream)`]()

### Protected data structures
* [`Hashing &dir`]()

***

### Protected functions
#### `bucket (db::Hashing &, int size = 100)`
Default constructor for the class. It is always linked to a Hashing object and initialises all the auxiliar data.

#### `int insert (char *key, int addr)`
Inserts the key and its address calling [`simple_insert`]() to the `keys` and `rec_addr` arrays. It too handles the overflow of `num_keys`.

#### `int simple_insert (const char *key, int addr)`


#### `int remove (const char *key)`
#### `int simple_remove (const char *key)`
#### `int search (const char *key)`
#### `int redistribute (bucket &new_bucket)`
#### `db::bucket* split ()`
#### `int find_buddy ()`
#### `int find (const char * key)`
#### `int combine (bucket *buddy, int buddy_ind)`
#### `int check_combine ()`
#### `int make_addr (char *key, int levels)`
#### `int hash (char *key)`
#### `std::ostream &print (std::ostream &stream)`

***
### Protected data structures
#### `Hashing &dir`
