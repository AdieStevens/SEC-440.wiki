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

![{4EAE59BF-9234-4F9A-B18A-43C2FE7BF392}](https://github.com/user-attachments/assets/e2a4f89a-abea-4db0-a72c-4d3aa2757d80)

![{BC6BD6AC-21AE-446F-8F29-4328866A8A94}](https://github.com/user-attachments/assets/4ff5a429-21b4-40c1-a496-3fd3c6861f54)
