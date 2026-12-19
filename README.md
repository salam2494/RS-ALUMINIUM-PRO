# RS ALUMINIUM PRO — Android source prototype v1.8.12

## Current status (2026-12-18)
This is an Android Studio source project, **not an installable APK**. It includes the v1.8.9 per-profile starter-template and editable-template-title work, plus a privacy-scope correction in v1.8.12 that disables Android app-data auto-backup. The standalone Kotlin calculation sources compile with `kotlinc`, and a focused executable smoke test covers cut calculations, profile-specific template assignment, glass-size calculation, and invalid-input rejection. Full Android Compose compilation, Android JUnit execution, APK installation, and physical-device QA have **not** been performed. This project archive has no Gradle wrapper, and a Gradle executable / Android SDK is not available in the current build environment.

## v1.8.12 changes
- Disabled Android application auto-backup (`android:allowBackup="false"`) to match the agreed no-cloud-backup scope.
- Incremented Android version to 1.8.12 (versionCode 39).
- Re-ran the standalone Kotlin smoke check: 7 assertions passed.
- Full Android build and device QA are still pending.

## Current agreed scope
- Local profile library with add, edit, and delete; supports local/imported records and future profile additions.
- Optional profile image selection, preview, replacement, and removal.
- Profile-specific user-entered cutting rules and basic rule-based cut calculations; deductions must be confirmed by the fabricator.
- PDF and Excel-compatible CSV export (CSV, not native XLSX).
- Local Completed List for saved jobs.
- One empty starter cutting-list template is created for every unique catalogue profile; each profile can have its own editable template title. Only user-entered, workshop-verified cutting rules are used for calculations.
- Explicitly excluded: stock-bar optimization, wastage calculation, user login/accounts, and cloud backup/sync.

## Data verification note
The 334 Sliding entries are profile-code/index references with catalogue page references. This does **not** mean all 334 cross-sections, dimensions, wall thicknesses, or kg/m values have been verified. Do not use unverified values for fabrication. Casement source-page previews and the previously transcribed records retain their catalogue references.

## v1.8.6 changes
- Prevented overflow in CSV total-length calculations by using 64-bit multiplication.
- Added a pure Kotlin regression test for large total cut lengths and negative input validation.
- Incremented Android version to 1.8.6 (versionCode 34).
- This update has not been through a full Android build or device QA.

---

## Historical release notes

# RS ALUMINIUM PRO — Android prototype v1.6.0

## Included in this prototype
- Profile-specific cutting rules (profile code, part, width/height axis, deduction, pieces per unit, optional panel multiplier) are saved locally and restored after app restart. Users can delete saved rules.
- Rule-based cut calculation uses only explicitly entered rules; no unverified manufacturer deductions are assumed.
- Bengali Jetpack Compose Android application shell.
- Local profile library with add, edit, and delete confirmation.
- Profile metadata: series, local/imported source, section dimensions, kg/m weight, catalogue page and notes.
- Search across profile code/name, series, source, section and notes.
- Filters for Sliding/Casement and দেশি/বিদেশি profiles.
- Initial AL TAISEER/TALCO profile records, with catalogue references retained where available.
- Cutting input screen for window type, width, height and quantity.

## Catalogue accuracy and safety
- Profiles 25188, 25194, 25615 and 25385 have section/weight details transcribed in the earlier prototype; verify against the original supplier catalogue before production use.
- 24420, 24421 and 23326 are index references only. Their cross-sections and weights remain unverified.
- Cutting output is intentionally not calculated yet. No fabrication formula is assumed; each series and window configuration must be validated against the actual workshop rules/catalogue.

## Not implemented yet
- Cutting rules and profiles are currently stored on the device only; they are not yet linked to individual cloud accounts or synchronized between devices.
- User registration/login and cloud data isolation.
- Owner/Super Admin dashboard and remote profile governance.
- Cloud backup/synchronization.
- Premium subscription/payment.
- Verified automatic cutting optimizer, stock-bar optimization and cut-list export.
- Release signing, device QA and Play Store publication.

