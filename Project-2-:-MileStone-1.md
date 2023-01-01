# Project 2 : MileStone 1
## Page IO / File IO
```cpp
namespace db_io {
    namespace page_io {
        // Read a page(pagenum) from file(fd) into buffer(dest)
        void read_page(int fd, pagenum_t pagenum, void* dest);
        // Write a src to page(pagenum) of file(fd)
        void write_page(int fd, pagenum_t pagenum, const page_t* src);
        /* 
        Set header page of file(fd), 
        [0] = magic number(2022), 
        [1] = next page number(next_free_page), 
        [2] = number of pages(page_cnt)
        */
        void set_header_page(int fd, pagenum_t next_free_page, pagenum_t page_cnt);
        // Make more free pages(new_page_cnt) of file(fd) from (start_page) where total number of pages is (total_cnt)
        void make_free_pages(int fd, pagenum_t start_pagenum, pagenum_t new_page_cnt, pagenum_t total_cnt);
        // Get next free page number of file(fd) from page(pagenum)
        pagenum_t get_next_free_page(int fd, pagenum_t pagenum);
        // Get total page count from header page where file is (fd).
        pagenum_t get_page_count(int fd);
    }
    namespace file_io {
        // Check validity of the magic number of a current file(fd)
        bool is_valid_magic_number(int fd);
        // Doubling size of the file(fd)
        void extend_file(int fd);
    }
}
```
### Page I/O Implementations
```void read_page(int, pagenum_t, void*)```
```cpp
void read_page(int fd, pagenum_t pagenum, void* dest) {
    pread(fd, dest, PAGE_SIZE, pagenum * PAGE_SIZE);
}
```
* Read 'pagenum' page (offset = pagenum * PAGE_SIZE) by ```pread()```.
* Type of 'dest' is ```void*``` because of flexibility of data control.

```void write_page(int, pagenum_t, const page_t*)```
```cpp
void write_page(int fd, pagenum_t pagenum, const page_t* src) {
    pwrite(fd, src->data, PAGE_SIZE, pagenum * PAGE_SIZE);
    sync();
}
```
* Write 'src' page to 'pagenum' page by ```pwrite()```.
* Call ```sync()``` to synchronize disk I/O.

```void set_header_page(int, pagenum_t, pagenum_t)```
```cpp 
void set_header_page(int fd, pagenum_t next_free_page, pagenum_t page_cnt) {
    page_t header_page;

    pagenum_t magic_number = MAGIC_NUMBER;

    memcpy(header_page.data, &magic_number, sizeof(pagenum_t));
    memcpy(header_page.data + sizeof(pagenum_t), &next_free_page, sizeof(pagenum_t));
    memcpy(header_page.data + sizeof(pagenum_t) * 2, &page_cnt, sizeof(pagenum_t));

    write_page(fd, 0, &header_page);
}
```
* Set header page info by copying memory at byte level (by ```memcpy()```).

```void make_free_pages(int, pagenum_t, pagenum_t, pagenum_t)```
```cpp
void make_free_pages(int fd, pagenum_t start_pagenum, pagenum_t new_page_cnt, pagenum_t total_cnt) {
    page_t free_page;
    for(pagenum_t i = start_pagenum; i < start_pagenum + new_page_cnt; i++) {
        pagenum_t next_free_page = (i + 1) % total_cnt;
        memcpy(free_page.data, &next_free_page, sizeof(pagenum_t));
        write_page(fd, i, &free_page);
    }
}
```
* Make 'new_page_cnt' more pages start from 'start_pagenum' page where the total count of the current file is 'total_cnt'.
* Set next free page number info iteratively.
* Next free page number is ```(i + 1) MOD total_cnt```. Because, last page should point next free page as zero.
* Set page info with byte level memory copy function (```memcpy()```).

```pagenum_t get_next_free_page(int, pagenum_t)```
```cpp
pagenum_t get_next_free_page(int fd, pagenum_t pagenum) {
    pagenum_t* buf = (pagenum_t*)malloc(PAGE_SIZE);
    int idx = (pagenum == 0);
    read_page(fd, pagenum, buf);
    pagenum_t next_free_page = buf[idx];
    free(buf);
    return next_free_page;
}
```
* Get next free page number from 'pagenum' page.
* If, 'pagenum' equals to zero, set idx to be 1 to get right info. (Because 'pagenum = 0' means header page.)
* Using temporary buffer(=buf, ```pagenum_t``` type) to get information from page.

```pagenum_t get_page_count(int)```
```cpp
pagenum_t get_page_count(int fd) {
    pagenum_t* buf = (pagenum_t*)malloc(PAGE_SIZE);
    read_page(fd, 0, buf);
    pagenum_t page_cnt = buf[2];
    free(buf);
    return page_cnt;
}
```
* Get total page count of current file.
* Using temporary buffer(=buf, ```pagenum_t``` type) to get information from page.

