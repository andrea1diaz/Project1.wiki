Approach to recreate the [`file::buffer_file`](https://github.com/andrea1diaz/Project1/wiki/Buffer-File) and [`file::length_field_buffer`](https://github.com/andrea1diaz/Project1/wiki/Length-Field-Buffer) without so much abstraction to manage the B+ Tree

## pagemanager [:link:](https://github.com/andrea1diaz/Project1/blob/master/src/pagemanager.h)

### Private variables
```
std::string fileName;
int pageSize;
bool empty;
long page_id_count;
```

### Public methods
* [`pagemanager(std::string file_name, bool trunc = false)`](#pagemanagerstdstring-file_name-bool-trunc--false)
* [`~pagemanager()`](#pagemanager)
* [`inline bool is_empty()`](#inline-bool-is_empty)
* [`template <class Register> void save(const long &n, Register &reg)`](#template-class-register-void-saveconst-long-n-register-reg)
* [`template <class Register> bool recover(const long &n, Register &reg)`](#template-class-register-bool-recoverconst-long-n-register-reg)
* [`template <class Register> void erase(const long &n, Register &reg)`](#template-class-register-void-eraseconst-long-n-register-reg)

***

### Public methods
#### `pagemanager(std::string file_name, bool trunc = false)`
Default constructor, opens the file and if `trunc` is true, empties the file.

#### `~pagemanager()`
Closes the file.

#### `inline bool is_empty()`
Returns the value of `empty`

#### `template <class Register> void save(const long &n, Register &reg)`
Writes the `reg` in the file.

#### `template <class Register> bool recover(const long &n, Register &reg)`
Reads the value of the file and puts it in the `reg`.

#### `template <class Register> void erase(const long &n, Register &reg)`
Sets a `reg` as deleted.