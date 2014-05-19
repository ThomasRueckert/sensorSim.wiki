# Error solutions etc.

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