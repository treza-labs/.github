# Security Policy

## Reporting a Vulnerability

Treza Labs takes security seriously. We appreciate your efforts to responsibly disclose your findings.

### How to Report

**Please DO NOT report security vulnerabilities through public GitHub issues.**

Instead, report vulnerabilities via email to:

📧 **security@trezalabs.com**

### What to Include

Please include the following information in your report:

- **Description**: A clear description of the vulnerability
- **Impact**: The potential impact of the vulnerability
- **Steps to Reproduce**: Detailed steps to reproduce the issue
- **Affected Repositories**: Which repositories are affected
- **Proof of Concept**: Code or screenshots demonstrating the vulnerability (if applicable)
- **Suggested Fix**: Any recommendations for fixing the issue (optional)

### Scope

The following repositories are in scope for security reports:

| Repository | Type | Scope |
|------------|------|-------|
| `treza-contracts` | Smart Contracts | All Solidity/Anchor contracts |
| `treza-sdk` | SDK | Core and React packages |
| `treza-app` | Web Application | API routes, authentication |
| `treza-terraform` | Infrastructure | Enclave configurations |
| `treza-cli` | CLI Tool | Authentication, key handling |

### Out of Scope

- Issues in third-party dependencies (report to their maintainers)
- Social engineering attacks
- Denial of service attacks
- Issues requiring physical access

### Response Timeline

| Action | Timeframe |
|--------|-----------|
| Initial Response | Within 48 hours |
| Severity Assessment | Within 5 business days |
| Status Update | Every 7 days |
| Resolution Target | Based on severity |

### Severity Levels

| Severity | Description | Target Resolution |
|----------|-------------|-------------------|
| **Critical** | Funds at risk, key compromise, data breach | 24-48 hours |
| **High** | Significant impact to security or privacy | 7 days |
| **Medium** | Limited impact, requires specific conditions | 30 days |
| **Low** | Minimal impact, defense in depth | 90 days |

### Bug Bounty

We are committed to working with security researchers. While we don't currently have a formal bug bounty program, we:

- Acknowledge researchers who help improve our security
- Provide recognition in our security hall of fame (with permission)
- May offer rewards for critical findings at our discretion

### Safe Harbor

We consider security research conducted in accordance with this policy to be:

- Authorized concerning any applicable anti-hacking laws
- Authorized concerning any relevant anti-circumvention laws
- Exempt from restrictions in our Terms of Service that would interfere with security research

We will not pursue legal action against researchers who:

- Act in good faith
- Avoid privacy violations and data destruction
- Do not exploit vulnerabilities beyond what's necessary to demonstrate them
- Report findings promptly and don't disclose publicly before resolution

### Supported Versions

We provide security updates for the following versions:

| Repository | Supported Versions |
|------------|-------------------|
| `treza-contracts` | Latest release |
| `treza-sdk` | Latest major version |
| `treza-app` | Production deployment |

### Contact

- **Security Reports**: security@trezalabs.com
- **General Inquiries**: hello@trezalabs.com
- **Website**: https://trezalabs.com

---

Thank you for helping keep Treza and our users safe!
