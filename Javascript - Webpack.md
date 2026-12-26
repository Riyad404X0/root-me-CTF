# CTF-Documentation
# CTF Name : root-me
# Category : web exploitation
# Challenge Name : Javascript - Webpack
# get password
we have this website her for ducks and Challenge Name is Javascript - Webpack
<img width="1596" height="721" alt="1" src="https://github.com/user-attachments/assets/1699aab3-86dc-49a5-a2fc-f5d27cb562e0" />

Webpack is a tool that takes your application’s dependencies and bundles them into static files optimized for web browsers. It helps manage and transform resources, improving load times and scalability

and we need take look at source page and will see thre is css file and js files 
<img width="1599" height="778" alt="2" src="https://github.com/user-attachments/assets/8dd6f1c9-6cb0-42cc-a37f-2460a1c1a7cc" />
and let's take look inside app.a92c5074dafac0cb6365.js file 
and when we look at last line we see is name app.a92c5074dafac0cb6365.js.map is has .map in end and our url mot has .map in end 
<img width="1599" height="776" alt="3" src="https://github.com/user-attachments/assets/eb7230ed-f2cb-4504-922c-a3baae9e39fb" />
and let's add .map for url 
<img width="1599" height="822" alt="4" src="https://github.com/user-attachments/assets/27994117-4f58-4c5b-87bc-dc5c2f494a71" />
ctrl + F and serch for flag and we get our password aka flag

Done!


