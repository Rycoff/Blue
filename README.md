# HTB - Blue

### Machine Information

- Difficulty: Easy
- OS: Windows
- Status: Retired
- Access: VIP

Blue is a Windows machine vulnerable to the EternalBlue exploit (MS17-010 / CVE-2017-0144), which affects multiple versions of Microsoft Windows:

- Windows Vista
- Windows 7
- Windows Server 2008
- Windows 8.1
- Windows Server 2012
- Windows 10
- Windows Server 2016

## 1. Initial Enumeration

I started by performing an Nmap scan against the target machine to identify open ports, running services, and potential vulnerabilities.

```bash
sudo nmap -sV -sC 10.129.2.60
```
### Scan Explanation
- `-sV` enables version detection, allowing Nmap to identify service versions running on open ports.
- `-sC` runs Nmap's default script set, which performs basic enumeration and vulnerability-related checks against discovered services.

This type of scan is useful during the initial reconnaissance phase because it provides a quick overview of the target system and helps identify potential attack vectors.

### Scan Results

The scan revealed several open ports, including SMB services running on port 445, which is commonly associated with Windows file sharing.

From the gathered information, it appeared that the target was running an older version of Windows that could potentially be vulnerable to the EternalBlue exploit (MS17-010).

### Scan Result

<img width="977" height="844" alt="image" src="https://github.com/user-attachments/assets/f4b6c568-c302-4537-ae2f-5e12a656c21b" />

## 2. Service Enumeration

After discovering that SMB was running on port 445, I continued enumerating the SMB service to gather additional information about the target.

### SMB Enumeration

To interact with the SMB service and check for accessible shares, I used `smbclient`:

```bash
smbclient -L \\\\110.129.2.60
```
### Command Explanation
- `-L` lists available SMB shares on the target.

This is useful during SMB enumeration because some systems allow anonymous access to shared resources or reveal useful information without authentication.

### Results

The command successfully communicated with the SMB service and revealed information about the target system and available shares.

The presence of SMBv1 and exposed SMB services further suggested that the machine could potentially be vulnerable to MS17-010 (EternalBlue).

### Scan Result - smbclient
<img width="688" height="867" alt="image" src="https://github.com/user-attachments/assets/22d2b838-e410-40d6-86d8-aec61e3df6c3" />
<img width="768" height="231" alt="image" src="https://github.com/user-attachments/assets/3d3f56be-1311-4141-9ab6-7c021a865260" />
<img width="761" height="274" alt="image" src="https://github.com/user-attachments/assets/d1ab5ce3-c2e3-4f7a-9e7d-7bfa7d55d54b" />


## 3. Vulnerability Identification

To verify whether the machine was vulnerable to MS17-010, I ran the following command:

```bash
sudo nmap --script=smb-vuln-ms17-010 10.129.2.60
```
### Scan Result

<img width="911" height="693" alt="image" src="https://github.com/user-attachments/assets/a47823d2-5aae-4f5b-8a9b-0d25bb2620e9" />

### Results

The scan confirmed that the target was vulnerable to MS17-010, also known as EternalBlue.

This vulnerability affects SMBv1 and allows remote code execution on vulnerable Windows systems.

## 4. Exploitation

After confirming that the target was vulnerable to MS17-010 (CVE-2017-0144), I used Metasploit to identify and exploit the vulnerability in order to gain remote access to the machine.

### Metasploit

I started the Metasploit Framework:

```bash
msfconsole
```

Within Metasploit, I searched for an exploit module related to the vulnerability using its CVE / MS17-010 identifier:

<img width="772" height="927" alt="image" src="https://github.com/user-attachments/assets/53fdf0e1-d409-4972-983c-64734b728d79" />

The search returned the EternalBlue exploit module targeting SMBv1 on vulnerable Windows systems.

I then selected the module:

<img width="1507" height="721" alt="image" src="https://github.com/user-attachments/assets/a5b529fe-02ba-45c5-ba6a-d94edbccedde" />

### Exploit Configuration

After selecting the EternalBlue exploit module, I configured the required parameters to ensure proper communication between the attacker and the target system.

