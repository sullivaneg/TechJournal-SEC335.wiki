# Intro to Eth. Hacking and Passive Recon

## Code of Ethics
<img width="1197" height="683" alt="image" src="https://github.com/user-attachments/assets/6bb4dd53-7711-4379-b49b-997c25f46e64" /><br>
<img width="1216" height="435" alt="image" src="https://github.com/user-attachments/assets/95f959a2-4686-4ecd-8775-5eb56fdce264" /><br>

## Types of Security Assessments
* Vulnerability Scanning/Assessment
  * Identifies potential vulnerabilities
  * Identify and fix **potential** vulnerabilities
* Penetration Testing
  * Identifies and exploits vulnerabilities to verify
  * Identify and fix **proven** vulnerabilities
  * Not trying to evade detection
* Red Teaming
  * Attempts to evade detection
* Adversary Emulation
  * Attempts to emulate a specific adversary/threat

## Transparent vs Opaque Box Testing
* Transparent Box
  * AKA White Box, Open Box
  * Testers have knowledge of target systems/networks
  * Work with and/or get documentation from system administrators
* Opaque Box
  * AKA Black Box, Closed Box
  * Tests have no knowledge of target systems/networks
  * Simulate what an attacker would do

***
# Phases of Penetration Testing
1. Reconnaissance
  * Identify potential targets
  * No interaction with environment yet!
2. Scanning
  * Scan for live hosts (web applications, databases, etc.)
  * Identify potential vulnerabilities (misconfigurations, missing patches, password spraying)
3. Exploitation
  * Attempt to exploit vulnerabilities found in scanning phase
4. Post-Exploitation & Maintaining Access
  * Maintain persistence, pivot, escalate privileges
5. Reporting

## Reconnaissance
* Active vs Passive Recon
  * Passive - OSINT, Publicly available info
  * Active - Interacting directly with the target (Need permission)
* Goals of Recon
  * Network Information (IPs, CIDR, Domains)
  * Systems (Server Names/IPs)
  * Web Apps
  * Security Tools (Firewalls, IDS/IPS, Endpoint Security)
  * People (Leadership, Admins, Engineers, Developers, etc.)
  * Partners (Vendors, Hosting Providers)

### Passive Recon Sources
* Domain Registration -> ICANN, Domain Registration (contact names, addresses, nameserver info)
* IP Address Registration -> IANA - Five Regions: AfriNIC, APNIC, ARIN, LACNIC, RIPE
* Google Dorking -> [Google Hacking](https://www.exploit-db.com/google-hacking-database)
* Shodan - Search engine for servers
* TheHarvester, Netcraft, Metagoofil [Check Activity Documentation](https://github.com/sullivaneg/TechJournal-SEC335/wiki/Assignment-1.2---Google-Remote-Desktop-Access)

### DNS Reconnaissance
* DNS (name to IP mapping) can provide a tester with systems to target in Phase 2 (scanning)
* Nslookup and Dig are useful command line tools
* Dnsrecon (included in Kali) offers a streamlines approach to gathering data (have to pull down to the latest version)
* MxToolbox (Find email service provider, DNS information, WhoIs information, etc.)
