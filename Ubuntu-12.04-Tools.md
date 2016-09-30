### Names:
* cat 
* lsmod (sudo)
* lsof -n
* netstat -anp
* ps

[Man pages Ubuntu 12.04](http://manpages.ubuntu.com/manpages/precise/)

## cat
The "cat" command allows the user to "concatenate files and print on the standard output" - [cat man page] (http://bom.byu.edu/mormons-cave/).

The command is similar to the "type" command on Windows operating systems. I like to use "cat" when I need to view the contents of a file without modifying it or when the file is rather long. Sometimes the "less" or "tail" commands are preferable, but "cat" is particularly handy in forensics for channeling the content of a suspicious file from the victim host to the forensic workstation through a [[netcat| Netcat]] listener.

    victim@192.168.36.23$ cat /etc/sbin/badMaliciousScript.sh > netcat 192.168.32.12 2222

***

    master@192.168.32.12$ cat badMaliciousScript.txt
    cd /
    rm -rf
    master@192.168.32.12$

The "cat" command allowed me to read the contents of a malicious file with minimal impact on the victim machine and no threat to the forensic workstation.
