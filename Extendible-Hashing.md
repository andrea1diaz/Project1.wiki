We created a specific class for this structure that manages the principal file, its buffer, the bucket file and its corresponding buffer.

## Hashing[:link:](https://github.com/andrea1diaz/Project1/blob/master/src/extendible-hashing.h)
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
* [`Hashing (int size = -1);`](https://github.com/andrea1diaz/Project1/wiki/_new#hashing-int-size---1)
* [`~Hashing();`]()
* [`int open (char *name);`]()
* [`int create (char *name);`]()
* [`int close ();`]()
* [`int insert (char *key, int addr);`]()
* [`int remove (char *key);`]()
* [`int search (char *key);`]()
* [`int get_indexed_files_names ();`]()
* [`std::vector<char *> get_indexed_files ();`]()
* [`int make_addr (char *key, int levels);`]()
* [`int hash (char *key);`]()
* [`std::ostream &print (std::ostream &stream);`]()

### Protected methods
* [`int double_size ();`]()
* [`int collapse ();`]()
* [`int insert_bucket (int bucket_addr, int first, int last);`]()
* [`int remove_bucket (int bucket_ind, int levels);`]()
* [`int find (char *key);`]()
* [`int store_bucket (db::bucket *bkt);`]()
* [`int load_bucket (db::bucket *bkt, int bucket_addr);`]()
* [`int pack () const;`]()
* [`int unpack ();`]()

### Protected data structures
* [`db::bucket *current_bucket;`]()
* [`db::bucket *print_bucket;`]()
* [`db::bucket_buffer *bkt_buffer;`]()
* [`file::buffer_file *dir_file;`]()
* [`file::buffer_file_bucket *bucket_file;`]()
* [`file::length_field_buffer *dir_buffer;`]()






***

### Public Methods

#### `Hashing (int)`
Default constructor that recibes one parameter `int`, this parameter has a default value of `-1`. The parameter sets the max keys per bucket in the Hash, it too initialises all the protected variables and protected data structures;

#### `~Hashing()`
#### `int open (char *name)`
#### `int create (char *name)`
#### `int close ()`
#### `int insert (char *key, int addr)`
#### `int remove (char *key)`
#### `int search (char *key)`
#### `int get_indexed_files_names ()`
#### `std::vector<char *> get_indexed_files ()`
#### `int make_addr (char *key, int levels)`
#### `int hash (char *key)`
#### `std::ostream &print (std::ostream &stream)`

### Protected methods
#### `int double_size ();`]()
#### `int collapse ();`]()
#### `int insert_bucket (int bucket_addr, int first, int last);`]()
#### `int remove_bucket (int bucket_ind, int levels);`]()
#### `int find (char *key);`]()
#### `int store_bucket (db::bucket *bkt);`]()
#### `int load_bucket (db::bucket *bkt, int bucket_addr);`]()
#### `int pack () const;`]()
#### `int unpack ();`]()

### Protected data structures
#### `db::bucket *current_bucket`
#### `db::bucket *print_bucket`
#### `db::bucket_buffer *bkt_buffer`
#### `file::buffer_file *dir_file`
#### `file::buffer_file_bucket *bucket_file`
#### `file::length_field_buffer *dir_buffer`