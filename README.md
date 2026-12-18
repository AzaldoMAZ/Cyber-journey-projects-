# Cybersecurity Projects: Honeypot, Network Monitoring & Web App Assessment

Hands-on projects from early in my cybersecurity training, each covering a different side of security work: attracting and logging attackers, monitoring network traffic and scanning a web application for vulnerabilities.

| Project | What it shows | Tools |
|---|---|---|
| [SSH honeypot](SSH-honeypot/) | A fake SSH server that logs every login attempt, records attacker commands and source locations, and writes a security report | Python, Paramiko |
| [Wireshark network monitoring](Wireshark-Based%20Network%20Security%20Monitoring/) | Captured and reviewed live traffic, produced a monitoring checklist and network security assessment | Wireshark |
| [Web app vulnerability assessment](web%20application%20vulnerability%20assessment%20using%20industry%20security%20tools./) | Scanned a deliberately vulnerable web app with Nikto and verified the findings manually | Nikto, Kali Linux |

## Running the honeypot

```bash
cd SSH-honeypot/advanced-ssh-honeypot
pip install paramiko colorama requests   # requests enables attacker geolocation
python honeypot.py
```

The script generates its own SSH host key (`server.key`) on first run. Run it only on an isolated machine or VM, never on a production host.

## Skills demonstrated

Deception and threat-intelligence gathering · Network traffic analysis · Vulnerability scanning and verification · Python scripting · Security reporting

All testing was done against systems I own or deliberately vulnerable lab targets.
