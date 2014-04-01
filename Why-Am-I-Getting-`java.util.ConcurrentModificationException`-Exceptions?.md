<!-- # Why Am I Getting `java.util.ConcurrentModificationException` Exceptions? -->

### Table of Contents

1.  [Overview](#Overview)
    -  [Tested Configurations](#TestedConfigurations)

## <a name="Overview"></a>Overview

As of this writing, Adobe ColdFusion (9.0.1 with hot fix installed) Server Monitor appears to have a bug, when the memory tracking is enabled from within the server monitor. As load to your application increases, `java.util.ConcurrentModificationException` may occur which possibly reference many Mach-II components as the exception source. This issue can be fixed by simply turning off the memory tracking from the server monitor.

### <a name="TestedConfigurations"></a>Tested Configurations

-   ACF 9.0.1, CentOS, Apache
-   Please add your configuration if you experience this issue on ACF9

## More References

-   [ACF bug 76714](http://www.elliottsprehn.com/cfbugs/bugs/76714#stack-trace)
-   [Mach-II Dev List discussion regarding this issue](https://groups.google.com/forum/?hl=en#!topic/mach-ii-developers/lqsNFuN5c-Q)
