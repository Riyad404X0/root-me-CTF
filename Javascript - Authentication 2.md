# CTF-Documentation
# CTF Name : root-me
# Category : web exploitation
# Challenge Name : Javascript - Authentication 2
we see have this webpage ,login page over her 
<img width="1600" height="779" alt="1" src="https://github.com/user-attachments/assets/6f81fdb4-50c7-4a3b-80a7-0d9b0d09ed32" />
and when we go to source page 
we see java secript file login.js 
<img width="1599" height="778" alt="2" src="https://github.com/user-attachments/assets/ab603e95-dc4b-41ad-a184-60b2ebdf8cd7" />
and when we opne we see js code 
<img width="1599" height="778" alt="3" src="https://github.com/user-attachments/assets/c03493ac-41bd-4fcb-9b1a-b16670620fe1" />
let's breaks down the code 

        for (i = 0; i < TheLists.length; i++)
    {
        if (TheLists[i].indexOf(username) == 0)
        {
            var TheSplit = TheLists[i].split(":");
            var TheUsername = TheSplit[0];
            var ThePassword = TheSplit[1];
            if (username == TheUsername && password == ThePassword)
            {
                alert("Vous pouvez utiliser ce mot de passe pour valider ce challenge (en majuscules) / You can use this password to validate this challenge (uppercase)");



