Provided [Assignment](https://docs.google.com/document/d/1_21spV0o8FFgehjMg6kv8XX6Nm29cT4ai6UArOB0loU/edit)


# LAB
Exercise 1 Network Information
SUBMISSION: Open a command prompt and run the command
ipconfig /all
and put the output for **ONLY** your LAN IP address in your GitHub submission and put two asterisks next to your IP address, Physical Address, Subnet Mask, and Default Gateway.

_Ethernet adapter Ethernet:_

   _Connection-specific DNS Suffix  . : champlain.edu_

   _Description . . . . . . . . . . . : Intel(R) Ethernet Connection (10) I219-V_

 _**  Physical Address. . . . . . . . . : 54-05-DB-31-9F-66_

   _DHCP Enabled. . . . . . . . . . . : Yes_

   _Autoconfiguration Enabled . . . . : Yes_

   _Link-local IPv6 Address . . . . . : fe80::e4bd:b985:370d:403b%2(Preferred)_

 _**  IPv4 Address. . . . . . . . . . . : 184.171.152.224(Preferred)_

  _** Subnet Mask . . . . . . . . . . . : 255.255.255.0_

   _Lease Obtained. . . . . . . . . . : Sunday, November 8, 2020 1:34:50 PM_

   _Lease Expires . . . . . . . . . . : Sunday, November 8, 2020 5:39:55 PM_

  _** Default Gateway . . . . . . . . . : 184.171.152.250_

   _DHCP Server . . . . . . . . . . . : 216.93.150.163_

   _DHCPv6 IAID . . . . . . . . . . . : 609486299_

   _DHCPv6 Client DUID. . . . . . . . : 00-01-00-01-27-0F-1D-32-E0-D4-E8-84-A9-9F_

   _DNS Servers . . . . . . . . . . . : 216.93.145.253_
                                       _216.93.145.247_

   _NetBIOS over Tcpip. . . . . . . . : Enabled_

Nmap allows the usage of a range of IP address, where a range is specified with a hyphen between the lower number and the upper number in the range. These ranges can be used in any of the dotted quad numbers that make up the IPv4 address. Here are two examples for a Class C (/24) range and a Class B (/16) range.

NOTE: When you are performing a port scan, it is imperative you only scan IP addresses that are within the "SCOPE" of your assessment. Port scans are not illegal, UNLESS it causes a disruption of service. A simple port scan can disrupt some types of network services. It is best to double-check to ensure you are typing the proper IP addresses or address ranges before you run the scan.

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.1.32/27, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "27" as the "Mask Bits."  List the range of IP addresses you can scan.

_192.168.0.1 - 192.168.0.254_

SUBMISSION: If you were told the "SCOPE" of your scan is all hosts within the subnet: 192.168.4.0/255.255.255.0, what is the "Host Address Range" you are allowed to scan? Use http://www.subnet-calculator.com/ and enter the IP address and the "255.255.255.0" as the "Subnet Mask." List the range of IP addresses you can scan.

_192.168.4.1 - 192.168.4.254_


# Using ZenMap

Start Zenmap and set the Target to the range of your network and set the “Profile” to Ping Scan.  In the first submission, type in your IP and subnet mask into the website:  http://www.subnet-calculator.com/ to complete the rest of the lab.

SUBMISSION: What is the nmap command displayed in the Command window?

_nmap -sn 184.171.152.1 - 184.171.152.254_

SUBMISSION: Look at the Nmap Options Summary Page. What does the option –sn specify?

_Ping Scan: Disable Port Scan_

Click Scan and wait for your scan to complete. Provide a synopsis of your results including:

1) the number of hosts scanned
_2_
2) the number that are up
_0 up_
3) how long the scan took.
_8.71 Seconds_



# Quick Scan

Change the Profile to Quick Scan.

SUBMISSION:What is the nmap command displayed in the Command window?

_nmap -T4 -F 184.171.152.1 - 184.171.152.254_

SUBMISSION: Look at the Nmap Options Summary Page. What do the options –T4 and -F mean?

_-F is Fast Mode, scanning fewer ports than a default scan. -T can be set from 0 to 5 to depend on the timing template set._

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results (use the table below) including:

1) the number of hosts scanned
_2 ips_
2) the number that are up
_0 host_
3) how long the scan took
_8.91 Seconds_
4) explain what is different about these results versus the ping scan.  Provide details in your response.  What specifically is different?
_More likely because of my ethernet connection I'm only getting similar results. What this is supposed to do overall is provide a faster result while showing a lesser number of results to save time._


# Regular Scan

Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Regular Scan.

SUBMISSION: What is the nmap command displayed in the Command window? 

_nmap 184.171.152.1 - 184.171.152.254_

SUBMISSION: Click Scan and wait for your scan to complete. Provide a synopsis of your results including:
1) the number of hosts scanned
2
2) the number that are up
0
3) how long the scan took
8.63 seconds
4) The synopsis for this section must compare the results with the results from above and emphasize any differences. (What differences are there between this scan and the “Quick Scan.”) 
Goes through the regular process not skipping any ports with the cost of time but the reward of a more accurate scan.


# Service and OS Detection

The Intensive Scan Profile and Quick Scan Plus profile each do both Service and OS detection although in different ways. 
SUBMISSION: Choose each of these profiles and record the nmap commands. Use the Options Summary Page to compare the options used by each.

**Intense Scan**
**Command**


_-A option_
_Enable OS detection, version detection, script scanning, and traceroute_
_-v option_
_Increase verbosity level (use -vv or more for greater effect)_


**Quick Scan Plus **
**Command**


_-sV option_
_Probe open ports to determine service/version info_
_-O option_
_Enable OS detection_
_--version-light_
_Limit to most likely probes (intensity 2)_

Click the Scan menu and open a new Window. Set your target to the same range used above and set the Profile to Quick Scan Plus


Click Scan and wait for your scan to complete.
Which host on your network has the most network ports open?  (You may see more on your own hosts because you are scanning from it so exclude your system).

_184.171.152.254_

Why did we start this assignment with a ping scan first?

_To ensure a proper connection that we currently have._




