# Authentication Weaknesses — DVWA and SSH Lab

## DVWA
The supplied assignment reports the lab credential pair `admin:password` and a successful DVWA Brute Force module response. Burp Suite Intruder was used to compare response codes, lengths, and application messages. The recorded successful response was HTTP 200, length 4980, with the message `Welcome to the password protected area admin`.

## SSH lab
The assignment reports use of Metasploit module `auxiliary/scanner/ssh/ssh_login` against private lab address `192.168.5.131:22`, resulting in successful SSH authentication and a shell session.

## Defensive recommendations
- Remove default accounts/passwords or force rotation at provisioning.
- Prefer MFA for privileged access.
- Use rate limits, adaptive throttling, and alerting.
- Restrict administrative interfaces and SSH to approved access paths.
- Prefer SSH keys or centrally managed identity over password-based remote login where feasible.
- Monitor failed and successful authentication events.
