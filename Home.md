Welcome to the syslog-ng-docker wiki!


## Reload Syslog

You can reload syslog-ng in docker with the following command:

`docker exec -ti syslog-ng "/usr/sbin/syslog-ng-ctl reload"`


## Open Ports

* 514, both TCP and UDP, for RFC3164 (BSD-syslog) formatted traffic
* 601 TCP, for RFC5424 (IETF-syslog) formatted traffic
* 6514 TCP, for TLS-encrypted traffic

[More](https://www.syslog-ng.com/technical-documents/doc/syslog-ng-open-source-edition/3.16/release-notes/default-network-drivers-receive-and-parse-common-syslog-messages)
