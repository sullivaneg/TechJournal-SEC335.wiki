# Prelab
1. Pick a password of interest from the rockyou.txt file
    * `cd /usr/share/wordlists/`
2. I wanted to pick a Zelda themed password:
    * `cat rockyou.txt | grep "zelda"`
    * Password 1: `zelda+link`
3. Create an MD5 representation for that password
    * `echo -n 'zelda+link' | md5sum`
    * `ebc5e60b5661ba6e9f6b0d0588636938  -`
4. Create an SHA256 representation for that password too
    * `echo -n 'zelda+link' | sha256sum`
    * `d35b02c737b2b45f1c549818408e5070056ebb88c26c52f14cff8dd4461f3275 -`
5. Try to find results on google:
    * Easily found cracking resources for the common password hashes

***

# Overview
"We've exhausted our password guessing tricks and now we need to see what we can do to derive passwords from hashes that we have recovered from an exploited system.  There are several tools we can use.  This lab will continue our adventures against bios.shire.local (10.0.5.21).


Figure out how to download the seclists package to kali, this may take some time. Investigate /usr/share/seclists and spend some time exploring the Passwords/Common-Credentials sub-directory. Trying some shorter wordlists is probably a good idea before passing in the entire rockyou.txt file to a tool.

Now, one of the password guessing victims from last week has a bit more privilege on bios.shire.local than the other users.  If you've not cracked that user, do so (you may ask a neighbor what wordlist they used).  Leverage that account to become root on 10.0.5.21. When you login as a user, it is a good idea to see what groups they are in. Please don't perform any destructive actions on bios or change any passwords."

## Finding the root account
* Bilbo,  are not part of the wheel group<br>
<img width="1091" height="51" alt="Screenshot 2026-04-08 at 12 56 13 PM" src="https://github.com/user-attachments/assets/49b67ca9-8f0c-459c-bbfd-cc25c974f961" /><br>
<img width="1090" height="164" alt="Screenshot 2026-04-08 at 1 00 14 PM" src="https://github.com/user-attachments/assets/b33ff165-c6a9-45b3-a856-90d7062b6360" /><br>
* Pippin (Peregrin Took) has the wheel group<br>
<img width="1090" height="53" alt="Screenshot 2026-04-08 at 12 58 30 PM" src="https://github.com/user-attachments/assets/68716cab-db0c-4f6b-8cf9-ded84d616732" /><br>

## Checking the last 3 entries in /etc/passwd and /etc/shadow
`tail -n 3 /etc/passwd` and `tail -n 3 /etc/shadow`
    > <details><summary>Results</summary><img width="1092" height="178" alt="Screenshot 2026-04-08 at 1 11 37 PM" src="https://github.com/user-attachments/assets/87446e36-a44d-4d33-9c2c-519fb4d65799" /></details>

## Research what hashing algorithm is being used on this server

```
mark:$6$.n.:17736:0:99999:7:::
[--] [----] [---] - [---] ----
|      |      |   |   |   |||+-----------> 9. Unused
|      |      |   |   |   ||+------------> 8. Expiration date
|      |      |   |   |   |+-------------> 7. Inactivity period
|      |      |   |   |   +--------------> 6. Warning period
|      |      |   |   +------------------> 5. Maximum password age
|      |      |   +----------------------> 4. Minimum password age
|      |      +--------------------------> 3. Last password change
|      +---------------------------------> 2. Encrypted Password
+----------------------------------------> 1. Username

Source: https://linuxize.com/post/etc-shadow-file/
```
* Encrypted Password: is stored in the format `$type$salt$hash`
    * `$1$` -> MD5
    * `$2b$` -> bcrypt
    * `$5$` -> SHA-256
    * **`$6$` -> SHA-512**
    * `$y$` -> yescrypt (default on Debian13, Ubuntu 22.04+ and Fedora 35+)

## Examine User Galadriel's Shadow Entry
```
galadriel:$6$rounds=1000$poPWvLT/CfA/sxS/$lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/:19143:0:99999:7:::
```
### What is the salt?
`poPWvLT/CfA/sxS/`
### What is the hashed salt+password?
`lHbu1oMqRV2aM18fkFPbJw25U2.POqhonSmaUpbzPIPVKl2IxS86Qq8q9v3fYu5Y6qlWwbmqekbL3g1vtPmlQ/`

![299A9CCB-C97E-4225-9C5A-EBABA757A1A7_4_5005_c](https://github.com/user-attachments/assets/6942aa96-8d42-4a1b-b42c-587f8d14f307)

## Unshadow Utility
* Unshadow combines passed and shadow files. 
* Usage: `unshadow [password-file] [shadow-file] > [output-file]`
* Used to create a file that John the Ripper can use<br>
<img width="731" height="156" alt="Screenshot 2026-04-08 at 2 12 01 PM" src="https://github.com/user-attachments/assets/04e5373b-b21f-4d9a-ab5d-93ab27948322" /><br>

## John The Ripper
* I created a shortened password list by case insensitive grep and since I know nothing about Lord of the Rings, I just used their names. Hoping that this knocks out a couple passwords, if it doesn't I will actually look up relevant words to the characters.
* I used `John --help` to pick out what to use
    * `John --wordlist=shortened-password-list.txt unshadow.txt`
    > <details><summary>Passwords</summary>OH! So they were all name-related passwords, and my results were pretty immediate<br><img width="736" height="244" alt="Screenshot 2026-04-08 at 2 35 41 PM" src="https://github.com/user-attachments/assets/0883dd4a-f67d-48d2-88c9-a4a50de5ea07" /></details>

## Reverse Engineering    

<details><summary>Results</summary><img width="734" height="193" alt="Screenshot 2026-04-08 at 3 31 16 PM" src="https://github.com/user-attachments/assets/e3d0b03f-639b-43b9-816d-2b64f18969e4" /></details>

## Hashcat
`hash cat -m 1800 -a 0 -o cracked.txt unshadow.txt shortened-password-list.txt`
<details><summary>Passwords</summary><img width="1113" height="100" alt="Screenshot 2026-04-08 at 3 35 35 PM" src="https://github.com/user-attachments/assets/8ce21455-978a-4504-a0f9-cfb9602bb8a1" /></details>

# Updated List of Passwords
<details><summary>Passwords</summary>

| Username | Password | IP Address | Service | Sudo User? |
| :---- | :---- | :---- | :---- | :---- |
| bilbo | Rivendell107 | 10.0.5.21/admin | http |  |
| pippin | adminPippin | 10.0.5.21/admin | http |  |
| frodo | 1Brandywine | 10.0.5.21/admin | http |  |
| samwise | RosieRosie | 10.0.5.21/admin | http |  |
| bilbo.baggins | Frodo2013 | 10.0.5.21 | SSH | No |
| peregrin.took | 28Peregrin | 10.0.5.21 | SSH | Yes |
| frodo.baggins | Strider2020 | 10.0.5.21 | SSH | No |
| samwise.gamgee | Mallorn79 | 10.0.5.21 | SSH | No |
| gandalf.grey | gandalfrockyou | 10.0.5.21 | SSH | No |
| boromir | BoRomir2000Z | 10.0.5.21 | SSH | No |
| galadriel | galadrielarwen111 | 10.0.5.21 | SSH | No |

</details>