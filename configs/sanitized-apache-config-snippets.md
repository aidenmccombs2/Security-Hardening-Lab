# Sanitized Apache Config Snippets

This file contains small, sanitized examples of Apache hardening changes made during the lab. These are representative snippets only, not full production configuration files.

## Apache 2.4 Directory Configuration
```apache
<Directory /var/www/html>
    Options FollowSymLinks
    Options -Includes
    Options -Indexes
    AllowOverride All
    Require all granted
</Directory>
```

## Security Settings
```apache
ServerTokens Prod
ServerSignature Off
```

## Example Hardening Themes
```text
- Updated Apache configuration to Apache 2.4 syntax
- Disabled directory listing and server-side includes
- Reduced version and OS information leakage
- Removed sample/manual content
- Disabled unnecessary modules such as status, info, and autoindex
- Tightened ownership and permissions on web content and configuration files
```

## Notes
- These snippets are sanitized examples based on lab configuration changes.
- Hostnames, IP addresses, usernames, and other environment-specific details have been omitted.
- The goal was to show representative hardening changes without exposing full lab config files
