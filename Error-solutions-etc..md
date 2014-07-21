# Error solutions etc.

### Error Code 139 in Omnet++

> SIGSEV, segmentation fault

<pre>
valgrind --leak-check=full --track-origins=yes --show-reachable=yes \
--log-file=valgrindlog.txt ./NAME_OF_YOUR_EXECUTABLE -r RUN_NUMBER -u \
Cmdenv -c NAME_OF_YOUR_CONFIGURATION -n NED_PATH1; NED_PATH2 -l \
LIB_PATH1 -l LIB_PATH2 --record-eventlog=false --debug-on-errors=false \
./omnetpp.ini
</pre>

### Error with generated *_m.h files when building mixim
> for example: modules/mac/./Mac80211.h:28:27: fatal error: Mac80211Pkt_m.h: No such file or directory

1. Extract "mixim-2.3.tar.gz" (tar xvzf mixim-2.3.tar.gz)
2. Change into the directory just extracted (cd mixim-2.3)
3. Execute "make makefiles"
4. Start the build by "make"
5. Import the just built project using the omnet++ IDE

or/and execute from mixim root directory:

`find . -type d -exec sh -c '(cd {} && opp_msgc -I ./ *.msg)' \;`

[source: google groups](https://groups.google.com/forum/#!msg/omnetpp/-64IaJhkAT4/wfdJwYVBRtwJ)

### Some projects cannot be imported because they already exist in the workspace error in Eclipse

> Uncheck the "copy projects into workspace" checkbox, and then click "refresh" button, you will be able to import the project

[source: stack overflow](http://stackoverflow.com/questions/6715403/some-projects-cannot-be-imported-because-they-already-exist-in-the-workspace-err)