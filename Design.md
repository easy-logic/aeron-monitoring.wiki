The component diagram presents high-level design of the application:

https://www.draw.io/?lightbox=1&highlight=0000ff&edit=_blank&layers=1&nav=1&title=aeron-monitoring-design.html#Uhttps%3A%2F%2Fdrive.google.com%2Fuc%3Fid%3D1oodSHfsXgxwIklC3cN8BWIxIYGMDsuN1%26export%3Ddownload

The application provides an API for reading information from Media Driver's C'n'C file and other sources. On the phase 1 the following metrics will be provided: 
- MediaDriver's global counters
- Counters for every channel and stream 
As it is done in AeronStat. 
The full list of phase 1 metrics can be found here - https://github.com/easy-logic/aeron-monitoring/wiki/REST%20API

The application supports multiple MediaDriver's running on a single machine and need to be configured with the path to every MediaDriver's directory. Howerer, by default it will try to use the default directory ( which is /dev/shm/aeron-[username] ). 

Later the following sources of metrics can be added: 
- error messages from C'n'C file
- loss report data
- events log
