# Nmap Basics — Host & Service Discovery

Quick reference notes for network scanning and enumeration in lab environments.

| Command / Flag | Description |
| :--- | :--- |
| `nmap <target>` | Basic scan of the top 1000 TCP ports |
| `nmap -sn <network/24>` | Ping scan (host discovery only, no port scan) |
| `nmap -sS <target>` | TCP SYN (stealth) scan |
| `nmap -sT <target>` | Full TCP Connect scan |
| `nmap -sU <target>` | UDP port scan |
| `nmap -sV <target>` | Service and version detection on open ports |
| `nmap -O <target>` | Operating system detection |
| `nmap -p 22,80,443 <target>` | Scan specific ports |
| `nmap -p- <target>` | Scan all 65,535 TCP ports |
| `nmap -oN output.txt <target>` | Save scan output in normal text format |
