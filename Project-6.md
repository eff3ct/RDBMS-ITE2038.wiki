---
THIS IMPLEMENTATION IS BASED ON PROJECT 5 MILESTONE 1
---
# Project 6
## Recovery
---
## Analysis Pass
* The analysis pass is executed by ```int LogBufferManager::analyze_log()```
* I used ```std::set``` to seperate winner and loser trxs.
    * If current log is begin log, I insert trx id into set.
    * If current log is commit log or rollback log, then I erase trx id from set and insert it into winner trx set.
* If final trx set is empty, it means there is no loser trx so i did return 0.
   * And reset log file because previous log is not required.
* Else, it means current DB state should be recovered therefore i did return 1.

## Redo Pass
* The redo pass is executed by ```void LogBufferManager::redo_pass()```
* It scans log file from beginning and rollbacks all log.
* If current log's LSN is smaller than or equals to page LSN, then do a consider-redo.
* Else, do a redo based on the log.

## Undo Pass
* The undo pass is executed by ```void LogBufferManager::undo_pass()```
* It scans log file from end of it.
* If, current log is update log, I undo that log and wrote CLR for it.
* If, current log is begin log, then I wrote rollback log.

### End of Recovery.
* I did flush all log ang logmsg.
---

## Simple test result
### ```simple_recovery_test.cc```
* Make a random table -> Crash on update only transaction -> Recovery
---
```
[ANALYSIS] Analysis pass start
[ANALYSIS] Analysis success. Winner: 1, Loser: 2
[REDO] Redo pass start
LSN 0 [BEGIN] Transaction id 1
LSN 28 [COMMIT] Transaction id 1
LSN 56 [BEGIN] Transaction id 2
LSN 84 [CONSIDER-REDO] Transaction id 2
LSN 332 [CONSIDER-REDO] Transaction id 2
LSN 580 [CONSIDER-REDO] Transaction id 2
LSN 828 [CONSIDER-REDO] Transaction id 2
LSN 1076 [CONSIDER-REDO] Transaction id 2
LSN 1324 [CONSIDER-REDO] Transaction id 2
LSN 1572 [CONSIDER-REDO] Transaction id 2
LSN 1820 [CONSIDER-REDO] Transaction id 2
LSN 2068 [CONSIDER-REDO] Transaction id 2
[REDO] Redo pass end
[UNDO] Undo pass start
LSN 2068 [UPDATE] Transaction id 2 undo apply
LSN 1820 [UPDATE] Transaction id 2 undo apply
LSN 1572 [UPDATE] Transaction id 2 undo apply
LSN 1324 [UPDATE] Transaction id 2 undo apply
LSN 1076 [UPDATE] Transaction id 2 undo apply
LSN 828 [UPDATE] Transaction id 2 undo apply
LSN 580 [UPDATE] Transaction id 2 undo apply
LSN 332 [UPDATE] Transaction id 2 undo apply
LSN 84 [UPDATE] Transaction id 2 undo apply
LSN 56 [BEGIN] Transaction id 2
[UNDO] Undo pass end
```
---
* Each pass executed correctly on this very simple test.

## Log Class
### ```log_t```
* Abstract class for each logs.
* Each log class override ```void write_log(int fd)``` function.
### ```begin_log_t, commit_log_t, rollback_log_t, update_log_t, compensate_log_t```
* Each class inherits ```log_t```

## LogBufferManager
* Manages all log instances.
* Recovery process occured in its function.
