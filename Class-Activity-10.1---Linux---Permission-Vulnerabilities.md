# Overview
This lab explores how Linux file permissions can introduce security vulnerabilities. We will learn about Set User ID (SUID) programs and improperly configured file access controls. 

***
# SUID Programs
"The following 'C' program prints out the "effective user name" of the running process as opposed to the user who invoked that process. So if bob runs this program, bob would be printed out.  If it is run as sudo, root would be printed out.  If the suid bit is set, the owner of the file will be the effective user.  So if root owns the file and bob runs it, the effective user will be root."

```
#include <stdlib.h>
#include <pwd.h>
#include <stdio.h>
#include <unistd.h>

/*
SEC335 SUID PROGRAMS
* Make sure to run
* sudo chown root:root nameofprogram
* sudo chmod u+s nameofprogram 
*/

int main(int argc, char *argv[])
{
  struct passwd *pw;
  uid_t uid;

  uid = geteuid ();
  pw = getpwuid (uid);
  if (pw)
    {
      puts (pw->pw_name);
      exit (EXIT_SUCCESS);
    }
  else
  {
      puts ("Error");
      exit (EXIT_FAILURE);
  }
}
```
<br>This program prints the username of the effective user.<br>
<img width="634" height="321" alt="Screenshot 2026-04-25 at 9 13 42 PM" src="https://github.com/user-attachments/assets/dcc429ce-6631-4d0e-8a3d-346e391aa209" /><br>

## What are the permissions of the effective_user program?
* `ls -l effective_user`<br>
<img width="620" height="63" alt="Screenshot 2026-04-25 at 9 14 59 PM" src="https://github.com/user-attachments/assets/2b28a5b2-00f4-4a79-87f2-f2d7b3945d08" /><br>

* Repeat the following use of ls -l and stat on the passwd program<br>
<img width="652" height="239" alt="Screenshot 2026-04-25 at 9 18 53 PM" src="https://github.com/user-attachments/assets/4121f0fe-e39c-4403-bae7-b51e3292e146" /><br>

* "The octal code is not intuitive.  The /usr/bin/passwd program has the suid bit set which means that the program runs with the owner's permissions (root).  This makes sense because when a normal user changes their password the /etc/passwd and /etc/shadow files must be changed.  Note the leading 4 in the octal code.  This indicates a suid executable (the 'x' is implied)."

## Figure out how to change the ownership of your c program executable such that the file is owned by user: root and group: root. Once you've done that, add the suid bit to the program (this is shown in the screenshot) and execute the program as a normal user. Provide a screenshot similar to the one below:

* 'sudo chown root:root effective_user`<br>
<img width="711" height="257" alt="Screenshot 2026-04-25 at 9 26 54 PM" src="https://github.com/user-attachments/assets/2aee2c19-3bb2-4a32-b56f-a86685d09cd7" /><br>
* Notice how the effective user is root even running as a normal user


## 
* Resource: I googled how to find suid files on Linux and this was the first result -> [](https://docs.oracle.com/cd/E19683-01/816-4883/6mb2joatb/index.html)
* Example: `find directory -user root -perm -4000 -exec ls -ldb {} \; >/tmp/filename`
* What I used: `find / -perm -4000 -type f 2>/dev/null`<br>
<img width="754" height="591" alt="image" src="https://github.com/user-attachments/assets/11de6730-9205-402a-a9eb-817a87c247c9" />

## A suid program has been hidden on rocky (10.0.17.200). Please hunt it down. Provide a screenshot that shows the command and file found.  It will be obvious and the name will start with a 'b'.
1. SSH into my account on the Rocky Server
2. Same command as above<br>
<img width="1166" height="558" alt="image" src="https://github.com/user-attachments/assets/e64945cf-2b86-49df-87d3-2b3bb873a6e1" /><br>

# rwx errors
## "Consider the following screenshot. This user created a file under /etc/ that is world writable. Were this file to be of any security relevance, this could be a problem. Create such a file, and figure out how to find it. Show your command."<br>

<img width="601" height="193" alt="Screenshot 2026-04-25 at 10 52 55 PM" src="https://github.com/user-attachments/assets/61340288-d8f5-43e7-959f-9f4f726c9326" />

**My command:** (Source: [](https://stackoverflow.com/questions/4210042/how-do-i-exclude-a-directory-when-using-find))<br>
<img width="712" height="92" alt="image" src="https://github.com/user-attachments/assets/1ff8e85b-1e11-4c1d-a146-209d9d85aae5" />







