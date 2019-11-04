The command line tool for scope loading is bin/[loadscope.jy](http://www-01.ibm.com/support/knowledgecenter/SSPLFC_7.3.0/com.ibm.taddm.doc_7.3/UserGuide/t_cmdb_loaddiscoveryscope.html?lang=en). When updating an existing scope, the script first deletes the old scope. This deletion process can take a long time, especially for larger scopes.

[loadscope\_threaded.py](https://github.com/doormat18/taddm-tools/blob/master/custom/loadscope_threaded.py) was developed as a wrapper script for loadscope.jy that will handle the scope delete using multiple threads and will improve the performance while loading scopes.

### Installation

This script only works with TADDM 7.3+. Download [loadscope\_threaded.py](https://github.com/doormat18/taddm-tools/raw/master/custom/loadscope_threaded.py) and place it under dist/custom. Now just use this script as you would normally use loadscope.jy with the same options.