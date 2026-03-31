# Network Traffic Analysis using Wireshark

Overview
This project demonstrates practical network traffic analysis using Wireshark. A live packet capture was performed on a Wi-Fi network to analyze protocols, identify patterns, and detect potential anomalies.

 Objectives
- Capture real network traffic
- Identify common protocols (DNS, TLS, TCP)
- Analyze packet behavior
- Detect suspicious activity patterns
- Provide security recommendations

Tools Used
- Wireshark
- Windows Environment

Key Findings
- 41,000+ packets captured in 5 minutes
- Majority traffic encrypted using TLS 1.3
- DNS queries revealed multiple external services
- TCP three-way handshakes observed
- Minor TCP anomalies detected (Duplicate ACK, Missing Segments)

Suspicious Observations
- High volume DNS requests
- Third-party tracking domains (Hotjar, DataDog, Intercom)
- TCP anomalies (packet loss indicators)

Security Recommendations
- Enforce HTTPS everywhere
- Implement DNS monitoring
- Deploy IDS/IPS systems
- Use firewall with deep packet inspection

Project Structure
→ Full analysis report
→ Wireshark captures
→ Raw packet capture file

Skills Demonstrated
- Network packet analysis
- Protocol inspection
- Threat identification
- Security reporting

Note
All traffic captured was from my own device and network for ethical and legal compliance.
