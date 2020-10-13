The Buffer File orders the operations that the [`length_field_buffer`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer) will handle directly to the file.

## buffer_file [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/bufferfile.h)

### Protected variables
```
int header_size; // size of the header
std::fstream file; // file to pass to the length_field_buffer
```

### Public methods
* [`buffer_file (file::length_field_buffer &)`](#buffer_file-filelength_field_buffer-)
* [`int open (char *filename)`](#int-open-char-filename)
* [`int create (char *filename)`](#int-create-char-filename)
* [`int close()`](#int-close)
* [`int read (int addr = -1)`](#int-read-int-addr---1)
* [`int write (int addr = -1)`](#int-write-int-addr---1)
* [`int rewind ()`](#int-rewind-)
* [`int append()`](#int-append)
* [`file::length_field_buffer &get_buffer ()`](#filelength_field_buffer-get_buffer-)

### Protected methods
* [`int read_header()`](#int-read_header)
* [`int write_header()`](#int-write_header)

### Protected data structures
* [`file::length_field_buffer &buffer`](#filelength_field_buffer-buffer)

***

### Public methods
#### `buffer_file (file::length_field_buffer &)`
Its default constructor only initialise the `buffer_file` with an existing [`file::length_field_buffer`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer)

#### `int open (char *filename)`
Opens the filename in binary mode and reads the header ([`read_header`](#int-read_header)) changing the position of the cursor in the file just after it.

#### `int create (char *filename)`
Opens the filename in binary mode and writes the header ([`write_header`](#int-write_header)).

#### `int close()`
Closes the file and cleans the `buffer`.

#### `int read (int addr = -1)`
If the `addr` is -1 it calls [`file::length_field_buffer::read`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer#int-read-stdfstream-stream) otherwise calls [`file::length_field_buffer::dread`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer#int-dread-stdfstream-stream-int-addr) 

#### `int write (int addr = -1)`
If the `addr` is -1 it calls [`file::length_field_buffer::write`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer#int-write-stdfstream-stream) otherwise calls [`file::length_field_buffer::dwrite`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer#int-dwrite-stdfstream-stream-int-addr 

#### `int rewind ()`
Changes the position in the file to the beginning.

#### `int append()`
Calls [`file::length_field_buffer::write`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer#int-write-stdfstream-stream) after positioning the file cursor to the end of it.

#### `file::length_field_buffer &get_buffer ()`
Returns the `buffer`.

***

### Protected methods
#### `int read_header()`
Calls [`file::length_field_buffer::read_header`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer#int-read_header-stdfstream-stream)

#### `int write_header()`
Calls [`file::length_field_buffer::write_header`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer#int-write_header-stdfstream-stream)

***

### Protected data structures
#### `file::length_field_buffer &buffer`
[`file::length_field_buffer`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer) object.