## How to run Slow Read test

### Slow Read Denial of Service attack #

Idea is to send legitimate HTTP requests, and read responses slowly aiming to keep as many connections as possible in active state.


### Details #

Attack exploits the fact that most of modern web servers are not limiting the connection duration if there is a data flow going on, and with possibility to prolong TCP connection virtually forever with zero or minimal data flow by manipulating TCP receive window size value, it is possible to acquire concurrent connections pool of the application.
Possibility to prolong TCP connection is described in several vulnerability reports: [MS09-048](https://learn.microsoft.com/en-us/security-updates/securitybulletins/2009/ms09-048), [CVE-2008-4609](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2008-4609), [CVE-2009-1925](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2009-1925), [CVE-2009-1926](http://cve.mitre.org/cgi-bin/cvename.cgi?name=CVE-2009-1926).

Prerequisites for the successful attack are:
- victim server should accept connections with advertised window smaller than server socket send buffer, the smaller the better

- attacker needs to request a resource that doesn't fit into server's socket send buffer, which is usually between 64K and 128K. To fill up server socket's send buffer for sure, consider using HTTP pipelining (-k argument of slowhttptest)

slowhttptest controls the incoming data rate by manipulating receive buffer size through SO\_RCVBUF socket option _and_ by varying reading rate from it by application.
Note, that different operating systems might have different behavior. For example, OSX uses the value we set SO\_RCVBUF to in initial SYN packet, while Linux systems double this value (to allow space for bookkeeping overhead) when it is set using setsockopt. Minimum doubled value for Linux systems is 256 or the first value of /proc/sys/net/ipv4/tcp\_rmem, whichever is larger. Also, changing receive buffer size on OSX doesn't work if connecting to localhost.

**Update, macOS 15 (2026):** the note above understates it. Current macOS does
not merely ignore a small `SO_RCVBUF` on localhost — it discards it on every
connection once the handshake completes, and keeps growing the buffer
afterwards. Measured: 212 bytes requested, 8404 while the non-blocking connect
is still in flight, 326640 once established; re-applying 212 after connect is
undone within a second by receive-buffer autotuning
(`net.inet.tcp.doautorcvbuf`). So on current macOS `-w`/`-y` do not control the
advertised window. The attack still runs, but each connection absorbs far more
of the response than asked before it backs up, and results are not comparable
with a platform that honours the setting. `slowhttptest-ng` detects this and
says so in its report; the classic tool does not.

For SSL connections, slow reading from receive buffer engages after SSL handshake is finished. However, as initial window size is smaller than usual, handshake might require more TCP packets and last longer than usual.

[My write up](http://blog.shekyan.com/2012/01/are-you-ready-for-slow-reading.html) on the topic reveals even more details.

### Example #

Actual example of usage:
```
./slowhttptest -c 1000 -X -g -o slow_read_stats -r 200 -w 512 -y 1024 -n 5 -z 32 -k 3 -u https://mysecureserver/resources/index.html -p 3 
```

-X starts Slow Read test with 1000 connections, creating 200 connections per second.
Initial SYN packet for every connection would have random advertised window size value between 512 and 1024, and application would read 32 bytes every 5 seconds from each socket's receive buffer.
To multiply overall response size, we use pipeline factor 3 to request the same resource 3 times per socket.
Probe connection would consider server DoSed, if no response was received after 3 seconds.