## Exercise
💡Webshells like simple-backdoor.php are effective but are not terribly stealthy.  Basic IDS/IPS systems will be able to detect "shell-like" behavior by seeing content that looks like commands, prompts and sensitive files like /etc/passwd.


Wireshark Capture of traditional webshell

Target pippin with a traditional webshell (one without encryption or obfuscation).  Capture a dump of /etc/passwd using Wireshark on your interface.

## Deliverable 4
We generate a weevely PHP agent by running the command: weevely generate INSERT_PASSWORD_HERE agent.php
We get a weevely session by running the command: weevely URL_LOCATION_OF_THE_AGENT INSERT_PASSWORD_HERE
Reflection: This was a really fun lab to do. I enjoyed using weevely because it is a really simple but a powerful tool that can even encrypt traffic and thus bypass IDS/IPS systems.
