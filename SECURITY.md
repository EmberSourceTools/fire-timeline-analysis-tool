# Security Policy

## Scope

This policy covers security issues affecting the Fire Timeline Analysis Tool, including its distributed HTML application, local case-file handling, imports, exports, and related application code maintained in this repository.

The tool is designed for offline, browser-based operation. **Offline operation does not eliminate security risks**, including malicious files, unsafe local storage, vulnerable browsers, or accidental disclosure of investigative records.

## Supported versions

Security fixes, if issued, are expected to target the latest published release. Older versions may not receive fixes. Check [GitHub Releases](https://github.com/EmberSourceTools/fire-timeline-analysis-tool/releases) for the latest published version and any applicable advisories.

This statement is not a guarantee of a particular support or response period.

## Reporting a vulnerability

**Do not disclose an unpatched vulnerability through a public GitHub Issue.**

Preferred method:

1. Open the repository's [Security tab](https://github.com/EmberSourceTools/fire-timeline-analysis-tool/security).
2. If **Report a vulnerability** / private vulnerability reporting is available, use it to submit the report confidentially.
3. If private reporting is not available, do **not** post exploit details publicly. Contact a repository maintainer through an established private channel, if one is listed, or wait until a private reporting route is available.

Include only information necessary to investigate:

- Application version and browser/operating-system version.
- A clear description of the suspected vulnerability and its potential impact.
- Reproduction steps using **synthetic data only**.
- Relevant error messages or minimal proof-of-concept material, without real case data.
- Any suggested mitigation or workaround.

Do not include credentials, access tokens, personal information, confidential records, investigative evidence, or sensitive agency information.

## Response and disclosure

Reports will be reviewed as maintainer availability permits. No fixed acknowledgment, remediation, or disclosure timeline is promised.

If a vulnerability is confirmed, maintainers may coordinate a fix, release notes, and appropriate disclosure. Please allow reasonable time for review and remediation before public disclosure. Avoid testing against systems or data you do not own or have permission to assess.

## Safe use and data protection

- Keep your browser and operating system updated.
- Obtain application files from the official repository or published releases.
- Preserve original evidence separately from working copies and exports.
- Store case files and reports in locations approved by your organization, with appropriate access controls, backups, and retention practices.
- Treat imported files and case packages from unknown sources as untrusted.
- Review exported files before sharing; they may contain sensitive investigative information.
- Verify critical timestamps, clock offsets, calculations, and outputs independently.

## Non-security bugs

For ordinary defects or enhancement requests, use [GitHub Issues](https://github.com/EmberSourceTools/fire-timeline-analysis-tool/issues) without attaching sensitive case materials.

## Disclaimer

This policy does not represent a security certification, independent audit, or warranty. Users remain responsible for evaluating the software for their environment and intended investigative use.
