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
    * 