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