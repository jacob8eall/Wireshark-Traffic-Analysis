# Wireshark Traffic Analysis

## 🔹 Objective
Briefly state what the project is about and why you did it.
*Example: Analyze packet captures to detect suspicious activity and learn to differentiate normal vs malicious traffic.*

## 🔹 Tools Used
- Wireshark
- Kali Linux
- TCP/IP protocols (DNS, HTTP, SSH)

## 🔹 Steps
1. Captured network traffic using Wireshark.
2. Filtered DNS queries and HTTP GET requests.
3. Identified unusual activity such as repeated failed SSH login attempts.
4. Documented findings with screenshots.

## 🔹 Key Findings
- Detected clear text HTTP traffic with credentials exposed.
- Observed brute force attempts on SSH (multiple failed login attempts from same IP).
- Learned to create display filters (`ip.addr == x.x.x.x`).

## 🔹 Screenshots
![Screenshot of Wireshark filter](./screenshots/wireshark-http.png)

## 🔹 Lessons Learned
- Difference between TCP handshake vs reset packets.
- Importance of encrypting traffic (HTTPS vs HTTP).
