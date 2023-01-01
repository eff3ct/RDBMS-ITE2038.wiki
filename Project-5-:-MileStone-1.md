---
I didn't implement up to milestone 2 because milestone 1 deadlock test failed.

Also, this version of implementation doesn't support deadlock detection correctly.

Thank you. :)

---

# Project 5 : MileStone 1
---
## Overall structure of current implementation.
![image](https://user-images.githubusercontent.com/25074844/210176903-afe9e770-8feb-47d2-840e-fab4ac0570fb.png)
![image](https://user-images.githubusercontent.com/25074844/210176905-2efa4d14-2603-4138-b6f6-d839507ad806.png)

---
## Lock Mode
### Shared Lock
* Shared lock is defined in ```lock_table.h``` by macro which represents 0. (```SHARED_LOCK```)
* Multiple threads can aquire a same record shared lock concurrently.

### Exclusive lock
* Shared lock is defined in ```lock_table.h``` by macro which represents 1. (```EXCLUSIVE_LOCK```)
* ONLY one thread can aquire a record exclusive lock at one time, the others should wait for signal.

---
## Deadlock detection
* This implementation failed to implement deadlock detection correctly.
* It falls into lost wake-up state by unknown reason (all threads are waiting for ```trx_manager_latch```)
* Therefore, below explanations may not be correct.
### DFS cycle detection algorithm
* Deadlock detection can be implemented by cycle detection on wait-for graph.
* Current implementation find a cycle on the wait-for graph.
* I implement it by iterative DFS cycle detection algorithm.
```cpp
std::set<int> visited;
    visited.insert(trx_id);

    std::stack<std::pair<int, int>> dfs_stk;
    dfs_stk.push({ trx_id, trx_id });
    while(!dfs_stk.empty()) {
        int prev = dfs_stk.top().first;
        int curr = dfs_stk.top().second;

        dfs_stk.pop();

        if(prev != curr) {
            if(trx_id == curr) return true;
            if(visited.find(curr) != visited.end()) continue;
        } 

        visited.insert(curr);

        for(const int& next : trx_adj[curr]) {
            dfs_stk.push({ curr, next });
        }
    }

    return false;
```
* In brief, it checks whether ```curr``` node is same as ```trx_id``` to determine cycle.

---
## Abort and rollback
### Log for rollback.
* I record all write actions into ```log_t``` structure.
* ```log_t``` records 'value', 'record_id', 'page_id', 'table_id', 'value size'.
* I store the log into relevant stack.

### Rollback
* When abort has occured by deadlock detection, rollback would start.
* Rollback has implemented by ```TrxManager::undo_actions()``` using above ```log_t``` stack.
* Until stack is empty, it records all of logs into DB.

## Transaction Manager
### ```trx.cc```
```cpp
// Transaction Manager
class TrxManager {
    private:
        struct log_t {
            std::string old_value;
            int old_val_size;
            int64_t table_id;
            pagenum_t page_id;
            slotnum_t slot_num;
        };
        
        std::unordered_map<int, lock_t*> trx_table;
        std::map<int, std::set<int>> trx_adj;
        std::map<int, std::stack<log_t>> trx_log_table;

        void remove_trx_node(int trx_id);
        void undo_actions(int trx_id);
        
    public:
        // initialize transaction manager
        void init();
        // print adj
        void print_adj();
        // add log
        void add_log_to_trx(int64_t table_id, pagenum_t page_id, slotnum_t slot_num, int trx_id);
        // update wait for graph
        void update_graph(lock_t* lock);
        // check cycle
        bool is_deadlock(int trx_id);
        // Add transaction to trx_table
        void start_trx(int trx_id);
        // Add action on trx_id
        void add_action(int trx_id, lock_t* lock_obj);
        // Remove transaction from trx_table
        void remove_trx(int trx_id);
        // Abort transaction
        void abort_trx(int trx_id);
};
```
### private field
* ```log_t``` is a internal struct that is used for logging update operations. (to undo when abort has occured.)
* ```trx_table``` is a transaction table.
* ```trx_adj``` is a adjacency list for wait-for graph. This implementation uses ```std::map<int, std::set<int>>```.
* ```trx_log_table``` logs every update operations. Using a stack to implement undo easily.
* ```void remove_trx_node(int trx_id)``` removes all ```trx_id``` related edges and node from ```trx_adj```.
* ```void undo_actions(int trx_id)``` undo all actions when abort has occured due to a deadlock.
### public field
* ```void init()``` initialize the transaction table, wait-for graph and log stack.
* ```void print_adj()``` shows the graph connection status(util function).
* ```void add_log_to_trx(int64_t table_id, pagenum_t page_id, slotnum_t slot_num, int trx_id)``` adds a update log to stack.
* ```void update_graph(lock_t* lock)``` updates wait-for graph.
    * It check in-front of ```lock``` and add relevant edges.
* ```bool is_deadlock(int trx_id)``` check a deadlock(cycle detection on the wait-for graph). It calls dfs cycle detection inside.
* ```void start_trx(int trx_id)``` starts transaction.
* ```void add_action(int trx_id, lock_t* lock_obj)``` add S / X lock to the transaction table.
* ```void remove_trx(int trx_id)``` removes a transaction from transaction table.
* ```void abort_trx(int trx_id)``` aborts a transaction.
---
### trx.cc APIs
* ```int trx_begin()``` : Begin a transaction.
    * Return : Unique transaction id(>0).
    * Implementation : It calls ```TrxManager::start_trx()``` which adds a transaction table entry.
* ```int trx_commit(int)``` : Commit a transaction.
    * Return : Commited transaction id.
    * Implementation : It calls ```TrxManager::remove_trx()``` which removes all of locks related to ```trx_id``` and deletes transaction table entry.
* ```int trx_get_lock(int64_t, pagenum_t, slot_num, int, int)``` : Try to get a lock and add it into transaction table.
    * Return : If success return 0, else return -1.
    * Implemetation : Acquire lock first, and add it to a transaction table. Check deadlock to determine abortion. Check conflict operations to determine current thread should sleep. Last, add a log to a stack.
---

## Lock Table
### ```lock_t```
```cpp
struct lock_t {
    lock_t* prev;
    lock_t* next;
    lock_table_entry_t* sentinel;
    pthread_cond_t cond;
    int lock_mode;
    pagenum_t record_id;
    lock_t* next_trx_lock_obj;
    int owner_trx_id;

    lock_t() {
        prev = nullptr;
        next = nullptr;
        sentinel = nullptr;
        cond = PTHREAD_COND_INITIALIZER;
        lock_mode = -1;
        record_id = -1;
        next_trx_lock_obj = nullptr;
        owner_trx_id = -1;
    }

    lock_t(pagenum_t record_id, int trx_id, int lock_mode) {
        prev = nullptr;
        next = nullptr;
        sentinel = nullptr;
        cond = PTHREAD_COND_INITIALIZER;
        this->lock_mode = lock_mode;
        this->record_id = record_id;
        this->owner_trx_id = trx_id;
        this->next_trx_lock_obj = nullptr;
    }
};
```
* ```is_pinned``` has been replaced by ```pthread_cond_t cond```.
* Some members are added for project 5 specification.

### lock_table.cc
* ```void unlink_and_wake_threads(lock_t* lock_obj)``` : wake threads by ```pthread_cond_signal()``` and unlink ```lock_obj``` from lock table.
* ```bool is_conflict(lock_t* lock_obj)``` : check conflict (S<-X / X<-X / X<-S)
* ```lock_t* lock_acquire(int64_t table_io, pagenum_t page_id, int64_t key, int trx_id, int lock_mode)``` : Insert lock into lock table. If lock is already existing, it returns ```nullptr```. Also, if current lock mode is X and S lock is already existing in lock table, convert S lock into X lock.
* ```int lock_release(lock_t* lock_obj)``` : call ```unlink_and_wake_threads()``` internally.

## Buffer
* buffer latch, buffer page latch has been added.
* ```find_victim()``` has implemented by ```pthread_mutex_trylock()```.




