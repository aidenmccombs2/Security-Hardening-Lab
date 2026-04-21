# Findings Summary

## Main Issues Identified
- Non-essential accounts present in privileged Active Directory groups
- Potential risk from unnecessary domain trusts
- Need to verify that remote administration was restricted to secure methods and authorized admin accounts
- Outdated Apache and PHP versions requiring upgrade
- Legacy Apache configuration requiring modernization
- Information leakage through Apache version and OS details
- Unnecessary modules and sample/manual content increasing attack surface
- Weak file and configuration permissions on the Linux web server

## Remediation Actions
- Removed non-essential members from privileged AD groups
- Reviewed trusts for unnecessary or risky relationships
- Confirmed remote admin access controls
- Upgraded Apache from 2.2 to 2.4
- Upgraded PHP from 5 to 7
- Updated host configuration to Apache 2.4 `Require` syntax
- Disabled directory listing and server-side includes
- Set `ServerTokens Prod` and `ServerSignature Off`
- Removed sample/manual content
- Disabled unused modules including `status`, `info`, and `autoindex`
- Tightened permissions so only `root` could modify critical content and configuration