## Build status
This archive contains Android source code, not an installable APK. It has not been compiled or device-tested in this environment. Open the project in Android Studio with Android Gradle Plugin/Kotlin versions compatible with the installed Android toolchain.

## Next milestones
1. Extract and visually verify the exact sliding/casement profile cross-sections and catalogue identifiers.
2. Record user-approved fabrication rules for each profile system and validate with sample jobs.
3. Implement the cutting-list engine and unit tests.
4. Add secure accounts, per-user cloud data isolation, owner/admin controls and backup.
5. Add subscription handling, QA, signing and Play Store preparation.


## v0.7.0 — Manual cut-list optimizer

- Added a manual cut-piece list: profile label/code, verified cut length (mm), and quantity.
- Added configurable stock-bar length and saw kerf.
- Added a First-Fit Decreasing bar-packing plan with per-bar piece allocation and estimated offcut.
- The optimizer deliberately does **not** invent sliding/casement window deductions. Enter cut lengths only after confirming the applicable system's fabrication rules.
- This is Android Studio source; build and device testing are still required before APK release.


## v0.8.0 update
- Added a dimension-to-cut-length helper: enter a measured dimension and a manually verified deduction, then the app calculates the resulting cut length and adds the requested quantity to the cut list.
- The app does not assume sliding/casement deductions; users must enter deductions verified for their own profile/system.
- Version code/name updated to 8 / 0.8.0.
- This is still source code; an Android Studio/Gradle build and physical-device testing are required before an APK can be released.


## v0.9.0 — Profile-safe stock-bar planning

- Stock bars are now planned independently for each profile code. Different aluminium sections are never mixed into the same stock bar.
- Kerf is counted between pieces only, not after the final piece on a bar.
- Added unit tests for profile separation, kerf accounting, and quantity expansion.
- The planner remains a First-Fit Decreasing heuristic; it is not guaranteed to find the mathematical minimum number of bars.
- Window-specific deductions are still intentionally manual until the exact profile series and workshop cutting rules are verified.

## Build and verification status

This update is source-only. It has not been compiled or run on an Android device in this environment. Run the app unit tests and assemble a debug APK in Android Studio before workshop use.


## v1.0.0 — Verified-rule calculation engine foundation

- Added a pure Kotlin cutting-rule engine that accepts a profile code, part name, width/height source, user-verified deduction, pieces per unit, and optional panel-count multiplier.
- Supports window quantity and 1–4 panel count; validates dimensions, deductions, and piece quantities.
- Added unit tests for width/height deductions, window/panel quantity multiplication, and invalid deductions.
- No manufacturer or workshop deduction is prefilled. Rules must be confirmed for the exact profile system before production use.
- This engine is currently a tested-code foundation; the Android screen for managing and applying saved rules is the next integration step.

## Verification status

- Source compilation for the standalone cutting-rule engine: see release notes after local check.
- Full Android Gradle build, JUnit execution, APK signing, and physical-device QA remain outstanding.


## v1.1.0 — Cutting-rule screen integration

- Added an in-app editor for profile code, part name, width/height source, verified deduction, pieces per unit, and optional panel-count multiplication.
- Added window width/height, window quantity, and 1–4 panel inputs to apply the entered rules and display a per-profile/part cut list.
- Rules are currently held in screen memory only and reset when the screen/app is recreated; persistent rule storage and profile selection/filtering are the next tasks.
- The screen does not prefill manufacturer deductions. The user must enter workshop-verified values.

## v1.1.0 verification

- Standalone Kotlin cutting-rule engine compiled successfully with kotlinc.
- Full Android Compose build and device test were not run because Gradle/Android SDK build tooling is not available in this environment.

## v1.3.0 update
- The cutting-rule editor now receives the saved profile catalog and lets the user select a profile directly from a dropdown.
- The selected profile code is filled into the rule form; users can still edit the code manually for custom/imported profiles.
- Android package version updated to 1.3.0 (versionCode 13).


