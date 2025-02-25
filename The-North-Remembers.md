## Lab Overview: 

This hands-on lab focuses on detecting adversarial activities on Windows endpoints using Sysmon and Velociraptor. Students will learn how attackers leverage PsExec for lateral movement, Named Pipes for covert communication, and various injection techniques to execute code stealthily. The lab will cover Windows Event Logs, Sysmon logging, and Velociraptor's endpoint telemetry collection to detect and analyze these threats effectively.
By the end of the lab, you will have a structured approach to threat hunting, leveraging both Sysmon and Velociraptor for deep endpoint visibility and forensic analysis.

**Objectives:** 

🔹 Detect and analyze PsExec execution on Windows endpoints using Sysmon and Event Logs.

🔹 Identify and monitor Named Pipes activity leveraged by attackers for remote code execution and  C2 communications.

🔹 Utilize Sysmon for real-time logging and telemetry collection to detect threats.

🔹 Correlate multiple logs and telemetry sources to identify adversary techniques.

**Learning Outcomes:**

🔹 Understand how adversaries use PsExec, Named Pipes, and Injection techniques for stealthy execution and lateral movement.

🔹 Configure Sysmon with a custom logging policy to detect key attack techniques.

🔹 Query Windows Event Logs and Sysmon logs to detect suspicious execution patterns.

🔹 Correlate logs from multiple sources to develop a clear timeline of an attack.


## Task #1 -- Detecting Named Pipes

**Section 1: Introduction to Named Pipes in Windows**

Named pipes are an inter-process communication (IPC) mechanism in Windows that allow data exchange between local and remote processes.
Common legitimate uses include:
* Windows RPC (Remote Procedure Call) communications.
* Client-server applications exchanging data securely.
* Communication between system processes (e.g., lsass.exe, svchost.exe).

However, adversaries exploit named pipes for covert command execution and stealthy lateral movement (more later in the course) using tools like:

* Cobalt Strike
* Meterpreter
* Impacket's SMBExec and PsExec
* Sliver C2

Why are Named Pipes a Security Concern? 

* Attackers use named pipes to execute commands remotely without dropping files to disk.
* They facilitate "fileless" attacks that evade traditional antivirus solutions.
* Named pipes help attackers blend in with legitimate Windows system processes.

**Section : Setting up the Lab**

1. Enable Windows Event Logging for Named Pipes

```
auditpol /set /subcategory:"Process Creation" /success:enable /failure:enable
```

2. Verify logging is active:

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" -MaxEvents 5 |
Where-Object {$_.Id -eq 4688}
```

**Section 3: Simulating Named Pipe Remote Execution**

1. Start your kali web server in your Public Directory 
2. Go to DC02 and browse to your server and download 'NamedPipes.exe'
3. Go to DC01 and browse ro your server and upload ‘NamedPipesClient.exe”
4. On your DC02 run NamedPipes.exe

![image](https://github.com/user-attachments/assets/c9da20c2-dddb-41c9-9cbe-df92513eb1f6)

5. On DC01 run ‘NamedPipesClient.exe 192.168.56.11’ 

![image](https://github.com/user-attachments/assets/a04b3b90-0f0e-48b3-ab64-578f10d006b7)

6. Then on DC02 you should see that it also says it was connected successfully
7. Run a command on through DC01 to execute on DC02:

![image](https://github.com/user-attachments/assets/b5b8a585-e0a0-40f7-a8ce-b01fb9b3f3a9)

NOTE: it says error but it does in fact work 

**Section 4: Detecting Named Pipe Execution**

1. Use Powershell to identify suspicous processes: 

```
Get-WinEvent -LogName Security | Where-Object { $_.Id -eq 4688 -and $_.Message -match "Pipe" }
```

![image](https://github.com/user-attachments/assets/90bdc58e-49a3-4590-9f2f-0be8e273754b)

We cannot view the cmd parameters because named pipes are used to hide the actual commands being executed and usually they cannot be seen unless you enable detailed process tracking. 

2. Use pipelist.exe from sysinternals to find the named pipe: 

```
pipelist64.exe
```

![image](https://github.com/user-attachments/assets/900bfd3f-00b7-4333-b614-bcc6f47ec870)

3. Detecting named pipes with Sysmon

```
# Event ID 17 - Named pipe create
# Event ID 18 - Named pipe connected
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" | Where-Object { $_.Id -eq 17 -or $_.Id -eq 18 }
```

4. Filter for suspicous pipes 

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" | Where-Object { $_.Message -match "PSEXESVC|mimilib|maliciouspipe" }
```

