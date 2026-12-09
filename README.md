HTB Sherlock – Assistant: Task Write-up
Evidence: Windows Program Compatibility Assistant (PCA) logs from C:\Windows\appcompat\pca\ 
PcaAppLaunchDic.txt (last launch time per executable) and PcaGeneralDb0.txt (PCA events:
pipe-delimited, with timestamp, result code, path, product, vendor, version, and a message). All events
occurred on 2026-04-08 under user cyberjunkie.
In PcaGeneralDb0, result code 0 with message “Installer failed”, code 2 with “Abnormal process exit with code
0x1”, and code 3 with “PCA resolve is called” are the key patterns used below.
Task 1 – Downloaded archive utility setup
Answer: C:\Users\cyberjunkie\Downloads\7z2600-x64.exe
PcaAppLaunchDic shows the 7-Zip installer being launched from the user's Downloads folder at 11:30:37.
PcaGeneralDb0 identifies it as product 7-zip, vendor Igor Pavlov, version 26.00.
PcaAppLaunchDic: C:\Users\cyberjunkie\Downloads\7z2600-x64.exe|2026-04-08 11:30:37.758
Task 2 – Successful installation time
Answer: 2026-04-08 11:30:39
The first attempt failed: at 11:30:26 PCA logged an abnormal exit (0x1) and 'Installer failed' for
7z2600-x64.exe. The installer was re-run (launch at 11:30:37) and the next PCA event at 11:30:39 is a normal
resolve (code 3) with no failure, which marks the successful install. 7zFM.exe (the installed 7-Zip File
Manager) appears afterwards, confirming it worked.
11:30:26.117|2|...7z2600-x64.exe|...|Abnormal process exit with code 0x1
11:30:26.150|0|...7z2600-x64.exe|...|Installer failed
11:30:39.242|3|...7z2600-x64.exe|...|PCA resolve is called ... result: 0
Task 3 – Exfiltration tool name and version
Answer: rclone 1.73.3
After setting up 7-Zip, the attacker downloaded and extracted the Rclone release into Downloads. Rclone is a
CLI cloud-sync tool commonly abused for exfiltration. PCA records the product as 'rclone' and the version as
1.73.3, matching the folder name rclone-v1.73.3-windows-amd64.
PcaAppLaunchDic:
C:\Users\cyberjunkie\Downloads\rclone-v1.73.3-windows-amd64\rclone.exe|2026-04-08
11:32:00.303
PcaGeneralDb0: ...|rclone|https://rclone.org|1.73.3|...
Task 4 – When the GUI-launched tool was killed
Answer: 2026-04-08 11:32:08
Rclone is command-line only. The attacker double-clicked rclone.exe (launch at 11:32:00), which flashes a
console and does nothing useful, leaving a PCA record. At 11:32:08 PCA logs 'Abnormal process exit with
code 0x1' (result code 2), i.e. the process was terminated, and a follow-up resolve event 0.3 s later. This is the
kill time.
11:32:08.187|2|...rclone.exe|rclone|...|1.73.3|...|Abnormal process exit with code 0x1
11:32:08.517|3|...rclone.exe|...|PCA resolve is called
Task 5 – Start of data collection
Answer: 2026-04-08 11:37:07
PcaAppLaunchDic records the first launch of 7zFM.exe (7-Zip File Manager) at 11:37:07.600. The attacker
used 7-Zip to archive (collect/stage) the data before exfiltration, so this launch is the best evidence of
collection starting.
PcaAppLaunchDic: C:\Program Files\7-Zip\7zFM.exe|2026-04-08 11:37:07.600
Task 6 – Duration of data collection (seconds)
Answer: 175.443
Temporal proximity: 7zFM.exe was launched at 11:37:07.600 (Task 5). PcaGeneralDb0 logs the 7zFM.exe
event at 11:40:03.043, when the process ended/was resolved. 11:40:03.043 - 11:37:07.600 = 175.443
seconds.
11:40:03.043|3|%programfiles%\7-Zip\7zFM.exe|7-zip|igor pavlov|26.00|...
Calc: 11:40:03.043 - 11:37:07.600 = 2:55.443 = 175.443 s
Task 7 – Secure-deletion tool path
Answer: C:\Program Files\Eraser\Eraser.exe
WindowsTerminal.exe was launched at 11:40:16, about 13 seconds after collection ended, consistent with
running rclone from the command line. The attacker then downloaded the Eraser 6.2.0.2996 installer
(11:42:11) and launched the installed Eraser.exe at 11:43:38. Eraser is a secure file-wiping tool used to
permanently delete the tools and leave no traces.
C:\Program Files\WindowsApps\Microsoft.WindowsTerminal_1.23.20211.0_x64__8wekyb3d8bbwe\Window
sTerminal.exe|2026-04-08 11:40:16.828
C:\Users\cyberjunkie\Downloads\Eraser 6.2.0.2996.exe|2026-04-08 11:42:11.726
C:\Program Files\Eraser\Eraser.exe|2026-04-08 11:43:38.671
Attack timeline (2026-04-08)
Time
Event
11:30:26
11:30:39
7-Zip installer fails
7-Zip installed successfully
11:32:00
rclone.exe launched via GUI
11:32:08
11:37:07
rclone process killed
7zFM.exe launched - data collection begins
11:40:03
11:40:16
7zFM.exe ends - collection concluded (175.443 s)
Windows Terminal opened (rclone via CLI likely)
11:42:11
11:43:38
Eraser installer launched
Eraser.exe launched - anti-forensic cleanup
