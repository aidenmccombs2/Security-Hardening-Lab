# Security Hardening Lab — Windows Domain & Apache Web Server

## Overview
This lab focused on hardening a Windows domain environment and a Linux-based Apache web server using DISA STIG guidance. The goal was to reduce attack surface, enforce least privilege, and improve baseline system security through practical configuration changes rather than just reviewing a checklist.

## Objective
- Review and reduce unnecessary privileged access in Active Directory
- Validate trust and delegation settings in a Windows domain
- Upgrade and harden an Apache/PHP web server
- Apply STIG-based remediation to improve security posture across Windows and Linux systems

## Environment
- Domain Controller / Active Directory environment
- Linux web server hosting Joomla
- Apache
- PHP
- STIGViewer
- XP Cyber Range lab environment

## Tools Used
- STIGViewer
- Active Directory administrative tools
- Apache configuration files
- Linux command line
- Joomla web server environment

## Key Tasks Performed

### Active Directory Hardening
- Reviewed privileged groups including Domain Admins, Enterprise Admins, and Administrators
- Removed permission overlap by identifying and removing unnecessary accounts from multiple privileged groups
- Reviewed account delegation settings
- Checked trust relationships for risky or unnecessary external trusts

### Apache and PHP Hardening
- Upgraded Apache from 2.2 to 2.4
- Upgraded PHP from 5 to 7
- Resolved legacy configuration issues introduced by the upgrade
- Updated Apache configuration to use Apache 2.4 `Require` syntax
- Disabled directory listing and server-side includes
- Removed sample/manual content and disabled unnecessary modules

### Information Disclosure and Permissions Hardening
- Reduced Apache information leakage using `ServerTokens Prod` and `ServerSignature Off`
- Tightened web content and configuration permissions
- Changed ownership of critical Joomla content to `root:root`
- Applied restrictive file and directory permissions (`755` for directories, `644` for files)

### STIG-Based Security Review
- Used DISA STIG guidance and STIGViewer to identify and prioritize issues
- Focused on hardening steps tied to CAT I and other significant findings
- Translated STIG requirements into concrete Windows and Linux configuration changes

## Results
- Reduced privileged access overlap in Active Directory
- Improved administrative security posture in the Windows domain
- Modernized an outdated Apache/PHP stack
- Reduced attack surface by disabling unnecessary features, modules, and documentation
- Minimized information leakage from the web server
- Strengthened file and configuration protections through stricter ownership and permissions
- Passed the website check and Findings 1–6 in the lab environment

## Key Skills Demonstrated
- Active Directory hardening
- Least privilege enforcement
- Apache/PHP security hardening
- DISA STIG remediation
- Windows and Linux administration
- Secure configuration management
- Attack surface reduction

## What I Learned
This lab helped me understand how to apply formal security guidance in a practical environment. The most valuable lesson was learning how to turn STIG requirements into real system changes that improved security on both Windows and Linux. It also showed me that hardening is an iterative process: small configuration details can affect both security and functionality.

## Screenshots

### Active Directory Privileged Group Review
![Active Directory Privileged Group Review](screenshots/ad-privileged-groups.png)

### Apache Version Upgrade Verification
![Apache Version Upgrade Verification](screenshots/apache-version-upgrade.png)

### Apache Directory Hardening Configuration
![Apache Directory Hardening Configuration](screenshots/apache-config-hardening.png)

### Apache Information Disclosure Hardening
![Apache Information Disclosure Hardening](screenshots/apache-security-conf.png)

### Web Content Ownership and Permissions Hardening
![Web Content Ownership and Permissions Hardening](screenshots/permissions-hardening.png)
