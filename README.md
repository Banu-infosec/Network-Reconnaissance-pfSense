

\# Network Reconnaissance \& Vulnerability Assessment Using pfSense



\## Project Overview

This project demonstrates network reconnaissance and vulnerability assessment in an isolated virtual lab. It uses pfSense as a firewall, Kali Linux as the testing machine, and Metasploitable 2 as the intentionally vulnerable target.



The project focuses on network segmentation, service identification, security assessment, traffic analysis, and firewall rule testing.



\## Lab Environment



| Component | Configuration |

|---|---|

| Firewall | pfSense |

| Attacker machine | Kali Linux |

| Target machine | Metasploitable 2 |

| Virtualization | Oracle VirtualBox |

| Traffic analysis | Wireshark |



\### Network Configuration



\- pfSense LAN: 192.168.10.1/24

\- pfSense DMZ (OPT1): 192.168.20.1/24

\- Kali Linux: 192.168.10.101

\- Metasploitable 2: 192.168.20.101



\## Tools Used



\- pfSense

\- Kali Linux

\- Nmap

\- Wireshark

\- Nikto

\- cURL

\- FTP and Telnet clients



\## Practical Work Performed



1\. Configured pfSense LAN and DMZ interfaces.

2\. Connected Kali Linux and Metasploitable 2 to the virtual lab.

3\. Performed network reconnaissance and service detection using Nmap.

4\. Tested anonymous FTP authentication.

5\. Identified Telnet exposure and inspected traffic using Wireshark.

6\. Executed selected Nmap vulnerability detection scripts.

7\. Reviewed HTTP response headers and web paths using cURL.

8\. Assessed the web server using Nikto.

9\. Configured and tested an ICMP firewall rule in pfSense.

10\.Configured a pfSense LAN firewall rule to block TCP port 23 (Telnet) from Kali Linux (192.168.10.100) to Metasploitable 2 (192.168.20.101).

11\.Verified the firewall rule using Nmap. Telnet port 23 changed from open before remediation to filtered after the rule was applied.



\## Key Observations



\- Nmap identified 23 open TCP ports on the target.

\- Anonymous FTP authentication was permitted.

\- Telnet was accessible, and session traffic was observable in Wireshark.

\- Selected SMB vulnerability checks returned negative results; one script encountered an execution error.

\- The HTTP paths `/test/` and `/doc/` returned HTTP 200 responses.

\- ICMP connectivity testing completed successfully after configuring the pfSense firewall rule.



\## Security Recommendations



\- Disable anonymous FTP unless it is required.

\- Replace Telnet with encrypted SSH.

\- Disable unnecessary services and restrict unused ports.

\- Review access permissions for exposed web directories.

\- Review HTTP security headers.

\- Keep services and software updated.

\- Apply restrictive firewall rules between network segments.



\## Evidence



Screenshots are available in the `Evidence` folder.



| Screenshot | Description |

|---|---|

| 01 | Virtual lab architecture |

| 02A–02B | pfSense interface configuration |

| 03 | Nmap service detection |

| 04 | Anonymous FTP testing |

| 05 | Telnet login prompt |

| 06 | Telnet traffic analysis using Wireshark |

| 07A–07B | Nmap vulnerability assessment |

| 08 | HTTP header analysis |

| 09 | Nikto web assessment |

| 10 | Successful ICMP connectivity test |

| 11 | pfSense ICMP firewall rule |



\## Project Report



The detailed assessment report is available in the `Report` folder.



\## Limitations



\- Testing was performed in an isolated virtual lab using an intentionally vulnerable target.

\- No vulnerability exploitation was performed.

\- No credentials were entered during the Telnet traffic capture.

\- HTTP 200 responses do not independently confirm sensitive information exposure.

\- No formal CVSS scoring was performed.



\## Learning Outcomes



\- Understanding network segmentation and firewall configuration.

\- Performing network reconnaissance and service identification.

\- Identifying potential security weaknesses.

\- Analysing network traffic using Wireshark.

\- Testing firewall rules and connectivity.

\- Documenting security observations and recommendations.



