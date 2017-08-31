### Compiler installation problems

If you see the following, you need to install BerkeleyDB STL headers, or tell R where to find them:

```
* installing *source* package ‘PeakSegPipeline’ ...
** libs
g++ -std=c++0x -I/home/thocking/lib64/R/include -DNDEBUG  -I/usr/local/include    -fpic  -g -O2 -c PeakSegFPOPLog.cpp -o PeakSegFPOPLog.o
PeakSegFPOPLog.cpp:10:26: error: dbstl_vector.h: No such file or directory
PeakSegFPOPLog.cpp: In function ‘int PeakSegFPOP_disk(char*, char*)’:
PeakSegFPOPLog.cpp:149: error: ‘dbstl’ has not been declared
PeakSegFPOPLog.cpp:149: error: expected primary-expression before ‘>’ token
PeakSegFPOPLog.cpp:149: error: ‘funTraits’ was not declared in this scope
PeakSegFPOPLog.cpp:150: error: ‘dbstl’ has not been declared
PeakSegFPOPLog.cpp:150: error: expected primary-expression before ‘>’ token
PeakSegFPOPLog.cpp:150: error: ‘::instance’ has not been declared
PeakSegFPOPLog.cpp:156: error: ‘DbEnv’ was not declared in this scope
PeakSegFPOPLog.cpp:156: error: ‘env’ was not declared in this scope
PeakSegFPOPLog.cpp:157: error: ‘Db’ was not declared in this scope
PeakSegFPOPLog.cpp:157: error: ‘db’ was not declared in this scope
PeakSegFPOPLog.cpp:157: error: ‘dbstl’ has not been declared
PeakSegFPOPLog.cpp:157: error: ‘DB_RECNO’ was not declared in this scope
```