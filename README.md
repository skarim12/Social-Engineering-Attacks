# Performing Social Engineering Attacks

## Overview

This lab explores how attackers exploit human behavior and system vulnerabilities through social engineering techniques. Using Kali Linux and various penetration testing tools, I performed reconnaissance, conducted a spear phishing campaign, created payloads for watering hole attacks, and exploited a stored Cross-Site Scripting (XSS) vulnerability.

The objective was to understand how attackers use deception to obtain credentials, establish unauthorized access, and move further into a network.

## Lab Objectives

- Perform reconnaissance to support a spear phishing attack.
- Execute a spear phishing campaign using the Social-Engineer Toolkit (SET).
- Craft payloads with Metasploit for watering hole attacks.
- Exploit stored XSS vulnerabilities using OWASP Juice Shop.
- Establish Meterpreter sessions and gather information from compromised systems.
- Research defensive measures against email spoofing and malicious domains.

## Tools & Technologies

- **Kali Linux** – Penetration testing environment.
- **SEToolkit** – Social engineering and phishing campaigns.
- **Metasploit Framework** – Payload generation and exploitation.
- **Meterpreter** – Post-exploitation access and information gathering.
- **OWASP Juice Shop** – Intentionally vulnerable web application.
- **pfSense** – Firewall and network security.
- **Firefox** – Browser security configuration.

## Lab Methodology

### 1. Reconnaissance

Performed passive reconnaissance using the organization's website to identify C-level executives and gather publicly available information, including names and email addresses.

This information was used to identify potential targets for a spear phishing campaign and understand how attackers use publicly available information to make phishing attempts more convincing.

### 2. Spear Phishing Campaign

Used the Social-Engineer Toolkit (SEToolkit) to configure and execute a spear phishing campaign.

- Configured SEToolkit using the Social Engineering Attacks menu.
- Selected the Mass Mailer option.
- Configured the campaign to target a single email address.
- Used an impersonated executive identity to make the email appear legitimate.
- Created a convincing message containing a phishing link.
- Examined the credentials captured during the lab.

### 3. Watering Hole Attack Preparation

Used the Metasploit Framework to prepare an HTA payload for a watering hole attack.

- Launched Metasploit using `msfconsole`.
- Searched for available HTA modules.
- Configured the HTA server address and URI path.
- Prepared the payload for delivery through a compromised website.

### 4. Stored XSS Exploitation

Used OWASP Juice Shop, an intentionally vulnerable web application, to demonstrate a stored XSS watering hole attack.

- Navigated to the Customer Feedback section.
- Submitted a comment containing the configured malicious link.
- Verified that the link was stored and displayed on the feedback page.
- Demonstrated how another user viewing the page could encounter the malicious link.
- Established a Meterpreter session after the link was accessed in the lab.

### 5. Post-Exploitation

After establishing Meterpreter sessions, I gathered information from the compromised machine.

- Used `sessions` to identify available Meterpreter sessions.
- Used `sessions -i` to interact with a specific session.
- Used `getuid` to identify the current user.
- Used `pwd` to identify the current working directory.
- Navigated through the user's directories.
- Located and retrieved an SSH private key file (`id_rsa.ppk`).
- Converted the private key into an OpenSSH-compatible format.
- Demonstrated how exposed credentials could provide access to the pfSense firewall.

## Security Recommendations

The lab demonstrated several security weaknesses that organizations should address.

| Security Control | Purpose |
|---|---|
| SPF | Identifies authorized mail servers for a domain. |
| DKIM | Uses digital signatures to verify email authenticity and integrity. |
| DMARC | Enforces email authentication policies and provides reporting. |
| Firefox Punycode | Helps identify suspicious look-alike internationalized domains. |
| Input Sanitization | Helps prevent stored XSS vulnerabilities. |
| Private Key Protection | Prevents unauthorized access through exposed SSH credentials. |
| Security Awareness Training | Helps employees recognize phishing emails and suspicious links. |

Implementing SPF, DKIM, and DMARC together helps organizations prevent unauthorized email spoofing. Additionally, configuring Firefox to display Punycode can help users recognize potentially deceptive domains.

## Key Takeaways

- Publicly available information can be used to create convincing spear phishing attacks.
- Email spoofing can make malicious messages appear to originate from trusted individuals.
- Stored XSS vulnerabilities can expose website visitors to malicious content.
- Meterpreter sessions provide attackers with access to information on compromised systems.
- Exposed private keys can create opportunities for further unauthorized access.
- Security awareness training and proper technical controls are both necessary to reduce social engineering risks.

## Conclusion

This lab demonstrated how social engineering attacks can compromise both users and systems. By combining reconnaissance, spear phishing, Metasploit payloads, and stored XSS exploitation, I was able to simulate multiple stages of an attack and demonstrate how access to one machine could lead to further compromise of the network.

The lab reinforced the importance of email authentication, secure web applications, private key protection, and employee cybersecurity awareness.

---

**Author:** Saminur Karim  
**Focus:** Cybersecurity | Ethical Hacking | Penetration Testing
