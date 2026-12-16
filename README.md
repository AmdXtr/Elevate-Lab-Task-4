# Elevate-Lab-Task-4
Task 4 : Setup and Use a Firewall on Windows/Linux
Environment
Kali Linux on VirtualBox (IP: 192.168.56.101, Host-only Adapter)
Windows host machine, used for connection testing
Tools: UFW, Python 3 http.server, PowerShell Test-NetConnection


## Steps and Commands

| Step | Command | Run on |
|---|---|---|
| Check firewall status | `sudo ufw status` | Kali |
| Start a test service on port 23 | `sudo python3 -m http.server 23` | Kali |
| Test before blocking | `Test-NetConnection 192.168.56.101 -Port 23` | Windows |
| Block Telnet (port 23) | `sudo ufw deny 23/tcp` | Kali |
| Allow SSH (port 22) | `sudo ufw allow 22/tcp` | Kali |
| Enable the firewall | `sudo ufw enable` | Kali |
| List the rules | `sudo ufw status numbered` | Kali |
| Test after blocking | `Test-NetConnection 192.168.56.101 -Port 23` | Windows |
| Save the configuration | `sudo ufw status verbose > firewall_rules.txt` | Kali |
| Remove the test rule | `sudo ufw delete deny 23/tcp` | Kali |
| Restore original state | `sudo ufw delete allow 22/tcp` and `sudo ufw disable` | Kali |

## Results

| Test | Expected `TcpTestSucceeded` |
|---|---|
| Before the block rule | True |
| After the block rule | False |

A Python web server stood in for a Telnet service, so that port 23 had something listening during the test.

## How a Firewall Filters Traffic
A firewall checks network packets against rules based on direction, IP address, port and protocol. The first matching rule decides whether a packet is allowed, denied (silently dropped) or rejected (refused with a reply). If no rule matches, the default policy applies. UFW by default denies incoming and allows outgoing traffic. It is a front end for Netfilter, the Linux packet filtering system.

## Files
- `firewall_rules.txt`: saved firewall configuration
- `screenshots/`: proof of the rules and tests
