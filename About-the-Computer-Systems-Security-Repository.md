Welcome to the Computer Systems Security Wiki! This document provides a comprehensive overview of our project, its goals, and how you can get involved.

Project Overview
The Computer-Systems-Security project, developed by University of the Incarnate Word cybersecurity students for the Fall 2025 Cyber Systems Security 3345 course, focuses on understanding and defending against common computer system threats. The primary goal is to provide a practical, hands-on exploration of vulnerabilities and defense techniques, with a specific focus on confidentiality.

This project will demonstrate how unauthorized access to confidential information occurs through a controlled, educational simulation of a phishing attack. The simulation will involve creating a fake login page that mimics a legitimate service and sending a simulated email (the "phishing lure") to direct users to this page. If a user "enters" credentials, the platform will log this information in a safe, educational manner before explaining how their confidential information could be stolen in a real-world scenario.

This project directly illustrates the real-world consequences of social engineering, such as:

* Data Exfiltration: Stealing data for distribution.

* Data Breach: Stealing data for disclosure.

* Identity Theft: Using personally identifiable information to impersonate someone.

The core of this project is to highlight how unauthorized individuals can gain access to information that should be accessible only to approved users.


##  Casebook Table of Contents
Document | Focus | Status
-- | -- | --
[[Chain of Custody]] | Documents the secure handling of evidence (logs and code). | Complete
[[Evidence Analysis]] | Details the examination of the phishing page, logs, and firewall controls. | Complete
[[Timeline of Events]] | Reconstructs the steps of the simulated attack and defense validation. | Complete
[[Final Report]] | The concluding forensic report summarizing findings and lessons learned. | Complete


##  Case Summary (Brief)
Category | Detail
-- | --
Scenario | Simulated organization requiring segmented network & phishing awareness training3.
Core Goal | Demonstrate how segmentation, firewalls, and controlled phishing simulations work together to protect confidentiality4.
Key Objectives | Create isolated VLANs (Internal, Guest, IoT); implement firewall rules; host phishing simulation safely; and validate connectivity and log security events5.
Team Members | Caylan Barnes, Mia Gonzalez, & Nick Ortiz.

Evidence Identification
<html>
<body>
<!--StartFragment--><html><head></head><body>
Item No. | Description of Evidence | Location/Source | Role/Source IP
-- | -- | -- | --
E-001 | Phishing Page Screenshot: Visual proof of the fake login page. | Internal Web Server (PC2 in VLAN20) 8 | Hosted in Guest VLAN (192.168.20.x)
E-002 | Credential Capture Output: Log file showing the captured dummy credentials. | Internal Web Server (PC2 in VLAN20) 99 | Hosted in Guest VLAN (192.168.20.x)
E-003 | Firewall Log Entries: Log showing DROP/BLOCK actions for cross-VLAN traffic. | Logging Server (PC3 in VLAN30) 10 | Hosted in IoT VLAN (192.168.30.x)

</body></html><!--EndFragment-->
</body>
</html>


Acquisition and Integrity
<html>
<body>
<!--StartFragment--><html><head></head><body>
Evidence Item | Action Taken | Handled By |
-- | -- | -- | --
E-001, E-002 | Captured screenshots and retrieved log files demonstrating the phishing attack and capture1212. | Nick Ortiz (Development) | 
E-003 | Retrieved and reviewed the firewall logs showing all dropped packets131313. | Mia Gonzalez (Research) | 
All Evidence | Stored in a documented, secure location for report generation. | Caylan Barnes (Reporting) | 

</body></html><!--EndFragment-->
</body>
</html>

Evidence Analysis
<html>
<body>
<!--StartFragment--><html><head></head><body>
Artifact | Finding | Purpose
-- | -- | --
Fake Login Page (E-001) | A training-safe phishing lure was created and clicked, loading a fake login page (See  16161616). | Confirmed the ability to deceive users and host the simulation safely17.
Credential Capture Log (E-002) | Entering dummy credentials (e.g., student01 / Training123) resulted in the server successfully capturing the attempt18181818. | Demonstrated the confidentiality risk of credential theft19191919.

</body></html><!--EndFragment-->
</body>
</html>

