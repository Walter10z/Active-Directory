# Active Directory Home Lab: Attacking and Detecting with Splunk

![Lab network diagram: Windows Server 2022 domain controller, Windows 10 client, Splunk server, and Kali Linux attacker](https://github.com/Walter10z/Active-Directory/assets/102203609/bd410c60-a06e-4872-9866-e02df7f42841)

## TL;DR

I built a small Active Directory domain in VirtualBox, sent its logs to Splunk, and attacked it from Kali Linux.

- **Attack:** a Crowbar brute-force attack over RDP against a domain user succeeded and gave me a remote session on the Windows 10 machine.
- **Detection:** in Splunk, I found the failed logons (Event ID 4625) followed by the successful one (Event ID 4624) for the targeted account.
- **Simulation:** I also used Atomic Red Team to run two MITRE ATT&CK techniques on the Windows 10 machine: creating a local account and running PowerShell.

## Contents

- [Lab Environment](#lab-environment)
- [Building the Lab](#building-the-lab)
- [Attack: Brute-Forcing RDP with Crowbar](#attack-brute-forcing-rdp-with-crowbar)
- [Detection: Investigating in Splunk](#detection-investigating-in-splunk)
- [Attack Simulation with Atomic Red Team](#attack-simulation-with-atomic-red-team)
- [MITRE ATT&CK Mapping](#mitre-attck-mapping)
- [How to Prevent This Attack](#how-to-prevent-this-attack)
- [Lessons Learned](#lessons-learned)
- [Skills Demonstrated](#skills-demonstrated)

## Lab Environment

| Machine | Role |
|---|---|
| Windows Server 2022 | Domain controller running Active Directory |
| Windows 10 | Domain-joined client and attack target |
| Ubuntu 22.04 LTS | Splunk server (SIEM) |
| Kali Linux | Attacker machine |

**Tools:** VirtualBox, Splunk, Splunk Universal Forwarder, Sysmon, Crowbar, Atomic Red Team

## Building the Lab

### 1. Install Sysmon and the Splunk Universal Forwarder

On both Windows machines, I installed **Sysmon** for detailed endpoint telemetry and the **Splunk Universal Forwarder** to send Windows and Sysmon logs to the Splunk server.

![Sysmon and the Splunk Universal Forwarder installed on the domain controller ADDC01](https://github.com/Walter10z/Active-Directory/assets/102203609/04c477ca-8082-4212-8913-662224ec1bc8)

*Sysmon and the Splunk Universal Forwarder on the domain controller (ADDC01).*

### 2. Install Active Directory

I added the Active Directory Domain Services role to Windows Server 2022 and promoted it to a domain controller.

![Adding the Active Directory Domain Services role in Server Manager](https://github.com/Walter10z/Active-Directory/assets/102203609/91ba52cf-0fb3-4b83-88b3-107264ff3121)

*Adding Active Directory Domain Services.*

### 3. Join Windows 10 to the domain

I joined the Windows 10 machine to the new domain and created domain user accounts in Active Directory, including the one used later as the attack target.

![Joining the Windows 10 machine to the Active Directory domain](https://github.com/Walter10z/Active-Directory/assets/102203609/fc462d87-f60b-4dc9-a6f2-1c409baabe67)

*Joining Windows 10 to the domain.*

### 4. Set up Kali Linux

I installed Kali Linux and configured its network settings so that it could reach the other machines.

![Kali Linux network configuration](https://github.com/Walter10z/Active-Directory/assets/102203609/f0f04db7-7f26-4b7f-be46-13af4c024802)

*Kali Linux network setup.*

## Attack: Brute-Forcing RDP with Crowbar

Crowbar is a brute-force tool that supports RDP and is used by penetration testers and attackers alike. On Kali, I downloaded and unzipped Crowbar, then created a wordlist of 20 passwords.

![Crowbar installed on Kali Linux with a 20-password wordlist](https://github.com/Walter10z/Active-Directory/assets/102203609/e42eac2d-5f53-4650-a02f-1c4c1b657af9)

*Crowbar and the password wordlist on Kali Linux.*

With all four machines running, I launched the attack against the Windows 10 machine, targeting the domain user Jenny Smith (`jsmith`). Crowbar found the correct password, which gave me access over RDP.

![Crowbar brute-force attack succeeding against the jsmith account over RDP](https://github.com/Walter10z/Active-Directory/assets/102203609/28e4e5ce-e5b4-4680-8f48-371fc8b47ffb)

*A successful brute-force attack against `jsmith`.*

## Detection: Investigating in Splunk

### Failed logons

Windows records every failed logon as **Event ID 4625**. I searched for failed logons against the targeted account:

```spl
index=endpoint jsmith EventCode=4625
```

![Splunk search results for Event ID 4625 failed logons for jsmith](https://github.com/Walter10z/Active-Directory/assets/102203609/01370be4-5742-488b-86cd-c42db6bccc9d)

*Failed logons for `jsmith` from the brute-force attempts.*

### Successful logon

Next, I checked whether any attempt succeeded. Windows records a successful logon as **Event ID 4624**:

```spl
index=endpoint jsmith EventCode=4624
```

![Splunk search results for Event ID 4624 successful logons for jsmith](https://github.com/Walter10z/Active-Directory/assets/102203609/5b2dd180-f988-40f4-93bd-ac7c205a8950)

*Successful logon for `jsmith`.*

### Findings

A burst of failed logons for one account, followed shortly by a successful one, is the classic sign that a brute-force attack worked. The logs confirmed that the attacker got into the Windows 10 machine through RDP. They also gave me indicators of compromise (IOCs), such as the source of the logons, to scope the incident and decide whether to escalate.

## Attack Simulation with Atomic Red Team

[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team), by Red Canary, is a library of small tests ("atomics") that each simulate one MITRE ATT&CK technique. Running them lets you check whether your logging and detections would catch that technique.

I installed Atomic Red Team on the Windows 10 machine and ran two tests.

![Installing Atomic Red Team on Windows 10](https://github.com/Walter10z/Active-Directory/assets/102203609/9004c14c-117a-4a9a-a3c7-167e613dcaaf)

*Installing Atomic Red Team.*

![Running Atomic Red Team test T1136.001, creating a local account](https://github.com/Walter10z/Active-Directory/assets/102203609/305c3816-b4e6-4d6c-b2f9-a4766ecfdafb)

*T1136.001: creating a local account, a common way for attackers to keep access.*

![Running Atomic Red Team test T1059.001, PowerShell execution](https://github.com/Walter10z/Active-Directory/assets/102203609/4f41742a-4f7d-4ac2-a8cc-caf2ffff918c)

*T1059.001: running commands through PowerShell.*

## MITRE ATT&CK Mapping

| Technique | ID | Where it appears in this lab |
|---|---|---|
| Brute Force: Password Guessing | [T1110.001](https://attack.mitre.org/techniques/T1110/001/) | Crowbar wordlist attack against `jsmith` |
| Remote Services: Remote Desktop Protocol | [T1021.001](https://attack.mitre.org/techniques/T1021/001/) | RDP session gained after the brute force |
| Create Account: Local Account | [T1136.001](https://attack.mitre.org/techniques/T1136/001/) | Atomic Red Team test |
| Command and Scripting Interpreter: PowerShell | [T1059.001](https://attack.mitre.org/techniques/T1059/001/) | Atomic Red Team test |

## How to Prevent This Attack

- **Account lockout policy:** lock an account after a few failed attempts. A 20-password guessing attack would have been stopped early.
- **Strong passwords:** enforce length and complexity, and block common passwords, so that wordlists don't work.
- **Limit RDP exposure:** allow RDP only from trusted hosts or through a VPN or gateway, and enable Network Level Authentication.
- **MFA:** require multi-factor authentication for remote access, so a guessed password alone isn't enough.
- **Alerting:** create a Splunk alert for many 4625 events followed by a 4624 for the same account, so a brute-force attack is caught as it happens.

## Lessons Learned

- **Weak passwords fall fast.** A wordlist of only 20 passwords was enough to get into a domain account, because nothing limited the attempts.
- **Logging has to be set up before an attack.** Because Sysmon and the forwarder were already in place, the attack was visible in Splunk afterward.
- **Event IDs tell the story.** Failed logons (4625) followed by a success (4624) were all it took to confirm the compromise.
- **Seeing both sides helps.** Running the attack myself made it clear what the defender's logs should show.

## Skills Demonstrated

- Active Directory: domain controller setup, domain join, and user management
- Splunk: log ingestion with the Universal Forwarder and SPL searches
- Sysmon endpoint logging
- Windows security event analysis (4624, 4625)
- Brute-force attacks with Crowbar
- Attack simulation with Atomic Red Team and MITRE ATT&CK mapping
- VirtualBox networking across Windows and Linux machines
