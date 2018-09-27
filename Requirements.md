# General requirements

Create a stand-alone application which works together with [Aeron Media Driver](https://github.com/real-logic/aeron/wiki/Media-Driver-Operation) and gives access to the [Aeron Media runtime statistics, logs and errors](https://github.com/real-logic/aeron/wiki/Monitoring-and-Debugging) via:

* HTTP REST API
* Web Interface

The application should also have the plug-in system, which would allow extending its functionality, like, for example, publishing statistics into external systems. The plug-ins should be executed in the same process in separate threads.

# Security

The application should work in LAN only.
Extending security options is possible in future releases.

# Implementation

Java Technology should be used for the implementation

# Configuration

The following options should be configurable as well as have default values:

1. Aeron directory name
2. HTTP/HTTPS port

# Deliverables

1. A self-containing jar
2. A jar with the internal API used in separate apps accessing Aeron data