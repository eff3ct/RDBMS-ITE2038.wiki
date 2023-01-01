# Modification of Disk Space Manager
## Table Manager
* Add a **TableManager** to manage table ids.
```cpp
// Manger for opened tables.
class TableManager {
    int64_t next_table_id;
    std::map<int, int64_t> fd_to_table_id;
    std::map<int64_t, int> table_id_to_fd;
    std::vector<int> opened_files;

    public:
        TableManager() : next_table_id(0) {}
        int64_t get_table_id(int fd);
        int get_fd(int64_t table_id);
        void insert_table(int fd);
        void close_all();
};
```
* This manager provides fd/table_id changer and manages files.
* The changers are implemented by ```std::map``` data structure.
* ONLY one instance is exising.

## File I/O implementation
```cpp
namespace file_io {
    off_t get_file_size(int fd);
    bool is_valid_magic_number(int fd);
    void extend_file(int fd);
    void read_page(int fd, pagenum_t pagenum, void* dest);
    void write_page(int fd, pagenum_t pagenum, const page_t* src);
    void make_free_pages(int fd, pagenum_t start_pagenum, pagenum_t new_page_cnt, pagenum_t total_cnt);
}
```
* Provides useful file I/O functions which used for the Disk Space Manager.
---
# Page Structure Implementation
## A Brief Overview of ```page.h```
* There're two structs in page.
```cpp
struct page_t {
    char data[PAGE_SIZE];
};

struct slot_t {
    char data[SLOT_SIZE];
};
```
* This implementation provides a **'interface'** to manipulate an internal page or a leaf page.
* Interfaces for page I/O and slot I/O

## Page I/O Implementation
```cpp

namespace page_io {
    pagenum_t get_next_free_page(const page_t* page, pagenum_t pagenum);
    bool is_leaf(const page_t* page);
    uint32_t get_key_count(const page_t* page);
    void set_key_count(page_t* page, uint32_t key_count);
    pagenum_t get_parent_page(const page_t* page);
    void set_parent_page(page_t* page, pagenum_t parent_page);

    namespace header {
        void set_header_page(page_t* header_page, pagenum_t next_free_page, pagenum_t page_cnt, pagenum_t root_page);
        void set_root_page(page_t* header_page, pagenum_t root_page);
        pagenum_t get_root_page(const page_t* header_page);
        pagenum_t get_page_count(const page_t* header_page);
    }
    namespace internal {
        void set_new_internal_page(page_t* internal_page);
        int64_t get_key(const page_t* internal_page, pagenum_t idx);
        pagenum_t get_child(const page_t* internal_page, pagenum_t idx);
        void set_key(page_t* internal_page, pagenum_t idx, int64_t key);
        void set_child(page_t* internal_page, pagenum_t idx, pagenum_t child);
    }
    namespace leaf {
        void set_new_leaf_page(page_t* leaf_page);
        void update_free_space(page_t* leaf_page, slotnum_t size);
        void set_free_space(page_t* leaf_page, pagenum_t free_space);
        void set_slot(page_t* leaf_page, slotnum_t slot_num, const slot_t* slot);
        void set_record(page_t* leaf_page, slotnum_t offset, const char* value, uint16_t size);
        void get_record(const page_t* leaf_page, slotnum_t offset, char* value, uint16_t size);
        void set_right_sibling(page_t* leaf_page, pagenum_t right_sibling);
        pagenum_t get_free_space(const page_t* leaf_page);
        pagenum_t get_right_sibling(const page_t* leaf_page);
        int64_t get_key(const page_t* leaf_page, slotnum_t slot_num);
        slotnum_t get_record_size(const page_t* leaf_page, slotnum_t slot_num);
        slotnum_t get_offset(const page_t* leaf_page, slotnum_t slot_num);
    }
}
```
* Interfaces are splitted into three different page types. (Header / Internal / Leaf)
* Functions are implemented by ```memcpy()``` function.
## Slot I/O Implementation
```cpp
namespace slot_io {
    void read_slot(const page_t* page, slotnum_t slot_num, slot_t* slot);
    void set_new_slot(slot_t* slot, int64_t key, slotnum_t size, slotnum_t offset);
    void set_offset(slot_t* slot, slotnum_t offset);
    slotnum_t get_record_size(const slot_t* slot);
    slotnum_t get_offset(const slot_t* slot);
    int64_t get_key(const slot_t* slot);
}
```
* Provides the slot I/O interface.
---
# On-Disk B+tree Implementation
* This implementation is heaviliy based on ```bpt.cc```.
## Utility Functions + Struct
### 0. comparison struct (used for sort & temp vector)
```cpp
struct comparison_struct {
    slot_t slot;
    std::string record;

    bool operator<(const comparison_struct& other) const {
        int64_t key1 = slot_io::get_key(&slot);
        int64_t key2 = slot_io::get_key(&other.slot);
        return key1 < key2;
    }
};
```
---
```
/* Util Functions */
slotnum_t cut_leaf(page_t* leaf);
slotnum_t cut_internal();
pagenum_t get_left_idx(int64_t table_id, pagenum_t parent, pagenum_t left);
pagenum_t get_neighbor_idx(int64_t table_id, pagenum_t node);
```
### 1. ```slotnum_t cut_leaf(page_t* leaf)```
* Cut leaf node into half of its size.
* Implementation : Calculate a summation of record size until it is larger than (PAGE_SIZE - PAGE_HEADER_SIZE) / 2. And return idx at that point.
### 2. ```slotnum_t cut_internal()```
* Cut internal node into half.
* Implementation : Return INTERNAL_ORDER / 2.
### 3. ```pagenum_t get_left_idx(int64_t table_id, pagenum_t parent, pagenum_t left)```
* Get a index number of 'left' page which is obtained from the 'parent' page.
* Implementation : Iterate a children list until this function finds left page number.
### 4. ```pagenum_t get_neighbor_idx(int64_t table_id, pagenum_t node)```
* Get a left neighbor node's index number from iterating parent page of current node.
* Implementation : Iterate a children list until this function finds current node page number. And return ```i - 1```th index.