## v1.4.0 update
- Added a glass-size estimate using fabricator-entered width and height deductions.
- No manufacturer-specific glass clearance is assumed; users must enter verified deductions for their own profile/system.
- Added unit tests for valid calculation and invalid deductions.
- Android APK build/device test remains pending where Android SDK tooling is unavailable.


## v1.5.0 — Milestones 1–5 integration pass

- Consolidated the initial Android app shell, local profile catalog, saved profile-specific cutting rules, 1–4 panel quantity calculation, and user-entered glass deduction estimate.
- Made the full cutting screen vertically scrollable so its sections remain reachable on smaller phones.
- Clarified that glass sizing is a per-frame/per-sash estimate: calculate each distinct sash separately when their dimensions differ.
- Profile records and cutting rules remain device-local; no user login/cloud isolation is included in these first five milestones.
- Profile IDs 24420, 24421 and 23326 remain index-only entries; their cross-sections and weights must be verified from the original supplier pages before production use.

### Milestones 1–5 status
1. Android project/app shell: source present; full Android build still pending.
2. Profile catalog: local add/edit/delete/search/filter present; supplier data verification is incomplete for some imported profiles.
3. Cutting calculator: rule-based engine and manual stock-bar optimizer present; fabrication deductions must be entered and verified by the user.
4. Panel calculation: 1–4 panel input and optional panel multiplier present; each profile rule must reflect the actual workshop design.
5. Glass estimate: user-entered width/height deductions and validation present; it is not a manufacturer-verified glass formula.

### Validation limitations
Pure Kotlin calculation sources can be compiled independently. A complete Android Gradle build, JUnit run in Android project context, APK installation, and physical-device QA are not claimed until performed with Android SDK/Gradle tooling.


## v1.6.0 — Profile catalogue data improvements

- Added separate width, height, and wall-thickness fields (mm) to each profile record.
- Added an explicit verification status so catalogue-checked records are distinguishable from user-entered or still-unverified records.
- Profile search now also searches the structured dimensions and verification status.
- Profile cards show the structured dimensions and verification state.
- Added positive-number validation for dimension and weight fields when saving a profile.
- Kept the existing local add/edit/delete, Sliding/Casement filters, and domestic/imported filters.
- The four Casement seed entries use the recorded catalogue values and page references 38–41. Sliding codes 24420, 24421, and 23326 remain clearly marked as awaiting full section/weight verification; no dimensions were invented.

### v1.6.0 verification

- Standalone Kotlin cutting-rule and glass-calculation source files compile successfully with `kotlinc`.
- Android Compose project build, Android unit-test execution, APK installation, and device QA have not been run; Android SDK/Gradle tooling is not available in this environment.
- This remains a source-code prototype, not a release APK.


## v1.6.1 — Additional visually verified sliding profiles

- Added sliding profile codes 14879, 24726, 24727, and 26384 from the uploaded AL TAISEER/TALCO Sliding Windows & Doors catalogue, PDF page 71 (footer 04:34).
- Recorded the visible section dimensions, wall thickness, and kg/m values; these entries are marked as visually verified from the catalogue page.
- Existing sliding profile records 24420, 24421, and 23326 remain unverified and are not assigned invented dimensions.


## v1.6.2 catalog migration update
- Existing users receive newly bundled catalog seed entries once, even if they already had saved profiles.
- Existing records and user edits are preserved; duplicate profile codes are not appended during the one-time migration.
- A regression test documents this migration behavior.
- Android Gradle tests/build could not be run in this environment because the Gradle executable/wrapper is unavailable.

## v1.6.3 update
- Added duplicate profile-code validation when adding or editing catalog entries; editing the same record remains allowed.
- Corrected the sliding catalogue page display to distinguish printed page `04:34` from PDF page 71.
- Unverified profile-code references now identify PDF page numbers consistently.
- Added `ProfileCodeValidationTest` regression coverage. Android Gradle build/tests still require a Gradle-enabled environment.


