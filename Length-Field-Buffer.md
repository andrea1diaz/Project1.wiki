The Length Field Buffer handles all operation directed to the actual file.

## length_field_buffer [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/length_field_buffer.h)

### Protected variables
```
bool initialized;// control variable
int packing; // control variablechar *buffer;
char *buffer;
int buffer_size; // auxiliar to the buffer
int size; // maximum size of buffer
int next; // used in clear()
```

### Public methods
* [`length_field_buffer (int size = 1000000)`](#length_field_buffer-int-size--1000000)
* [`void clear ()`](#void-clear-)
* [`int read (std::fstream &stream)`](#int-read-stdfstream-stream)
* [`int dread (std::fstream &stream, int addr)`](#int-dread-stdfstream-stream-int-addr)
* [`int write (std::fstream &stream)`](#int-write-stdfstream-stream)
* [`int dwrite (std::fstream &stream, int addr)`](#int-dwrite-stdfstream-stream-int-addr)
* [`int add_field (int field_size)`](#int-add_field-int-field_size)
* [`int pack (const void *field, int sz = -1)`](#int-pack-const-void-field-int-sz---1)
* [`int unpack (void *field, int sz = -1)`](#int-unpack-void-field-int-sz---1)
* [`length_field_buffer &operator = (const length_field_buffer &)`]()
* [`int read_header (std::fstream &stream)`](#int-read_header-stdfstream-stream)
* [`int write_header (std::fstream &stream)`](#int-write_header-stdfstream-stream)

***

### Public methods
#### `length_field_buffer (int size = 1000000)`
Default constructor, it initialises all variables.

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

#### `int pack (const void *field, int sz = -1)`
Saves all the data in the buffer to later write it in the file.

#### `int unpack (void *field, int sz = -1)`
Writes all the data from the buffer to our `keys`.

#### `int read_header (std::fstream &stream)`
Reads from the file the variables related it with the `buffer` and saves them in the structure.

#### `int write_header (std::fstream &stream)`
Writes the variables related it with the `buffer` and saves them in the file.