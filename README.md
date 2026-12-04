<p align="center">
  <img src="assets/profile-banner.svg" alt="0xM44k. Security tools, web and mobile apps, and MCP. The card names scopekeeper, ruleglass, and mcp-lantern." width="100%">
</p>

<p align="center">
  <a href="mailto:m11k.08k3@gmail.com"><img src="https://img.shields.io/badge/email-contact-00f3ff?style=flat-square&labelColor=0e1620" alt="Email"></a>
</p>

## About me

I studied computer science with a focus on cyber security (B.Tech). I work in both security and software development.

On the security side I write tools that check one thing carefully. They answer questions like which MCP servers on my machine could leak data when combined, what changed in a lockfile, which firewall rule decides a packet, what an AI agent left in memory, and whether a host really logs what its owner thinks it does. I also build web and mobile applications, and I do research around the Model Context Protocol (MCP): how agents get access to tools, and how that access can be kept under control.

The repositories below are personal projects. You can read the code, run the tests and try each one yourself. Each README also says where the tool stops, because a security result is only useful when you know what it did not look at.

## Projects

| Project | What it does |
|---|---|
| [**mcp-lantern**](https://github.com/0xM44k/mcp-lantern) | Reads MCP client configs and shows which combinations of servers could let injected text leak data or run commands |
| [**ramnesia**](https://github.com/0xM44k/ramnesia) | Looks through a memory dump or a running process for what an AI agent left behind: prompts, tool calls, keys, model details |
| [**tracecheck**](https://github.com/0xM44k/tracecheck) | Runs harmless versions of attacker techniques and checks whether the host's own logs recorded them |
| [**ruleglass**](https://github.com/0xM44k/ruleglass) | Reads iptables rulesets, traces a packet through them, and answers UNCERTAIN when it cannot know |
| [**scopekeeper**](https://github.com/0xM44k/scopekeeper) | Checks command targets against a written test scope and keeps a hash-chained log of what ran |
| [**lockdiff**](https://github.com/0xM44k/lockdiff) | Compares npm, Yarn or pnpm lockfiles for changed hashes, new download hosts and new install scripts |
| [**cryptoscan**](https://github.com/0xM44k/cryptoscan) | Lists the cryptography in a codebase and ranks what to migrate first for post-quantum |
| [**tabletop**](https://github.com/0xM44k/tabletop) | Turns a short description of your systems into an incident response exercise you can run offline |
| [**static-triage**](https://github.com/0xM44k/static-triage) | Scores a Windows PE, an ELF, or a script from its bytes. It does not run the file |
| [**yara-analysis-lab**](https://github.com/0xM44k/yara-analysis-lab) | Compiles a small rule set and scans a file. The sample is not executed |
| [**ml-malware-classifier**](https://github.com/0xM44k/ml-malware-classifier) | Trains a logistic model on features measured from lab-built PE files |
| [**ids-ips**](https://github.com/0xM44k/ids-ips) | Replays a capture and records a simulated block. The host firewall is not changed |
| [**ddos-mitigation**](https://github.com/0xM44k/ddos-mitigation) | Replays a capture and rate-limits a noisy source. Nothing is sent |
| [**arp-defender**](https://github.com/0xM44k/arp-defender) | Reports an ARP binding conflict and does not block the claimed IP |
| [**dns-tunnel-detector**](https://github.com/0xM44k/dns-tunnel-detector) | Alerts on a DNS query only when the name and the query behavior both look wrong |

Most are written in Python and have no third-party dependencies. tracecheck is written in Go.

## Skills

- **Security:** vulnerability assessment and penetration testing, web application security, incident response, SIEM and log analysis, digital forensics, malware analysis
- **Tools:** Linux, Burp Suite, Metasploit, iptables, Volatility 3
- **Development:** Python, Go, JavaScript, TypeScript, HTML and CSS

## Certifications

- [Offensive Pentesting](https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-DXCTUQ1VEG.png) learning path, TryHackMe, 2023
- [Cyber Defense](https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-XJCSUNF8KI.png) learning path, TryHackMe, 2023
- [Jr Penetration Tester](https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-HPOIIPHDG2.png) learning path, TryHackMe, 2023
- Cyber Security Master Program (certificate course), Cyber Heals, 2023
- [Fundamentals of Red Hat Enterprise Linux](https://coursera.org/verify/6R3BRZMZY97R), Coursera, 2023
- Database Foundations Certified Junior Associate, Oracle, 2023
- [AWS Academy Cloud Security Foundations](https://www.credly.com/go/fCq0sYmy), 2022

---

<p align="center">
  <sub><code>m11k.08k3@gmail.com</code></sub>
</p>