- `RHOSTS` was set to the target machine’s IP address to define the remote system that the exploit should be executed against.
- `LHOST` was set to my local machine’s IP address in order to receive the incoming connection once the payload was successfully executed.

These settings are required to establish a connection between the exploited host and the attacker machine during a reverse connection scenario.

<img width="1876" height="862" alt="image" src="https://github.com/user-attachments/assets/52e48094-64a1-4166-b903-d3840752916c" />

### Exploitation

After configuring the EternalBlue exploit module with the required parameters, I executed the attack against the target system.

```bash
exploit
```

<img width="1894" height="789" alt="image" src="https://github.com/user-attachments/assets/e9143e28-2480-4793-85a3-237b33354397" />

## 5. Privilege Escalation

After gaining initial access to the target system, I performed basic system enumeration to understand the current user context and gather information relevant for potential privilege escalation.

### Initial System Enumeration

To identify the operating system and system details, I executed:

```bash
sysinfo
```
<img width="619" height="213" alt="image" src="https://github.com/user-attachments/assets/ade12e5f-f7f6-474e-a57e-f0b9c5df679f" />

This provided key information about the target environment, including OS version and architecture.

### Current User Context

To verify the privileges of the current session, I used:

```bash
getuid
```
<img width="463" height="71" alt="image" src="https://github.com/user-attachments/assets/0e9a2d26-70aa-4f1f-bf66-37a8f800bedc" />

This confirmed the user level of the compromised session.

### Network Configuration

To gather network-related information about the target, I ran:

```bash
ipconfig
```

<img width="445" height="880" alt="image" src="https://github.com/user-attachments/assets/ebe248a0-6c80-43e1-82ad-7388ec3cbe7d" />

### Shell Access

Further enumeration required a more interactive session on the target system, so I established a command shell from the Meterpreter session.

<img width="633" height="179" alt="image" src="https://github.com/user-attachments/assets/2f1b7dde-4b1e-4514-98dc-f7b640f2e0a4" />

### User and Group Enumeration

To understand local users and group memberships on the system, I executed:

```bash
net user
net localgroup administrators
```

<img width="821" height="880" alt="image" src="https://github.com/user-attachments/assets/0d80ebad-b10e-456e-adbc-e0ce5dcb2ef1" />

These commands were used to identify potential privilege escalation paths based on account privileges.

### Additional System Information

Further system-level details were collected using:

```bash
systeminfo
```

<img width="907" height="854" alt="image" src="https://github.com/user-attachments/assets/c5dc79b4-eee6-42a2-beca-3e70f40c07ca" />

This provided additional context about installed patches and system configuration, which is useful for identifying potential privilege escalation vectors.

## 6. Flags

### User Flag

After gaining initial access to the system, I located and retrieved the user flag.

<img width="545" height="920" alt="image" src="https://github.com/user-attachments/assets/148d7c70-c1df-4bf8-8f32-820c724aeb24" />

### Root Flag

After successfully escalating privileges to NT AUTHORITY\SYSTEM, I retrieved the root flag from the Administrator desktop.

<img width="510" height="408" alt="image" src="https://github.com/user-attachments/assets/72feb8d1-ca6a-4e1c-b695-28a1e9e88e14" />

## 7. Lessons Learned

- Importance of SMB enumeration
- How MS17-010 affects outdated Windows systems
- Basic usage of Metasploit for exploitation
- Understanding the reconnaissance workflow

## 8. Mitigation Recommendations

The system was vulnerable to EternalBlue (MS17-010), a critical vulnerability affecting the SMBv1 protocol. Exploitation allowed remote code execution without authentication, resulting in complete system compromise.

To mitigate this vulnerability, the following actions are recommended:

- Apply Microsoft's security update MS17-010 and ensure all systems are regularly patched.
- Disable SMBv1 across the environment, as the protocol is deprecated and contains multiple security weaknesses.
- Restrict SMB access using firewall rules and network segmentation to limit exposure to trusted hosts only.
- Implement vulnerability scanning and patch management processes to identify and remediate outdated systems.
- Monitor SMB traffic and configure intrusion detection systems to detect exploitation attempts against SMB services.

These measures significantly reduce the risk of remote code execution attacks and lateral movement within the network.

## 9. Key Takeway

Importance of patch management and legacy protocol removal.
