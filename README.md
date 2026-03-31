# Phishing Email Detection & Awareness System

## Overview
This project analyzes phishing email samples to identify common phishing indicators and classify their risk levels. It also provides awareness guidelines to help users detect and prevent phishing attacks.

---

## Tools Used

- Social Engineering Toolkit (SET)
- Google Message Header Analyzer
- VirusTotal
- Browser inspection tools

---

## Analysis Approach

### 1. Email Content Analysis
- Checked sender email authenticity
- Identified generic greetings
- Detected malicious attachments (.exe files)
- Observed social engineering techniques (urgency, fear)
- Verified impersonation attempts

### 2. Email Header Analysis
- Analyzed SPF, DKIM, DMARC authentication
- Traced email routing path
- Checked sender IP and servers

### 3. URL Analysis
- Scanned phishing links using VirusTotal
- Checked domain reputation
- Identified redirect behavior

---

## Key Phishing Indicators

- Suspicious sender domain (e.g., Gmail instead of company domain)
- Generic greetings like "Hi everyone"
- Requests to disable antivirus
- Urgent or threatening language
- Malicious attachments (.exe)
- Fake links with deceptive domains

---

## Risk Classification

- Email Content: HIGH RISK (Phishing)
- Header Authentication: Technically Safe but requires verification
- URL Analysis: HIGH RISK (Phishing detected)

---

## Proof of Concept

- Screenshots of tool outputs are available in the `Proof of Concept/` folder.

---

## Prevention Tips

- Never open unknown attachments
- Avoid clicking suspicious links
- Verify sender email domain
- Do not share sensitive information
- Always use official platforms

---

## Created
Yanamadala Syam Nithin

syamnithin2003@gmail.com

---

## Conclusion
Phishing attacks rely on human error rather than technical flaws. Awareness and careful verification are the strongest defenses against such attacks.
