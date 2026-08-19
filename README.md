# Drake-Tax-Software

## Introduction

Drake Tax Software is a Windows-based professional tax preparation system for preparing, calculating, reviewing, printing, and electronically filing federal and state returns. The desktop application uses a screen-oriented data-entry model: preparers enter source information into dedicated input screens, while the calculation engine generates the applicable tax forms, schedules, state results, and electronic-filing records. This separation is important operationally because most corrections should be made at the originating input screen rather than directly overriding calculated values.

The application supports individual and business return workflows, multiple preparers, reusable employer and client data, state packages, return diagnostics, PDF output, electronic acknowledgements, and office-level status tracking. A return can be opened by taxpayer identifier or name, and the Data Entry Menu provides access to screens through menu items or the Selector Field. The Selector Field accepts screen codes, form numbers, state abbreviations, and search terms, which makes keyboard-driven navigation practical in high-volume environments.

For IT teams, Drake Tax should be treated as both an application workload and a sensitive-data platform. Deployment decisions affect shared access, backup behavior, updates, printing, and recovery. The software can operate on a local workstation or in a networked configuration, and Internet connectivity is required for functions such as software updates and electronic filing. Administration also includes user authentication, multi-factor authentication, state-module installation, data protection, and verification that each workstation can calculate, view, print, and transmit returns reliably during production periods.

## Installation, Security, and Network Deployment

A production deployment should begin with supported Windows infrastructure, adequate local resources, and a clearly defined installation path. Current desktop releases support Windows 11 and supported Windows Server editions; ARM processors are not supported. A practical baseline is at least 4 GB of RAM and sufficient disk capacity for the application and client population, while 8 GB of RAM, a multi-core processor, and SSD storage provide better responsiveness. Required runtime components include the supported .NET environment, and WebView2 is needed for certain integrated document and portal functions.

During installation, Drake Tax can be placed on a local or network drive. In a multi-user office, standardize the shared path before deploying workstations and verify read/write permissions using non-production data. State modules are installed separately from the federal package, so a workstation cannot open state-specific data-entry screens until the applicable module is present.

Initial launch creates the administrative security context. The administrator password must contain at least eight characters and include uppercase, lowercase, numeric, and special characters. Multi-factor authentication is configured during setup, with settings managed by the primary administrator under `Setup > Preparer(s)`. Avoid shared preparer credentials; return ownership defaults to the currently logged-in preparer and therefore affects accountability.

Before go-live, open a practice return from every workstation, calculate it, enter a state screen, generate output, and verify network access. This acceptance test exposes path, permission, runtime, printer, and module-installation problems before live client files are involved.

## Data Entry, Navigation, and Calculation

Drake Tax is optimized around structured input screens rather than direct form editing. From `Open/Create`, a new return is initialized with the taxpayer’s identifying number; existing returns can be found by identifier or name and filtered by return type or update status. Within a return, the Selector Field is the fastest navigation mechanism. It accepts screen codes such as `W2`, form numbers, state abbreviations, and descriptive search phrases. Screen names and tabs indicate when data already exists, helping preparers avoid duplicate entry.

Some fields support controlled data reuse. For example, entering an employer EIN on a W-2 stores the associated employer information for later returns using the same EIN. Repeating source documents can be entered with keyboard navigation: `Page Down` creates another instance of a screen, while `Esc` saves the entry and returns to the Data Entry Menu. Field-level help is available with `F1`, `Shift+?`, or the context menu.

State processing is primarily driven by federal input. Relevant federal values flow into installed state packages; state screens are then used to supplement or override state-specific information. This makes upstream data quality important because one federal entry can affect several downstream forms.

Calculation is an explicit validation step. `Ctrl+C` or Calculate opens Calculation Results with income, taxable income, tax, refund or balance due, payment method, and e-file eligibility. EF Messages identify blocking conditions. Blue messages can open the related input screen directly, creating a practical correction loop: enter data, calculate, inspect the message, correct the source field, and recalculate.

## Electronic Filing and Return Verification

Electronic filing should be handled as a controlled processing pipeline rather than a single send operation. A return is first calculated and checked for e-file eligibility. Calculation Results uses status indicators to distinguish eligible returns from returns containing EF Messages. Blocking messages must be resolved before transmission; recalculate after each correction so the electronic-file record is regenerated from current data.

The operational sequence is `Select Returns for EF`, `Transmit/Receive`, and `Process Acks`. Selection creates the batch intended for transmission. Transmit/Receive sends the selected electronic files and retrieves available acknowledgements. Processing acknowledgements then posts returned status information into the EF database. This separation helps support teams isolate a failure to preparation, transmission, acknowledgement retrieval, or acknowledgement processing.

The EF database is searchable by taxpayer identifier, EIN, ITIN, or last name and provides return-level details including filing status, associated fees, bank-product information, and reject data. When a preparer reports that a return was sent but not accepted, inspect this database before retransmitting; the issue may be an unprocessed acknowledgement or a rejection requiring correction.

Use View/Print as the final human verification layer. `Ctrl+V` opens generated forms in a tree, allowing individual forms or groups to be reviewed and printed. This is useful after major data changes because successful calculation does not replace form-level review. A production checklist should require calculation, no blocking EF Messages, visual form review, transmission, and confirmed acknowledgement processing.

## Backup, Restore, and Data Integrity

Drake Tax backups should be managed as application-consistent backups, not merely as copies of individual return files. A full backup can include tax returns, setup files, and system data such as the electronic-filing database, client-status data, and scheduler information. The document archive can also be included. This matters during disaster recovery because restoring only client returns may leave the rebuilt environment without office configuration or operational history.

Automatic backup behavior is incremental. The first run creates a full backup; changed files are captured on subsequent days, and a new full cycle begins after six incremental days. The automatic job runs only on the machine where it was enabled, and that machine must be powered on with a user logged in. Assign backup responsibility to a workstation or server that is predictably available.

For manual network backups, ensure other workstations are not actively editing returns. Large backups are usually faster when written to local disk first and then copied to slower removable media. Maintain at least one protected off-system copy and periodically perform a test restore.

After restoring client data, run `Tools > Repair Index Files` and rebuild the relevant indexes. Index repair is also appropriate after operations that change client identifiers. A restore is not complete until returns can be found through `Open/Create`, representative files calculate successfully, and e-file and client-status data are accessible. Treat these checks as part of the recovery procedure rather than optional post-restore troubleshooting.
