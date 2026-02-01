# Wireshark Network Traffic Analysis Project

## Project Overview

This project demonstrates **basic network traffic capture and analysis** using **Wireshark** in a **controlled lab environment**. The objective is to understand how data flows across a network and what information can be observed at the packet level.

> ⚠️ All traffic capture and analysis were performed **only on a local lab setup** for educational purposes.

---

## Tools Used

* **Wireshark** – Network protocol analyzer
* **Kali Linux** – Security testing operating system

---

## Project Objectives

* Capture live network packets in a lab environment
* Analyze different types of network traffic
* Understand what information is visible in unencrypted communication

---

## Traffic Analyzed

The following types of traffic were captured and analyzed:

* **HTTP** – To observe request and response data
* **DNS** – To analyze domain name queries and responses
* **ICMP** – To observe basic network connectivity (ping)

---

## Methodology

1. Wireshark was launched on Kali Linux.
2. The active network interface was selected for packet capture.
3. Network traffic was generated using browser requests and terminal commands.
4. Display filters such as `http`, `dns`, and `icmp` were applied.
5. Captured packets were analyzed to observe source IPs, destination IPs, protocols, and request details.

---

## Key Observations

* Packet-level details such as source and destination addresses are visible.
* HTTP traffic can expose request information in plaintext.
* DNS queries reveal the domain names being accessed.
* Unencrypted traffic can pose security and privacy risks.

---

## Learning Outcomes

* Practical understanding of **network traffic analysis**
* Hands-on experience with **Wireshark filters and packet inspection**
* Awareness of the importance of **encryption and secure communication**

---



**Demo Video:**

* LinkedIn: https://www.linkedin.com/posts/amal-n-k-032255364_cybersecurity-wireshark-networksecurity-activity-7423688563374088193-EIEt?utm_source=share&utm_medium=member_desktop&rcm=ACoAAFpzDuYBobGpFzcFAwUt0hxKGZ3Bx7RDj08

---

## Conclusion

This project provided foundational knowledge of how network traffic can be captured and analyzed using Wireshark. Understanding visible network data is an essential skill in network security and cyber security monitoring.

---

## Disclaimer

This project is intended strictly for **educational pur

