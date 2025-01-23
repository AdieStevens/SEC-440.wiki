## Overview

In this lab we were preparing our environment for labs to come. We are using the Game Of Active Directory environment as shown below: 

<img width="1271" alt="image" src="https://github.com/user-attachments/assets/4db0e2fd-b900-4245-9fb8-00cc49be7d90" />

**NOTE** Infomartion on this lab environment can be found [here](https://orange-cyberdefense.github.io/GOAD/labs/GOAD/)

The goal of this lab is to complete the following tasks: 

1. Verify access to all Virtual Machines (VMs) in the GOAD environment.
2. Install and configure Sysmon on all Windows systems to collect logs.
3. Install and configure Velociraptor on the Ubuntu VM.
4. Deploy the Velociraptor agent on all Windows VMs.

## Part 1 - Verifying Access 

Will not dive into this part much, it was pretty straight forward. All credentials for all users within this enterprise can be found [here](https://github.com/Orange-Cyberdefense/GOAD/blob/main/ad/GOAD/data/config.json)

Here is the info of the GOAD VM's I set up: 

| VM Name       | Hostname     | Domain                     | IP Address     |
|---------------|--------------|----------------------------|----------------|
| GOAD-DC01     | kingslanding | sevenkingdoms.local        | 192.168.56.10  |
| GOAD-DC02     | winterfell   | north.sevenkingdoms.local  | 192.168.56.11  |
| GOAD-DC03     | meereen      | essos.local                | 192.168.56.12  |
| GOAD-SRV02    | castelblack  | north.sevenkingdoms.local  | 192.168.56.22  |
| GOAD-SRV03    | braavos      | essos.local                | 192.168.56.23  |

Then we have three of our own VMs: 

| VM Name   | Hostname   | IP Address                                  |
|-----------|------------|---------------------------------------------|
| Win11     | Windows11  | 192.168.56.202, 192.168.2.112              |
| kali      | kali       | 192.168.56.50, 192.168.2.126               |
| ubuntu    | linuxa     | 192.168.2.128, 192.168.56.201, 172.17.0.1  |

To prove our access we simply logged into each system got the IP Address, hostname and user then took a screenshot. 

## Part 2 - Install Sysmon and Configure Logging 

We were supposed to do this through the Sysmon Config Pusher application in order to do this in the most efficient way, however, that was not working in the moment so I just did it manually on each Windows machine by doing the following: 

1. Download sysmonconfigs to your kali linux machine in a folder called "sysmon"

2. On your kali linux machine open up a terminal and browse to that "sysmon" folder

3. then enter the following command:  

```
"python3 -m http.server 8000" #this opens up a local server for that directory
```

4. Set a password for every Administrator there is in each domain (ESSOS, KINGSLANDING, NORTH) 

5. Sign into one of the GOAD boxes with the enterprise admin of whichever domain it is on

6. Go to IE and browse to that IP (the ip that is 192.168.56.x) and download the sysmon.exe and sysmonconfig.xml locally. 

7. From here you just run the following

```
sysmon.exe -accepteula -i sysmonconfig-export.xml
sysmon.exe -c
```

Now to check if this works you can go to **EventViewer -> Applications and Service Logs -> Microsoft -> Windows -> Sysmon -> Operational** once in here you can check the event IDs to see recent activity on your system. 

Here is a [reference](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) to see what each Event ID means

## Part 3 - Installing and Configurating Velociraptor

First you want to ssh into Ubuntu via Kali: 

```
ssh user1@192.168.56.201

# Create Velociraptor Directory

mkdir Velocirapter
cd Velocirapter

# Retrieve Velocirapter download

Wget -c https://github.com/Velocidex/velociraptor/releases/download/v0.73/velociraptor-v0.73.3-linux-amd64 

# Give proper permissions so you can run it

Chmod +x velociraptor-xyz-linux-amd64

# Generate config with interactive input

./velociraptor-xyz-linux-amd64 config generate -i #Defaults on everything except for hostname & user

#Bind server address

sed -e '/bind_address:/{s/127.0.0.1/192.168.56.201/}' -i server.config.yaml

#Configure server

sudo ./velociraptor-xyz-linux-amd64 --config server.config.yaml debian server

#Install server 

Sudo apt install /home/user1/velociraptor/velociraptor_server_xyz_amd65.deb

#Check if the status to confirm its working

Systemctl status velociraptor

#To check to see where what port & address it is using 

Sudo netstat -plunt 
```

Once you know the IP & Port being used for the GUI you can browse to it: 

![image](https://github.com/user-attachments/assets/3d80d642-e13f-4eac-86a9-13fa08847257)

## Part 4 - Deploying Velociraptor Agents

1. On kali download the windows velociraptor agent from [here](https://docs.velociraptor.app/downloads/ ) 

2. Then copy your client.config.yaml from your velociraptor server (ubuntu) onto your kali machine. 

3. Puth both of these new downloads (Windows Velociraptor .Exe & Client.config.yaml ) into a folder. Open up a terminal and browse to that folder & then host a local python webserver in that directory. 

4. Then on your Windows machine. Browse to your local web server being hosted by python (192.168.56.50:8000). Then download both files locally to a file on your windows machine. 

5. Next on your windows machine make sure you can browse to your ubuntu/velociraptor server.

6. Once you can confirm that, open up powershell as administrator.

7. Browse to the folder where your .exe and .yaml files are stored. Then run the following command: 

```
.\velociraptor-xyz-windows-amd64.exe –-config .\client.config.yaml service install
```

8. To confirm that your velociraptor agent is running go to “Services” and find “Velociraptor” and make sure the service is running:

![image](https://github.com/user-attachments/assets/02cf6252-8f34-45e2-b85b-e1dc180ce54a)

9. Then you can verify it is checking in my going to your velociraptor interface and search for your clients: 

![image](https://github.com/user-attachments/assets/00b5a0c3-a9a7-43ce-8ad5-d6a19235f0f0)
