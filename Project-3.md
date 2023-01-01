# Project 3
## Buffer Management
### Buffer Structure
```cpp
struct buffer_t {
    char frame[PAGE_SIZE];
    int64_t table_id;
    pagenum_t pagenum;
    bool is_dirty;
    bool is_pinned;
    struct buffer_t* next;
    struct buffer_t* prev;

    buffer_t();
};
```
* This buffer management implementation requires doubly-linked list and hash data structure.
* So, ```struct buffer_t* next``` and ```struct buffer_t* prev``` are required to link each blocks.

### BufferManager
* This implementation manages buffer blocks by one instance (named ```buffer_manager```).
```cpp
class BufferManager {
    /* field */
    buffer_t* buf_head;
    buffer_t* buf_tail;
    std::vector<buffer_t*> buf_pool;
    std::unordered_map<int64_t, buffer_t*> hash_pointer;
    int max_count;
    int cur_count;

    private:
        /* set buffer initial value */
        void set_buf(buffer_t* buf, int64_t table_id, pagenum_t pagenum);
        /* move buffer to head */
        void move_to_head(buffer_t* buf);
        /* insert into head */
        void insert_into_head(buffer_t* buf);
        /* convert pair to key */
        int64_t convert_pair_to_key(int64_t table_id, pagenum_t pagenum);
        /* flush buffer */
        void flush_buffer(buffer_t* buf);
        /* flush (pagenum) page buffer */
        void flush_buffer(int64_t table_id, pagenum_t pagenum);
        /* check (pagenum) page buffer exist */
        bool is_buffer_exist(int64_t table_id, pagenum_t pagenum);
        /* find buffer (pagenum) page buffer location */
        buffer_t* find_buffer(int64_t table_id, pagenum_t pagenum);
        /* find victim buffer (by LRU policy) */
        buffer_t* find_victim();

    public:
        /* constructor */
        BufferManager();
        /* set max buffer count */
        void set_max_count(int max_count);
        /* unpin buffer */
        void unpin_buffer(int64_t table_id, pagenum_t pagenum);
        /* open table */
        int64_t buffer_open_table_file(const char* pathname);
        /* allocate page */
        pagenum_t buffer_alloc_page(int64_t table_id);
        /* read page through buffer */
        buffer_t* buffer_read_page(int64_t table_id, pagenum_t pagenum);
        /* write page on buffer block */
        void buffer_write_page(int64_t table_id, pagenum_t pagenum); 
        /* free page */
        void buffer_free_page(int64_t table_id, pagenum_t pagenum);
        /* close table */
        void buffer_close_table_file();
        /* flush all buffer blocks and de-allocate buffer blocks */
        void destroy_all();
        /* Destructor */
        ~BufferManager();
};
```
### BufferManager - Member
```cpp
    buffer_t* buf_head;
    buffer_t* buf_tail;
    std::vector<buffer_t*> buf_pool;
    std::unordered_map<int64_t, buffer_t*> hash_pointer;
    int max_count;
    int cur_count;
```
* ```buf_head, buf_tail``` represent head and tail node in doubly-linked list.
* ```buf_pool``` is a pre-allocated buffer block pool.
* ```hash_pointer``` contains pointer informations.
    * With this hash structure, we can get certain buffer block in O(1)
* ```max_count``` is a maximum count of buffer blocks.
* ```cur_count``` is a current count of buffer blocks.

### BufferManager - private field functions
```cpp
    private:
        /* move buffer to head */
        void move_to_head(buffer_t* buf);
        /* insert into head */
        void insert_into_head(buffer_t* buf);
        /* convert pair to key */
        int64_t convert_pair_to_key(int64_t table_id, pagenum_t pagenum);
        /* flush buffer */
        void flush_buffer(buffer_t* buf);
        /* flush (pagenum) page buffer */
        void flush_buffer(int64_t table_id, pagenum_t pagenum);
        /* check (pagenum) page buffer exist */
        bool is_buffer_exist(int64_t table_id, pagenum_t pagenum);
        /* find buffer (pagenum) page buffer location */
        buffer_t* find_buffer(int64_t table_id, pagenum_t pagenum);
        /* find victim buffer (by LRU policy) */
        buffer_t* find_victim();
```
* ```move_to_head(buffer_t* buf)``` : move ```buf``` block to head of DLL(Doubly-Linked List).
* ```insert_into_head(buffer_t* buf)``` : insert new ```buf``` block to head of DLL.
* ```convert_pair_to_key(int64_t table_id, pagenum_t pagenum)``` : convert ```{table_id, pagenum}``` pair to 64bit integer key.
    * This function is required, because ```std::unordered_map``` doesn't support ```std::pair``` key.
    * Implementation : Shift ```table_id``` 32 bits to left and bitwise-OR pagenum to convert.
