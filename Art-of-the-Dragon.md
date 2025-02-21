## Lab Overview

In this lab, we will learn how to investigate and detect different code injection techniques used by threat actors to evade detection and maintain persistence on a compromised system. The lab consists of multiple tasks designed to provide hands-on experience in analyzing DLL Injection, Process Injection, and Remote PE Injection. These techniques are commonly used by adversaries to execute malicious code within the address space of legitimate processes, making detection and mitigation more challenging.

Through a combination of Sysmon, SysInternals, Process Hacker, Velociraptor, and other forensic tools, we will explore how these attacks work, how they can be identified, and how they can be remediated. This lab will provide a strong foundation for understanding advanced malware analysis, incident response, and digital forensics.

In today’s hands-on labs, you will perform the following:
Task #1 — Lab Setup or Getting Ready
Task #2 — DLL Injection Investigation
Task #3 — Process Injection (Sliver C2 Client)
Task #4 — Remote PE Injection
Task #5 — Lessons Learned (Reflection)

## Task 1 - Setup

Not going to go too in depth with this one as it is just a lab setup. 

First we need to extract lab files

1. Extract the provided injection-tools.7z to your kali working directory
2. Copy all files from each folder provided and put them under the Public directory
3. Start your local python web server
4. Go to your victim machine and download files

Next we want to modiify windows host file on our victim machine 

1. Go to `C:\Windows\System32\drivers\etc\` directory then edit the `host` file with notepad and add the following at the end of the file: 

```
192.168.56.50      simlab.local
```

2. Next confirm domain is reachable by pinging 'simlab.local'

## Task 2 - DLL Injection Investigation

**Overview:**

A malicious script downloads a DLL from an attacker’s server and injects it into an unknown process. You need to determine:
* The location of the downloaded DLL.
* Which process it was injected into.
* The keywords found inside the injected DLL.
* How to remove the injected DLL.

Steps: 

1. Execute the 'RemoteDLL.exe' on our victim machine as administrator

2. Then open sysmon -> filter log -> Event ID '11' -> enter

You should see a dll file was created that has a malicious name: 

![image](https://github.com/user-attachments/assets/dbc23dbf-4a0b-460c-87af-b33c2222c13e)

4. Do the same but filter for Event ID '8': 

![image](https://github.com/user-attachments/assets/9e4d55f6-5ce8-413c-8e05-9f6b7f748501)

5. Identify the Injected Process

* Open command prompt and run the 'ListDlls' executable from sysinternals

```
listdlls64.exe > dlls.txt
```

* Next search the output of this file for the dll

```
type dlls.txt | findstr /i "usercreds.dll"
```

![image](https://github.com/user-attachments/assets/796f4d10-471f-445a-ba48-648dcd004a68)

6. Open procexp64 from sysinternals to confirm the injection

* We know the parent process is explorer.exe, sense this is an injected dll we will click this process then press **Ctrl+D** to open the lower pane and list loaded DLLs

* From here you can do a **ctrl+f** and search for 'usercreds.dll.'

![image](https://github.com/user-attachments/assets/d9872c15-e6a9-4391-b618-bd735edeca43)

7. Analyze the DLLs contents using string executable from sysinternals

```
strtings usercred.dll > strings.txt
```

* Open this .txt file with a text editor of your choice and take note of any suspicous keywords

8. Unload the injected DLL using process Hacker

* First you need to download process hacker which can be found [here](https://processhacker.sourceforge.io/downloads.php) (it is now named "system informer" 

* Open process hacker and locate process hosting this malicious dll file

* Select 'modules' then find the usercreds.dll, right-click and select unload

![image](https://github.com/user-attachments/assets/205074cc-eedd-4a8a-8552-d0f6f26d1f44)

## Task 3 - Process Injection (Sliver C2 Client) 

**Overview:**

A downloader (SliverC2Downloader.exe) retrieves and executes a Sliver C2 client (runme.exe). You need to:

* Identify the origin of runme.exe.
* Find how it was executed.
* Make a copy of your implant.exe, name it runme.exe and make sure it is hosted by your Python web server.

Step: 

1. On our Kali Machine go to your /Public directory and run the following: 

```
cp implant.exe runme.exe # This copys implant and just renames it for runme.exe
```

2. Start local python server and grab the newly created runme.exe on the target machine

3. Back in kali start up sliver

```
sliver-server

mtls

multiplayer
```

4. Then back on windows machine run the SliverC2Downloader.exe (This injects a sliver client into our victim machine ) 

5. Back on our kali machine you will see a new sliver session was created. Go ahead and use that session id

```
use <session id> 
```

Then you are connect into your victims machine 

6. On sysmon we can only confirm the execution of the 'SliverC2Downloader.exe' and where it was connecting to. We cannot find the actual injection process 'runme.exe' because runme.exe was injected into memory, therefore, sysmon cannot detect it

![image](https://github.com/user-attachments/assets/9dbfbb80-b30b-4f0b-9a97-4dc2bcb9190a)

![image](https://github.com/user-attachments/assets/ee66edf3-4d7b-4d41-b4ad-212fe7038836)

7. Run the following command in powershell to try and list the process: 

```
Get-Process | Where-Object { $_.Path -like "*runme.exe*" }
```

It should return with nothing - which is correct because again this process is injected into memory

8. We can also use TCPView from sysinternals to check for the address this SliverC2Downloader is connecting to:

![image](https://github.com/user-attachments/assets/7e6d9ae3-e6d8-46c7-b8b1-0e01a9548ac1)

9. If we were to check our registry editor under 'HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run' we again will not find 'runme.exe' because it is injected into memory and it doesn't exist as a standalone file on disk

## Task 4 - Remotte PE Injection

**Overview:**

A downloader executes a fully in-memory PE, which continuously spawns message boxes. You need to:
* Identify the injection.
* Find the memory space used by the payload.

Steps: 

1. Run the attack simulation by executing 'RemoteMsgBox32.exe on the victim machine. 

2. Analyze memory space in process explorer

* Open process explorer 
* Goto the properties of the process then the Strings tab
* Search for one of the strings in the message box using **ctrl+f**

![image](https://github.com/user-attachments/assets/4c59b054-a25f-461e-8c01-cdc9c40e3e12)

* You will notice you cannot find any text of the message box in there, how come? Because this is not reading the processes memory rather it is reading the exe ALSO it may see it in strings but it would be put into unicode therefore unable for us to interpret

3. Use process hacker to dump memory 

* Open sysinformer (process hacker)
* Find RemoteMsgBox32.exe and double click on it
* Go to memory
* Then we want to dump the correct memory region to find the text message, we dumped the one with the read, write and execute permissions as that is a red flag. 
* Then once dumped we can go into cmd and run the following command from our sysinternals directory

![image](https://github.com/user-attachments/assets/1c2069ff-2759-4c4c-b53a-056443bad1b5)

* Then we were able to find the string of the message box: 

![image](https://github.com/user-attachments/assets/d7aac20c-5bbf-405f-a77d-a08312f7b5af)


