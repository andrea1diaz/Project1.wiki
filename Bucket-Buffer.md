The Bucket Buffer handles all operation directed to the actual file.

## bucket_buffer [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/bucketbuffer.h)

### Protected variables
```
bool initialized; // control variable
int packing; // control variable
int *field_size; // used to store the length of the data inserted in the bucket
int field_max; // maximum size of the field, it is set by 1 + 2 * hash_size + 1;
int field_num; // counter for number of fields
int buffer_size; // auxiliar to the buffer
int buffer_size_max; // maximum size of the buffer, it is set really high
int k_max; // maximum number of keys the bucket can store
int k_size; // size of key
char *dummy; // char that always stays in null, used for default values
char *buffer; 
int next_field; // used in clear()
int next_byte; // used in clear()
```

### Public methods
* [`bucket_buffer (int k_size, int size)`](#bucket_buffer-int-k_size-int-size)
* [`void clear ()`](#void-clear-)
* [`int read (std::fstream &stream)`](#int-read-stdfstream-stream)
* [`int dread (std::fstream &stream, int addr)`](#int-dread-stdfstream-stream-int-addr)
* [`int write (std::fstream &stream)`](#int-write-stdfstream-stream)
* [`int dwrite (std::fstream &stream, int addr)`](#int-dwrite-stdfstream-stream-int-addr)
* [`int add_field (int field_size)`](#int-add_field-int-field_size)
* [`int pack (const void *field, int sz = -1)`](#int-pack-const-void-field-int-sz---1)
* [`int pack (const bucket &bkt)`](#int-pack-const-bucket-bkt)
* [`int unpack (bucket &bkt)`](#int-unpack-bucket-bkt)
* [`int unpack (void *field, int sz = -1)`](#int-unpack-void-field-int-sz---1)
* [`int read_header (std::fstream &stream)`](#int-read_header-stdfstream-stream)
* [`int write_header (std::fstream &stream)`](#int-write_header-stdfstream-stream)

***

### Public methods
#### `bucket_buffer (int k_size, int size)`
Default constructor, it initialises all variables and adds null hash_size times fields to hold the upcoming data.

#### `void clear ()`
Cleans the `buffer` and its auxiliar variables.

#### `int read (std::fstream &stream)`
Reads the data from the file and place it in the `buffer`.

#### `int dread (std::fstream &stream, int addr)`
Ensures that the position in the file is valid and the call [`read`](#int-read-stdfstream-stream)

#### `int write (std::fstream &stream)`
Writes the data from the buffer to the file.

#### `int dwrite (std::fstream &stream, int addr)`
Ensures that the position in the file is valid and the call [`write`](#int-write-stdfstream-stream).

#### `int add_field (int field_size)`
Add another field to the `field_size` array and increases the `buffer_size`.

#### `int pack (const void *field, int sz = -1)`
Auxiliar function to [`pack`](#int-pack-const-bucket-bkt)

#### `int pack (const bucket &bkt)`
Saves all the data in the buffer to later write it in the file.

#### `int unpack (bucket &bkt)`
Writes all the data from the buffer to our `keys`.

#### `int unpack (void *field, int sz = -1)`
Auxiliar function to [`unpack`](#int-unpack-bucket-bkt)

#### `int read_header (std::fstream &stream)`
Reads from the file the variables related it with the `buffer` and saves them in the structure.

#### `int write_header (std::fstream &stream)`
Writes the variables related it with the `buffer` and saves them in the file.