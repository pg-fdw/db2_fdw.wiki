Check the following first:
* in ./sql there need to be:
  * db2_fdw--<_releasenumber_>.sql
  * uninstall_db2_fdw--<_releasenumber_>.sql
* in ./include/db2_fdw.h change `#define DB2_FDW_VERSION "<releasenumber>"`
* in ./db2_fdw.control change `default_version = '<releasenumber>'`
* in ./Makefile change `RELEASE = <releasenumber>`
* in ./META.json change `"version" : "<releasenumber>"` on two occurrences (line 5 and 15)