## v1.6.4 catalogue update
- Added 16 Casement SG 50.5 profile records transcribed from the supplied catalogue PDF pages 37–43 (printed page labels 05:40–05:46).
- Stored section dimensions and kg/m as shown in the drawings. Where wall thickness varies by wall/base, the single wall-thickness field is intentionally left blank; the note preserves the distinct drawing values.
- Bumped the one-time seed migration key to v3 so existing installs can receive these new records without overwriting saved profile edits. Existing user records are preserved and matching profile codes are not re-added.
- Android Gradle build/device tests remain unrun in this environment.


## v1.6.5 — Supplier catalogue image previews
- Bundled the original supplier catalogue page images for Casement SG 50.5 pages 37–43 as optimized in-app image assets.
- Profile cards for the newly transcribed Casement entries now show the corresponding original catalogue drawing page, so fabricators can visually compare the section drawing with its recorded code and dimensions.
- Images are source-page previews, not isolated profile crops; multiple profiles may share one catalogue page.
- Bumped Android version to 1.6.5 (versionCode 21).
- Android Gradle build, JUnit execution and device QA remain pending because Gradle/Android SDK build tooling is unavailable here.

## v1.6.6 — Sliding catalogue index reference
- Added the supplier's original Sliding Profile Index pages 03:01 and 03:02 as in-app reference images in the profile library.
- The two index pages provide profile codes and catalogue page references; they are not treated as verified section dimensions or weights. Each profile detail page must still be inspected before those values are entered.
- Updated Android version to 1.6.6 (versionCode 22).
- Source archive only. Full Android Gradle build and physical-device QA remain outstanding.


## v1.6.7 — Sliding profile index import
- Added 334 distinct profile-code references transcribed from the supplied Profile Index 03:01 and 03:02 pages.
- Index page references are preserved as references only; section dimensions, wall thickness, and kg/m remain unverified until each detailed drawing is checked.
- One-time migration preserves existing user records and edits, adding only missing profile codes.
- Android Gradle build/device test not run in this environment.


## v1.6.8 — Complete 334-code Sliding index batch
- Audited the bundled Sliding Profile Index dataset: 334 distinct profile codes, each with its printed catalogue page reference.
- Kept all 334 records in one bundled seed batch; one-time migration adds missing records while preserving existing user edits and records.
- Added `SLIDING_PROFILE_INDEX_334.csv` as a reviewable code/page manifest.
- Important: index presence and page references are verified from the index only. Cross-section drawings, dimensions, wall thickness and kg/m are NOT verified for all 334; those values remain blank/unverified until each detailed drawing is checked.
- Android Gradle build, full JUnit suite and physical-device QA have not been run in this environment.


## v1.6.9 — Cut quantity overflow protection

- Changed cut quantity multiplication to use 64-bit intermediate arithmetic.
- Rejects calculated quantities that exceed the supported 32-bit quantity range instead of silently overflowing to an incorrect/negative value.
- Added a regression test for oversized piece quantities.
- Standalone cutting-rule and glass-calculation source compilation checked with kotlinc; full Android Gradle build, JUnit execution and device QA remain pending.


## v1.7.0 — Android UI source correction

- Fixed a duplicate `label` argument in the cutting screen's profile-name input. The old call passed the mutable state variable positionally and also supplied the Compose `label` parameter by name, which prevents Kotlin compilation.
- Rewrote the field call with explicit `value` and `onValueChange` arguments.
- Bumped Android version to 1.7.0 (versionCode 26).
- Standalone cutting-rule and glass-calculation Kotlin sources compile with `kotlinc`; core smoke checks passed.
- Important: a full Android Gradle build, Android unit-test suite, APK installation, and device QA remain unverified because this environment has no Gradle executable/wrapper or Android SDK. This archive is corrected source code, not an installable APK.


## v1.7.1 — Existing-install catalog migration fix

