# CTF-Documentation
# CTF Name : root-me
# Category : web exploitation
# Challenge Name : Javascript - Obfuscation 1
# get password
we have this website and we see just white screen
<img width="1599" height="778" alt="1" src="https://github.com/user-attachments/assets/d7f4d639-cfee-491b-a2e3-05038525da59" />
and we need take look at source page for web page 
<img width="1599" height="766" alt="2" src="https://github.com/user-attachments/assets/73c42956-8a49-4c4d-8ac2-b39b8b0f23b7" />

    var pass = unescape("unescape%28%22String.fromCharCode%2528104%252C68%252C117%252C102%252C106%252C100%252C107%252C105%252C49%252C53%252C54%2529%22%29");

and we have this var is encoded 

