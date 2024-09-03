### Project Overview

Active reconnaissance on a selected target was conducted using commands and tools like Nmap and Wireshark. The focus was on understanding TCP connections, scripting for port scanning, and analyzing network traffic.

### Steps Undertaken

1. **Wireshark Capture on TCP Port 80**
   - Opened Wireshark with a display filter set to TCP port 80 to monitor HTTP traffic.
   - Executed the following command to establish a TCP connection:
     ```
     echo > /dev/tcp/[target_ip]/80
     ```
   - Captured the TCP handshake, data push, and teardown processes. 
   - **Deliverable 1:** Provided a screenshot of the Wireshark traffic, highlighting the interplay of TCP flags during the connection setup and teardown.

2. **Bash Script for Multiple Ports**
   - Created a list of targets using `sweep.txt` and identified a short list of popular TCP ports for scanning.
   - Developed a Bash script to automate TCP connection attempts to each target on the specified ports, incorporating enhancements such as:
     - Error checking
     - Parameter validation
     - Output formatting (CSV)
   - Collaborated with teammates to refine the script and included comments for clarity and credit.
   - **Deliverable 2:** Executed the script and provided a source code listing along with a screenshot of the program run.

3. **Investigating /dev/tcp**
   - Researched the `/dev/tcp` feature in Kali Linux, which allows for TCP connections to be made using file descriptors. 
   - Discovered that this is a built-in feature of Bash that treats `/dev/tcp/[hostname]/[port]` as a way to connect to a specified host and port.
   - **Deliverable 3:** Provided a brief explanation of the findings regarding `/dev/tcp`.

4. **Nmap Default Scan**
   - Initiated a new Wireshark session and ran a default Nmap scan against the target IP `10.0.5.31`:
     ```
     sudo nmap 10.0.5.31
     ```
   - Observed that the default scan begins with an ICMP echo request, SYN packets to ports 80 and 443, and an ICMP timestamp request, followed by a SYN scan of 1000 popular ports.
   - **Deliverable 4:** Provided a screenshot showing the output of the Nmap scan.

5. **Identifying Open Ports with Wireshark**
   - Found an open port from the Nmap output and created a display filter in Wireshark to observe the TCP flags during communication.
   - **Deliverable 5:** Submitted a screenshot of the TCP flags for the identified open port.

6. **Nmap Single Port Scan**
   - Restarted a new Wireshark capture and executed a targeted Nmap scan for port 3389:
     ```
     sudo nmap 10.0.5.31 -p 3389
     ```
   - Compared the results of running the command with and without `sudo`.
   - **Deliverable 6:** Described the differences observed in the two Wireshark captures.

7. **Limiting Nmap Host Discovery with -Pn**
   - Added the `-Pn` flag to the Nmap command to skip host discovery:
     ```
     sudo nmap -Pn 10.0.5.31
     ```
   - Captured the resulting Wireshark traffic, which should show a simple SYN scan.
   - **Deliverable 7:** Provided a Wireshark display showing only three packets as evidence of the SYN scan.
