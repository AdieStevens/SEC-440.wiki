## Part 1 - Installing Zeek 

1. SSH into Linux Server 

```
ssh username@192.168.56.201
```

2. On your linux server run the following commands to install zeek

```
echo 'deb http://download.opensuse.org/repositories/security:/zeek/xUbuntu_22.04/ /' | sudo tee /etc/apt/sources.list.d/security:zeek.list

curl -fsSL https://download.opensuse.org/repositories/security:zeek/xUbuntu_22.04/Release.key | gpg --dearmor | sudo tee /etc/apt/trusted.gpg.d/security_zeek.gpg > /dev/null

sudo apt update

sudo apt install zeek-6.0
``` 

3. Create Traffic Directory

```
mkdir ~/traffic
```

4. Download this [script](https://github.com/binaryz0ne/440/blob/main/Lab2-NetworkTraffic.7z) then extract it on kali using the following command: 

```
 7z x Lab2-NetworkTraffic.7z
```

5. Send it over to your linux server

```
Scp extract-all-files.bro user1@192.168.56.201:~/traffic
```

6. Modify your linux terminals envrinoment to includes Zeek's binary directory

```
nano ~/.bashrc

# At the end of the file type the following 

PATH=$PATH:/opt/zeek/bin
Export PATH

# Reload it

Source ~/.bashrc

```

7. Then check your version to verify installation: 

<img width="208" alt="image" src="https://github.com/user-attachments/assets/4cc50ad1-300f-4417-b396-6d34a3c9782f" />

## Part 2 - Capturing and Analyzing Network Traffic

1. First capture network traffic with zeek by running the following: 

```
#Make sure your interface is the one that has internet access

sudo /opt/zeek/bin/zeek -i ens160> –C -w goad.pcap
```

2. Generate traffic

```
Ping google.com
Ping champlain.edu
Wget ashemery.com
Curl ashemery.com
wget https://download.sysinternals.com/files/SysinternalsSuite.zip

```

3. Then "CTRL+C" to stop capture and run the following command: 

```
file goad.pcap
```

4. Use the followiing command to analyze the pcap file using zeek

```
/opt/zeek/bin/zeek –Cr goad.pcap 
```

After this multiple .log files should have been created; each of them representing different types of traffic captured: 

<img width="369" alt="image" src="https://github.com/user-attachments/assets/937d4044-043e-41b5-9227-f54fefc15c44" />

These logs represent the following: 

**conn.log:** Details all network connections, including source/destination IPs, ports, protocols, and connection duration.

**dhcp.log:** Logs DHCP (Dynamic Host Configuration Protocol) traffic, such as IP address assignments.

**dns.log:** Contains information about DNS queries and responses.

**files.log:** Tracks file-related activity, such as file transfers over HTTP, FTP, or other protocols.

**http.log:** Logs HTTP requests and responses, including URLs, methods, and user agents.

**ntp.log:** Logs Network Time Protocol (NTP) traffic for time synchronization.

**packet_filter.log:** Tracks packets filtered or dropped based on configuration.

**ssl.log:** Records details of SSL/TLS traffic, such as certificates and encryption details.

**weird.log:** Logs unusual or unexpected network activity, useful for identifying anomalies.

**x509.log:** Contains details of X.509 certificates used in SSL/TLS connections.

Within these logs include different headers each representing the following: 

**ts (Timestamp):** The exact time when the connection was observed) 

**uid (Unique ID):** A unique identifier assigned to each connection

**Id.orig_h & Id.orig_p  (Originating Host & Port ):** The IP & Port of the host that initiated connection

**Id.resp_h & Id.resp_p (Responding Host & Port):** The IP & Port of the host that responded

**proto (Protocol):** The protocol used in the connection 

**Service:** the detected application protocol 

**Duration:** The duration of the connection 

**Orig_bytes & resp_bytes (Original & Responding Bytes):** Number of bytes sent by originating host and responding host

**conn_state (connection state):** code representing the state of connection

**Local_orig:** whether originating host is part of local network (T/F)

**Local_resp:** weather the responding host is part of the local network (T/F)

**Missed_bytes:** Number of bytes missed in capture

**History:** Connection history, a string representing observed events

**Orig_pkts (Originating Packets):** Number of packets sent by originating host 

**Orig_ip_bytes:** Total IP-Layer bytes sent by the originating host

**Resp_pkts (responding packets):** Number of packets sent by the responding host 

**Resp_ip_bytes:** Total IP-Later bytes sent by the responding host

**Tunnel_parents:** Identifiers for any encapsulating tunnels

5. Using zeek-cut you can parse through logs

```
cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p proto
```

## Part 3 - Configuring Zeek and using ZeekControl

The Zeek could be controlled and configured using the ZeekControl shell. This shell provides the ability to check Zeek and to deploy, start, restart, and stop Zeek, plus other stuff.

Use the command below to start the ZeekControl (requires administrative privileges and that’s the reason of using sudo):

```
sudo /opt/zeek/bin/zeekctl
```

Once in the shell of zeekcontrol you can run different commands. For example here is the output of status: 

