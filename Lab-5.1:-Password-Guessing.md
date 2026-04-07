# Overview 
"Last week, during an exploit demonstration, we performed a hydra attack against the samwise account on cupcake.  This week, we will extend this sort of informed guessing attack against another target.  Trying to acquire easy to guess usernames/passwords is often the first step in the exploitation stage.  This is different from brute-force attempts which can be very processor-intensive, take a very long time and may not yield results."

# Scenario
"10.0.5.21 has a listing of bios that can in turn be used in information gathering.  If successful you can gain access to hidden resources and possibly a login or two."
***
# Password Guessing
## Part 1: NSLookup
<img width="443" height="66" alt="image" src="https://github.com/user-attachments/assets/8e1c1a24-3e2b-4475-b7a0-6ae27b0f078e" />

# Part 2: Gathering Info
<img width="443" height="66" alt="image" src="https://github.com/user-attachments/assets/a4e94b29-2b03-42da-a3d0-945c4fead704" /><br>
<img width="1264" height="793" alt="image" src="https://github.com/user-attachments/assets/fd74b801-1839-4d08-9049-86530e374174" /><br>

# Hacking the Shire Staff
## Wordlists and Dictionaries
"Password-guessing tools use wordlists/dictionaries to test combinations of usernames and passwords. Many files are available to download but crawling websites is a useful way to gather words/usernames that may be uniquely associated with a particular organization."

## cewl
The Custom Wordlist Generator(cewl) included in Kali, crawls websites and creates a custom wordlist.  Spend some time reading the man page.  You will need to play with the depth flag to single out a member's biography.  Cewl has some issues and we will work through them as they appear.

1. Reading the Documentation
    * [Documentation](https://www.kali.org/tools/cewl/)<br>
<img width="836" height="280" alt="image" src="https://github.com/user-attachments/assets/f8156980-f235-49c6-b8e0-e45b8c8b6d78" />
    * -w to write to a file
    * -d is depth (default is 2)
2. `cewl http://10.0.5.21/bios/frodo -d 2 -w frodo.txt`<br>
<img width="753" height="405" alt="image" src="https://github.com/user-attachments/assets/7ba112ea-6c67-40a6-b7aa-5f65493d02d0" /><br>
3. `cewl http://10.0.5.21/bios/pippin -d 2 -w pippin.txt`<br>
<img width="737" height="391" alt="image" src="https://github.com/user-attachments/assets/c0e58264-473c-4c71-ac42-67cd3569f22b" /><br>
4. `cewl http://10.0.5.21/bios/bilbo -d 2 -w bilbo.txt`<br>
<img width="802" height="382" alt="image" src="https://github.com/user-attachments/assets/bef6229b-9d1f-4e51-860c-d5c484c18699" /><br>
4. Grepping to Only get Proper nouns (only words with capital letters as the first letter) for each wordlists
  * [Answer](https://www.johndcook.com/blog/2023/07/17/searching-for-proper-nouns/) 
  * Can't grep and have the same input and output file so I used a temp file
5. Using Nano I deleted words like The, And and other words I thought didn't apply.

## rsmangler
"rsmangler is a tool that takes wordlists and "mangles" them by adding, leet speak, numbers, years, mix case, special characters and various other flags."
* Note that switches disable certain "mangles"
* Select the 4-5 most unique words for each of the target users (so, create 4 lists total)
* Run rsmangler on each list - in the interest of time
    * password sizes will range from 9-12 characters (use min/max)
    * Ideally, you should have a list under 1,500 entries
    * The linux "wc" command (aka word count) can show you how many lines are in a file
    * Record the command you used

### rsmangler
* [Man page](https://www.kali.org/tools/rsmangler/)
    * Basic Usage: `rsmangler --file wordlist.txt --output mangled.txt`
    * --max, -x: maximum word length
    * --min, -m: minimum word length
    * All options are ON by default, these parameters turn them OFF
        * Since we are working with proper nouns I'm going to take the "ed" and "ing" endings off `-e` and `-i`
        * I don't see the point of allowing duplicates
        * Since I customized my wordlist I don't think an acronym has any shot of being the password used
        * 
`rsmangler --file bilbo.txt --output biblo-mangled.txt -m 9 -x 12  -e -i --allow-duplicates --a -s
