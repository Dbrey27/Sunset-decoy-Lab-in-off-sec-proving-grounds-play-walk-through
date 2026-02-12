we are given an ip address that we are first going to use the tool Nmap to scan the ip-a :

<img width="761" height="349" alt="image" src="https://github.com/user-attachments/assets/7dde22a7-f26a-4ae2-874e-9d40384e1a48" />


Nmap tool scan output
we see we have two open ports 22(ssh) and 80(HTTP) meaning we can access its web browser as ashown below:

<img width="761" height="349" alt="image" src="https://github.com/user-attachments/assets/71f7a296-4fc4-4c00-8813-27df9340f2c4" />


http web browser
we find an interesting save.zip file which we are going to download it and see what it contains.When you try to unzip it you realize that it needs a password first.To convert this into something I can crack, I used zip2john. This tool takes the zip file and creates a file that will allow john to crack the password that was applied to it. The command I used to make this conversion was zip2john save.zip > save.john.

<img width="1100" height="203" alt="image" src="https://github.com/user-attachments/assets/688ab5de-a8d7-443c-b566-6e31cbf9b558" />


Afterwards we used the same tool john and our rockyou.txt file to crack the password of our zip file which we got as

<img width="906" height="217" alt="image" src="https://github.com/user-attachments/assets/b911352d-1678-429e-b6c5-0a0b34e32a84" />


After we attained our password we move ahead to unzip the file and we found interesting files in it etc/passwd and etc/shadow
<img width="336" height="217" alt="image" src="https://github.com/user-attachments/assets/ba5ad1e9-b785-46ca-8b02-7729343ab311" />


Looking into its contents we find
<img width="794" height="594" alt="image" src="https://github.com/user-attachments/assets/e9ade276-b241-49ca-a777-05163360c745" />


<img width="1100" height="508" alt="image" src="https://github.com/user-attachments/assets/0d330405-3667-4979-8ed3-2f631cf994aa" />



For further work i created new files and named them user1.pass and user1.shadow containing the /etc/passwd and /etc/shadow contents respectively. Then joined them to get one file named user1.unshadow
<img width="642" height="308" alt="image" src="https://github.com/user-attachments/assets/40a6ca08-a836-46fd-86fc-48a14155fea4" />


Then using again the john tool we went on to crack the user1.shadow file to get a password for ssh login

<img width="922" height="186" alt="image" src="https://github.com/user-attachments/assets/992e2efa-6b42-48dd-8b2e-822f2334e30a" />


now using the username and our ip-a of the machine we are going to login via ssh shell as shown below and when prompted for password we enter the one we obtained from above:

<img width="922" height="434" alt="image" src="https://github.com/user-attachments/assets/3c1bd8f0-23ce-4aec-b063-0c27836ea12d" />


After successfully logging in and trying to see the contents using ls command we get a message -rbash: cat: command not found. meaning our bash is missing some of the common command so we are going to run the command <export PATH=$PATH:/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin> to explicitly ensures you have access to common system commands even in a stripped-down environment.
and using again ls command we find a local.txt file which contains our first flag

<img width="1100" height="171" alt="image" src="https://github.com/user-attachments/assets/0efb1ee5-ad8c-42f0-9950-a0e4b473054e" />


Follow for more walkthroughs and how to attain the second flag soon!!!





