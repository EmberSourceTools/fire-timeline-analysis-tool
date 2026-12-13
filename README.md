# Fire Timeline Analysis Tool

An offline, browser-based application for organizing, analyzing, and presenting time-based information during fire investigations.

The tool is intended to support a transparent, source-based reconstruction of events. It does **not** determine origin or cause, replace investigative judgment, or independently establish the reliability or admissibility of evidence.

## Features

- **Source-based event records:** Associate events with their supporting information and document source details.
- **Hard and soft times:** Work with known timestamps and estimated times, including uncertainty windows.
- **Clock synchronization:** Document and apply clock offsets to compare timestamps from different sources.
- **Timeline visualization:** Review events and their temporal relationships in an interactive chart.
- **Annotations and relationships:** Add context to a timeline and document relevant connections.
- **Case validation:** Review warnings and failures requiring attention before relying on an output.
- **Reports and exports:** Generate timeline visuals and structured investigative outputs.
- **Case files:** Save and reopen project data for continued work.
- **Offline operation:** Run the application locally in a compatible modern browser without a hosted account.

Features and export formats may change between releases. Consult the application's interface and release notes for the capabilities of a particular build.

## Getting started

1. Download the latest published HTML application from this repository's **Releases** page, when available, or use the versioned HTML file in the repository.
2. Save it to a local folder.
3. Open the HTML file in a current version of Microsoft Edge or another compatible desktop browser.
4. Create a case and enter basic case information.
5. Add sources, document any clock-offset verification, and enter events.
6. Review the timeline, run case validation, and save your case file.
7. Export reports or visualizations as needed.

**Keep the application HTML and saved case files separate.** Back up case files in accordance with your organization's records, evidence-handling, and information-security policies.

## Suggested investigative workflow

1. Preserve original source records and record their provenance.
2. Document the time basis, timezone, clock accuracy, and any corrections for each source.
3. Distinguish observed timestamps from estimates or inferred event times.
4. Record uncertainty where the evidence does not support an exact time.
5. Review event order, source consistency, and any validation warnings.
6. Export and independently review the final work product before using it in a report or proceeding.

## Data handling and limitations

- The application is designed to operate locally; users remain responsible for how they store, transfer, secure, and retain case files and exports.
- A generated timeline is an analytical aid, not a substitute for preserving original evidence or documenting the underlying methodology.
- Validate critical calculations, clock adjustments, and exported outputs against source records.
- Do not assume that a successful validation check establishes evidentiary accuracy or admissibility.
- Test the application within your own environment before operational use.

## Versioning

The repository's initial application file is `FireTimelineAnalysisTool_v1_0_4.html`. Use GitHub Releases to identify subsequent published builds and their change notes. The application may separately track its case-file format version for compatibility purposes.

## License

The application is intended to be shared under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** with an **express additional permission for compensated professional services**.

Under that additional permission, individuals and organizations may use the software in paid investigations, inspections, consulting, expert-witness work, training, and similar professional services. This does **not** authorize selling, rebranding, commercially licensing, commercially hosting, or distributing a commercial derivative of the software itself without separate permission.

**User content is excluded:** Incident records, imported data, photographs, timelines, source documents, agency logos, case information, and exported reports do not become subject to the software license merely by being processed with the tool. Third-party components retain their own licenses; logos and trademarks are not licensed for reuse.

See the full license notice in the application source and the repository's `LICENSE.txt` **once published**. The full terms govern over this summary. Do not treat this README as a replacement for the license text. Creative Commons does not recommend CC licenses for software; the additional permission and software-specific terms should be reviewed by qualified counsel before public release.

## Issues and feedback

Use this repository's **Issues** tab, if enabled, to report reproducible defects or suggest improvements. Include:

- Application version and browser version
- Steps to reproduce the issue
- Expected and actual behavior
- Relevant error messages

**Do not upload real case files, personally identifiable information, confidential records, or evidentiary photographs to public issues.** Use synthetic or thoroughly sanitized examples.

## Disclaimer

This software is provided **as is**, without warranty. Users are responsible for confirming its suitability, accuracy, integrity, and compliance with applicable investigative, legal, agency, and records-management requirements. See the full license for applicable terms.
