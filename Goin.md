## Lab 9.2 - Exploiting Gloin
### Deliverable 1:
---
1. I grabbed the target IP address using the nslookup command with the familiar DNS server that I used in the previous labs.
2. I discovered the open ports with the nmap tool: nmap -sT 10.0.5.31
3. I discovered a vulnerability by Googling the software running on the target machine (Google brought me to exploitdb). 
4. I used SQL injection to recover the hash of the admin password as stated in exploitdb.
5. I had some problems with achieving root compromise because I didn't know the username of the server. Nmap aggressive scanning showed that the OS is probably Windows. So I decided to get the wordlist of the most common Windows usernames and I finally got in with the password hash I cracked online.
6. User-flag was located in the gloin user directory (just had to use commands cd and ls a bit).
7. Root-flag was located in the Administrator user directory (just used ls upon achieving root compromise).
8. The systems administrator should not install software that has known vulnerabilities (or at least he should upgrade it to the latest version if possible to mitigate potential vulnerabilities). Also, developers should use prepared SQL statements to prevent the SQL injection vulnerability.
---
### Deliverable 2:
I had some problems with this target because for some reason my Kali box is not working anymore. I solved this by installing nmap on my Windows box and then I was able to successfully complete the Lab. Also, I just needed to dig for the possible usernames for the gloin server a bit which took me a little bit more time.