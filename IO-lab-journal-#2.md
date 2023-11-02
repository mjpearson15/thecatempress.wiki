In this journal, explain how these tests might help troubleshoot system performance.

1. Iotop
It can be used to identify a process that might be causing a high kB read/write rate so that you can deal with it accordingly.

2. Ioping
Monitors I/O in real-time. It shows disk performance in the same way as ping shows network latency. 

3. Iostat
It monitors system input/output statistics for devices and partitions. It does this by observing the time the devices are active in relation to their average transfer rates. It generates reports that can be used to change system configurations to help balance the input/output load.

4. sysbench
Runs a specified number of threads and they all execute requests. It allows you to get a look at system performance and is important if you want to run a database under intensive load. 
