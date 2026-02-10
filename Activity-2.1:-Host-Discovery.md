# Objective
From canvas "In this activity you are going to enumerate the hosts in our target network 10.0.5.0/24 using various techniques beginning with "living-off-the-land techniques" and then by adding tools to the mix.  You may work with your teammates to come up with the solution but you will execute the solution in your own environment and submit your own results as deliverables."

***
# Ping
1. Use Wireshark on Kali to begin capture on the eth0, ping 10.0.5.21.<br>
<img width="624" height="157" alt="image" src="https://github.com/user-attachments/assets/77bae621-ca2e-4ef9-8861-d015038c6552" /><br>    
2. Write either a bash script or or one liner to ping ip's in the range of 10.0.5.2 - 10.0.5.50  your script should output a list of "up ip addresses" into a file called sweep.txt.  Submit a screenshot similar to the redacted one below that shows either your 1 liner command or source code, followed by a cat of sweep.txt.<br>
<img width="788" height="179" alt="image" src="https://github.com/user-attachments/assets/95de8ba9-1f12-4533-a4aa-7728d10f9255" />

# fping
Now, do the same thing with fping.  Investigate the switches that allow you to provide a range of ip addresses as well as reporting the "up" hosts.  You may need to throw out error messages.  Provide a screenshot similar to the one below.<br>
<img width="725" height="390" alt="image" src="https://github.com/user-attachments/assets/fad942a7-69ea-4d0c-b831-42ba3abfc0d2" /><br>
<img width="647" height="160" alt="image" src="https://github.com/user-attachments/assets/ddfed71f-c7f3-4865-aaf2-b0986d0722e6" /><br>

# nmap
1. Use nmap's -sn switch to scan 10.0.5.21, it should report that it is up.  Execute nmap with this exercise.  Capture traffic on eth0 using Wireshark.  Provide a screenshot of your wireshark output.<br>
> ```nmap -sn 10.0.15.21```
2.  Closely examine What destination ports and protocols were used in the use case?  What observations do you have when comparing this to the ping and fping tests?




