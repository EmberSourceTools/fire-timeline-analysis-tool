# Fire Timeline Analysis Tool

**EmberSource Tools | Offline investigative timeline analysis**

The **Fire Timeline Analysis Tool** is an offline, browser-based application designed for fire investigators to organize, analyze, reconstruct, and present incident timelines using multiple sources of evidence. Developed to support fire origin-and-cause investigations and forensic timeline analysis, the software provides source documentation, timestamp comparison, clock synchronization, temporal uncertainty assessment, and transparent, evidence-based event reconstruction. The application supports defensible investigative documentation but does not independently determine fire origin or cause, replace professional judgment, or establish the reliability or admissibility of evidence.

**Development Status:** Version 1.0.4 represents the initial public release of the Fire Timeline Analysis Tool. The application is under continued development, and user feedback is encouraged. Investigators should independently validate outputs before operational or evidentiary use.

<p align="center">
  <img src="docs/Timeline JPG.jpeg"
       alt="Timeline JPG"
       width="150">
</p>

## Download and run

**[Download the latest release](https://github.com/EmberSourceTools/fire-timeline-analysis-tool/releases)**

No installer or hosted account is required. The application is designed to run locally in a compatible desktop browser.

1. Open the **Releases** page linked above and select the latest published version. If no release is available, use the versioned HTML file in the repository.
2. Download the HTML application to a local folder.
3. Open the HTML file in a current version of Microsoft Edge or another compatible desktop browser.
4. Create a case, enter case information, and add sources and events.
5. Save your case file separately from the application HTML.

**Important:** Back up case files and follow your organization's records-management, evidence-handling, and information-security requirements. Test the application in your environment before operational use.

## Application preview

**Timeline Visualization:** Example showing source-coded events, estimated time windows, and event duration ranges.

<p align="center">
 <img src= "docs/TimelineChart.png"
       alt="Timeline Chart"
       width="850">
</p>

**Source Management:** Source records and associated information used to document the basis for timeline events.
<p align="center">
 <img src= "docs/SourcesList.png"
       alt="Sources List"
       width="850">
</p>

**Source Documentation:** Adding a new source, including time-reference information and clock synchronization options.

<p align="center">
 <img src= "docs/Source.png"
       alt="Source"
       width="500">
</p>

## Features

- **Source-based event records:** Associate events with supporting information and document source details.
- **Hard and soft times:** Work with known timestamps and estimated times, including uncertainty windows.
- **Clock synchronization:** Document and apply clock offsets when comparing timestamps from different sources.
- **Timeline visualization:** Review events and their temporal relationships in an interactive chart.
- **Annotations and relationships:** Add context to timelines and document relevant connections.
- **Case validation:** Review warnings and failures that require attention before relying on an output.
- **Reports and exports:** Generate timeline visuals and structured investigative outputs.
- **Case files:** Save and reopen project data for continued work.
- **Offline operation:** Work locally without requiring a hosted account.

Features and export formats may change between releases. Consult the application's interface and release notes for capabilities of a particular build.

## Suggested investigative workflow

1. Preserve original source records and document their provenance.
2. Record the time basis, timezone, clock accuracy, and any corrections for each source.
3. Distinguish observed timestamps from estimates or inferred event times.
4. Document uncertainty where evidence does not support an exact time.
5. Review event order, source consistency, and case-validation warnings.
6. Export and independently review the final work product before including it in a report or proceeding.

## Case file compatibility

The application uses versioned case files to support continued development and compatibility between releases.

- Keep an unchanged backup of each original case file before opening it with a newer application version.
- Check release notes for changes to the case-file format and any migration requirements.
- Do not assume that all future versions will read or write every older case format without changes.
- Verify case content and exported outputs after any migration or upgrade.

## Data handling and limitations

- The application is designed for local operation. Users remain responsible for storage, transfer, security, retention, and backup of case files and exports.
- A generated timeline is an analytical aid, not a substitute for preserving original evidence or documenting methodology.
- Independently verify critical calculations, clock adjustments, and exported outputs against source records.
- A successful validation check does not establish evidentiary accuracy or admissibility.
- Test the application within your own environment before operational use.

## Versioning

The initial application file for this repository is `FireTimelineAnalysisTool_v1_0_4.html`. Subsequent published builds should be identified through [GitHub Releases](https://github.com/EmberSourceTools/fire-timeline-analysis-tool/releases) with corresponding release notes. The application may separately track its case-file format version for compatibility purposes.

## License

The application is provided under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** with an **express additional permission for compensated professional services**, subject to the full terms in [`LICENSE.txt`](LICENSE.txt).

- **Paid professional use is permitted**, including investigations, inspections, consulting, expert-witness work, training, and similar services.
- **Commercializing the software itself is not authorized** by the additional permission, including selling, rebranding, commercially licensing, or commercially hosting the software or commercial derivatives without separate authorization.
- **User content is excluded:** Incident records, imported data, photographs, timelines, source documents, agency logos, case information, and exported reports do not become CC-licensed merely by being processed with the tool.
- **Third-party components, logos, and trademarks** remain subject to their respective rights and terms.

The full license controls over this summary. Creative Commons does not recommend CC licenses for software; the supplemental terms should be reviewed by qualified counsel before public release.

## Issues and feedback

Use the repository's [Issues](https://github.com/EmberSourceTools/fire-timeline-analysis-tool/issues) page, if enabled, to report reproducible defects or request enhancements. Include:

- Application and browser versions
- Steps to reproduce the issue
- Expected and actual behavior
- Relevant error messages

**Do not upload real case files, personally identifiable information, confidential records, or evidentiary photographs to public issues.** Use synthetic or thoroughly sanitized examples.

## Disclaimer

This software is provided **as is**, without warranty. Users are responsible for confirming its suitability, accuracy, integrity, and compliance with applicable investigative, legal, agency, and records-management requirements. See [`LICENSE.txt`](LICENSE.txt) for applicable terms.
