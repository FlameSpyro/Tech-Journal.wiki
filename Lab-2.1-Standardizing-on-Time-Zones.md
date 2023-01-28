# Notes on Lab (ubuntu)
* When it comes to logging files, the information may look correct however, its to note that the year and timezone are not present on the log which could cause a lot of issues later down the road.
* To combat the confusion, we go into the files of `sudo vi /etc/rsyslog.conf` to look for this on our desired machine in the labs case is rw01-eric we find the following line to uncomment `$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
* Restart syslog after making changes

