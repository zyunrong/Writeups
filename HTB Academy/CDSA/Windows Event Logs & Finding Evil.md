# File Upload Attacks Skills Assessment
1. [Description](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#description)
2. [Walkthrough](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#walkthrough)
   - [Q1](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#q1)
   - [Q2](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#q2)
   - [Q3](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#q3)
   - [Q4](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#q4)
   - [Q5](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#q5)
   - [Q6](https://github.com/zyunrong/Writeups/blob/main/HTB%20Academy/CDSA/Windows%20Event%20Logs%20%26%20Finding%20Evil.md#q6)
## Description
```
To keep you sharp, your SOC manager has assigned you the task of analyzing older attack logs and providing answers to specific questions.

Navigate to the bottom of this section and click on Click here to spawn the target system!

RDP to [Target IP] using the provided credentials, examine the logs located in the C:\Logs\* directories, and answer the questions below.
```
## Walkthrough
### Q1
```
By examining the logs located in the "C:\Logs\DLLHijack" directory, determine the process responsible for executing a 
DLL hijacking attack. Enter the process name as your answer. Answer format: _.exe
```
First, I checked what type of logs are in the DLLHijack directory. In this case, Sysmon logs.
<img width="1009" height="685" alt="image" src="https://github.com/user-attachments/assets/0764a11a-821b-4bb6-bbb2-ac2cbd6c70f0" />

Next, some common IOCs related to DLL Hijack are that the image loaded is not signed. 
Using this, we can build a detection to filter Sysmon logs for Event ID 7 (Images loaded), to find unsigned DLL that have been loaded into a process. 

`Get-WinEvent -FilterHashtable @{Path='C:\Logs\DLLHijack\DLLHijack.evtx'; ID=7} | Where-Object {$_.Properties[12].Value -eq "false"} | Format-List`
</br>
This query finds those logs with 'Signed: false', the corresponding index for the 'Signed' field is 12.
<img width="1006" height="670" alt="image" src="https://github.com/user-attachments/assets/d6b8cdf0-4555-40fb-9197-de56853f916d" />
Running this, we can see an executable loading `DismCore.dll` from the `ProgramData` directory which is the process responsible for executing the DLL Hijack.

### Q2
```
By examining the logs located in the "C:\Logs\PowershellExec" directory, determine the process that executed unmanaged 
PowerShell code. Enter the process name as your answer. Answer format: _.exe
```
Some common IOCs related to unmanaged PowerShell code is the loading of `clr.dll` or `clrjit.dll` into unmanaged processes,
allowing the execution of powershell commands directly inside the memory. Using this, we can once again filter Sysmon logs
for Event ID 7, to find those processes loading `clr.dll`.

`Get-WinEvent -FilterHashtable @{Path='C:\Logs\PowershellExec\PowershellExec.evtx'; ID=7} | Where-Object {$_.Properties[5].Value -like "*clr.dll"} | Format-List`
</br>
<img width="1008" height="360" alt="image" src="https://github.com/user-attachments/assets/3a99a4a5-479d-4d05-a85b-1d8b8fbcacdb" />

Running this, we found an executable that is an unmanaged process, that is not supposed to load `clr.dll`, which is the answer.
### Q3
```
By examining the logs located in the "C:\Logs\PowershellExec" directory, determine the process that injected into the 
process that executed unmanaged PowerShell code. Enter the process name as your answer. Answer format: _.exe
```
To inject the unmanaged powershell code, the original process would have to create a remote thread in the answer to Q2.
The logs for this can be found in Sysmon logs Event ID 8 (CreateRemoteThread). We can use the PID, `3776`, found in Q2 as the `TargetProcessID` to identify the source.

`Get-WinEvent -FilterHashtable @{Path='C:\Logs\PowershellExec\PowershellExec.evtx'; ID=8} | Where-Object {$_.Properties[6].Value -like "3776"} | Format-List`
<img width="1012" height="586" alt="image" src="https://github.com/user-attachments/assets/8ba988a0-8487-4cda-82a4-8eebc548b85f" />
Running this, we found the original process that injected the powershell code into PID 3776.
### Q4
```
By examining the logs located in the "C:\Logs\Dump" directory, determine the process that performed an LSASS dump. 
Enter the process name as your answer. Answer format: _.exe
```
Some common IOCs related to credential dumping using LSASS, are that the TargetUser and SourceUser is different.
Using this, we can build a detection to filter Sysmon logs for Event ID 10 (ProcessAccess), to find those targeting `lsass.exe`, with different SourceUser and TargetUser. 

`Get-WinEvent -FilterHashtable @{Path='C:\Logs\Dump\LsassDump.evtx'; ID=10} | Where-Object {$_.Properties[8].Value -like "*lsass.exe" -and $_.Properties[11].Value -ne $_.Properties[12].Value} | Format-List`
<img width="1011" height="348" alt="image" src="https://github.com/user-attachments/assets/57014aa1-0fe6-4d78-9bb7-7da4cf71b23a" />
From here, we can identify the `SourceImage` which has the process that performed the LSASS dump.
### Q5
```
By examining the logs located in the "C:\Logs\Dump" directory, determine if an ill-intended login took place after 
the LSASS dump. Answer format: Yes or No
```
To determine this, we would need to filter for successful logons (Event ID 4624) after 27 Apr 2022, 7:08:56PM (From Q4).

`Get-WinEvent -FilterHashtable @{Path='C:\Logs\Dump\*.evtx'; ID=4624; StartTime=$start} | Format-List`
<img width="999" height="692" alt="image" src="https://github.com/user-attachments/assets/eaabcba9-e174-4c23-b4b0-ecb00c15d690" />
After running this, the only successful logons are initiated by services.exe and seems to be part of normal process. As such, the answer is no ill-intended login took place.
### Q6
```
By examining the logs located in the "C:\Logs\StrangePPID" directory, determine a process that was used to temporarily
execute code based on a strange parent-child relationship. Enter the process name as your answer. Answer format: _.exe
```
To find this, we can filter through Sysmon logs Event ID 1 (Process Creation) to identify parent processes that create `cmd.exe`, which is used for code execution.

`Get-WinEvent -FilterHashtable @{Path='C:\Logs\StrangePPID\StrangePPID.evtx'; ID=1} | Where-Object {$_.Properties[4].Value -like "*cmd.exe"} | Format-List`
<img width="1006" height="465" alt="image" src="https://github.com/user-attachments/assets/899f5d60-9533-41f8-8fc5-834e8595356c" />

Lastly, we can find the suspicious parent process using `cmd.exe` to run `whoami`.
