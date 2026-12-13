# Live System Forensics: Volatile and Non-Volatile Evidence Collection

## 1. Objective

To acquire volatile and non-volatile digital evidence from an active computer system through live forensic investigation. The process focuses on collecting important system information while maintaining evidence integrity and following proper forensic chain-of-custody procedures.

## 2. Overview and Theoretical Background

A running computer system contains valuable digital evidence in its RAM, active network connections, running processes, and temporary system data.

Shutting down a system before collecting this information may result in the permanent loss of volatile evidence, including encryption keys, active network sessions, running malware activities, and information stored in memory.

**Live forensics**, also known as live response or forensic triage, involves examining a running system and collecting its current state using trusted forensic utilities before proceeding with static disk acquisition.

### Key Concepts

- **Volatile Evidence:** Digital information that is lost when a system loses power. Examples include RAM contents, active network connections, running processes, and encryption keys.

- **Live Forensics (Triage):** The process of collecting and examining temporary system information while the computer is running. It helps preserve evidence that may otherwise disappear after shutdown.

- **Non-Volatile Evidence:** Digital information that remains stored even after the system is powered off. Examples include files, disk contents, system logs, and registry data.

- **Chain of Custody:** A documented record of evidence collection, handling, transfer, and storage to maintain its authenticity and integrity.

## 3. Requirements and Tools

### Target Environment
- Running Windows operating system or Windows virtual machine.

### Tools and Utilities

| Tool | Purpose |
|---|---|
| FTK Imager Lite | Acquisition of physical memory (RAM). |
| WinPmem | Forensic memory acquisition. |
| Command Prompt | Identification of system processes and network connections. |
| PowerShell | Collection of system information and live response data. |

## 4. Step-by-Step Execution Procedure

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

**Output File:** `netstat_output.txt`

<img width="1021" height="621" alt="Screenshot (899)" src="https://github.com/user-attachments/assets/a72db513-2a60-4435-9c3e-bed3137d0769" />

:: Capture complete network adapter configuraƟon
ipconfig /all > C:\Forensics_Output\ipconfig_output.txt

<img width="760" height="97" alt="Screenshot (900)" src="https://github.com/user-attachments/assets/6b9bfc18-18f6-4b6d-a03f-f19ae813ee53" />

<img width="891" height="483" alt="Screenshot (901)" src="https://github.com/user-attachments/assets/fed198a0-43d8-41d8-8a9a-105db95d8d35" />

:: Export local DNS resolver cache
ipconfig /displaydns


<img width="1014" height="661" alt="Screenshot (902)" src="https://github.com/user-attachments/assets/87dd170b-be01-43f0-9b6f-040857389f3b" />


Explanation:
This information helps investigators identify suspicious network connections, potential command-and-control (C2) communication, and unauthorised remote access. By associating network connections and open ports with their respective Process IDs (PIDs), investigators can determine which processes are responsible for the network activity.
