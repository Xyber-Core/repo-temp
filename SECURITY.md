# 🔒 Coursework Archive Security Policy

<p align="center">
  <img src="https://img.shields.io/badge/WHITECLIFFE-COURSEWORK_ARCHIVE-161B22?style=for-the-badge&logo=github&logoColor=white" alt="Whitecliffe Coursework Archive" />
  <img src="https://img.shields.io/badge/SECURITY-RESPONSIBLE_REPORTING-B60205?style=for-the-badge" alt="Security and responsible reporting" />
</p>

## 📖 Overview

The **Whitecliffe Archive** is an independently maintained collection of coursework, student projects, assessment materials, and supporting documentation created by **Riker Hoch**.

This policy explains how to report potential security vulnerabilities and describes the general security expectations for projects in the archive. The repositories vary in subject, technology, age, and maintenance status, so security support may differ between projects.

Projects are retained primarily for academic, educational, portfolio, and reference purposes. Security support is provided on a reasonable-effort basis and is not guaranteed for every repository.

## 📌 Scope and Support

This policy applies to coursework and related projects maintained in the Whitecliffe Archive, including source code, websites, applications, configuration files, and demonstrations.

| Project stage | General status | Security support |
|:--|:--|:--|
| 🟢 In progress | Coursework or project work currently being developed. | Reports may be reviewed and addressed where practical. |
| 🔵 Completed | Work submitted or completed for a course. | Ongoing maintenance is not guaranteed. |
| ⚪ Archived | Work retained for historical or academic reference. | No ongoing security maintenance is provided. |

Coursework may demonstrate techniques without being complete or suitable for real-world use. A repository’s availability does not mean that its code is secure, production-ready, actively maintained, or suitable for deployment.

<details>
<summary><strong>📋 Support considerations</strong></summary>

When reviewing a report, the maintainer may consider:

- The repository’s current status and academic purpose.
- The severity and likely impact of the issue.
- Whether the issue can be reproduced.
- The age of the project and its dependencies.
- Whether changes would affect the preservation of submitted work.

Original coursework may be kept unchanged for academic reference. Where appropriate, a security fix or explanation may be recorded separately from the original submission.

</details>

## 🚨 Reporting a Security Issue

Please report suspected vulnerabilities privately.

**Do not post exploitable details, credentials, or personal information in public GitHub Issues, pull requests, discussions, or comments.**

### Reporting options

1. If the repository offers **private vulnerability reporting**, use that feature.
2. Otherwise, contact the maintainer through the contact method listed on the [Riker Hoch GitHub profile](https://github.com/Riker-Hoch).

If the issue affects a third-party library or service, consider notifying its maintainers as well. Reports about how a project in this archive uses or configures that component are still relevant here.

### What to include

Share as much of the following as you safely can:

- The affected repository and project.
- A clear description of the suspected issue.
- Steps to reproduce it, if available.
- The likely impact.
- Relevant versions, dependencies, or configuration.
- Supporting evidence that does not expose private information.

<details>
<summary><strong>🔍 Examples of security concerns</strong></summary>

Examples may include:

- Exposed passwords, API keys, or access tokens.
- Weak authentication or access controls.
- Accidental exposure of personal or confidential information.
- Unsafe handling of user input.
- Vulnerable dependencies.
- Misconfigured services or deployment settings.
- Potential injection or unintended access issues.

This list is illustrative and does not cover every possible vulnerability.

</details>

## 🔍 Review and Remediation

Reports are reviewed on a reasonable-effort basis. There is no guaranteed response time, remediation deadline, or commitment to ongoing monitoring.

Where practical, the maintainer may:

1. Review and assess the report.
2. Attempt to reproduce the issue.
3. Consider its impact and possible remedies.
4. Update the project, document a limitation, or provide mitigation guidance.
5. Keep any fix separate from the original coursework when needed for accurate preservation.

## 🛡️ Safe Use

Before running, adapting, or deploying coursework from the archive:

- Review unfamiliar code and dependencies.
- Use an isolated environment when appropriate.
- Use sample or anonymised data, not real personal or confidential data.
- Do not deploy coursework for operational use without your own review and testing.
- Check third-party components and their licences.
- Keep local development tools and dependencies reasonably up to date.

<details>
<summary><strong>🔑 Credentials and private information</strong></summary>

Public repositories should not contain information that is not intended for public release, including:

- Passwords, API keys, access tokens, or database credentials.
- Private certificates or encryption keys.
- Confidential institutional or organisational information.
- Personal information or academic records that have not been deliberately approved for public sharing.

Keep secret values out of version control. Use placeholders in example configuration files, such as `.env.example`, and keep real environment files out of the repository.

If a credential is exposed, revoke or rotate it as soon as possible. Deleting the file from the latest version may not remove it from the repository’s Git history.

</details>

## ⚖️ Disclaimer

The Whitecliffe Archive is an independently maintained student archive. It is **not an official Whitecliffe College service, repository, or publication**.

Projects are provided for academic, educational, portfolio, and reference purposes. Unless a repository states otherwise:

- Projects are provided “as is”.
- Security, reliability, and availability are not guaranteed.
- Older coursework may contain outdated dependencies or known limitations.
- Ongoing maintenance and security monitoring are not guaranteed.
- Users are responsible for assessing a project before using or deploying it.

The licence and any repository-specific notices also apply.

## 👤 Policy Maintainer

**Maintained by:** Riker Hoch  
**Organisation:** Whitecliffe Archive

- [Whitecliffe Archive on GitHub](https://github.com/Whitecliffe-Archive)
- [Riker Hoch on GitHub](https://github.com/Riker-Hoch)
- [Portfolio](https://rikerhoch.com)

---

<p align="center">
  <strong>WHITECLIFFE ARCHIVE</strong><br />
  <sub>Coursework · Student Projects · Academic Preservation</sub>
</p>