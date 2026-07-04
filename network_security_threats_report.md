# Task 4: Research Report on Common Network Security Threats

## Objective

The objective of this report is to explain some of the most common network security threats, including Denial-of-Service (DoS) attacks, Man-in-the-Middle (MITM) attacks, and spoofing. It also discusses how these attacks work, their impact on organizations, and the best practices to reduce the risks.


# Introduction

Network security is one of the most important parts of cybersecurity. Every day, organizations depend on computer networks to communicate, share information, and provide online services. Because of this, attackers continuously look for weaknesses that can be used to steal data, interrupt services, or gain unauthorized access.

Understanding common network attacks helps security professionals protect systems and respond quickly to potential threats.


# 1. Denial-of-Service (DoS) Attack

## What is a DoS Attack?

A Denial-of-Service (DoS) attack is an attempt to make a computer system or website unavailable by sending a large number of requests until the system becomes overloaded.

## How It Works

The attacker sends excessive traffic to a server. As the server becomes overwhelmed, it cannot respond to legitimate users.

## Impact

- Website or application becomes unavailable.
- Business operations may be interrupted.
- Financial loss due to downtime.
- Reduced customer trust.

## Prevention

- Use firewalls and intrusion prevention systems.
- Apply rate limiting.
- Use cloud-based DDoS protection services.
- Monitor network traffic regularly.

### Real-World Example

In October 2016, the Mirai Botnet launched a massive DDoS attack against Dyn, affecting popular websites such as Twitter, Netflix, Reddit, and Spotify.


# 2. Man-in-the-Middle (MITM) Attack

## What is a MITM Attack?

A Man-in-the-Middle attack occurs when an attacker secretly intercepts communication between two parties without their knowledge.

## How It Works

The attacker positions themselves between the user and the server. Instead of communicating directly, all data passes through the attacker first.

## Impact

- Theft of usernames and passwords.
- Exposure of sensitive information.
- Unauthorized access to accounts.
- Data manipulation.

## Prevention

- Always use HTTPS.
- Avoid public Wi-Fi for sensitive activities.
- Enable Multi-Factor Authentication (MFA).
- Use VPNs on untrusted networks.

### Real-World Example

Public Wi-Fi networks in airports and coffee shops have often been used by attackers to capture unencrypted user traffic.


# 3. Spoofing Attack

## What is Spoofing?

Spoofing is an attack where an attacker pretends to be a trusted device, user, or system to deceive victims.

Common examples include:

- IP Spoofing
- Email Spoofing
- ARP Spoofing
- DNS Spoofing

## How It Works

The attacker changes identifying information to appear legitimate and gain the victim's trust.

## Impact

- Identity theft.
- Unauthorized network access.
- Malware delivery.
- Data theft.

## Prevention

- Verify email senders.
- Use SPF, DKIM, and DMARC for email protection.
- Enable network monitoring.
- Keep systems updated.

### Real-World Example

Email spoofing is commonly used in phishing campaigns where attackers pretend to be banks or trusted companies.


# Best Practices for Network Security

- Keep operating systems and software updated.
- Use strong passwords and Multi-Factor Authentication.
- Install firewalls and antivirus software.
- Monitor network traffic regularly.
- Train employees to recognize cyber threats.
- Perform regular vulnerability assessments.
- Backup important data frequently.


# Conclusion

Network security threats continue to evolve as technology advances. Understanding attacks such as DoS, Man-in-the-Middle, and spoofing helps organizations improve their security posture. By following cybersecurity best practices, applying security updates, and educating users, many common attacks can be prevented or their impact significantly reduced.


# References

1. OWASP Foundation. (2024). *OWASP Top 10*. https://owasp.org/www-project-top-ten/

2. CISA. (2024). *Cybersecurity Best Practices*. https://www.cisa.gov/

3. NIST. (2024). *Cybersecurity Framework (CSF 2.0)*. https://www.nist.gov/cyberframework

4. Cloudflare Learning Center. *What is a DDoS Attack?* https://www.cloudflare.com/learning/ddos/what-is-a-ddos-attack/

5. Cisco. *What is Network Security?* https://www.cisco.com/c/en/us/products/security/what-is-network-security.html