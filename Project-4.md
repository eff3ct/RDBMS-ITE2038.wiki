# Project 4
## Lock Table
---
## Structures
### ```lock_t``` stucture
```cpp
struct lock_t {
    lock_t* prev;
    lock_t* next;
    lock_table_entry_t* sentinel;
    pthread_cond_t cond; // condition variable for current lock object.

    lock_t(); // constructor
};
``` 
### ```lock_table_entry_t``` structure
```cpp
struct lock_table_entry_t {
    int64_t table_id;
    int64_t record_id;
    lock_t* head;
    lock_t* tail;

    lock_table_entry_t(int64_t table_id, int64_t record_id) // constructor
};
```
* ```lock_table_entry_t``` is a structure that is used for a lock table(hash table)
## Global Variables
### ```lock_table```
```cpp
std::unordered_map<int64_t, lock_table_entry_t*> lock_table;
```
* ```lock_table``` is a hash table which is implemented by ```std::unordered_map```
* It uses ```int64_t``` as key, ```lock_table_entry_t``` pointer as value.
### ```lock_table_latch```
```cpp
pthread_mutex_t lock_table_latch;
```
* This variable is a latch(mutex) for lock table.

## APIs
### ```int init_lock_table()```
* Initialize the lock table.
* In this implementation, it only initialize ```lock_table_latch``` by ```PTHREAD_MUTEX_INITIALIZER```.

### ```lock_t* lock_acquire(int64_t table_id, int64_t key)```
* Get a lock of {table_id, key} entry.
* This implementation converts {table_id, key} pair into one key.
    * Implementation : Shift table_id to 32 bits left, and bitwise-OR the key into it.
* If there's no object in the lock table, then it acquires lock and return a pointer of object.
* Else, a thread waits until its predecessor wake it up.

### ```int lock_release(lock_t* lock_obj)```
* Release a lock.
* If there is a successor, then current thread wakes it up.

