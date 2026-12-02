# Pharmacy Benefit Re-Verification Dispatcher

Windows / Visual Basic REFramework. Reads the configured patient CSV and creates
verification requests. CareTend is not connected and CareTendEnabled must remain
false until login, collection/export and UI targets are implemented and verified.

## Configuration and flow

Main downloads Config.json from InsuranceReverification_Configs in
InsuranceReVerification. Bootstrap locators are Main arguments. Data/Config.json
is the local upload/test copy, not a runtime fallback. The schema-2 file contains
Settings, Constants and Validation. Queue names/folders, PatientInputFile,
VerificationCycle, email content/recipients and Credential Asset locators come
from configuration. Never store credentials in JSON.

Initialization loads CSV once with Read CSV and validates columns. Process
validates row values before adding the patient queue item. Columns are
PatientIdentifier, SourceQueue, LastEventType, LastEventDate, OnFileBIN, OnFilePCN,
OnFilePayerName and OnFileMemberId. Text/leading zeros are preserved.
Demo provenance remains PatientSourceLabel=MockCSV.

Patient queue: InsuranceReverification_Queue. Reporting queue:
InsuranceReverification_Reporting_Queue. Both default to InsuranceReVerification
and must remain separate. Dispatcher/Performer VerificationCycle must match.
A new cycle represents a new verification round; ordinary reruns retain the
cycle and skip existing requests using the stable patient/cycle reference.

## Errors, reporting and applications

Final BusinessException and exhausted SystemException outcomes publish EventJson
after recording dispatch outcome. Ordinary dispatches/duplicate skips are not
eligibility results. Trusted initialization/input errors can report a job-level
failure after central configuration is available.

Enabled emails use config HTML and direct Outlook. Duplicate skips do not send
success emails. Mail failure does not retry an already committed dispatch.
Reporting failure is retained separately and faults Main at shutdown without
changing the original patient result. Reconcile ambiguous queue acceptance before
rerunning; producer event caching is per run, not a durable outbox.

Open/Login/Close/Kill modules are scaffolding. Credentials use configured Assets.
Live patient search identifier and CareTend targets require access/confirmation.
Leave ProcessesToKill empty for demo runs. Generic cleanup is restricted to
approved current-session processes.

## Checks and release

DispatcherInputTests and DispatcherEmailRenderingTests are offline.
Tests/ManualSendTestEmails.xaml sends synthetic test emails and Main writes queues
and can send enabled emails; neither is an offline check.
Outlook acceptance is not independent inbox confirmation.

The user's 2026-11-24 logs confirmed duplicate skips and fresh-cycle demo requests
subsequently processed by Performer. Live CareTend remains unverified.

Code checks: uip.cmd rpa validate --project-dir . --output json and
uip.cmd rpa build . --log-level Warn --output json.
Review packages use prerelease versions; publishing is a separate action.
Historical docs, AI skills and generated evidence are archived outside source.
Main exposes in_ConfigBucketName and in_ConfigBucketFolder for the initial configuration download. Defaults preserve InsuranceReverification_Configs / InsuranceReVerification. These map to the existing InitAllSettings arguments; after download, operational folders come from central Config.json. Changing the bootstrap location does not require editing an activity or the downloaded JSON.
