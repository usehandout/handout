# Security policy

## Reporting a vulnerability

Report suspected vulnerabilities privately through GitHub's private vulnerability reporting on
this repository (Security tab, "Report a vulnerability"). The service's contact addresses are in its
security.txt (below).
Please do not open a public issue, and never include a real token, signed URL, password or
document body in a report.

Include what you found, how to reproduce it, the affected command, URL shape or route, and the
impact you believe it has. We acknowledge reports within two business days and aim to fix
confirmed critical issues within seven days.

## Scope

In scope: the `handout` CLI and agent skill published from this repository (the npm package
`@usehandout/cli` and the Claude Code plugin), and the Handout service they talk to
(`usehandout.com`, its API and its content host `usehandout.net`).

Out of scope: social engineering, denial of service by volume, findings that need a compromised
operator account, and third-party services (Google Cloud, Firebase, Cloudflare, Resend, Stripe).

The service's security contact is also published at
https://usehandout.com/.well-known/security.txt.
