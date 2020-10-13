The Bucket Buffer handles all operation directed to handle the actual file.

## bucket_buffer [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/bucketbuffer.h)

### Protected variables
```
bool initialized; \\ control variable
int packing; \\ control variable
int *field_size; \\ used to store the length of the data inserted in the bucket
int field_max; \\ maximum size of the field, it is set by 1 + 2 * hash_size + 1;
int field_num; \\ counter for number of fields
int buffer_size; \\ auxiliar to the buffer
int buffer_size_max; \\ maximum size of the buffer, it is set really high
int k_max; \\ maximum number of keys the bucket can store
int k_size; \\ size of key
char *dummy; \\ char that always stays in null, used for default values
char *buffer; 
int next_field; \\ used in clear()
int next_byte; \\ used in clear()
```

### Public methods
* [`bucket_buffer (int k_size, int size)`]()
* [`void clear ()`]()
* [`int read (std::fstream &stream)`]()
* [`int dread (std::fstream &stream, int addr)`]()
* [`int write (std::fstream &stream)`]()
* [`int dwrite (std::fstream &stream, int addr)`]()
* [`int add_field (int field_size)`]()
* [`int pack (const void *field, int sz = -1)`]()
* [`int pack (const bucket &bkt)`]()
* [`int unpack (bucket &bkt)`]()
* [`int unpack (void *field, int sz = -1)`]()
* [`int read_header (std::fstream &stream)`]()
* [`int write_header (std::fstream &stream)`]()

***

### Public methods
#### bucket_buffer (int k_size, int size)
#### void clear ()
#### int read (std::fstream &stream)
#### int dread (std::fstream &stream, int addr)
#### int write (std::fstream &stream)
#### int dwrite (std::fstream &stream, int addr)
#### int add_field (int field_size)
#### int pack (const void *field, int sz = -1)
#### int pack (const bucket &bkt)
#### int unpack (bucket &bkt)
#### int unpack (void *field, int sz = -1)
#### int read_header (std::fstream &stream)
#### int write_header (std::fstream &stream)