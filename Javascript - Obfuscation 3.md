# CTF-Documentation
# CTF Name : root-me
# Category : web exploitation
# Challenge Name : Javascript - Obfuscation 3
# get password
when we open webpage we get white screen 
and thay went us to input password 

let's take look at source page 
<img width="1599" height="760" alt="1" src="https://github.com/user-attachments/assets/c3e90182-451c-4468-a6e2-c2d1c649f3d9" />
will see

      String["fromCharCode"](dechiffre("\x35\x35\x2c\x35\x36\x2c\x35\x34\x2c\x37\x39\x2c\x31\x31\x35\x2c\x36\x39\x2c\x31\x31\x34\x2c\x31\x31\x36\x2c\x31\x30\x37\x2c\x34\x39\x2c\x35\x30"));

is Hex code 

     \x35\x35\x2c\x35\x36\x2c\x35\x34\x2c\x37\x39\x2c\x31\x31\x35\x2c\x36\x39\x2c\x31\x31\x34\x2c\x31\x31\x36\x2c\x31\x30\x37\x2c\x34\x39\x2c\x35\x30

and when we convert from hex to text we get 

55,56,54,79,115,69,114,116,107,49,50
<img width="1599" height="780" alt="2" src="https://github.com/user-attachments/assets/639009e5-9443-4ad2-b266-4b6d127ccf67" />

and is numbers and also is decimal 
and will get hint String["fromCharCode"] is function  

String.fromCharCode()

is will convert from decimal to string

and when we excute in console 
<img width="1599" height="778" alt="3" src="https://github.com/user-attachments/assets/008f0788-01ab-4e7a-bf7f-49bb6ecb9e44" />

we get password is : 786OsErtk12

Done!

