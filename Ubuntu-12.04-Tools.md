### Names:
* cat 
* lsmod
* lsof
* netstat -anp
* ps

[Man pages Ubuntu 12.04](http://manpages.ubuntu.com/manpages/precise/)

## cat
The `cat` command allows the user to "concatenate files and print on the standard output" - [cat man page] (http://bom.byu.edu/mormons-cave/).

The command is similar to the "type" command on Windows operating systems. I like to use `cat` when I need to view the contents of a file without modifying it or when the file is rather long. Sometimes the `less` or `tail` commands are preferable, but `cat` is particularly handy in forensics for channeling the content of a suspicious file from the victim host to the forensic workstation through a [[netcat| Netcat]] listener.

    victim@192.168.36.23$ cat /etc/sbin/badMaliciousScript.sh > netcat 192.168.32.12 2222

***

    master@192.168.32.12$ cat badMaliciousScript.txt
    cd /
    rm -rf
    master@192.168.32.12$

The `cat` command allowed me to read the contents of a malicious file with minimal impact on the victim machine and no threat to the forensic workstation.


## lsmod

The `lsmod` command shows the loadable kernel modules that are currently loaded on the operating system. Kernel modules provide extensions for the operating system to support hardware, file systems, or system calls. For more information about loadable kernel modules, see the [wikipedia page](https://en.wikipedia.org/wiki/Loadable_kernel_module). 

In cyber forensics, this command is helpful to determine if the core of the computer's operating system, the kernel, has been compromised by naming the extensions that should work with the computer hardware or file system. Be sure to run the command with sudo privileges to access all applicable information.

The output of this command shows what modules interact with the kernel. A malicious kernel module would show up in this list unless concealed with the name of a legitimate kernel module. If that is suspected, live investigation on the victim host would not be sufficient to yield confirming evidence.

##lsof

This command lists the open files for all processes and can show what ports have an active network connection. The `lsmod -n` command handle provides numeric addresses of hosts rather than host names, which prevents a spoofed host name from concealing the true identity of a network connection.

The open files for processes are important to investigate because these indicate the file system location of code being executed and under which user that is occurring. If a suspicious process is running, this command will point the forensic investigator to where the process could be running in the file system.

This example shows that a python command has an active TCP session on port 55946.

`python   872     root    3u     IPv4      13308      0t0      TCP 192.168.185.152:43582->192.168.241.3:56603 (ESTABLISHED)`


See this link for additional examples: [10 lsof Command Examples](http://www.tecmint.com/10-lsof-command-examples-in-linux/)


## netstat

The `netstat` command is useful to discover statistics and information about network activity. It reveals the state of network connections and configuration for the network on the host. This command applies to Windows and *nix operating systems, so it is handy to know.

On Ubuntu 12.04, the handles `netstat -anp` allow all network configurations to be shown with numeric addresses and corresponding process ID numbers. Running the command with sudo privileges gives all output.

    Active Internet connections (servers and established)
    Proto Recv-Q Send-Q Local Address           Foreign Address         State       PID/Program name
    tcp        0      0 127.0.0.1:53            0.0.0.0:*               LISTEN      1302/dnsmasq
    tcp        0      0 127.0.0.1:631           0.0.0.0:*               LISTEN      780/cupsd       
    tcp        0      0 192.168.185.152:38598   192.168.185.134:10000   ESTABLISHED 2581/netcat     
    tcp        1      0 192.168.185.152:33895   91.189.94.25:80         CLOSE_WAIT  2332/ubuntu-geoip-p
    tcp        0      0 192.168.185.152:43582   192.168.241.3:56603     ESTABLISHED 872/python

Having the process number for network connections is important because it allows the investigator to track down more information about the process maintaining that connection.

## ps

This handy command shows a snapshot of running processes. A forensic analyst should use the command handles that reveal all the running processes with the user running the process. 

Depending on the platform and distribution, BSD or Unix syntax may be necessary. Refer to the [man page](http://linuxcommand.org/man_pages/ps1.html) for specific instructions.

The command `ps aux` is in BSD syntax and revealed the following about the python process 872 seen above:

    root       872  0.0  0.8  13308  8908 ?        Ss   16:54   0:00 python /usr/sbin/rc-sysconf.py


The output shows the location of the executable file itself. From the `lsof -n` command, we see that process 872 was a python process running with root privileges, and with `ps aux`,  the process 872 is executing a file called rc-sysconf.py in the sbin directory under the directory usr. The contents of that file should be examined in a secure environment to discover more about the nature of the process activity. Finding information like this is critical to a forensic investigation.
