## Lab Overview

This lab provides hands-on experience with Quasar RAT, an open-source Remote Access Trojan (RAT). You will learn how to install, configure, and use Quasar RAT to simulate a real-world attack, performing various actions on a victim machine. Afterward, you will switch to a defender role and investigate the attack using Sysmon and Velociraptor to detect and analyze malicious activities.

**In this lab we performed the following:**

* Set up QuasarRAT on an attacker machine.
* Create and deploy a malicious payload to compromise a victim system.
* Remotely control the victim system, performing actions such as:
   * Uploading files
   * Sending messages and changing system settings
   * Keylogging and remote desktop monitoring
   * Process manipulation (starting/stopping programs)
   * Running remote commands
   * Attempting privilege escalation
* Hunt and analyze QuasarRAT activity using Sysmon and Velociraptor.
* Document findings, listing Indicators of Compromise (IOCs).


## Task 1 - Setting Up and Configuring the QuasarRAT

1. Download QuasarRAT from github and install it on your attacking machine (DC02) 

2. Configure payload 

* Open Quasar
* Go to 'Builder
* Then we put in the following: 

![{A182B7F7-182D-4174-81FA-53A4107F075F}](https://github.com/user-attachments/assets/5b37f64d-2967-42b9-8b6d-fb730b3812d4)

![{A11BB6C7-C5CF-4E1E-BBB8-2984C4184D7C}](https://github.com/user-attachments/assets/4a14aa5b-da66-4a7e-9a5b-cdc142637265)

![{7D1EAC0A-573C-4EA5-B73F-753FE89ECD18}](https://github.com/user-attachments/assets/b2b40388-0eeb-43cd-a873-072d95bae457)

![{98C3C22B-22B2-45B2-BD9E-749D16BAA864}](https://github.com/user-attachments/assets/514dfecf-10b7-4088-8148-17696042433f)

![{2BFFCCC0-0F1F-4639-8306-44113D6DFADB}](https://github.com/user-attachments/assets/11875be6-22a8-47da-b34b-4370fddf5e37)


3. Transfer the payload to our victim machine (DC01) -> Then run the .exe

4. Back on our Quasar Server wait for the connection to load: 

![{41AB5990-CA79-4025-A585-93BE92C131DA}](https://github.com/user-attachments/assets/1834d56c-4864-4f76-be93-f53cc1d6ccc0)


## Task 2 - Performing Remote Actions on our victim machine:

Right click your victim machine on your Quasar server to interact then we can do some of the following: 

1. Upload a file

![{DFA013F6-08A2-4C78-9E17-9CA511A3BB73}](https://github.com/user-attachments/assets/678f8ae4-dc62-4b95-b0b4-faabd7c25238)


![{5F150AEC-3BA5-46F4-BB07-DDE55F724D2C}](https://github.com/user-attachments/assets/8c0e56cd-9c0f-4693-96f1-033d72b418c0)


2. Kill a process 

![{4CDF40B3-771D-4B88-944E-60DFE7D3BFB7}](https://github.com/user-attachments/assets/7aa3ccf1-ab32-4f04-b350-aae87858bf30)

![{C42412BD-7F3F-4BCD-8722-24C83EFBA935}](https://github.com/user-attachments/assets/a0c7bc42-6e39-468c-9670-200d8c1f60f8)


3. Run remote commands: 

![{F244CF2B-5A7C-48D6-BDE0-3F599963BFE0}](https://github.com/user-attachments/assets/27b1519a-999e-4cc9-a6e9-a1f201577c97)

![{BC6BD6AC-21AE-446F-8F29-4328866A8A94}](https://github.com/user-attachments/assets/4ff5a429-21b4-40c1-a496-3fd3c6861f54)

4. Key log for passwords or other credentials

![{8B3601B1-4641-48F0-878E-A853344964FD}](https://github.com/user-attachments/assets/2548bb6b-a263-4a7c-a0eb-c34c8dcb0ccb)

![{5152CB27-D1FC-404F-937F-1070FFE53868}](https://github.com/user-attachments/assets/84a5b550-b2c2-422b-b0e5-0f4360531849)

5. Show Desktop Message Box: 

![{9FA29A79-9922-4A82-B1E7-B1D7096F8C8B}](https://github.com/user-attachments/assets/051fb0a6-6437-4329-89ef-633cd000352e)

![{10B971E0-A66D-4E7D-A40D-50600CBD4200}](https://github.com/user-attachments/assets/05b9253a-cbb4-4d0a-911b-9972346b0878)

6. Remote Desktop to monitor user

![{DDCD031D-E636-48B7-B6F0-AAF73A16D9FD}](https://github.com/user-attachments/assets/de5dc1b9-3f38-494e-8037-b71ccdd62cf5)

![{E60377E6-5E64-447C-8BA8-031C058CFE33}](https://github.com/user-attachments/assets/01f7065f-f5a6-48c1-81e0-22c814dee21a)

7. Elevate priveledges: 

![{7DAE83A5-AD3C-484D-BDA4-3BC3780121B3}](https://github.com/user-attachments/assets/14fb1106-a029-4eea-9211-2d95bd989bb3)


**NOTE:** These actions can be caught in sysmon (some are easier to catch then others). 