* ```flush_buffer(buffer_t* buf)``` : Write buffer(```buf```) content onto disk.
* ```flush_buffer(int64_t table_id, pagenum_t pagenum)``` : Write buffer(```{table_id, pagenum}```) content onto disk.
* ```is_buffer_exist(int64_t table_id, pagenum_t pagenum)``` : Check the finding buffer block exist.
* ```find_buffer(int64_t table_id, pagenum_t pagenum)``` : Find specific buffer block and return its pointer.
* ```find_victim()``` : Find victim buffer block pointer by LRU policy.
   * Implementation : Find victim buffer block starting from tail node. If block isn't pinned, select that block and return its pointer.

### BufferManager - public field functions
```cpp
    public:
        /* constructor */
        BufferManager();
        /* set max buffer count */
        void init_buf(int max_count);
        /* unpin buffer */
        void unpin_buffer(int64_t table_id, pagenum_t pagenum);
        /* open table */
        int64_t buffer_open_table_file(const char* pathname);
        /* allocate page */
        pagenum_t buffer_alloc_page(int64_t table_id);
        /* read page through buffer */
        buffer_t* buffer_read_page(int64_t table_id, pagenum_t pagenum);
        /* write page on buffer block */
        void buffer_write_page(int64_t table_id, pagenum_t pagenum); 
        /* free page */
        void buffer_free_page(int64_t table_id, pagenum_t pagenum);
        /* close table */
        void buffer_close_table_file();
        /* flush all buffer blocks and de-allocate buffer blocks */
        void destroy_all();
        /* Destructor */
        ~BufferManager();
```
* ```BufferManager()``` : Constructor for this class.
* ```init_buf(int max_count)``` : Allocate a buffer pool.
* ```unpin_buffer(int64_t table_id, pagenum_t pagenum)``` : un-pin the specific buffer block.
* ```buffer_open_table_file(const char* pathname)``` : open table file with ```file_open_table_file()```.
* ```buffer_alloc_page(int64_t table_id)``` : allocate a new page.
    * Implementation :
        * 1. Check header page is in a buffer list.
        * 2. If it isn't exist in a buffer list, call a ```file_alloc_page()```
        * 3. Else, modify header buffer block to allocate a new page.
        * 4. If there is no more available page, doubling file size and return first free page #.
        * 5. Else just return next free page #.
* ```buffer_read_page(int64_t table_id, pagenum_t pagenum)``` : Return a pointer which indicates a ```{table_id, pagenum}``` buffer block.
    * Implementation : 
        * 1. If read page exists in a buffer list, return its pointer. (Cache Hit)
        * 2. Else, read page from disk and insert it onto the buffer list. (Cache Miss)
* ```buffer_write_page(int64_t table_id, pagenum_t pagenum)``` : Set ```{table_id, pagenum}``` buffer block as write mode, which means set is_dirty to true.
* ```buffer_free_page(int64_t table_id, pagenum_t pagenum)``` : Free a specific page.
    * Implementation :
        * 1. Check header page is in a buffer list.
        * 2. If it isn't exist in a buffer list, call a ```file_free_page()```
        * 3. Else, free it as in ```file_free_page()``` with the header buffer block.
* ```buffer_close_table_file()``` : Close all table files by ```file_close_table_file```
* ```destroy_all()``` : Flush all buffer blocks and delete all buffer blocks except a head/tail node.
* ```~BufferManager()``` : A destructor for this class. Delete head/tail node.

## db.cc 
### ```int init_db(int num_buf)```
* Call a ```init_buf()``` through a ```buffer_manager``` instance.