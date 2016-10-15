
***

##1. Prepare Workstation
The SANS SIFT 3 workstation is a free download that provides many tools. It is a custom Ubuntu 14.04 installation with the capability to perform forensic investigation activities. Importing the machine from an open virtualization format file allows the investigator to set up a new workstation for each project, if desired.
* Prepare a Forensics log. Download the forensicslog.xlsx file template from my Google Drive. It has a formula for writing a timestamp as well as a good format for resources and tools used.

##2. Install any other necessary tools
* For the SANS SIFT 3 Ubuntu workstation, only tcpdstat, snort, argus needed to be installed after set up.
* Install tcpdstat. Thanks to the people at http://forensics.wikia.com/wiki/TCPdStat 

     `$ sudo apt-get install gcc make libpcap0.8-dev unzip`

     `$ wget https://github.com/netik/tcpdstat/archive/master.zip`

     `$ unzip master.zip`

     `$ cd tcpdstat-master`

     `$ make`

     `$ sudo make install`


* Install snort

    `$ sudo apt-get install snort`

* Install argus

    `$ sudo apt-get install argus-client`

* Locate useful tools: (installed on SIFT3)
  * tcptrace
  * tcpflow
  * diff


##3. Gather Evidence 
* Transfer Evidence Files to Workstation
  * Use netcat to transfer files from victim host or transfer by trusted removable media
  * Hash the files for evidence integrity protection
  
  * Individual Files

     `$ md5sum <filename>`

     `$ sha256sum <filename>`

  * Entire Directory

     `sha256sum * > sha256sums.txt`

     `find "$PWD" -type d | sort | while read dir; do cd "${dir}"; [ ! -f @md5Sum.md5 ] && echo "Processing " "${dir}" || echo "Skipped " "${dir}" " @md5Sum.md5 allready present" ; [ ! -f @md5Sum.md5 ] &&  md5sum * > @md5Sum.md5 ; chmod a=r "${dir}"/@md5Sum.md5 ;done`

     http://askubuntu.com/questions/318530/generate-md5-checksum-for-all-files-in-a-directory

* If this a Live Network Based Evidence investigation, perform those steps. They will not be described here for brevity.

##4. Perform Statistical Data analysis

Wireshark can provide statistics. The Statistics Menu shows options that display most of the information that tcpdstat can. Wireshark would be preferable in most cases for me because it is more likely to be the tool I would use to capture network traffic.
* For finer granularity of protocol information, use tcpdstat to get a quick overview about the network traffic. This will yield general information about the network traffic represented in the file: duration, protocols, amount of data transferred, IP flow/stream information

   `$ tcpdstat  (capture file) > (output file).txt`

* If tcpdstat reports a high amount of traffic through “other” protocols, Snort may be useful to identify other protocols.
d.	Identify suspicious traffic based on protocol summary
i.	Look for High and Low amounts of traffic on specific protocols.
1.	If there is low on many protocols—think port scan!

##5. Perform Alert Data analysis
Use a tool like Snort or Suricata to analyze the captured packets for malicious activity signatures.
* For Snort, use a snort config file 

   `$ sudo snort -c /etc/snort/snort.conf –r <pcap file>`

  * Unless specified with `–l` flag, the default output location is `/var/log/snort`
  * Inspect the alert file within that output location. URL links to information about the activity signatures may be provided there.
  * Identify patterns based on the alert data 

## 6. Perform Session Data analysis

The conclusions drawn from alert data can help focus investigation into session data. Look for anomalies within the session data to support or refute those previous conclusions. Tools like argus and ra are useful to do this.

  `$ argus -r <pcap file> -w - | ra -n -r -| grep -v drops > output.txt`

  * This command pipes the output of argus to standard output so ra can immediately process the data into a readable format. Piping to grep removes irrelevant information in the resulting output text file. 
* Pick through the output file to see what sessions may be initiated, established, or reset between hosts.
  * ra filtering may be tricky, but can be very helpful to narrow down the focus
  * Wireshark provides a GUI to view session data with the Statistics >> Conversation options.
  * The tool tcptrace is an alternative to argus and is simpler to use because it provides output that is easier to view and read.

##7. Perform Full Content Data analysis

Wireshark provides an easy way to see full content data. Just follow the TCP stream of a fishy TCP conversation. Or apply filters to IP addresses or ports and inspect the packets individually
* tcpflow is a useful command line tool to view the data contained in packets, but Wireshark is preferable for the ability to view packets individually and for the ease of viewing the TCP stream of a conversation.

    `$ tcpflow –r <pcap file> port xx or port yy`

* Verify the conclusions drawn from session data with full content data.
