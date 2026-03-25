# Analyzing-malicious-Artifact
Objective: To find the initial Indicators of Compromise (IOCs) from a malware sample without ever touching the malware itself.
# Mini-Incident Investigation: Anatomy of a Qakbot Phish

## Executive Summary

This report documents the analysis of a malicious document identified as part of a Qakbot phishing campaign. The initial artifact was analyzed in a sandbox environment to identify static and behavioral indicators. These indicators were then used to pivot to network traffic analysis, confirming the command-and-control (C2) communication. The findings provide actionable intelligence for detection and prevention.

---

## Phase 1: Initial Artifact Analysis (Static & Behavioral)

*   **Source:** Public submission on ANY.RUN.
*   **Link to Analysis:** [PASTE THE LINK TO THE ANY.RUN REPORT YOU USED HERE]
*   **Initial Vector:** A malicious Microsoft Word Document (`.doc` or `.docx`).
*   **Key Findings:**
    *   Upon execution, the document launched a `powershell.exe` process.
    *   The PowerShell process executed the following suspicious command: `[PASTE THE SUSPICIOUS COMMAND FROM YOUR NOTES HERE]`.
    *   This activity is consistent with known Qakbot TTPs for initial execution.

---

## Phase 2: Network Forensics (PCAP Analysis)

*   **Source:** Malware-Traffic-Analysis.net.
*   **Link to PCAP Source:** [PASTE THE LINK TO THE MALWARE-TRAFFIC-ANALYSIS PAGE HERE]
*   **Analysis Tool:** Wireshark
*   **Key Findings:**
    *   Using the C2 IP address (`[INSERT IP YOU FOUND]`) identified in Phase 1, the corresponding network traffic was isolated in the PCAP file.
    *   The malware was observed communicating with the C2 server over HTTP on port 80. The traffic consisted of HTTP POST requests, likely exfiltrating data or receiving further commands.

### Evidence: Wireshark Filtered Traffic
![Wireshark showing filtered C2 traffic to IP X.X.X.X](./images/your-wireshark-screenshot.png)

---

## Indicators of Compromise (IOCs)

The following IOCs were identified during the investigation and can be used for threat hunting, firewall rules, and SIEM alerts.

### File Hashes
*   **SHA256:** `[PASTE THE SHA256 HASH FROM YOUR NOTES]`

### Network Indicators
*   **C2 IP Address:** `[PASTE THE IP ADDRESS FROM YOUR NOTES]`
*   **C2 Domain:** `[PASTE THE DOMAIN FROM YOUR NOTES, IF ANY]`

---

## Conclusion & Recommendations

The analyzed activity is high-confidence malicious and attributed to the Qakbot trojan.

1.  **Block:** The identified C2 IP address and any associated domains should be blocked at the network perimeter firewall and proxy.
2.  **Detect:** A SIEM detection rule should be created to alert on any future outbound traffic to these network indicators.
3.  **Hunt:** Endpoint detection and response (EDR) logs should be queried for the identified file hash and any instances of `powershell.exe` executing similar commands.