### File I/O Implementations
```bool is_valid_magic_number(int)```
```cpp
bool is_valid_magic_number(int fd) {
    pagenum_t* buf = (pagenum_t*)malloc(PAGE_SIZE);
    page_io::read_page(fd, 0, buf);
    pagenum_t magic_number = buf[0];
    return magic_number == MAGIC_NUMBER;
    free(buf);
}
```
* Check current file's MAGIC NUMBER.
* Read header page by (```db_io::page_io::read_page()```) and check whether it is valid value.

```void extend_file(int)```
```cpp
void extend_file(int fd) {
    pagenum_t* buf = (pagenum_t*)malloc(PAGE_SIZE);
    page_io::read_page(fd, 0, buf);
            
    pagenum_t num_pages = buf[2];
    page_io::set_header_page(fd, num_pages, 2 * num_pages);
    page_io::make_free_pages(fd, num_pages, num_pages, 2 * num_pages);
    free(buf);
}
```
* Double the current file size.
---

## Disk Space Manager APIs
#### 1. ```int file_open_database_file(const char*)```

> Open existing DB file. If, DB file does not exist, create a file whose size is 10MiB. Returns 'file descripter(*fd*)' value.

* Implementation :
    1. Try to open *'pathname'* file with open function.
    2. If file descriptor is a negative value, make new file.
        1. Set header page.
        2. Make 2559 more pages.
    3. Check the magic number whether it is valid.
    4. Add opened file descriptor value to 'opened_file' vector. 

#### 2. ```pagenum_t file_alloc_page(int)```

> Allocate free page number on current file(*fd*).
> 
> If the file is full, **double** the size of it.
>
> Returns **allocated page number**.

* Implementation :
    1. Get next free page number from header page.
    2. If there is no more free page, extend current file size to double.
    3. Get new next free page which should become header page's next free page number from 'next_free_page' page.
    4. Modify header page info.
    5. Returns free page number.

#### 3. ```void file_free_page(int, pagenum_t)```

> Free *pagenum* page from current file(*fd*).

* Implementation :
    1. Get header page info (next free page number and total count of pages).
    2. Modify header page info (change current next free page to 'pagenum').
    3. Set next free page number on freed page('pagenum').
* Additional explanation :
    * Let 'a' be a next free page number of the header page.
    * Then, initial state of header page's link is like "header -> 'a' -> somewhere".
    * We want to free 'pagenum' page. So, link state should be like this "header -> 'pagenum' -> 'a' -> somewhere".

#### 4. ```void file_read_page(int, pagenum_t, struct page_t*)```

> Read *pagenum* page through a buffer(*dest*), where file is *fd*.

* Implementation :
    1. Read 'pagenum' page by 'dest' buffer.

#### 5. ```void file_write_page(int, pagenum_t, const struct page_t*)```

> Write *src* page data to *pagenum* page, where file is *fd*.

* Implementation :
    1. Write 'src' page to 'pagenum' page.

#### 6. ```void file_close_database_file()```

> Close **all** opened files.

* Implementation :
    1. Get all elements from 'opened_file' vector.
    2. Close all.

## Google Tests
* The test file is only available on google test. (When the testing is finished, the test file is deleted by ```remove()```)

#### 1. FileInitTest.HandlesInitialization
* Check the size of the generated file is 10MiB.
    * Implementation :
    * Call ```lseek()``` to get where the pointer of EOF.
    * Return the EOF offset.
* And check the count of total pages in file. Get total page number from header page and compare to INITIAL_DB_FILE_SIZE / PAGE_SIZE.
* Check opened file has valid file descriptor value.

#### 2. PageTest.HandlesPageAllocation
* Check ```file_alloc_page()``` and ```file_free_page()``` works properly.
    * Implementation :
    * If freed page number has not been found on remained free page list, this means it works properly otherwise it doesn't.

#### 3. PageIOTest.CheckReadWriteOperation
* Check ```file_write_page()``` and ```file_read_page()``` works properly.
    * Implementation :
    * Fill a page with character 'a' and write it on the allocated page.
    * Read allocated page and compare it with 'a' filled page (by ```memcpy()```)

#### 4.PageIOTest.AdvancedWritingTest
* Check ```file_write_page()``` and ```file_read_page()``` works properly with some arbitrary string.
    * Implementation :
    * Fill a page with a arbitrary string setted by me and write it on the allocated page.
    * Read allocated page and compare it with previous page which was setted by me.

#### 5.FileDoublingTest.CheckFileDoubling
* Check doubling file works properly.
    * Implementation :
    * Allocate all free 2559 pages.
    * Allocate one more page and check file size is equal to **2 * INITIAL_DB_FILE_SIZE**