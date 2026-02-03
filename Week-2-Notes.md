# Active Recon/Scanning
* Goals
  * Finding Live hosts (ICMP and/or TCP/UDP network scans)
  * Finding open ports on live hosts (TCP/UDP port scans
  * Gather information about firewalls and IDS/IPS

## Finding Live Hosts
* ICMP -> Ping
* Ping Sweep -> Scanning Method using ICMP to look for live hosts on networks
  * Pros
    * Simple and can be effective
  * Cons
    * Noisy and can be obvious to system defenders
    * Many Network Security Devices block ICMP
    * Not all systems respond to an echo request
* TCP/UDP Scanning -> NMAP
  * How to find live hosts if ICMP is blocked
  * Pros
    * Sometimes more reliable and less noisy if you target specific/well known ports
  * Cons
    * Can be slow

### NMAP 
* Nmap can potentially determine
  * Computers that are active on the target network
  * Listening ports
  * What service is running on those ports
  * Operating system
  * User Credentials<br>
<img width="825" height="206" alt="image" src="https://github.com/user-attachments/assets/2c25243e-cfbd-4ef6-b098-e649934b9ace" /><br>
<img width="502" height="317" alt="image" src="https://github.com/user-attachments/assets/bbb255be-1aae-4035-ba70-031c3d75822c" /><br>
* NMAP default scan
  * NMAP does discovery with an ICMP echo request, a TCP SYN packet to port 443, a TCP ACK packet to port 80, and an ICMP timestamp request. 
  * Then performs a 1,000 port scan 
    * NMAP has an option to do host discovery without a full port scan
      * -sn will only send pings and a few tcp packets to try and determine if a host is available
  * -sS Syn Scan
  * -T3 Normal timing
  * Standard Output (to monitor)
  * Simple port mapping to a list of services (nmap services)
* NMAP SYN Scan (-sS SYN Scan)
  * Default scan option used when no scan option is defined
  * Can be intentionally initiated when the -sS option is set
  * This scan initiates a TCP connection with the target but never completes the three-way handshake
  * AKA SYN Scan: It sends a SYN but does not send the final ACK
* NMAP TCP Connect (-sT TCP Connect Scan)
  * Can be used often to gather more information about the target than the stealth scan as a full TCP connection is made with the targeted host. 
  * Completes the 3-way handshake
* NMAP UDP Scan (-sU UDP Scan *Need to be root)
  * Unlike scanning TCP ports, UDP scans expect to receive replies back from systems that have the tested ports closed
  * If the packet sent gets a response the port is open
  * If no response the port could be open or could be filtered with a device like a firewall.
  * Closed UDP ports can be identified by an ICMP response with a type 3 and code 3 response (port unreachable)
  * Ports that are confirmed to be filtered will have an ICMP response of type 3 with codes of 1,2,9,10 or 13, indicating various unreachable errors
* NMAP "Flag Scans"
  * Simple network security devices may block SYN packets
  * NMAP ACK, FIN and XMAS scans are methods that set different flags in the TCP header to try and evade firewalls/IPSs
    * -sF FIN scan (sets the FIN flag)
    * -s A
  * Based on the RFC implementation of TCP
    * Closed ports should respond with RST packets
    * Open ports won't respond at all
    * Can help map firewall rules<br>
<img width="614" height="330" alt="image" src="https://github.com/user-attachments/assets/a7c375df-94cf-463d-85fb-2b70e334d854" /><br>
* NMAP Port Options (use the -p switch)
  * -p <port ranges> (only scan specific ports)
    * individual port #s, ranges separated by hyphen, -p- is a shortcut to scan 1 through 65535, commas can separate ports and ranges
  * When scanning a combination of protocols T: for TCP, U: for UDP, S: for SCTP, or P: for IP Protocol
  * The qualifier lasts until you specify another qualifier
  * For example, argument -p U:53,111,137,T:21-25,80,139,8080 would scan UDP ports 53, 111,and 137, as well as the listed TCP ports.

### ARP Ping-Host Discovery
* On local subnet -nmap will do "arp pings"
* ARP converts IP addresses to MAC addresses with layer 2 broadcasts
* So if a system responds, that IP is up
* Only works on same subnet -> ARP wont cross routers
* --disable-arp-ping if you don't want this to happen.

* Port Scan with only NMAP
  * For efficiency, you might want to separate host discovery and port scans.
  * To perform port scans without discovery
    * Use the -Pn (no ping - aka no host discovery) option
    * -sL (use the list of targets instead of discovery)

* NMAP Timing Options
  * Anomaly-Based Firewalls/IPS's can block IP addresses if thresholds are exceeded
  * May require more patient scans (T0/T1)<br>
<img width="744" height="261" alt="image" src="https://github.com/user-attachments/assets/fbebdd82-fb2f-458a-81f5-93be4aa7b2ad" /><br>

* NMAP Service and Version Detection
  * NMAP servision version sends "version specific probes" to open ports
  * Can also reveal info about application and version of service
  * -sV will perform service detection
  * Recommendation for multiple targets:
    * Do host discovery and port scanning first
    * Then perform -sV against specific ports (using -p <port_list>) 

* NMAP OS Fingerprinting
  * NMAP can also do remote OS detection using TCP/IP stack fingerprinting
  * Performs dozens of tests such as
    * TCP Initial sequence number sampling
    * TCP options support and ordering
    * and the inital window size check
  * Nmap compares the results to its nmap-os-db database of more than 2,600 known OS fingerprints and prints out the OS details if there is a match (notoriously unreliable)
  * -o calls the OS fingerprint test
  * --osscan-limit (Limit OS detection to promising target)
    * OS detection is far more effective if at least one open and one closed TCP port are found. Set this option and Nmap with skip OS detection against hosts that do not meet this criteria. 
  * --max-os-tries (Set the maximum number of OS detection tries against a target)
    * If cannot fingerprint on first try nmap will try 4 more times by default -> set lower for faster