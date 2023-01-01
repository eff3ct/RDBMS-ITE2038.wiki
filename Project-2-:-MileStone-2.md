# Project 2 : MileStone 2
## An Analysis of Insertion / Deletion
### Insertion
![bpt-insertion-analysis](https://user-images.githubusercontent.com/25074844/210176817-da6b935c-54e1-4e26-a928-9d976ccd77e4.png)
### Deletion
![bpt-deletion-analysis](https://user-images.githubusercontent.com/25074844/210176822-6df6bb00-01f3-463f-b029-b7248fb6519c.png)

---

## Flow of Structure Modification
### Split
* **Split** operation occurs when the data is inserted.
* When the number of keys is larger than max capacity, split operation should occur to satisfy B+tree condition.
    1. Check the count of keys whether it has been overflowed.
    2. If it has been overflowed, split operation should occur.
    3. Select a key which located in middle of them, and split this node into two nodes.
    4. And insert a key value to its parent node.
    5. At the parent node, check the count of keys whether it has been overflowed.
    6. Repeat this process until it statisfies B+tree condition.
### Merge 
* **Merge** operation occurs when the data is deleted. (in bpt.cc ```coalesce_nodes()```)
* When the number of keys is smaller than min value, merge operation should occur to statisfy B+tree condition.
    1. Check the count of keys whether it is smaller than min value.
    2. If it is smaller than min value, merge operation should occur.
    3. See its neighbor node to check whether it is possible to merge.
    4. Merge current node to neighbor node.
    5. Delete entry from its parent node.
    6. Repeat this process until it satisfies B+tree condition.

*Both flows are described well on above pictures. (Flow charts of Insertion and Deletion)*

---

## Required Changes for Building On-disk B+tree
* In In-memory B+tree, each node is implemented by ```struct node```, and each data location is represented with ```pointers```.
* To implement on-disk based B+tree, this point should be fixed by ```page``` structure.
    * Define page structures like header page, free page, leaf page and internal page.
* Our system should support variable length record, so record structure should be changed.
* I/O calls should change to Disk Space Manger APIs.