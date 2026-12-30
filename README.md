ha## Hi, I'm Moritz

I'm a 21-year-old Computer Science student at Leipzig University interested in web applications and cybersecurity :)

### Security Research

- [CVE-2026-120972](https://www.samba.org/samba/security/CVE-2026-120972.html) - Samba SMB cross-principal session reauthentication
- [CVE-2026-161215](https://nvd.nist.gov/vuln/detail/cve-2026-161215) - OpenSSH UpdateHostKeys improper compound known_hosts entry modification
- [CVE-2026-106555](https://nvd.nist.gov/vuln/detail/CVE-2026-106555) - OpenSSH GSSAPI cross-authentication state confusion
- [CVE-2026-106553](https://nvd.nist.gov/vuln/detail/CVE-2026-106553) - OpenSSH GSSAPI credential persistence after failed authentication
- [CVE-2026-89105](https://nvd.nist.gov/vuln/detail/CVE-2026-89105) - SAP HybridTokenAuthenticator cross-binding authentication bypass
- [CVE-2026-87853](https://nvd.nist.gov/vuln/detail/CVE-2026-87853) - SSSD cross-account authentication
- [CVE-2026-93999](https://nvd.nist.gov/vuln/detail/CVE-2026-93999) - Keycloak Disabled authorization survives token refresh
- [CVE-2026-78330](https://nvd.nist.gov/vuln/detail/CVE-2026-78330) - Apache Syncope privilege escalation via JWT authentication
- [CVE-2026-78336](https://nvd.nist.gov/vuln/detail/CVE-2026-78336) - Apache Syncope OIDC client secret disclosure
- [CVE-2026-106012](https://nvd.nist.gov/vuln/detail/CVE-2026-106012) - Apache Tomcat incorrect authorization via RequestDispatcher.forward()
- [CVE-2026-116561](https://nvd.nist.gov/vuln/detail/CVE-2026-116561) - Apache Tomcat Jakarta Authentication secureResponse() error handling
- [CVE-2026-134085](https://nvd.nist.gov/vuln/detail/CVE-2026-134085) - Microsoft SQL Server Database Mail authorization bypass

### Acknowledgment

- [SAP Security Researcher Acknowledgment](https://support.sap.com/en/my-support/knowledge-base/security-notes-news/credits-for-security-researchers.html) - September 2026, October 2026
- [Microsoft Security Researcher Acknowledgment](https://msrc.microsoft.com/special-mention) - 2026
- [MIT Kerberos Security Researcher Acknowledgment](https://web.mit.edu/kerberos/advisories/MITKRB5-SA-2026-001.txt) - 2026
  
I do not publicly release PoCs, but feel free to reach out via email if you have any questions.

And apparently, my C code was acceptable at least once - my patch for CVE-2026-106553 made it into OpenSSH upstream ([commit 6f9cd19](https://github.com/openssh/openssh-portable/commit/6f9cd19af05aa828d7778cfb047faaed1679e8b7)).

Occasionally I give the OpenSSH regression suite something new to test - CVE-2026-161215 got its own regression test ([commit 0a3408e](https://github.com/openssh/openssh-portable/commit/0a3408e9cae351586ce54c86af9d2ecff5e43c1d)).

I also reported a correctness bug in SQLite's SUM(), and the fix came with 128-bit integer arithmetic. Bit of an upgrade. ([commit 13c5b82](https://github.com/sqlite/sqlite/commit/13c5b8269aa8a3d9fde21dd52f36abd31e403ded)).

Along the way, I somehow ended up 9th on F5's VDP leaderboard for 2026. None of my F5 findings have a published CVE yet. Apparently, that wasn't a prerequisite.

- LinkedIn: [Moritz Theile](https://www.linkedin.com/in/moritz-theile-ab0607316)
- Mail: security@theile.xyz
