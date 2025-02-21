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
