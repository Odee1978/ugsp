# Security Policy

## Supported Versions

Security updates are provided for the latest stable release of Ubuntu GNOME Starter Pack (UGSP).

| Version | Security support |
| --- | --- |
| 0.6.0 | Supported |
| 0.5.x and earlier | Not supported |

## Reporting a Vulnerability

If you discover a potential security vulnerability in UGSP, please report it privately using GitHub's vulnerability reporting feature:

https://github.com/Odee1978/ugsp/security/advisories/new

Please do not disclose security vulnerabilities through public GitHub Issues.

When submitting a report, please include:

- UGSP version.
- Ubuntu version and desktop environment.
- Description of the vulnerability.
- Steps to reproduce the issue.
- Potential security impact.
- Relevant logs or screenshots, if available.

Please remove passwords, authentication tokens, private keys and other sensitive information before submitting your report.

## Security Practices

UGSP uses the following security measures:

- Unprivileged application execution.
- System authorization for privileged operations.
- Validation of trusted system executables.
- GPU fan control safety watchdog.
- Local application interface and Content Security Policy.
- Signed APT repository metadata.
- SHA-256 checksums for release packages.
- Dependency security audits and automated regression tests.
- No application telemetry.

## Responsible Disclosure

Please allow reasonable time for investigation and remediation before publicly disclosing a vulnerability.

We appreciate responsible security research and reports that help make UGSP safer for everyone.

## Official Distribution

Download UGSP only from official distribution channels:

- https://github.com/Odee1978/ugsp/releases
- https://linux.room.sk/ubuntu/

UGSP is an independent, closed-source project and is not affiliated with or endorsed by Canonical.