Timeline of Events
<html>
<body>
<!--StartFragment--><html><head></head><body>
Date/Time | Activity | Component/VM Involved | Team Contribution
-- | -- | -- | --
Setup Phase |   |   |  
[12/1/2025] | Virtual environment built and segmented2828. | VirtualBox | Nick Ortiz (Development)
[11/26/25] | Defined VLANs (10-Internal, 20-Guest, 30-IoT)2929. | Network Architecture | Mia Gonzalez (Research)
[12/4/25] | VMs configured with static IPs and assigned to respective VLANs30. | PC1, PC2, PC3 31 | Nick Ortiz (Development)
[12/2/2025 | Windows Firewall rules implemented to restrict lateral movement32323232. | Windows VMs | Nick Ortiz (Development)
Execution Phase |   |   |  
2025-12-06 | Connectivity Validation: Executed ping and curl tests. | PC1, PC2, PC3 | Mia Gonzalez (Research)
2025-12-06 | Confirmed Same-VLAN success and Cross-VLAN block (Evidence E-003)33. | Firewall Logs | Mia Gonzalez (Research)
2025-12-06 | Phishing Simulation: User clicked the lure and loaded the fake login page (Evidence E-001)34343434. | Internal Client $\to$ Phishing Server | Nick Ortiz (Development)
2025-12-06 | User entered dummy credentials, which were captured (Evidence E-002)35. | Phishing Server | Nick Ortiz (Development)
Reporting Phase |   |   |  
[12/7/2025] | All evidence (logs, screenshots) compiled and documented. | Secure Storage | Caylan Barnes (Reporting)
[12/7/2025] | Final Forensic Report drafted, incorporating all findings. | Final Report Document | Caylan Barnes (Reporting)

</body></html><!--EndFragment-->
</body>
</html>

Final Report
Throughout this semester, our team has investigated confidential phishing. Our simulation examined how an attack could be orchestrated through phishing emails, leading to an unsafe site. This site simulated a UIW login page, yet instead took the victims' information when they attempted to log in. Our team divided the roles amongst us to best suit our specialties. Gonzalez took the role of Project Leader/ Manager, Ortiz took the role of System Architect/ Engineer, and Barnes took the role of Security Analyst/ Documentation Lead. In all, our team shared the responsibilities between us, assisting and aiding our teammates when needed. We meet throughout the semester to discuss our projects’ progress and to maintain our goals and expectations.  

Like previously mentioned, our project was over a confidential phishing simulation. We applied core concepts learned throughout the semester; we used core Security+ concepts to simulate a realistic network security scenario. We built our simulation through Windows VirtualBox, where we implemented firewall rules, our phishing demo, and our validation testing. From this, we’ve gathered and documented our architecture, evidence, and troubleshooting when we ran into errors. In all, this project demonstrates how segmentation, firewalls, and controlled phishing simulations work together to protect confidentiality in a realistic virtual environment. Through the simulation, we isolated VLANs that were being accessed through the phishing site and implemented firewall rules restricting lateral movement. Our goal was to design and secure a small network while safely demonstrating how phishing attempts can compromise users if security controls are not in place.  

By using Windows virtual machines, we utilized Firewall rules to perform inter-VLAN routing and filtering, so that we could analyze the logs. There were three VLANs present in our system: VLAN10, which was our “safe” internal user endpoint, the one the users were “supposed” to have accessed. Our VLAN20, which was a guest system connected to our phishing server, was the one that would entrap the user.  Lastly, VLAN30, which utilizes loT, which was our tool to analyze the system from an admin perspective. The network architecture separated the traffic into multiple VLANs to limit lateral movement and ensure only authorized communication paths were allowed. We configured the virtual machine with static IP addresses, and each was assigned to a specific VLAN. Our final environment consisted of two internal Windows clients, a phishing server, firewall, and our admin workstation. Each was configured with a specific role, IP address, and VLAN to mirror a structured organizational environment. Our firewall design consisted of traffic restrictions and a segmentation strategy; this being the same-VLAN allowed, cross-VLAN restricted, and implementing a DMZ for testing traffic only. We had configured the system to log all dropped packets for auditing, and our final rule matrix included inbound and outbound requests, covered protocols, ports, and scopes. The firewall rules were created to enforce the least privilege by allowing essential communication while blocking unnecessary or risky traffic. Our connectivity tests verified that allowed paths worked correctly, while blocked paths were successfully denied and logged by the firewall.  

The phishing simulation worked from lure to capture. Within this we created a phishing lure, which when loaded took the user to a fake login page hosted in the DMZ. The user would then enter “dummy” credentials, and the server captured the attempt and displayed the completion page. Our simulation demonstrated confidentiality risks without entering any real data and simulated how users might be deceived by a fake site and how credential capture can occur. Throughout the project, we ran into some constraints that required troubleshooting. Initially, our VirtualBox had limitations and errors which we solved by adjusting the storage controllers and boot orders. We had to correct and configure the IP assignments and tune the firewall to follow the ICMP rules. By fixing these errors, we were able to keep the environment functional and accurate.  

Throughout this project, we had key takeaways; we got in-depth and hands-on learning through designing, implementing, and testing the environment. We learned that segmentation reduces the attack surface and lateral movement, and that firewall rule clarity improves maintainability and security within the network. We also learned that logging is essential for auditing and incident investigation, and the importance of reproducible setups, clear documentation, and testing. In all, our environment demonstrated that segmentation and firewalls protect confidentiality, while our phishing demonstration illustrated the risk of credential theft. If we were to continue configuring our system for a real-world scenario, we would implement SIEM integration and IDS/IPS for automated reporting.  

 
