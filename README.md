# W3 task
# Penetration Testing Report: PwnTillDawn Windows Box (10.150.150.11)

## Phase 1: Reconnaissance & Scanning
* **The Setup:** I established a secure connection to the lab environment using the `PwnTillDawn.ovpn` configuration file via OpenVPN on Kali Linux.
* **The Discovery:** An `nmap` scan of the network range identified a target at **10.150.150.11** running an older Windows version.
* **The Vulnerability:** Further scanning confirmed the target was vulnerable to **MS17-010 (EternalBlue)**, a critical RCE vulnerability in the SMBv1 protocol.

## Phase 2: Gaining Access (Exploitation)
* **The Attack:** I utilized the `exploit/windows/smb/ms17_010_eternalblue` module in Metasploit, configuring the `LHOST` and `RHOST` accordingly.
* **The Breakthrough:** The exploit executed successfully, granting a **Meterpreter session**. Running `getuid` confirmed elevated privileges as `NT AUTHORITY\SYSTEM`.

## Phase 3: Post-Exploitation & Challenges
* **The Initial Hurdle:** Initial automated searches for `flag.txt` returned no results, suggesting the flag was stored in a non-standard location.
* **The Pivot:** I transitioned from the Meterpreter prompt to a native Windows command shell to perform more granular enumeration.
* **Path Confusion:** I overcame a minor technical setback where I initially attempted to execute Windows-specific commands in my local Kali terminal rather than the remote shell.

## Phase 4: Action on Objectives (Finding the Flag)
* **Recursive Enumeration:** I executed a broad search across the entire `C:\` drive to locate any text files:
    ```cmd
    dir /s /b C:\*.txt
    ```
* **The Discovery:** The search identified a high-value file at `C:\Users\Administrator\Desktop\FLAG1.txt`.
* **The Flag:** I used the `type` command to retrieve the proof of compromise: 
    **`PwnTillDawnAcademyIsAwesome!!!`**
* **Additional Loot:** I also uncovered `C:\tmp\pw.txt`, which contained cleartext credentials for the **Administrator** and **Jboden**, highlighting significant security misconfigurations.

## Phase 5: Conclusion & Reporting
* **Verification:** The flag was submitted to the PwnTillDawn portal for validation.
* **Documentation:** All stages, including the exploit execution and file retrieval, were screenshotted for final submission to **Lecturer Adani Kamal**.
