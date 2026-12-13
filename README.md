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

**Purpose:**
- Creates a dedicated folder for storing forensic output.
- Keeps collected evidence organised in one location.
- Helps separate investigation-related files from other system data.

