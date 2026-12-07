# detection-lab

A home SOC lab for practising detection engineering end to end: generate attacker behaviour, collect the logs, write detections and prove that they fire.

> **Status: in progress.** This repository documents the build step by step. Sections marked *(planned)* are not finished yet.

## Architecture

```
                 +-------------------------+
                 |  Wazuh (SIEM / XDR)     |
                 |  Ubuntu VM, Docker      |
                 +-----------^-------------+
                             | agent logs
        +--------------------+---------------------+
        |                                          |
+-------+---------------+              +-----------+------------+
| Windows 10/11 VM      |              | Ubuntu VM              |
| Sysmon + Wazuh agent  |              | Zeek (network logs)    |
| Atomic Red Team       |              | Wazuh agent            |
+-----------------------+              +------------------------+
          isolated host-only network (no internet for test VMs)
```

| Component | Purpose |
|---|---|
| [Wazuh](https://documentation.wazuh.com) | Free SIEM/XDR: collects, searches and alerts on logs |
| [Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon) with the [sysmon-modular](https://github.com/olafhartong/sysmon-modular) config | Detailed Windows process, network and file events |
| [Zeek](https://zeek.org) | Network logs (`conn.log`, `dns.log`, `ssh.log`) used by my [sigma-rules](https://github.com/abdullah-talib/sigma-rules) |
| [Atomic Red Team](https://github.com/redcanaryco/atomic-red-team) | Safe, small attack simulations mapped to MITRE ATT&CK |
| [sigma-cli](https://github.com/SigmaHQ/sigma-cli) | Converts Sigma rules into SIEM queries |

## Requirements

- A host with 16 GB RAM or more (32 GB is comfortable) and about 150 GB of free disk space
- VirtualBox, VMware Workstation or Proxmox
- Windows 10/11 evaluation ISO and Ubuntu Server 22.04 or 24.04 ISO

## Build steps

1. **Network:** create an isolated host-only network so test attacks cannot leave the lab.
2. **Wazuh server:** deploy Wazuh with the official single-node Docker setup from [wazuh-docker](https://github.com/wazuh/wazuh-docker), following the Wazuh documentation for your version.
3. **Windows endpoint:** install Sysmon with the sysmon-modular configuration, then install the Wazuh agent and forward the Sysmon event channel.
4. **Zeek sensor:** install Zeek on the Ubuntu VM, monitor the lab interface, and ship Zeek logs to Wazuh with the agent.
5. **Attack simulation:** install Invoke-AtomicRedTeam on the Windows VM and run single techniques, one at a time.
6. **Detections:** write a Sigma rule for each technique, convert it, and record whether it fired in [sigma-rules/tests](https://github.com/abdullah-talib/sigma-rules/tree/main/tests).

## Detection log

| ATT&CK technique | Atomic test | Data source | Detection | Fired? |
|---|---|---|---|---|
| T1046 Network Service Discovery | `nmap -sS` from Ubuntu VM | Zeek `conn.log` | [Port scan correlation](https://github.com/abdullah-talib/sigma-rules/blob/main/rules/network/zeek/zeek_conn_port_scan_correlation.yml) | *(planned)* |
| T1110 Brute Force | `hydra` against lab SSH | Zeek `ssh.log` | [SSH brute force correlation](https://github.com/abdullah-talib/sigma-rules/blob/main/rules/network/zeek/zeek_ssh_bruteforce_correlation.yml) | *(planned)* |
| T1571 Non-Standard Port | `nc` to port 4444 | Zeek `conn.log` | [C2 port rule](https://github.com/abdullah-talib/sigma-rules/blob/main/rules/network/zeek/zeek_conn_outbound_c2_ports.yml) | *(planned)* |
| T1059.001 PowerShell | Atomic T1059.001 | Sysmon event 1 | *(planned)* | *(planned)* |
| T1053.005 Scheduled Task | Atomic T1053.005 | Sysmon event 1, Security 4698 | *(planned)* | *(planned)* |

## Safety

- Run attack simulations only inside this isolated lab, never on machines you do not own.
- Snapshot every VM before running Atomic tests and roll back afterwards.
- Never expose the Wazuh dashboard or lab VMs to the internet.

## License

[MIT](LICENSE)
