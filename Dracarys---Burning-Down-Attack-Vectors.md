## Lab Overview

This hands-on lab focuses on detecting and analyzing malicious files on Windows endpoints using YARA and Velociraptor. Students will learn how to generate custom YARA rules using yarGen, use YARA to scan and identify malicious files, and leverage Velociraptor for advanced endpoint threat hunting. The lab provides a structured approach to identifying adversarial activity and enhancing detection capabilities through automated rule generation and endpoint telemetry collection. By the end of the lab, students will have a solid foundation in file-based threat detection and forensic analysis using these powerful tools.

## Task 1 - Installing and Using yarGen to generate YARA rules

**Step 1: Create a Python Virtual Environment and Install Dependencies**

In kali machine: 

1. Create directory where you want yara installed

```
mkdir yara
cd yara
```

2. Install python3 venv

```
sudo apt install python3 
Sud apt install python3-venv
Sudo apt install python3-pip -y
```

3. Activate the virtual environment:

```
source yargen_env/bin/activate
```

4. Clone the yarGen repository:

```
git clone https://github.com/Neo23x0/yarGen.git
```

5. Navigate to the yarGen directory:

```
cd yarGen
```

6. Install the required dependencies:

```
pip3 install -r requirements.txt
```

**Step 2: Update the yarGen Database**

1. To ensure we have the latest rules, we need to update the yarGen database:
```
python3 yarGen.py --update
```

**Step 3: Collect Executables into a "threats" Directory**

1. Navigate to your working directory

```
cd /home/vagrant/yara/yarGen
```

2. Create directory named threats: 

```
Mkdir threats
```

3. Copy all executables used in previous labs (including Sliver C2 implants, downloaders, injectors, and NamedPipe tools) into the threats directory.

```
Cp /home/vargarnt/Public/*.exe threats
```

**Step 4: Generate YARA Rule**

1. Run yarGen to analyze the executables and generate a yargen_rules.yar file:

```
python3 yarGen.py -m threats/ -o yargen_rules.yar
```

**Step 5: Verify the Generated YARA Rules**

1. In here you should see the programs we have ran in our preivous labs

```
Cat yargen_rules.yar
```

![image](https://github.com/user-attachments/assets/0987e480-323d-4079-962f-96c5219fb6d8)

## Task 2 - Threat Hunting using YARA

**Step 1:**

On DC02

1. Open powershell
2. Create tools directory
3. Navigate to tools directory 
4. Download the latest yara release from [here](https://github.com/VirusTotal/yara/releases/tag/v4.5.2) on your kali system 
5. Extract it on kali then start up your python local web server
6. In powershell run the following command to fetch the yara installer 

```
Invoke-WebRequest -Uri "http://192.168.56.50/yara64.exe" -OutFile "yara64.exe"
```

7. Verify installation with: 

```
./yara64.exe --version
```

**Step 2: Copy YARA Rules to the System**

1. Copy yargen_rules.yar from kali over to DC02
```
Invoke-WebRequest -Uri "http://192.168.56.50/yargen_rules.yar" -OutFile "yargen_rules.yar"
```

**Step 3: Hunt for Malicious Files with YARA**

1. Run YARA against common malware drop locations:
 * ./yara64.exe -r C:\Tools\yargen_rules.yar C:\Users\Public\Downloads
 * ./yara64.exe -r C:\Tools\yargen_rules.yar C:\Windows\Temp
 * ./yara64.exe -r C:\Tools\yargen_rules.yar C:\Users\
       * ./yara64.exe -r C:\Tools\yargen_rules.yar C:\Users\  2> error.txt #this will get rid of any error messages

**Step 4: Document Findings**

1. Create result directory
2. Save the output of the scan to results

```
./yara64.exe -r C:\Path\to\yargen_rules.yar C:\ > C:\Path\to\Results\yara_results.txt
```

3. If malicious files are found, quarantine them:
```
Move-Item -Path C:\Path\To\MaliciousFile -Destination C:\Results\Quarantine -Force
```

## Task 3 - Threat Hunting using Velociraptor

**Step 1 - Getting Ready: **

1. Open the Velociraptor web interface and log in.
 * Reminder: https://192.168.56.201:8889/
2. Click on the Search clients and hit the search button or Enter on your keyboard.
3. Ensure the target system (with the installed agent) is available for queries.

![image](https://github.com/user-attachments/assets/f7c57103-33e3-4ff4-b9fb-35b60ddff6a7)

**Step 2 - Hunting for Evidence of Downloads:**

1. Navigate to Hunt Manager and select the + button to create a New Hunt.
2. On the Configure Hunt tab, write a description of the hunt in the Description field (optional).
3. At the Hunt State option, make sure to select the Start Hunt Immediately option.
4. Goto the Select Artifacts tab and choose Windows.Analysis.EvidenceOfDownload.
5. Read the description of the artifact that you have selected.
6. Before moving forward, check the other tabs without doing any changes this time.
7. Click Launch to run the artifact on the selected endpoint.
8. Analyze the output to identify suspicious or unauthorized file downloads.
    * Go to results 
    * Download results
    * Extract them
    * Navigate to endpoint of interest

**NOTE:** You can look at results without extracting them in velociraptor it just is a little trickier reading

**Step 3: Detecting SysInternals Tool Usage: **

1. Same thing as before but this time chose

```Windows.Registry.Sysinternals.Eulacheck```

2. Get results same way as before or whichever way youp refer

**Step 4 - Parsing Windows Event Logs:**

1. Same steps as before but this time choose 

```Windows.EventLogs.Evtx```

2. I would suggest going onto your endpoints and clearing all log history then running the .exes again so you do not generate too much traffic

**Step 5 - Investigating Executed Applications**

1. Same thing as before but run

```Windows.Forensics.Prefetch```

2. The hunt ran but it did not include any data on the targeted endpoints. After asking some classmates and doing some research I found that Windows Server by default disables prefetch. 

![image](https://github.com/user-attachments/assets/30952d28-469b-4188-9ab0-1793ba77beed)

To try to resolve this issue I enabled prefetch on my DC02 by doing the following: 

![image](https://github.com/user-attachments/assets/98d9d4f2-2c06-4345-8421-bcb3a6fd215d)

After that I still was getting no data so I am just going to ask Professor in class how to resolve this. 

**Step 6: Listing Running Processes**

1. Again same thing as before but run this: 

```Windows.System.Pslist```

2. Then navigate through your results to find suspicious processes that are running on your endpoints: 

![image](https://github.com/user-attachments/assets/7b5e5d85-e861-4177-81a0-91ab9570bcf6)

