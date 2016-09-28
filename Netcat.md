## Netcat: The Poor Man's FTP, Forensic Swiss Army Knife

### Description
A simple tool that creates TCP connections between machines, **netcat** provides a way to transfer data from the victim host to the forensic workstation with minimal impact on the victim machine.

### Personal Review
I like using netcat for quick transfers of files and data. It is quick and easy to [install](https://www.howtoinstall.co/en/ubuntu/precise/netcat) on Ubuntu 12.04 and most other operating systems. Netcat makes it easy to setup a listener on the workstation and directly save the output of a command to a text file on the forensic workstation. It can also be handy to spin up a quick chat session with a peer from the victim machine. Also, who knew it could be used to scan for open ports or serve a simple webpage?!

### Usage Notes
* Set up a verbose-mode listener on the workstation on port 2222:

    `nc -v -l -p 2222`

* Send standard output from a command on the victim host to the workstation on port 2222:

    `<example command> |  <workstationIPaddress> 2222`

Be aware of the correct command line commands used to call the trusted copy/version of the tool: "nc", "netcat", "ncat" (Windows) etc.

### Download Sources
* [Ubuntu Package](http://packages.ubuntu.com/search?keywords=netcat)
* [Nmap: Windows or *nix] (https://nmap.org/download.html)
* [Windows executable] (https://joncraton.org/blog/46/netcat-for-windows/)

### Further Reading
* Very thorough [Digital Ocean tutorial](https://www.digitalocean.com/community/tutorials/how-to-use-netcat-to-establish-and-test-tcp-and-udp-connections-on-a-vps)