# CTF-Documentation
# CTF Name : root-me
# Category : web exploitation
# Challenge Name : Javascript - Obfuscation 1
# get password
when we open website we get input box and thay said we need to enter password
<img width="1599" height="778" alt="1" src="https://github.com/user-attachments/assets/1a1cc537-d70b-4e4d-acdf-6238bcaf9899" />
and we need take look at source code for this website
<img width="1599" height="778" alt="2" src="https://github.com/user-attachments/assets/2b09c8dd-8fda-4c82-bf5d-3cb00d7dd5c7" />
let's breaks down the code 

         pass = '%63%70%61%73%62%69%65%6e%64%75%72%70%61%73%73%77%6f%72%64';
              h = window.prompt('Entrez le mot de passe / Enter password');
              if(h == unescape(pass)) {
                  alert('Password accepté, vous pouvez valider le challenge avec ce mot de passe.\nYou an validate the challenge using this pass.');


    pass = '%63%70%61%73%62%69%65%6e%64%75%72%70%61%73%73%77%6f%72%64';
this pass var is likely encoded but we don't know what type is it , we need to copy pass var and go to CyberChef website 

https://gchq.github.io/CyberChef/

and use The Magic operation and is url-encode

and we get password is : cpasbiendurpassword

Done!