**Conclusion**

* Named pipes are critical for both legitimate and malicious IPC.
* Attackers exploit named pipes for stealthy command execution and lateral movement.
* Windows Event Logs, Sysmon, and PowerShell are essential tools for detecting and hunting named pipe abuse.

## Task #2 - Detecting PsExec

**Section 1: Introduction to PsExec**

What is PsExec?
* PsExec is a lightweight tool from Sysinternals Suite that allows administrators to run commands on remote systems.
* Common use cases:
    * Remote command execution 
    * Deploying software
    * Troubleshooting systems
* However, threat actors also use PsExec for lateral movement within networks.

Why is PsExec a Security Concern? 

* It provides remote command execution without needing additional software.
* Attackers often abuse it to move laterally after compromising an initial system.
* It leaves forensic artifacts that defenders can analyze.

**Section 2: Lab Requirements**

Previous labs have given us all the requirements we need the only thing I had to do was install sysinternals on my target machine

**Section3: Using PsExec for Remote Command Execution**

1. List running processes on target machine

* Target machine: 

![image](https://github.com/user-attachments/assets/c8b351fe-aafa-4b69-a48e-8b276ba6f655)

* Make sure you are in your sysinternals directory and then run this command

```
.\psexec64.exe \\192.168.56.11 -u north\administrator -i tasklist
```

![image](https://github.com/user-attachments/assets/bb42487b-4a0f-4e37-828f-151d25ebfe4f)

2. Create a new process on the target system

```
.\PsExec64.exe \\192.168.56.50 -u north\administrator -s cmd.exe
```

![image](https://github.com/user-attachments/assets/a78c70fb-03ce-468b-bedc-99ef99de166f)

3. Deploy a malicious file (simulation) 

```
\PsExec64.exe \\192.168.56.50 -u north\administrator -d -i -s cmd.exe /c “echo Simulating CMD Execution” 
```

![image](https://github.com/user-attachments/assets/8aa7ceb2-a000-4d99-a58f-6c7cc43b90f4)

![image](https://github.com/user-attachments/assets/2761827d-d23b-4962-9bfe-2a82d6773b8c)

**Section 4: Detetcting PsExec Execution**

Windows Event Logs
* Relevant Event IDs: 
   * Event ID 4624 – Logon event (Type 3 for network logon)
   * Event ID 5145 – Access to a file share
   * Event ID 4688 – Process creation (Shows PsExec execution)
        * Last two are only available if auditing is enabled

1. Show at least two succesfsul logon events of Type 3 using powershell 

```
Get-WinEvent -LogName Security | Where-Object { $_.Id -eq 4624 -and $_.Message -match "Logon Type:\s+3" } | Select-Object TimeCreated, Id, ProviderName, Message -First 2 | Format-List
```

Sysmon Event Logs

* Relavent Event IDs: 
   * Event ID 1 – Process Creation (Detects psexec.exe)
   * Event ID 11 – File Created (psexecsvc.exe is dropped)
   * Event ID 13 – Registry Value Set (Logs PsExec Service info)
   * Event ID 17 – Pipe Created (PSEXECSVC pipe created)
   * Event ID 18 – Connection to Pipe

1. Event ID #1: 

```

Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" | Where-Object {
    $_.Id -eq 1 -and $_.Message -match "PSEXESVC.exe"
} | Select-Object TimeCreated, Id, ProviderName, Message | Format-List -Force
```

2. Event ID #11: 

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" | Where-Object {
    $_.Id -eq 11 -and $_.Message -match "PSEXECSVC.exe"
} | Select-Object TimeCreated, Id, ProviderName, Message | Format-List
```

3. Event ID #13: 

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" | Where-Object {
    $_.Id -eq 13 -and $_.Message -match "PSEXESVC"
} | Select-Object TimeCreated, Id, ProviderName, Message | Format-List
```

4. Event ID #17: 

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" | Where-Object {
    $_.Id -eq 17 -and $_.Message -match "PSEXESVC"
} | Select-Object TimeCreated, Id, ProviderName, Message | Format-List
```

5. Event ID #18: 

```
Get-WinEvent -LogName "Microsoft-Windows-Sysmon/Operational" | Where-Object {
    $_.Id -eq 18 -and $_.Message -match "PSEXESVC"
} | Select-Object TimeCreated, Id, ProviderName, Message | Format-List
```

**Conclusion:**

* PsExec is a powerful tool, but it is commonly misused by attackers.
* Detecting PsExec activity requires monitoring Event Logs and Sysmon.
* Hardening strategies can prevent unauthorized PsExec execution.
