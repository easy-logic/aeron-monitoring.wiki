Plug-in is an optional task which the application:

* loads from a path(s) provided with the **-Dloader.path** command line argument;
* initializes;
* runs in a separate thread within the thread pool.

Plug-in should implement [Plug-in interface](https://github.com/easy-logic/aeron-monitoring/blob/master/core/src/main/java/io/aeron/monitoring/ext/Plugin.java)