The Buffer File Bucket orders the operations that the [`bucket_buffer`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer) will handle directly to the file.

## buffer_file_bucket [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/bufferfilebucket.h)

### Protected variables
```
int header_size; // size of the header
std::fstream file; // file to pass to the length_field_buffer
```

### Public methods
* [`buffer_file (db::bucket_buffer &)`](#buffer_file-dbbucket_buffer-)
* [`int open (char *filename)`](#int-open-char-filename)
* [`int create (char *filename)`](#int-create-char-filename)
* [`int close()`](#int-close)
* [`int read (int addr = -1)`](#int-read-int-addr---1)
* [`int write (int addr = -1)`](#int-write-int-addr---1)
* [`int rewind ()`](#int-rewind-)
* [`int append()`](#int-append)
* [`db::bucket_buffer&get_buffer ()`](#dbbucket_buffer-get_buffer-)

### Protected methods
* [`int read_header()`](#int-read_header)
* [`int write_header()`](#int-write_header)

### Protected data structures
* [`db::bucket_buffer &buffer`](#dbbucket_buffer-buffer)

***

### Public methods
#### `buffer_file (db::bucket_buffer &)`
Its default constructor only initialise the `buffer_file` with an existing [`db::bucket_buffer`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer)

#### `int open (char *filename)`
Opens the filename in binary mode and reads the header ([`read_header`](#int-read_header)) changing the position of the cursor in the file just after it.

#### `int create (char *filename)`
Opens the filename in binary mode and writes the header ([`write_header`](#int-write_header)).

#### `int close()`
Closes the file and cleans the `buffer`.

#### `int read (int addr = -1)`
If the `addr` is -1 it calls [`file::length_field_buffer::read`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer#int-read-stdfstream-stream) otherwise calls [`db::bucket_buffer::dread`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer#int-dread-stdfstream-stream-int-addr) 

#### `int write (int addr = -1)`
If the `addr` is -1 it calls [`file::length_field_buffer::write`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer#int-write-stdfstream-stream) otherwise calls [`db::bucket_buffer::dwrite`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer#int-dwrite-stdfstream-stream-int-addr 

#### `int rewind ()`
Changes the position in the file to the beginning.

#### `int append()`
Calls [`db::bucket_buffer::write`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer#int-write-stdfstream-stream) after positioning the file cursor to the end of it.

#### `db::bucket_buffer &get_buffer ()`
Returns the `buffer`.

***

### Protected methods
#### `int read_header()`
Calls [`db::bucket_buffer::read_header`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer#int-read_header-stdfstream-stream)

#### `int write_header()`
Calls [`db::bucket_buffer::write_header`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer#int-write_header-stdfstream-stream)

***

### Protected data structures
#### `db::bucket_buffer &buffer`
[`db::bucket_buffer`](https://github.com/andrea1diaz/Project1/wiki/Bucket-Buffer) object.