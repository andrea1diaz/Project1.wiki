We created a specific class for this structure that manages the principal file, its buffer, the bucket file and its corresponding buffer. This class creates an abstraction of the work done by the bucket and buffer files, not opening, writing or reading anything directly from them; making the interaction with the Hashing indexing easier for the user.

## Hashing [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/extendible-hashing.h)
### Protected auxiliar variables
```
int max_keys; // size of max keys the buckets will contain
int levels; // counter of levels in the hashing
int num_entries; // counter of keys indexed
int *bucket_addr; // array of buckets in the hash
char *file_name; // filename to create the .dir and .bkt files
std::vector<char *> indexed_files; // auxiliar data for the ncurses visualisation.
```

### Public methods
* [`Hashing (int size = -1);`](#hashing-int)
* [`~Hashing();`](#hashing)
* [`int open (char *name);`](#int-open-char-name)
* [`int create (char *name);`](#int-create-char-name)
* [`int close ();`](#int-close-)
* [`int insert (char *key, int addr);`](#int-insert-char-key-int-addr)
* [`int remove (char *key);`](#int-remove-char-key)
* [`int search (char *key);`](#int-search-char-key)
* [`std::vector<char *> get_indexed_files ();`](#stdvectorchar--get_indexed_files-)
* [`int make_addr (char *key, int levels);`](#int-make_addr-char-key-int-levels)
* [`int hash (char *key);`](#int-hash-char-key)
* [`std::ostream &print (std::ostream &stream);`](#stdostream-print-stdostream-stream)

### Protected methods
* [`int double_size ();`](#int-double_size-)
* [`int collapse ();`](#int-collapse-)
* [`int insert_bucket (int bucket_addr, int first, int last);`](#int-insert_bucket-int-bucket_addr-int-first-int-last)
* [`int remove_bucket (int bucket_ind, int levels);`](#int-remove_bucket-int-bucket_ind-int-levels)
* [`int find (char *key);`](#int-find-char-key)
* [`int store_bucket (db::bucket *bkt);`](#int-store_bucket-dbbucket-bkt)
* [`int load_bucket (db::bucket *bkt, int bucket_addr);`](#int-store_bucket-dbbucket-bkt)
* [`int pack () const;`](#int-pack--const)
* [`int unpack ();`](#int-unpack-)

### Protected data structures
* [`db::bucket *current_bucket;`](#dbbucket-current_bucket)
* [`db::bucket *print_bucket;`](#dbbucket-print_bucket)
* [`db::bucket_buffer *bkt_buffer;`](#dbbucket_buffer-bkt_buffer)
* [`file::buffer_file *dir_file;`](#filebuffer_file-dir_file)
* [`file::buffer_file_bucket *bucket_file;`](#filebuffer_file_bucket-bucket_file)
* [`file::length_field_buffer *dir_buffer;`](#filelength_field_buffer-dir_buffer)






***

### Public Methods

#### `Hashing (int)`
Default constructor that recibes one parameter `int`, this parameter has a default value of `-1`. The parameter sets the max keys per bucket in the Hash, it too initialises all the protected variables and protected data structures.

#### `~Hashing()`
Calls the [`close ()`](#int-close-) function.

#### `int open (char *name)`
Gets the .dir and .bkt files calling the [`make_names`](#void-make_names-char-name-char-dir_name-char-bucket_name) function. With the names it opens the [`dir_file`](#filebuffer_file-dir_file), unpacks it and opens the bucket file. The `bucket_file` and [`dir_file`](#filebuffer_file-dir_file) have their own open function from the [`file::buffer_file`]() and [`file::buffer_file_bucket`](). If the file cannot be open or found it returns -1.

#### `int create (char *name)`
Creates the .dir and .bkt files calling the [`make_names`](#void-make_names-char-name-char-dir_name-char-bucket_name) function. With the names it creates the [`dir_file`](#filebuffer_file-dir_file) and `bucket_file`, it too calls the [`store_bucket`](#int-store_bucket-dbbucket-bkt) function to make space for the initial keys in the level 0.
 
#### `int close ()`
Closes the open files saving the last information in their buffers. Calls the [`pack`](#int-pack--const) function.

#### `int insert (char *key, int addr)`
Inserts the new key in the `current_bucket` with [`db::bucket::insert`]() function.

#### `int remove (char *key)`
Locates the key and loads the bucket where it is contained to then remove it from the `bucket_buffer`.

#### `int search (char *key)`
Locates the key and loads the bucket where it is contained into the `current_bucket`. It returns the address of the key.

#### `std::vector<char *> get_indexed_files ()`
Returns a vector with the list of the indexed files of the session.

#### `std::ostream &print (std::ostream &stream)`
Prints the current data inside the Hash buckets.

***

### Protected methods
#### `int double_size ()`
Used by [`db::bucket`](https://github.com/andrea1diaz/Project1/wiki/Bucket) to double the size of the buckets that the Hash can contain and adds another level to it. This way the size of the Hash is only increased when necessary. 

#### `int collapse ()`
Used by [`db::bucket`](https://github.com/andrea1diaz/Project1/wiki/Bucket) to halve the size of the buckets that the Hash can contain and adds another level to it.

#### `int insert_bucket (int bucket_addr, int first, int last)`
Used by [`db::bucket`](https://github.com/andrea1diaz/Project1/wiki/Bucket) to insert a new bucket in the `bucket_addr`.

#### `int remove_bucket (int bucket_ind, int levels)`
Used by [`db::bucket`](https://github.com/andrea1diaz/Project1/wiki/Bucket) to delete a bucket in the `bucket_addr`.

#### `int find (char *key)`
It returns the address of the bucket where the key is contained by calling the [`make_addr`](#int-make_addr-char-key-int-levels) function.

#### `int store_bucket (db::bucket *bkt)`
Packs the `bkt` and adds it to the `bucket_file`.

#### `int load_bucket (db::bucket *bkt, int bucket_addr)`
Loads all the information in of the `bkt` in `current_bucket`.

#### `int pack () const`
Saves all the information of the auxiliar variables in the `dir_file` and 

#### `int unpack ()`
Loads all the information from the [`dir_buffer`]() into the auxiliary variables.

***

### Protected data structures
#### `db::bucket *current_bucket`
Stores a single bucket as the Hash only stores one bucket loaded at a time.

#### `db::bucket *print_bucket`
Its an auxiliar bucket for the [`print`](#stdostream-print-stdostream-stream) function. It is never used in Hash operations.

#### `db::bucket_buffer *bkt_buffer`
Buffer for the [`bucket_file`](#filebuffer_file_bucket-bucket_file)

#### `file::buffer_file *dir_file`
The principal file for the Hash. It will handle all operations made to the actual files with the help of its buffer.

#### `file::buffer_file_bucket *bucket_file`
The [`file::buffer_file_bucket`]() for the bucket_file. It will handle all operations made to the actual files with the help of its buffer.

#### `file::length_field_buffer *dir_buffer`
Buffer of type [`file::length_field_buffer`]() for the [`dir_file`](#filebuffer_file-dir_file)

***

### Auxiliar functions
#### `void make_names (char *name, char *&dir_name, char *&bucket_name)`
Creates the `name.dir` and `name.bkt` file and stores them in the `dir_name` and `bucket_name` variables.

#### `int make_addr (char *key, int levels)`
Auxiliar function to create the addresses for the buckets.

#### `int hash (char *key)`
Hashes the key. Used by [`make_addr`](#int-make_addr-char-key-int-levels)