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

```‘/home/vagrant/yara/yarGen’```

2. Create directory named threats: 

```Mkdir threats```

3. Copy all executables used in previous labs (including Sliver C2 implants, downloaders, injectors, and NamedPipe tools) into the threats directory.

```Cp /home/vargarnt/Public/*.exe threats```

**Step 4: Generate YARA Rule**

1. Run yarGen to analyze the executables and generate a yargen_rules.yar file:

```python3 yarGen.py -m threats/ -o yargen_rules.yar```


