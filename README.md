# 🛡️ Python Cybersecurity Swiss Army Knife

A unified, interactive Command Line Interface (CLI) security suite built entirely in Python. This portable toolkit showcases core defensive and offensive cybersecurity concepts, ranging from network reconnaissance to secure software development and cryptography.

Developed and tested in a mobile environment (`Pydroid 3` on Android), this project demonstrates that effective security engineering tools can be built, executed, and debugged on any platform.

---

## 🚀 Interactive Tool Suite Features

### 1. Secure vs. Vulnerable Ping (Command Injection Demo)
* **What it does:** Simulates how unsanitized user inputs passed directly to operating system shells allow malicious actors to perform Remote Code Execution (RCE). It pits a vulnerable command runner (`shell=True`) against a secure parameter-blocked execution model (`shell=False`).
* **Concepts:** System-level command handling, input validation, secure coding.

### 2. EXIF Metadata Extractor
* **What it does:** Reads and extracts hidden camera tags (manufacturer, device model, software version, original timestamps) stored within the EXIF headers of JPEG image files.
* **Concepts:** Digital Forensics, OSINT, metadata leaks.

### 3. WPA2 PMK Derivation Simulator
* **What it does:** Simulates the heavy-duty PBKDF2 hashing algorithm (4,096 iterations with SSID salting) used dynamically during the WPA2 handshake.
* **Concepts:** Wireless network security, key-derivation math, defense against offline dictionary brute-forcing.

### 4. Subdomain Harvester
* **What it does:** Programmatically tests active DNS targets using a dictionary list of common prefixes (e.g., `dev`, `admin`, `api`) to quickly discover and map an organization's exposed attack surface.
* **Concepts:** Reconnaissance, attack surface mapping, HTTP response parsing.

### 5. robots.txt Downloader
* **What it does:** Automatically queries a target site's web server, downloads its indexing guidelines (`robots.txt`), and displays restricted directory paths that administrators attempt to hide from search engine indexers.
* **Concepts:** Active information gathering, search crawler manipulation.

### 6. SQL Injection (SQLi) Simulator
* **What it does:** Initializes an ephemeral SQLite database in system memory to show how string-concatenated SQL queries are completely bypassed using basic payloads (e.g., `' OR '1'='1`). It then demonstrates mitigation using parameterized queries.
* **Concepts:** OWASP Top 10 web vulnerabilities, database defense, parameterization.

---

## 📦 How to Run

1. Clone this repository:
   ```bash
   git clone [https://github.com/YOUR_USERNAME/python-cybersecurity-suite.git](https://github.com/YOUR_USERNAME/python-cybersecurity-suite.git)
