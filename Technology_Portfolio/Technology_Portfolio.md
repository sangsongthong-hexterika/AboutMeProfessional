# Technology Portfolio

This page links together my certifications, projects, write-ups, and external technical profiles. Projects are grouped by my infrastructure base (on-prem and cloud) and the security direction I'm building toward.

Each project is carried from setup through configuration and testing, with the implementation documented as I go, and is intended to become three things simultaneously:

+ technical documentation,
+ a portfolio artifact,
+ and a reusable template or workflow for the next one.

## Certifications

+ **CompTIA Security+ ce** — [Verify on Credly](https://www.credly.com/badges/b856b0d7-bb20-466c-8981-b7744f8bb64f/public_url)
+ **ISC2 Certified in Cybersecurity (CC)** — [Verify on Credly](https://www.credly.com/badges/2219a41c-2094-41a5-a530-28cf093c2c29/public_url)
+ **TryHackMe Junior Penetration Tester Path Completion** — [Certificate](https://tryhackme-certificates.s3-eu-west-1.amazonaws.com/THM-MISC2CWYYQ.pdf)
+ Full badge wallet: [Credly profile](https://www.credly.com/users/sangsongthong-chantaranothai)

## Technical Projects

**Featured:** [AWS IAM access control for a fictional hospital](https://github.com/sangsongthong-hexterika/AWS-IAM-Security/blob/main/sample-work/02-fictional-hospital/fictional-hospital.md): each department reads what patient care needs, writes only its own records, and can't delete or see data outside its role. Verified with 90 IAM Policy Simulator tests.

### On-Prem Infrastructure

Skills: Windows and Linux deployment, Active Directory, DNS and email authentication, RJ45 termination and cable testing

| Repository | Description |
| --- | --- |
| [IT Support Notes](https://github.com/sangsongthong-hexterika/IT-Support-Notes) | Live domain and email setup (GitHub Pages custom domain, SPF/DKIM/DMARC), Linux fundamentals, and file transfer security testing |

### Cloud (AWS)

Skills: IAM users, groups and least-privilege policies, S3 access control, access verification with IAM Policy Simulator

| Repository | Description |
| --- | --- |
| [AWS IAM Security](https://github.com/sangsongthong-hexterika/AWS-IAM-Security) | AWS account foundation and organization-specific IAM access models. Hospital model complete (Phase 1, 90 permission tests); four more organizations planned. |
| [Active Directory Home Lab](https://github.com/sangsongthong-hexterika/ActiveDirectory-HomeLab) | Windows Server domain controller and domain-joined client, being rebuilt on AWS inside a VPC. The earlier local build (AD DS install, DC promotion, OUs, domain users, SMB share permissions) is documented in the repo. |

### Security (SOC, Pentest)

Skills: Windows Event Log investigation, MITRE ATT&CK mapping, Nmap, Burp Suite, Hydra, Netcat, pentest report writing, web application testing

| Repository | Description |
| --- | --- |
| [SOC Analyst Lab](https://github.com/sangsongthong-hexterika/SOC-Analyst-Lab) | Windows Event Log investigation: logons, process creation, account creation, service installs and log clearing (Event IDs 4624/4625, 4688, 4720, 7045, 1102) |
| [Mock Pentest Reports](https://github.com/sangsongthong-hexterika/MockPenetrationTestingReport) | Full engagement report (TryHackMe GoldenEye) written on a reusable, versioned report template |
| [TryHackMe Walkthroughs](https://github.com/sangsongthong-hexterika/TryHackMe-Walkthroughs) | Room walkthroughs covering full attack chains |
| [PortSwigger Labs](https://github.com/sangsongthong-hexterika/PortSwiggerWalkthroughs) | Web application security labs |

---

## Professional Profiles

💼 [Personal LinkedIn](https://www.linkedin.com/in/sangsongthong-chantaranothai-sec/)

🌍 [Languages Portfolio](https://github.com/sangsongthong-hexterika/AboutMeProfessional/blob/main/Languages_Portfolio/Languages_portfolio.md)

📦 [HackTheBox](https://profile.hackthebox.com/profile/019d6d52-dc66-7256-83d1-264146618095)

🛡️ [TryHackMe](https://tryhackme.com/p/gexter5thm)

---