- Fixed a seed-migration marker collision: the prior code used the v3 marker even though the expanded Casement seed batch required a new migration. Existing v1.6.2-era installs could therefore skip the added SG 50.5 profiles.
- Introduced a distinct v4 migration marker so missing seed records are added once while existing profile records and user edits remain unchanged.
- Extracted the seed merge into a shared helper and updated the migration unit test to exercise that exact helper.
- Android Gradle build, JUnit execution, APK install and device QA remain pending; this is corrected Android source, not an APK.


## v1.8.0 — Scope cleanup and PDF cutting-list export

- Added a PDF export action for the manual cut list, rule-based cut calculations, and estimated glass dimensions. The Android document picker lets the user choose where to save the PDF; no broad storage permission is requested.
- Removed the stock-bar optimizer and remaining-length/waste display from the cutting screen, matching the agreed reduced project scope. The unused optimizer unit test was removed.
- Kept profile catalogue editing, saved cutting rules, dimension calculations, and glass-size estimate.
- Explicitly out of scope: stock-bar optimization, wastage calculation, user login/accounts, and cloud backup/sync.
- Owner/Super Admin controls, complete catalogue verification, Android build, device QA, and APK generation remain outstanding.
- This is source-only. The Android Gradle build and PDF-on-device test have not been run in this environment.


## v1.8.1 — Profile-specific saved cutting lists
- Each selected profile now displays only its own saved cutting-list parts.
- Cutting calculations use only the selected profile's saved rules, preventing rules from other profiles from being mixed into one result.
- A profile with no saved parts clearly shows that its cutting list has not been created yet.
- Added a pure Kotlin test for profile-specific rule filtering.
- Deduction values remain user-entered and must be verified against the user's workshop practice; no manufacturer-specific values are invented.
- Full Android Gradle build and on-device testing remain pending because this environment has no Android SDK/Gradle installation.


## v1.8.2 — Per-profile cutting-list coverage

- Added a coverage/status helper that returns one cutting-list status for every catalogue profile, including profiles with no saved workshop rules yet.
- Saved rules remain separated by profile code; unconfigured profiles are explicitly represented as needing their workshop rule template.
- Added a unit test for configured and unconfigured profile statuses.
- Scope remains: no stock-bar optimization, no wastage calculation, no user login/accounts, and no cloud backup/sync.
- Profile cutting deductions are not invented; the user must enter verified workshop values before relying on a profile's cutting list.
- Android Gradle build, full test execution, device QA, and APK generation remain outstanding.


## v1.8.3 — Profile photo support
- Added an optional image URI to each profile record and persisted it in the existing local profile store. Existing profile data migrates safely because missing image values default to empty.
- Added image selection, preview, replacement, and removal to the add/edit profile dialog.
- Profile cards display the selected profile photo when one is assigned; supplier catalogue page previews remain available as before.
- Bumped Android version to 1.8.3 (versionCode 31).
- Full Android Gradle build, APK creation, and device QA remain pending; do not treat this source update as a tested APK.

## v1.8.4 — Excel-compatible cutting-list export
- Added CSV export for manual cut pieces, profile-rule calculations, and optional glass-size estimate.
- CSV uses UTF-8 with BOM so Bengali text is more likely to open correctly in Microsoft Excel.
- Added basic CSV quoting/escaping for commas and quotation marks in profile and part names.
- Export uses Android's document picker and does not request broad storage permissions.
- CSV export is Excel-compatible; a native XLSX workbook is not included in this update.
- Full Android Gradle build, APK creation, and device QA remain pending.


## v1.8.5 — Completed jobs history
- Added a local Completed List screen in the app navigation.
- Added an optional project/customer name field to the cutting screen.
- Users can save the current manual cut pieces and profile-rule calculated pieces as a completed job.
- Completed jobs show their saved date, piece count, and cut details; users can open details or delete a saved entry.
- Completed job history is stored locally on the device using app-private preferences; it is not cloud-synced.
- Bumped Android version to 1.8.5 (versionCode 33).
- Android Gradle build, unit tests, APK installation, and physical-device QA remain pending.

