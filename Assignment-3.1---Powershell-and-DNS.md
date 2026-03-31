# Objective
Achieving DNS resolution with Powershell scripting.

***
# Preparation
**Source**: [Resolve-DnsName](https://learn.microsoft.com/en-us/powershell/module/dnsclient/resolve-dnsname?view=windowsserver2025-ps)
<img width="782" height="154" alt="image" src="https://github.com/user-attachments/assets/e6eed0bf-f206-462f-8bf0-2d19f4d91a7c" />
  * `Resolve-DnsName` is the Cmdlet
  * `-DnsOnly` resolves the argument using only DNS (doesn't use LLMNR or NetBIOS queries)
  * `-Server` specifies the DNS Name that we are trying to resolve an IP against
  * `-ErrorAction` Specifies what to do with an error

***
## Deliverable 1: 
Provide a screenshot showing the program run against the foster subnet. The simplistic run shown here, just increments the octet in the 192.168.3.0/24 from 1 to 254.

<img width="703" height="151" alt="image" src="https://github.com/user-attachments/assets/0f7586b1-0a42-46c3-8ce7-1ed4a40e48e3" />


# Note:
I couldn't find my git directory in git bash. Here's how I found it:
<img width="420" height="57" alt="image" src="https://github.com/user-attachments/assets/91891479-849e-4faa-aeda-a26044512bd5" />
