# Live System Forensics: Volatile and Non-Volatile Evidence Collection

### Key Concepts

- **Volatile Evidence:** Digital information that is lost when a system loses power. Examples include RAM contents, active network connections, running processes, and encryption keys.

- **Live Forensics (Triage):** The process of collecting and examining temporary system information while the computer is running. It helps preserve evidence that may otherwise disappear after shutdown.

- **Non-Volatile Evidence:** Digital information that remains stored even after the system is powered off. Examples include files, disk contents, system logs, and registry data.

- **Chain of Custody:** A documented record of evidence collection, handling, transfer, and storage to maintain its authenticity and integrity.

### Target Environment
- Running Windows operating system or Windows virtual machine.

## Step-by-Step Execution Procedure

### Step 1: Creating a Dedicated Evidence Directory

A separate folder was created on the local system to store all collected forensic evidence and output files. This helps keep the collected data organised and prevents accidental overwriting of existing files.

**Command:**

```cmd
mkdir Forensics_Output
```

<img width="1024" height="663" alt="Screenshot (897)" src="https://github.com/user-attachments/assets/c3f8fe04-de01-4404-8573-55b48413dfd6" />

**Purpose:**
- Creates a dedicated folder for storing forensic output.
- Keeps collected evidence organised in one location.
- Helps separate investigation-related files from other system data.

### Step 2: Collecting Active Network Connections and Configurations

The system's current network activity was examined to identify active connections, listening ports, and associated process IDs (PIDs). The collected information was redirected to a text file for documentation and further forensic analysis.

**Command:**

```cmd
netstat -ano > C:\Forensics_Output\netstat_output.txt
```

<img width="765" height="110" alt="Screenshot (898)" src="https://github.com/user-attachments/assets/98391350-8587-4fb1-9440-1c2b2a31ed69" />

**Purpose:**
- Displays active TCP connections and listening ports.
- Identifies the Process ID (PID) associated with each connection.
- Redirects the command output into a text file.
- Helps document the network activity present at the time of investigation.

<img width="1021" height="621" alt="Screenshot (899)" src="https://github.com/user-attachments/assets/a72db513-2a60-4435-9c3e-bed3137d0769" />

:: Capture complete network adapter configuration
ipconfig /all > C:\Forensics_Output\ipconfig_output.txt

<img width="760" height="97" alt="Screenshot (900)" src="https://github.com/user-attachments/assets/6b9bfc18-18f6-4b6d-a03f-f19ae813ee53" />

<img width="891" height="483" alt="Screenshot (901)" src="https://github.com/user-attachments/assets/fed198a0-43d8-41d8-8a9a-105db95d8d35" />

:: Export local DNS resolver cache
ipconfig /displaydns


<img width="1014" height="661" alt="Screenshot (902)" src="https://github.com/user-attachments/assets/87dd170b-be01-43f0-9b6f-040857389f3b" />

### Step 3: Enumerating Running Processes and Services

The running processes on the system were examined and their details were exported into a text file. This information helps document the programs currently executing during the forensic investigation.

**Command:**

```cmd
tasklist /v > C:\Forensics_Output\running_processes.txt
```


<img width="806" height="125" alt="Screenshot (903)" src="https://github.com/user-attachments/assets/97e63a9a-32cd-4a2e-970b-7a31aa78903f" />

<img width="1027" height="649" alt="Screenshot (904)" src="https://github.com/user-attachments/assets/36785086-3b7b-4b70-9aea-2598e4b3169c" />

**Purpose:**
- Retrieves a list of currently running processes.
- Displays additional process details, including window titles and session information.
- Helps identify unfamiliar or potentially suspicious processes.
- Provides information that can be used for further forensic investigation.

Export system services status
sc query > C:\Forensics_Output\services_status.txt

<img width="836" height="78" alt="Screenshot (905)" src="https://github.com/user-attachments/assets/bcf477e0-149e-4b15-9863-bfc59ed10efd" />


<img width="1025" height="642" alt="Screenshot (906)" src="https://github.com/user-attachments/assets/d507a66b-ef88-4250-989d-838667a04d2b" />


**Explanation:** This provides a snapshot of active software applications and
background daemons, which is vital for idenƟfying malicious code running
in memory.


### **Step 4: Acquiring Process Memory and Triage Artifacts**

Process-specific memory data was collected using Windows Task Manager to preserve relevant execution information while avoiding a full system memory dump.

**Procedure:**

1. Opened Windows Task Manager and selected the **Details** tab.
2. Selected the required running process and created a user-mode memory dump.
3. Saved the generated dump files for further forensic examination.
4. Transferred the collected files to the designated forensic working directory.

**Purpose:**

- Captures process-specific memory information.
- Preserves relevant execution data for further analysis.
- Helps investigate suspicious process behaviour.
- Avoids performing a full kernel memory acquisition during this step.


<img width="949" height="703" alt="Screenshot (907)" src="https://github.com/user-attachments/assets/3c92a39b-39e9-4ea5-b790-7a8ea42dfc6e" />

<img width="549" height="304" alt="Screenshot (908)" src="https://github.com/user-attachments/assets/018dcf17-12cb-4aed-a067-e9e2a635f0ba" />


### **Step 5: Generating Cryptographic Hashes for Integrity Verification**

SHA-256 cryptographic hashing was performed on the collected evidence file to establish its integrity and provide a reference value for future verification.

**Command (PowerShell):**

```
Get-FileHash -Path "C:\Forensics_Output\netstat_output.txt" -Algorithm SHA256
```

**Purpose:**

- Generates a SHA-256 hash value for the evidence file.
- Establishes an integrity reference for the collected data.
- Helps detect unauthorised modifications to the file.
- Supports evidence integrity verification during forensic examination.


**Output:** SHA-256 hash value of `netstat_output.txt`.

**GitHub screenshot:** Include the PowerShell command and its resulting hash value.

**Explanation:**

The generated SHA-256 hash serves as a unique digital fingerprint of the evidence file. Comparing hash values during subsequent verification helps identify any changes made to the collected evidence and supports the integrity of the chain-of-custody process.

## 5. Observations and Results

- Collected system information, including process listings, service statuses, network connection details, and other available triage artifacts.
- Saved the collected forensic outputs in the designated directory: `C:\Forensics_Output`.
- Generated cryptographic hash values to establish integrity reference points for the collected evidence files.
- Organised the collected data for further forensic examination.

## 6. Conclusion

Live forensic data collection was carried out on a running Windows system to document its active state and preserve relevant system information. Network connections, running processes, service details, and process-specific memory artifacts were collected and stored in a dedicated evidence directory.

SHA-256 hashing was used to establish integrity reference values for the collected files. This exercise provided practical exposure to live system triage, evidence handling, and fundamental digital forensic procedures.
