1. Objective
To gather volatile and non-volatile digital evidence from a computer system that is currently running. The process involves performing live forensic investigation (triage) while maintaining the integrity of the collected evidence and following proper chain-of-custody procedures.
2. Theory and Concepts
When a computer is switched on and running, important digital evidence is present in its RAM, active network connections, running processes, and temporary system data.

If the computer is immediately shut down, volatile information such as encryption keys, active malware activities, network connections, and credentials stored in memory may be permanently lost.

Live forensics is a method of collecting this temporary system information using trusted forensic tools before proceeding with disk imaging or other static evidence collection.

Important Concepts:

- Volatile Evidence: Digital information that disappears when the computer is powered off. Examples include RAM contents, active network connections, running processes, and encryption keys.

- Live Forensics (Triage): A forensic technique used to collect information from a running computer before shutting it down. It helps preserve important temporary evidence, including active processes, malware activities, and network-related information.
3. Requirements and Tools Used
- Target Environment: A running Windows operating system or a virtual machine.

- Forensic Tools and Built-in Utilities:
- FTK Imager Lite / WinPmem: Used to capture the physical memory (RAM) of the system for forensic examination.
- Command Prompt / PowerShell: Used to identify and collect information about running processes, active network connections, and system activities.
