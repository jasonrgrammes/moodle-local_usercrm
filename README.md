# User CRM & Accounting

A staff workspace for Moodle user records, transcripts, accounting records, private documents, company rosters, restricted instructors, and personalized Welcome Emails.

Component: `local_studentcrm` · Release: **0.13.0-beta4** · Target: **Moodle 5.3 / PHP 8.3 or later** · License: **GNU GPL v3 or later**.

This is a beta submission candidate. Independent fresh-install, database-matrix, privacy acceptance, and Moodle Marketplace CI validation remain release gates; it is not represented as Marketplace approved or stable.

## Features

- Automatic staff-only **CRM** link in Moodle's main navigation and per-user profile access.
- **Add User Type**, **Directories**, and **Tools** dropdowns; active/inactive/all status selector; alphabet navigation and one profile-field filter.
- User profile and custom-field mappings, learning history, printable transcripts, PDF and CSV exports.
- Manual charges, payments, refunds, references and supporting documents; read-only integration with Moodle payment records and reviewed PayPal CSV import. This does not process payments or connect to the PayPal API.
- Named Welcome Email templates with visible merge-field names, Cc, preview, history and reviewed resend. Existing passwords cannot be retrieved; reset links are available.
- Restricted Instructor setup with multiple Groups, native primary Group persistence and optional Program course mappings. Instructors see only assigned users; grade editing, payment and document privileges remain restricted.
- Optional company enrollment: cohort-based company rosters, independently managed course enrollment, preview, existing-account reuse, CSV intake, automatic once-per-client welcome outbox, and record-preserving removal policies.

## Installation

1. Back up Moodle code and database. Test this beta on a separate Moodle installation.
2. Upload `local_usercrm-0.13.0-beta4.zip` using **Site Administration > Plugins > Install Plugins**, or extract `studentcrm/` to Moodle's `local/` directory (`public/local/` on the public-directory layout).
3. Complete Moodle's plugin installation. The CRM menu link appears automatically for authorized staff; no custom-menu edit is required.
4. Open **Site Administration > Plugins > Local Plugins > User CRM Settings**. Set the Welcome Email sender address/name and configure Moodle outgoing mail to authorize the sender.
5. Configure Moodle cron for queued emails and profile reconciliation. Use the CRM's preview before applying account/enrollment changes.

Core directory, reports, manual accounting and document features use Moodle data. No hosted CRM subscription or external API key is required for these features. No user records, saved templates, payment transactions, credentials or site configuration are bundled.

## Optional plugins and setup

- **CRM Client Enrollment (`enrol_companycrm`)**: separate companion archive required for company enrollment. Install after the CRM, enable it in enrollment plugins, then enable Client Enrollment in CRM settings. No Cohort Sync instances are created by this workflow.
- **CRM Document Upload (`profilefield_studentcrmdoc`)**: separate companion archive required to embed the three upload slots in native profile editing. Configure credential requirements deliberately. The core CRM supporting-document uploader is separate.
- **Authentications (`local_signupguard`)**: Account Maintenance opens its review page when installed. Otherwise the link opens https://marketplace.moodle.com/plugins/local_signupguard . Installation does not install or purchase Authentications.
- **Accountations (`local_accountlations`)**: optional company billable-contact linkage when its supported company API is present. This linkage creates/reuses a contact; it does not post charges automatically.
- **Shopping Cart (`enrol_cart`)**, **BTW Training**, and **FMCSA TPR**: optional integrations are detected. Their data must exist before corresponding report sections are available. Instructor course mappings can instead be chosen in CRM Program Settings.

For legacy Group-based Instructor setup, create a custom menu profile field named **Group** in a **Cohort** category and populate its valid Group names. A custom **Phone** field can supply the Phone profile value. Open **CRM > Tools > Program Settings** to choose the profile menu and its Instructor courses with dropdown selectors. No profile or course identifiers are assumed. Group rosters and course enrollment are separate controls.

## Access and account behavior

CRM navigation follows existing staff access checks. Site administrators remain unrestricted. Instructor creation installs/uses a restricted course role and a system restriction role; administrators should review these before assigning staff. Restricted instructors use CRM views and scoped exam controls rather than broad native gradebook/report access. Existing grades, attempts and completion records are not recreated by enrollment transfers.

On this product's fresh installation, automatic 365-day inactivity suspension and Client Enrollment are **off** until enabled. Moodle's global unverified-account deletion setting is not changed. Existing installations retain their choices on upgrade. Account suspension and deletion through bulk actions require the existing Moodle capabilities and confirmation workflow.

The plugin replaces the read-only Browse List of Users view for authorized account administrators with its active-first list, retaining core account mutation/confirmation URLs. Disable/uninstall only after evaluating integrations and Moodle's normal plugin uninstall data-deletion warning.

## Email, privacy and retention

Emails use the site's configured Moodle mail transport. Acceptance by the mail server is not proof of inbox delivery. Configure SPF, DKIM and DMARC with the mail provider. Cc recipients receive the individualized message and any profile values included by the template author; use Cc only when that disclosure is intended.

CRM records and supporting/credential documents contain personal data. A Moodle Privacy API provider covers user records and files; institutions must set retention policies and validate exports/erasure, including business contact records and actor references, before production release. The audit trail stores email content and delivery details for history/resend. The operator controls saved template text. Ordinary roster removal preserves academic and accounting history. No learner data is sent to Customations by the standalone CRM.

## Development and validation

The source includes regression coverage and CLI verification tools guarded by CLI execution. The Marketplace submission kit supplies checksums, six privacy-safe screenshots, the icon, listing text and a readiness report. `RELEASE-READINESS.txt` distinguishes performed checks from outstanding independent acceptance checks. Do not advertise untested Moodle versions.

Support provider: Customations (United States), info@customations.net. Use the public issue tracker below for bug reports and feature requests. Never post user records or credentials in public issues.

## Trial and purchase

New installations and upgrades to this commercial edition receive a 30-day CRM workspace trial. The one-time price is US$29.95 through Moodle Marketplace, with no recurring subscription. After the trial, the CRM workspace requires a signed, site-specific activation key. Existing Moodle accounts, course access, enrollments, grades, attempts, completion and stored CRM records are never removed or suspended by trial expiry. Native profile credential uploads and scoped document downloads continue. Existing client synchronization and queued welcome delivery continue to preserve established enrollment obligations; the license restricts CRM workspace use, not native Moodle enrollment.

The trial timestamp is stored once and is not reset by upgrades. Activation verifies an offline signature and the exact Moodle site URL; no remote licensing API or CRM data transmission occurs. After purchase, email info@customations.net with the Marketplace order reference and Moodle URL for publisher-verified activation. No automated activation fulfillment or card collection is included. The publisher's signing key is not distributed. These commercial terms do not remove GPL rights.

Source and documentation: https://github.com/jasonrgrammes/moodle-local_usercrm
Issues: https://github.com/jasonrgrammes/moodle-local_usercrm/issues

The download is named local_usercrm; the internal component remains local_studentcrm to preserve upgrade compatibility.

## Distribution files

Install `local_usercrm-0.13.0-beta4.zip` through Moodle. It includes the complete PHP/JavaScript/CSS source under `studentcrm/`, tests, license and bundled product icon; extract it for code review. The internal component is preserved for upgrades. This repository initially publishes complete source distributions as ZIP archives.

Optional companion downloads are separate installation packages: `enrol_companycrm-0.1.0.zip` and `profilefield_studentcrmdoc-1.0.4.zip`. Install only after reviewing their setup instructions and testing on a separate Moodle instance. They are not part of the main CRM installation archive.
