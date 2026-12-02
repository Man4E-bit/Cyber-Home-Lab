# Home SOC Lab:Wazuh SIEM onKali
Linux

## Project Overview
I am an aspiring Cybersecurity Analyst
Building a home lab to practice Blue Team
defense and incident response. This respository
documents my hands-on projects.

## Project 1:Linux Log Monitoring 
with Wazuh
**Goal:** Deploy a Security Information
and Event Management (SIEM) system to 
monitor a local network andd detect
simulated attacks.

**Environment:**
*    **Attacker:** Kali linux
*    **Victim:** Metasploitable
*    **SIEM:** Wazuh 4.14 (Manager, Indexer, Dashboard)

**What i did:**
1.Installed Wazuh on Kali Linux VM.
2.Configure the network to allow 
agent communication.

**Skills Learned:** Linux CLI,
Network Configuration, SIEM
Deployment, Log Analysis.

## Project 2: Bash Automation
Scripting
**Goal:** Create an automated backup
script for a linux server.
*    **Script:** 'backup.sh'
*    **Details:** Uses 'tar' to
  compress the '/home/msfadmin'
  directory, dynamically names
  the file using the current date,
  and hanldes permission errors
  gracefully
