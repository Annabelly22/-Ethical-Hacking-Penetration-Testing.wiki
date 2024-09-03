### Project Overview

For this assignment, our group has chosen to research  a medium-sized organization. The goal is to gather comprehensive information about the organization based on its domain names and IP addresses, utilizing various passive reconnaissance techniques.

### Steps Undertaken

1. **Using theHarvester for Information Gathering**
   - We utilized theHarvester tool from Kali Linux to gather information using passive techniques. 
   - Command executed: 
     ```
     theHarvester -d [insertorganization.com] -b all > output.txt
     ```
   - This command allowed us to collect data about the organization without performing any DNS queries.

2. **Website Identification and Analysis via Netcraft**
   - After gathering initial data, we compiled a list of all identified websites. 
   - We then used Netcraft to generate site reports for each one. The reports helped us identify the technologies used by those sites.
   - Netcraft site report link: [Netcraft Site Report](https://sitereport.netcraft.com/)

3. **Document Gathering with Metagoofil and Metadata Analysis with Exiftool**
   - We installed Metagoofil on Kali to find and download public documents for our organization:
     ```
     metagoofil -d [insertorganization.com] -t pdf,docx -o output_directory
     ```
   - After gathering the documents, we used Exiftool to analyze the metadata for interesting information, such as authors, dates, and version numbers.

4. **Google Hacking Exploration**
   - We explored various Google Hacking resources to discover additional information:
     - [Exploit DB Google Hacking Database](https://www.exploit-db.com/google-hacking-database/)
     - [Power Searching with Google Course](http://www.powersearchingwithgoogle.com/course/aps/skills)
   - This step provided insights into potential vulnerabilities and public data related to our organization.

5. **Note Compilation for Further Recon**
   - We compiled our findings which included:
     - Networks to scan
     - Systems to scan
     - Individuals to target for social engineering

The combination of passive reconnaissance techniques and tools allowed us to build a comprehensive profile of the organization, which could be used further investigations.

Source Code:
https://github.com/Annabelly22/git/blob/master/portscanner.sh  

## /dev/tcp/host/port
The /dev/tcp/host/port is not an actual file stored on the filesystem. It's a feature provided by Bash that allows network communication directly from within the shell.This feature lets you open TCP connections and interact with network services directly from the command line
To test if a particular port on a host is open, you can use:<br>

timeout 1 bash -c "echo >/dev/tcp/hostname/port"
