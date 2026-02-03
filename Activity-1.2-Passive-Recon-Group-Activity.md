# Objective
For this activity we chose a medium sized enterprise and did passive recon. I'm not going to put any specific information on the company we chose here but I want to highlight the tools we used. 

### 
## theHarvester
theHarvester is tool that Kali comes with. 
* -d -> defines your domain
* -b -> defines the source<br>
For this activity we ran ```-d <yourorganization> -b all```

## Netcraft
We used Netcraft.com to generate site reports for the sites that harvester identified.
* ```https://sitereport.netcraft.com/```
* This told us that our organization uses AWS and cloudfront, etc. 

## Metagoofil
Metagoofil is a script that runs on Kali to find and download public documents for a given domain. 
* The script Exiftool can be used to analyze the metadata.

### Installing Metagoofil
1. ```sudo apt-get update```
2. ```mkdir <directory name>``` -> ```cd <directory name>```
3. ```sudo git clone https://github.com/opsdisk/metagoofil.git```
4. ```cd metagoofil```
5. View help -> ```sudo python3 metagoofil.py -h```
6. If you get errors about python's googlesearch packet -> ```pp3 install google==2.0.1 --break-system-packages``` 
  * Note: Metagoofil doesn't properly download the discovered files but it gives you their links so we can use scripting.

### Metagoofil Usage 
Metagoofil will search a domain (-d) for public files of specified type (-t). You can use (-l) to limit the number of files found.
1. Make sure you're in the directory where you installed metagoofil.py
2. If you're in /home/student/Desktop, make a directory to store files -> ```mkdir metagood_out```
3. ```sudo python3 metagoofil.py -d <your domain i.e champlain.edu> -t <file type i.e pdf> -1 10 -f metagoo_out/mydomainfiles.txt```
4. Check that mydomainfiles.txt actually contains urls
5. Scripting time! -> Create a file called ```download.bash```<br>
<img width="736" height="186" alt="image" src="https://github.com/user-attachments/assets/dbf2f94a-765b-44d7-8bac-fb6031f65505" /><br>
* If this doesn't download a list of files to metagoo_out try --user-agent "Mozilla/5.0" with curl

### Metadata extraction with exiftool
ExifTool is an open-source tool for metadata extraction with support for several file types.<br>
1. Install -> ```sudo apt-get install exiftool```
2. cd to the metagoo_out directory
3. To use it against one of the files -> ```sudo exiftool filenam_of_a_file```
4. To use it on all the files in the directory -> ```sudo exiftool *.pdf|more```

## Resources for Google Hacking
* [Google Hacking Database - Exploit DB](https://www.exploit-db.com/google-hacking-database/)
* [Power searching with Google](http://www.powersearchingwithgoogle.com/course/aps/skills)<br>
Using some of these methods I found files about legal cases against our company as well as profiles for lawyers that represented them.

## Further Recon
We wrote up notes on steps for further recon such as:
* Networks to scan
* Systems to scan
* Data on applications
* Data on security systems
* Individuals to target (social engineering)

