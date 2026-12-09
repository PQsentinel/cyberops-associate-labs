# Lab 06 — Exploring Processes, Threads, Handles, and Windows Registry

## Objectives

Explore Windows processes, threads, and handles using Process Explorer, and investigate how Windows Registry settings affect application behaviour.

## Part 1: Exploring Processes

### a. Exploring active processes

Used Process Explorer from the Windows Sysinternals Suite to examine running processes.

- Downloaded and extracted the Windows Sysinternals Suite.
- Launched Process Explorer as an administrator and accepted the licence agreement.
- Used the Find Window's Process tool to identify the process associated with an open Microsoft Edge browser window.
- Examined the process tree and identified the parent process and associated child processes.

**Observation: What happened to the browser window when its process was killed?**

When the Microsoft Edge process was terminated using the Kill Process option, the browser window immediately closed without prompting for confirmation or saving the current session.

### b. Exploring parent and child processes

Opened Command Prompt (`cmd.exe`) and examined its process relationships in Process Explorer.

- Identified `explorer.exe` as the parent process of `cmd.exe`.
- Identified `conhost.exe` (Console Window Host) as a child process.
- Executed a continuous ping command to observe process activity.

**Observation: What happened during the ping process?**

A temporary child process named `PING.EXE` appeared beneath `cmd.exe` in the Process Explorer hierarchy. It consumed a small amount of CPU and memory while the ping operation was running and automatically closed after the operation finished.

### c. Checking a process with VirusTotal

Right-clicked `conhost.exe` in Process Explorer and used the VirusTotal option to check its reputation.

The executable returned a detection score of **0/77**, indicating that none of the 77 engines flagged it in the scan recorded during the exercise.

**Observation: What happened to the child process `conhost.exe` when `cmd.exe` was killed?**

When the parent `cmd.exe` process was terminated, its child process `conhost.exe` was also terminated, as observed during the exercise.

## Part 2: Exploring Threads and Handles

### a. Exploring threads

Selected `conhost.exe` in Process Explorer, opened its Properties window, and navigated to the Threads tab to examine its active execution threads.

**Observation: What type of information is available in the Properties window?**

The Threads tab displayed thread-level information, including:

- Thread ID (TID).
- CPU usage.
- Cycles Delta.
- Suspend Count.
- Start Address.
- Thread start time and state.
- Kernel and user time.
- Context switches.
- Base and dynamic priority.

This information helps in understanding how individual threads execute within a process.

### b. Exploring handles

Navigated to View → Lower Pane View → Handles in Process Explorer to inspect the handles associated with `conhost.exe`.

**Observation: What are the handles pointing to?**

The handles pointed to operating system resources associated with `conhost.exe`, including:

- Section objects.
- Semaphores.
- Thread objects.
- Window stations.

Handles allow processes to access and interact with resources managed by the Windows operating system.

## Part 3: Exploring Windows Registry

### a. Exploring Registry keys

Opened Windows Registry Editor using `regedit.exe` and reviewed the five primary registry root keys:

- `HKEY_CLASSES_ROOT`
- `HKEY_CURRENT_USER`
- `HKEY_LOCAL_MACHINE`
- `HKEY_USERS`
- `HKEY_CURRENT_CONFIG`

### b. Modifying a Registry value

Navigated to the following registry path:

`HKEY_CURRENT_USER\Software\Sysinternals\Process Explorer`

Located the `EulaAccepted` DWORD value and changed its data from `1` to `0`.

**Observation: What was the value of the registry key in the Data column?**

The value displayed in the Data column changed to `0x00000000 (0)`.

**Observation: What happened when Process Explorer was opened again after the change?**

Upon reopening Process Explorer, the Sysinternals Software Licence Agreement appeared again, requiring acceptance before the main monitoring window could open.

## Conclusion

This lab provided practical experience in exploring Windows processes, threads, handles, and registry settings using Process Explorer and Windows Registry Editor.

I learned how to identify parent and child processes, observe temporary processes, examine thread-level information, and understand how handles provide access to operating system resources.

The registry exercise also demonstrated how changing a configuration value can affect application behaviour.

These concepts are relevant to cybersecurity operations because understanding normal process behaviour, system resources, and registry configurations helps when investigating suspicious activities on Windows systems.


## Evidence

The following screenshots document the practical exercises performed during this lab.

### 1. Process Tree
![Process Tree](evidence/process-tree.png)

### 2. Ping Process
![Ping Process](evidence/ping-process.png)

### 3. VirusTotal Analysis of ConHost
![ConHost VirusTotal Analysis](evidence/conhost-virustotal.png)

### 4. Thread Analysis
![Thread Analysis](evidence/thread-analysis.png)

### 5. Handle Analysis
![Handle Analysis](evidence/handle-analysis.png)

### 6. Registry Value Modification
![Registry Value Modification](evidence/registry-value-modification.png)

### 7. Registry Value Verification
![Registry Value Verification](evidence/registry-value-verification.png)

### 8. Process Explorer EULA
![Process Explorer EULA](evidence/process-explorer-eula.png)
