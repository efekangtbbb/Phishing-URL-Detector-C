# 🎣 Phishing URL Detector in C (`Phishing-URL-Detector-C`)

A zero-dependency command-line lexical URL scanner written in C. It inspects suspicious URL patterns commonly used in social engineering and phishing campaigns without requiring external regex or networking libraries.

## 🚀 Features
- **Protocol Verification:** Checks whether the link enforces `https://` encryption.
- **Subdomain & Hyphen Auditing:** Flags excessive dots (`.`) and hyphens (`-`) often used in typosquatting domains.
- **Credential Redirection Detection:** Identifies `@` symbols used to mask true destination hosts.

## 🛠️ Compilation & Usage
```bash
gcc phishing_detector.c -o phishing_detector
./phishing_detector
