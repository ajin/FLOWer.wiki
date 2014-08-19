## Storage location
FLOWer case files are stored in the `<server>/storage/1` directory, which is a directory that FLOWer automatically generates as a sub directory to the directory based on the created case identification. 

The top directory of this storage directory consists of a various number. In this tree you will find a hexadecimal notation of the class id and object id in 8 hexadecimal ciphers (see `ServerGuide.pdf` manual). Following `SQL` query will translate the class id and object id into a storage path. 

```SQL
select '1/'||ltrim(to_char(:class_id, 'XXXXX'))||'/'||
       substr(lpad(ltrim(to_char(:object_id, 'XXXXXXXX')), 8, '0'), 1, 3)||'/'||
       substr(lpad(ltrim(to_char(:object_id, 'XXXXXXXX')), 8, '0'), 4, 3)||'/'||
       substr(lpad(ltrim(to_char(:object_id, 'XXXXXXXX')), 8, '0'), 7, 2) storage from dual;
```

### Status and History files
There are various files stored within a case identification storage directory. The `status` file contains information about the current state of the case. The `history` file shows the audit trails; the history of a case. 

As `ServerGuide.pdf` mentioned, if a case has crashed while performing, it is possible that this directory will have more than one `status` file. 