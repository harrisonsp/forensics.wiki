
* Intel/McAfee: [Fport.exe](http://www.mcafee.com/us/downloads/free-tools/fport.aspx)
* Sysinternals: [PsLoggedon](https://technet.microsoft.com/en-us/sysinternals/psloggedon.aspx)
* Sysinternals: [Process Explorer](https://technet.microsoft.com/en-us/sysinternals/processexplorer.aspx)
* Sysinternals: [ProcDump v8.0](https://technet.microsoft.com/en-us/sysinternals/dd996900.aspx)
* [WindowsXP-KB838079-SupportTools version 6.0.2900.2180](https://support.microsoft.com/en-us/kb/838079)

[Sysinternals](https://technet.microsoft.com/en-us/sysinternals/bb545021.aspx)

###FPort
FPort lists all open TCP connections on a host and shows the application maintaining that connection. This is extremely useful in a forensic investigation because the analyst can find information about active network connections with the path to the executable file of the application.

###PsLoggedOn
PsLoggedOn shows all users logged in, whether they are logged on locally or remotely. Useful information about authorized access.

###Process Explorer
Think of the Windows Task Manager. Think about anabolic steriods. Then think about doomsday preppers. Now we have an approximation of Process Explorer. Process Explorer does it all.

This Sysinternals tool allows thorough forensic inspection of processes on a host. It provides tools to inspect network connection information per process, to view process memory space, to see company information and image signing verification, to submit and scan files for profiling malicious content, and so much more. It is everything you thought the Windows Task Manager should be able to do but for some reason does not do.

I recommend using this tool on any modern Windows host. The all-in-one nature makes correlating data collected across the system with various tools much more efficient and ready for almost anything that can be thrown at it.


Stay tuned for more about ProcDump and WindowsXP-KB838079-SupportTools!


