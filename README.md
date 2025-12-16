# 🛡️ Assisted Lab: Performing and Detecting CSRF (Cross-Site Request Forgery)

## 📌 Lab Overview
In this lab, I performed and analyzed a **Cross-Site Request Forgery (CSRF)** attack against a deliberately vulnerable web application (**DVWA**) hosted on an internal **LAMP** server. The exercise simulated both **attacker behavior** (exploiting CSRF to take over an account) and **defensive analysis** (reviewing Apache logs to identify evidence and indicators of compromise).

The lab highlights a key challenge with CSRF: **it closely mimics legitimate user behavior**, making detection difficult without context.

---

## 🎯 Objectives (CompTIA CySA+ Alignment)

This lab aligns with the following **CompTIA CySA+ objectives**:

- **1.1** Explain the importance of system and network architecture concepts in security operations  
- **1.2** Analyze indicators of potentially malicious activity  
- **1.3** Use appropriate tools and techniques to determine malicious activity  
- **1.4** Compare and contrast threat intelligence and threat hunting concepts  
- **2.4** Recommend controls to mitigate attacks and software vulnerabilities  
- **3.2** Perform incident response activities  
- **3.5** Explain concepts related to attack methodology frameworks  

---

## 🖥️ Lab Environment

| Component | Details |
|---------|--------|
| Attacker Machine | Kali Linux (KALI) |
| Target Server | Ubuntu Server (LAMP) |
| Web Application | Damn Vulnerable Web Application (DVWA) |
| DVWA Security Level | Low |
| Web Server | Apache |
| Logs Analyzed | `/var/log/apache2/access.log` |

---

## 🔴 Phase 1 — CSRF Exploitation (Attacker Perspective)

### Attack Summary
1. Logged into DVWA as **admin**
2. Verified credentials using the **Test Credentials** feature
3. Changed the admin password legitimately to establish baseline behavior
4. Observed that DVWA performs password changes via **URL parameters (GET request)**:
/vulnerabilities/csrf/?password_new=password1&password_conf=password1&Change=Change

markdown
Copy code
5. Crafted a malicious CSRF link that silently changes the password
6. Simulated a victim clicking the link, changing the password to `abc123`
7. Confirmed:
- Old password no longer works
- Attacker-controlled password works
8. Result: **Successful account takeover via CSRF**

### Key Weaknesses Identified
- Password changes performed via **GET requests**
- No requirement for **current password**
- No **CSRF token**
- No validation of request origin
- Sensitive data exposed in URLs and logs

---

## 🔍 Phase 2 — CSRF Investigation (Defender Perspective)

### Log Analysis Steps
1. Logged into the **LAMP** server
2. Elevated privileges and navigated to Apache logs:
```bash
sudo su
cd /var/log/apache2
less access.log
Identified relevant request patterns:

Access to CSRF page

Credential testing (POST requests)

Password changes visible in URLs

Login failure and success sequences

Key Findings
Password values were logged in plain text

CSRF requests are indistinguishable from legitimate user activity

No obvious payloads, encoding, or injected commands

Detection relies heavily on context (user reports, timing, patterns)

🚨 Indicators of Compromise (IoCs)
Observable Indicators
Multiple password changes via GET requests

Users reporting sudden inability to log in

Login failure patterns following password changes

Reuse of the same password across multiple affected accounts (potential pattern)

Important Note
CSRF does not leave strong standalone IoCs in web logs. Correlation across:

User complaints

Timing of events

Repeated behavior
is required for confident detection.

🧠 Lab Questions — Verified Answers
What would make the password change page more secure? (Select two)
✅ Require the current password to be provided
✅ Use HTTPS

What other means is there to test if a password change was effective?
✅ The primary login page

The core of this CSRF attack is tricking a victim into clicking a link that runs commands against their account.
✅ True

Is the POST request to test credentials evidence of a malicious event?
✅ False

Is the CSRF password change request an IoC without context?
✅ No

🛡️ Mitigation & Security Recommendations
Preventive Controls
Implement CSRF tokens tied to user sessions

Require current password for sensitive actions

Use POST requests for state-changing operations

Enforce SameSite cookies (Lax or Strict)

Validate Origin and Referer headers

Never include sensitive data in URLs

Apply Secure and HttpOnly cookie flags

Detection Enhancements
Monitor for:

Password changes followed by failed logins

Multiple password changes in short timeframes

Correlate logs with:

User helpdesk reports

Authentication systems

Centralize logs into a SIEM for behavioral analysis

📌 Conclusion
This lab demonstrates why CSRF is dangerous and difficult to detect. Unlike injection-based attacks, CSRF abuses trust in authenticated sessions and often appears indistinguishable from valid user behavior in logs. Effective defense requires secure application design, strong validation, and context-driven investigations rather than signature-based detection alone.