## Additional source-level QA pass (2026-12-18, follow-up)
- Recompiled `CuttingRules.kt` and `GlassCalculation.kt` with the available Kotlin compiler: PASS.
- Ran an executable smoke test covering case-insensitive profile-specific rule selection, status rows for configured/unconfigured profiles, width/height deductions, window/panel quantity multiplication, and 64-bit total-length arithmetic: PASS.
- The existing JUnit source includes regression coverage for profile separation and unconfigured-profile status rows; JUnit itself was not run because the Android Gradle/JUnit runtime is unavailable.
- No Android APK is claimed. Full Compose compilation, Android unit tests, installation, and physical-device QA remain pending.
## v1.8.7 — Profile image visibility improvement

- Profile cards now show a clear image placeholder when a profile has no saved photo or when its saved image cannot be decoded. This makes missing profile imagery visible instead of silently leaving the card blank.
- Existing image selection, preview, replacement, removal, and persisted image URI behavior remain in place.
- Android version updated to 1.8.7 (versionCode 35).
- Pure Kotlin calculation sources compile in the current validation environment. Full Android Gradle build, Android unit-test execution, APK installation, and physical-device QA remain outstanding because Android Gradle/SDK tooling is unavailable.


## v1.8.8 — Starter cutting templates for every profile
- Added persistent, profile-code-specific basic cutting-template records for every profile in the loaded catalogue; existing template records are preserved and new catalogue profiles receive a starter record automatically.
- The cutting screen shows saved-template coverage and identifies the selected profile's template.
- Starter templates intentionally contain no fabricated part names or deduction values. Users must add workshop-verified cutting rules before calculating cuts.
- This is the basic per-profile template foundation; full template editing/assignment workflows and final Android device QA remain to be completed.


## v1.8.9 — Editable per-profile template names and model coverage

- Added an editable, locally saved template title for the currently selected profile.
- Template title edits update only the matching profile-code record; other profile templates remain unchanged.
- Added a pure Kotlin template model helper that creates one empty starter template per unique catalogue profile and attaches only matching saved rules.
- Added regression coverage for unique profile templates, empty unconfigured templates, and profile-specific rule assignment.
- No deduction values or part names are fabricated.
- Android Gradle build, JUnit execution, APK creation, installation, and physical-device QA remain pending until Android build tooling is available.


## v1.8.9 packaging consistency pass
- Aligned Android Gradle metadata with the included v1.8.9 source: `versionName = 1.8.9`, `versionCode = 37`.
- Updated this README's current release and status description to match the source archive.
- This metadata-only consistency pass does not imply a successful Android build or a tested APK.


## v1.8.11 — Source QA and release metadata consistency
- Aligned the Android app metadata with this source archive: `versionName = 1.8.11`, `versionCode = 38`.
- Rechecked the 334-row Sliding profile index CSV; all 334 rows are present with profile-code, catalogue-page, and verification-status fields.
- Recompiled the standalone cutting and glass calculation sources with `kotlinc`.
- Ran a focused executable smoke test for width/height deductions, panel and window quantity multiplication, profile-specific template assignment, glass-size calculation, and invalid input rejection.
- This is still source code, not an APK. Full Android/Compose build, Android JUnit execution, installation, and physical-device QA remain outstanding.

## Automated Android APK build

This source package includes a GitHub Actions workflow at `.github/workflows/android-apk.yml`.

1. Upload/extract this project into a GitHub repository.
2. Open the repository's **Actions** tab.
3. Select **Build RS ALUMINIUM PRO APK** and choose **Run workflow** (or push to `main`/`master`).
4. Wait for the workflow to finish. It runs the unit tests, builds the debug APK, and publishes `RS-ALUMINIUM-PRO-debug-apk` as a downloadable workflow artifact.

The APK output inside the build runner is `app/build/outputs/apk/debug/app-debug.apk`.
This workflow is a build route; an APK is not included in this source ZIP until the workflow has successfully run.
