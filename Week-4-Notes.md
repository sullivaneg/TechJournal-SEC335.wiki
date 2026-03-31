# Vulnerability Detection

## Overview of this week's lab:
All of this is pulled from the assignment information on canvas.

### Background Info
* Shared Target
* All targets have a user-level flag and a root-level flag
* **range-deployer and /or deploy user(s) are out of scope**
* You can reset the target to it's beginning snapshot
* Adjust any exploit that seeks to modify a critical authentication file like /etc/passwd to use a unique to you username
* There are tools that automate the process of vulnerability detection as well as the process of exploitation like Nessus and metasploit (we need to learn to use them before we can use them)
* It is **very likely that you will not understand** all the techniques used in the demonstration

### Passive recon
For this lab assume passive recon is already done. We have a target list and are now ready for active recon. 

### Port Scan and Service Detection
* Scanning all ports, particularly UDP ports takes time
  * Scan the top 100 or so TCP ports
* Detect service version information
* Armed with version information and possibly the OS
* See what can be done to figure out what major/minor release of the target OS might be
  * Google is your friend here

* **nmaptocsv Tool*: Nmap scans are particularly useful

### Potential Service and/or OS Vulnerabilities
* Are there any obvious vulnerabilities?
* Navigate to the services interactively to see if configuration or service content might have indications of security flaws
* searchsploit/exploitdb

### Establishing a Foothold
* How can you influence the target to run code or commands of your choosing?
* Can you establish any sort of "shell" access to the target

### Privilege Escalation
* If your foothold is precarious or at a low privileged level, can you increase those privileges to a higher root/Administrator/System level?
* This means assessing the target for LOCAL Privilege Escalation
(PrivEsc) vulnerabilitie


***
# Shellshock Vulnerability
* Shellshock is a Remote Command Execution vulnerability in BASH
* The vulnerability relies in the fact that BASH incorrectly executes trailing commands when it imports a function definition stored into an environment variable

<img width="891" height="558" alt="image" src="https://github.com/user-attachments/assets/0bc339ec-fba0-41be-b3d9-b3d22347837b" />

* Any *NIX OS can be vulnerably, any product/appliance using bash can be vulnerable: Vulnerable since version 1.03 of Bash released
in September 1989

* RCE via Apache with mod_cgi, CGI Scripts, Python, Perl
* RCE on DHCP clients using Hostile DHCP Server
* OpenSSH RCE/Privilege escalation

## Shellshock Remote Command Execution via Apache CGI Script Proof Of Concept
### Victim Requirements
* Apache Web Server
* Mod_cgi enabled
* Helloworld.cgi script

### Attacker Requirements
* Listener running to accept incoming connections