<img width="419" alt="image" src="https://github.com/user-attachments/assets/f28bebb6-387a-47a6-a262-27779af6a239" />

From here you can run the 'help' command to get info on other useful commands to run in the control shell

## Part 4 - Using Zeek Scripts

First create two new directories for pcap files because if you don’t zeek will overwrite these files. 

```

mkdir pcap1

Mkdir pcap 2 

scp 2018-05-24-Trickbot-infection-in-AD-environment.pcap.zip user1@192.168.56.201:~/pcap1

scp 2018-05-24-Trickbot-infection-on-single-host.pcap.zip user1@192.168.56.201:~/pcap2

```

Then unzip files in both directories 

```
unzip file.pcap.zip
```

Within pcap1 directory run: 

```
sudo /opt/zeek/bin/zeek -Cr 2018-05-24-Trickbot-infection-in-AD-environment.pcap /path/to/extract-all-files.bro
```

Within pcap2 directory run: 

```
sudo /opt/zeek/bin/zeek -Cr 2018-05-24-Trickbot-infection-on-single-host.pcap
```

After running the command there were all sorts of logs created that have information on the traffic capture alongside a directory created named “extract_files”

If you go into your “extracted_files” directory and run the “file *” command it identifies the type of each file: 

<img width="423" alt="image" src="https://github.com/user-attachments/assets/93ebcee7-acff-4bb7-833e-f745b0317d51" />

We can run a zeek-cut command to parse through the files.log in order to tell us where the file was downloaded and its identity. For this I ran the following command: 

```
cat files.log | zeek-cut id.resp_h source mime_type filename
```

<img width="425" alt="image" src="https://github.com/user-attachments/assets/76ae4472-8b2a-4213-81bb-38ecc86e99f6" />

## Part 5 - Traffic Analysis using Zeek +Friends

**Task #1:** Clear Windows Event Logs

```
for /F "tokens=*" %1 in ('wevtutil.exe el') DO wevtutil.exe cl "%1"
```

**Task #2:** Using CrackMapExec

On our linux machine make sure you are listening on ens192 and zeek has started and sending all packets to a .pcap file. Then run the command on our attacking kali machine: 

```
sudo crackmapexec smb 192.168.56.1/24 -u test -p test –shares
```

This will generate smb traffic throughout our network we can analysis it in the conn.logs (grepping 445) as well as any smb logs. 

Then we can also track this on the attacked windows machine using sysmon where we can check event IDs for the following

1. Network Connections 

2. User Enumeration

3. Null Sessions

4. Weird User Logon/Logoff

5. Other findings

**Task #3:** Delete all zeek logs and clear window event logs

To clear windows event logs you can do what we did earlier

To clear all zeek logs (if you did not make a specific .pcap or directory where this traffic is stored) run the following\

```
sudo rm -rf /opt/zeek/bin/logs/*
```

**Task #4:** Running nmap

Start Zeek and make sure it is listening on our GOAD Envrinment

Run this nmap scan to generate traffic on all systems ( Note – to include our windows 11 machine just simply add the ip address which was easy because it was in the same network): 

```
sudo nmap -Pn -p- -sC -sV -oA full_scan_goad 192.168.56.10-12,22-23,202
```

While capturing nmap traffic through zeek we mainly want to look at the following logs: 

1. Conn.log: for multiple rapid connections from our attacker ip to different ports

2. Weird.log: for unusual port scanning behavior

3. Known_services.log: to see if nmap identified new services 

4. Packet_filter.log: for if a file got blocked by the firewall

5. Dns.log: for hostname queries

6. Ssl.log: for TLS handshakres if nmap scanned ssl services 

To provide proof of the activity that nmap has generated I simply ran the following command: 

```
Cat conn.log | zeek-cut id.orig_h id.orig_p id.resp_h id.resp_p
```


This just shows the very very log list of all the ports nmap scanned from my attacker machine (192.168.56.50) against the .56 network specified in the nmap scan. 

Then in our attacked windows machine we can check in our sysmon for the following: 

1. Network Connections 
2. Null Sessions
3. Other findings (I did not find much other than many network connections to different ports)

## Reflection

After this lab it is clear to see that by combining Zeek’s network anaylsising with sysmon’s host-based event tracking, cyber security defenders can better understand potential threats and enhance detection and response capabilities. This lab highlighted the limitations of only having one logging tool on ones network, in order to get a complete understanding of system threats it is essential to have multiple tools installed into your system to know how and why these events are occurring. 

The lab itself was a bit tricky, it took some playing around in the zeek configuration settings in order to get it to analyze the traffic you wanted without crashing. All the solutions were not that hard to find and after you found them it made sense. On top of this one problem I kept running into was not being able to generate smb logs with my crackmapexec command which I was a little confused about, to resolve this issue I simply took a more aggressive approach by adding in a user and password to the attack, this ended up triggering those logs that I was looking for. 

## Troubleshooting Steps

Any issues regarding zeek you can go into your zeekcontrol and run 'diag'. This will give you info on what is going wrong IF your zeek is crashing. Once any zeek configs are changed make sure you run a 'deploy' command because this will reinstall zeek and all the new configs for you. 

Everything else went smoothly