## Find
```
/* Find */
pagenum_t find_leaf(int64_t table_id, pagenum_t root, int64_t key);
std::pair<pagenum_t, slotnum_t> find(int64_t table_id, pagenum_t root, int64_t key);
```
### 1. ```pagenum_t find_leaf(int64_t table_id, pagenum_t root, int64_t key)```
* Find the leaf node's page number.
* Implementation : Find a proper location to our key until it gets to leaf node and return that leaf page number.
### 2. ```std::pair<pagenum_t, slotnum_t> find(int64_t table_id, pagenum_t root, int64_t key)```
* Find a key record location (return value : [leaf page #, slot #])
* Implementation : Use the find_leaf function to get leaf page #. Find proper slot by using key. Return a pair of leaf page # and slot #.
## Insertion
```cpp
/* Insertion */
pagenum_t make_internal_node(int64_t table_id);
pagenum_t make_leaf(int64_t table_id);
pagenum_t insert_into_leaf(int64_t table_id, pagenum_t leaf, int64_t key, const char* value, uint16_t size);
pagenum_t insert_into_leaf_after_splitting(int64_t table_id, pagenum_t root, pagenum_t leaf, int64_t key, const char* value, uint16_t size);
pagenum_t insert_into_node(int64_t table_id, pagenum_t root, pagenum_t node, slotnum_t left_idx, int64_t key, pagenum_t right);
pagenum_t insert_into_node_after_splitting(int64_t table_id, pagenum_t root, pagenum_t old_node, pagenum_t left_index, int64_t key, pagenum_t right);
pagenum_t insert_into_parent(int64_t table_id, pagenum_t root, pagenum_t left, int64_t key, pagenum_t right);
pagenum_t insert_into_new_root(int64_t table_id, pagenum_t left, int64_t key, pagenum_t right);
pagenum_t start_new_tree(int64_t table_id, int64_t key, const char* value, uint16_t size);
pagenum_t insert(int64_t table_id, pagenum_t root, int64_t key, const char* value, uint16_t size);
```
### 1. ```pagenum_t make_internal_node(int64_t table_id)```
* Make internal node.
* Implementation : Call ```page_io::internal::set_new_internal_page()``` function to set internal page. 
### 2. ```pagenum_t make_leaf_node(int64_t table_id)```
* Make internal node.
* Implementation : Call ```page_io::leaf::set_new_leaf_page()``` function to set leaf page. 
### 3. ```pagenum_t insert_into_leaf(int64_t table_id, pagenum_t leaf, int64_t key, const char* value, uint16_t size)```
* Insert key and value into leaf page.
* Implementation : Collect all slots and values including ```key``` and ```value``` into vector. Sort the vector using ```std::sort()``` and set slots and values from start.
### 4. ```pagenum_t insert_into_leaf_after_splitting(int64_t table_id, pagenum_t root, pagenum_t leaf, int64_t key, const char* value, uint16_t size)```
* Insert key and value into leaf page and split a page.
* Implementation : Using temp vectors to set proper location to insert. Get split point by ```cut_leaf()```. Split the leaf page into two. Set a right sibling and a parent properly. Lastly, call ```insert_into_parent()``` function to insert new key into its parent.
### 5. ```pagenum_t insert_into_node(int64_t table_id, pagenum_t root, pagenum_t node, slotnum_t left_idx, int64_t key, pagenum_t right)```
* Insert a key into internal page.
* Implementation : Shift branch factors to right. Insert a key into ```left_idx``` and insert a page number into ```left_idx + 1```.
### 6. ```pagenum_t insert_into_node_after_splitting(int64_t table_id, pagenum_t root, pagenum_t old_node, pagenum_t left_index, int64_t key, pagenum_t right)```
* Split a internal page into two pages. 
* Implementation : Collect all keys and page numbers into vector. Get a split point by ```cut_internal()```. Split the internal pages into two.
Set child's parent to right internal page. Lastly, call ```insert_into_parent()```.
### 7. ```pagenum_t insert_into_parent(int64_t table_id, pagenum_t root, pagenum_t left, int64_t key, pagenum_t right)```
* Insert a key into parent.
* Implementation :
    * Case 1. New root -> Call ```insert_into_new_root()```
    * Case 2. Enough room for new key -> Call ```insert_into_node()```
    * Case 3. Should be split -> Call ```insert_into_node_after_splitting()```
### 8. ```pagenum_t insert_into_new_root(int64_t table_id, pagenum_t left, int64_t key, pagenum_t right)```
* Insert key into new root page.
* Implementation : Make a new internal node and set child to left and right. Also, set the key to root. Change root page number at header page.
### 9. ```pagenum_t start_new_tree(int64_t table_id, int64_t key, const char* value, uint16_t size)```
* Make a new tree with key and value.
* Implementation : Make a new leaf node. Set the key and value. Change root page to new root.
### 10. ```pagenum_t insert(int64_t table_id, pagenum_t root, int64_t key, const char* value, uint16_t size)```
* Master insertion function. 
* Implementation :
    * Case : Key exists -> return root
    * Case : No tree -> start new tree
    * Case : Room for value -> insert into leaf
    * Case : No room for value -> insert and split

## Deletion
```cpp
/* Deletion */
pagenum_t adjust_root(int64_t table_id, pagenum_t root);
pagenum_t merge_nodes(int64_t table_id, pagenum_t root, pagenum_t node, pagenum_t neighbor, pagenum_t neighbor_idx, int64_t prime_key);
pagenum_t redistribute_nodes(int64_t table_id, pagenum_t root, pagenum_t node, pagenum_t neighbor, pagenum_t neighbor_idx, pagenum_t prime_key_idx, int64_t prime_key);
pagenum_t remove_entry_from_node(int64_t table_id, int64_t key, pagenum_t node);
pagenum_t delete_entry(int64_t table_id, pagenum_t root, pagenum_t node, int64_t key);
pagenum_t master_delete(int64_t table_id, pagenum_t root, int64_t key);
```
### 1. ```pagenum_t adjust_root(int64_t table_id, pagenum_t root)```
* Adjust root node.
* Implementation : Check the number of key. If key exists, return.
Else, check whether this node is leaf. If leaf, change header's root page number to zero. Else, pull its child to root node, and change header's root page number to child node page number.

### 2. ```pagenum_t merge_nodes(int64_t table_id, pagenum_t root, pagenum_t node, pagenum_t neighbor, pagenum_t neighbor_idx, int64_t prime_key)```
* Merge two nodes. 
* Implementation : 
    * Case : Leaf node
        * Move key/values to neighbor.
        * Set a right sibling properly.
    * Case : Internal node
        * Move key/child to neighbor.
        * Set child's parent to neighbor.

### 3. ```pagenum_t redistribute_nodes(int64_t table_id, pagenum_t root, pagenum_t node, pagenum_t neighbor, pagenum_t neighbor_idx, pagenum_t prime_key_idx, int64_t prime_key)```
* Redistribute key/value to neighbor node.
* Implementation :
    * Move one entry to node.
    * Re-assign offset/value/key.. etc properly.

### 4. ```pagenum_t remove_entry_from_node(int64_t table_id, int64_t key, pagenum_t node)```
* Remove entry at node page.
* Implementation : 
    * Case : Leaf node
        * Delete corresponding key/value and pack the page.
    * Case : Internal node
        * Delete corresponding key/child and pack the page.

### 5. ```pagenum_t delete_entry(int64_t table_id, pagenum_t root, pagenum_t node, int64_t key)```
* Control function of delete.
* Check conditions to determine merge or redistribute.
* Implementation : 
    * Case : Root -> adjust root
    * Case : Internal node and the key count is bigger than min -> return root
    * Case : Leaf node and no need to struct modification -> return root
    * Case : Internal node and the key count is smaller than min ->
         * Merge (count of keys is lower than a internal order value.)
         * Redistribute (count of keys is bigger than the internal order value.)
    * Case : Leaf node and mergeable -> Call ```merge_nodes()```
    * Case : Leaf node and non-mergeable -> Call ```redistribute_nodes()``` until it statisfies B+tree condition.
        
---
# DB APIs
### 1. ```int64_t open_table(const char* pathname)```
* Open a table.
* Pathnames are managed by global variable ```opened_file_paths``` to prevent double open.
* Max table count is 20, so if caller trys to open more than 20 tables, function returns an error value(-1).

### 2. ```int db_insert(int64_t table_id, int64_t key, const char* value, uint16_t val_size)```
* Insert key/value into DB.
* Check the value size is in proper range.

### 3. ```int db_find(int64_t table_id, int64_t key, char* ret_val, uint16_t* val_size)```
* Find key and save its value to ```ret_val``` and size to ```val_size```

### 4. ```int db_delete(int64_t table_id, int64_t key)```
* Delete the key.

### 5. ```int db_scan(int64_t table_id, int64_t begin_key, int64_t end_key, std::vector<int64_t>* keys, std::vector<char*>* values, std::vector<uint16_t>* val_sizes)```
* Scan from ```begin_key``` to ```end_key```.
* Store finds into keys, values and val_sizes.

### 6. ```int init_db()```
* Initialize DB.
* In this implementation, function does nothing.

### 7. ```int shutdown_db()```
* Close all table files.
---
# Google Tests
## ```on-disk-bpt-test.cc```
---
* Test1 : Double file open(same file can't open twice.) test.
---
* Test2 : db_scan() test. with 1000 keys.
---
* Test3 : Insert 100'000 keys and delete all and insert 100'000 keys again test.
---
* Test4 : Insert 100 keys test.
* Test5 : Delete 100 keys test.
---
* Test6 : Insert 10000 keys test.
* Test7 : Delete 10000 keys test.
---
* Test8 : Insert 100'000 keys test.
* Test9 : Delete 100'000 keys test.
---
* Test10 : Insert 100'000 keys in random order test.
* Test11 : Delete 100'000 keys in random order test.
---