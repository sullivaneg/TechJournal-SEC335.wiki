# Objective

***
# Deliverable 5
**Goals:** Use nmap to find your DNS servers.  Figure out how to:
  * skip host discovery
  * use a grepable output to send results to dns-servers2.txt
  * only scan for a single tcp port across 10.0.5.0/24
  * only report "open" ports
  * see if you can use a bash 1 or 2 liner to list the unique IP addresses that respond to DNS lookups.

1. Skip host discovery (Source: [Host Discovery - Nmap Docs](https://nmap.org/book/man-host-discovery.html))
  * `-Pn`
2. I found this source, I'm going to edit it to work for this goal: [Nmap Docs - SOLUTION: Scan a Large Network for a Certain Open TCP Port](https://nmap.org/book/solution-find-open-port.html)
  * `nmap -Pn -p<portnumber> -oG <logfilename.gnmap><target networks>`
  * `nmap -Pn -p53 --open 10.0.5.0/24 -oG dns-servers.txt`
  * Need to grep for output: grep the network address -> `nmap 10.0.5.0/24 --open -Pn -p53 | grep "10.0.5.*" -oG > dns-servers.txt`

<img width="692" height="111" alt="image" src="https://github.com/user-attachments/assets/2305b6e0-c118-450b-8f36-20fd40258ebe" /><br>

# Deliverable 6
<img width="960" height="277" alt="image" src="https://github.com/user-attachments/assets/ee389aaa-5090-4485-9a3f-4515c6000fe1" />


***
# Troubleshooting
### Issue 1: I kept getting weird outputs for my Deliverable 5 command
  * I figured out that the issue was that I cloned my git directory as root and so I needed to use sudo to create/write files in the directory so I was using sudo for that command. **Nmap gets weird with sudo.**
  > Solution: `sudo chown champuser:champuser <my tech journal directory>` and `sudo chown champuser:champuser *` within my Week3 directory