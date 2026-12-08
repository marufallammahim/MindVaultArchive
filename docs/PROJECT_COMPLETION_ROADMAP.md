# MindVaultArchive — Project Completion Roadmap

Repository: `marufallammahim/MindVaultArchive`  
Target branch: `feature/ultimate-all-in-one-mindvault`  
Last reviewed: 2026-11-24  
Baseline validation commit: `a89a4a18074a72ceb6a0d0404a8b370af3e69955`  
Latest source SHA reviewed: `42761c63f827b275c5cce918f54775c2e692f0b3`

This roadmap is evidence-based. A feature is not complete merely because a screen or button exists. Completion requires a working UI-to-provider/service-to-storage flow, user-visible loading/empty/error states, and focused tests.

## CI baseline

All three required workflows completed successfully on baseline commit `a89a4a18074a72ceb6a0d0404a8b370af3e69955`:

| Workflow | Result | Evidence |
|---|---|---|
| Feature Branch - Code Check | PASS | Run 43398969671; `flutter analyze` logged `No issues found!` |
| Feature Branch - Regression Tests | PASS | Run 43398969696; `51: All tests passed!` |
| Feature Branch - Android APK Artifact | PASS | Run 43398969673; artifact `MindVaultArchive-debug-136`, 100,738,323 bytes, not expired |

Artifact metadata step passed. APK archive is available from the run's Artifacts section. CI success is not equivalent to physical-device QA.

## Log findings requiring follow-up

| Finding | Evidence | Plan |
|---|---|---|
| Drift warns about multiple `AppDatabase` instances during tests | Regression job 131796761097; repeated Drift warning | Trace all test constructors and executor sharing. The backup test intentionally creates source and target databases; confirm distinct executors and close lifecycle before changing. Do not silence the warning without proof. |
| GitHub Actions Node 20 deprecation | Code Check, Regression, APK job logs | Review action compatibility and migrate supported actions versions in a dedicated workflow change. |
| `actions/setup-java@v4` deprecation | APK job log | Verify v5 compatibility and update in same workflow maintenance milestone. |
| Node `punycode` and `url.parse()` deprecation | APK job log | Identify which action/tool emits it; upgrade only the responsible dependency/action. |
| `cp -n` portability warnings | APK build log | Inspect `tool/regenerate_platforms.sh`; replace with portable, behavior-preserving logic and test reruns. |
| Kotlin Gradle Plugin warning for `file_picker` and `share_plus` | APK build log | Inspect resolved plugin versions and Android Gradle configuration; do not perform broad dependency upgrades without compatibility review. |

## Milestones

### 0. Build and runtime stability — IN PROGRESS
- [x] Correct Editor `prefer_const_constructors` lint.
- [x] Flutter formatting workflow passed on baseline SHA.
- [x] `flutter analyze` passed on baseline SHA.
- [x] Unit/widget regression suite passed (51 tests) on baseline SHA.
- [x] Android debug APK build and artifact upload passed on baseline SHA.
- [ ] Investigate Drift multiple-database warnings and verify executor isolation.
- [x] Upgrade workflow references: checkout v4→v5, setup-java v4→v6, upload-artifact v4→v6 (new versions still require validation on latest SHA).
- [x] Replace non-portable cp -n scaffold copying with copy_missing_tree using find -print0 and guarded cp -pP; Linux runner validation is still required.
- [ ] Review Kotlin/Gradle plugin warnings and apply safe compatibility updates.
- [ ] Repeat all required CI workflows on the final updated branch SHA.

### 1. Shared Neo-Brutalist UI across every route — PARTIAL
Reference direction: warm cream/dotted canvas; palette yellow `#F7CB46`, cream `#FCEFE8`, cyan `#C0F7FE`, green `#99E885`, pale pink `#E9E0E8`; strong high-contrast outlines; hard offset shadows; bold typography; visible focus/pressed/disabled states.
- [ ] Inventory every GoRouter route and screen widget.
- [ ] Audit hard-coded colors, borders, shadows, padding, typography and icon surfaces per screen.
- [ ] Apply shared design tokens and reusable Neo-Brutalist components without changing behavior.
- [ ] Verify Light, Dark and AMOLED contrast and text scaling.
- [ ] Capture emulator screenshots at phone sizes and compare against supplied references; document unavoidable differences.

### 2. Notes, editor and recovery — PARTIAL / VERIFY
- [ ] Trace create/edit/autosave/debounce/retry/save-before-exit end-to-end.
- [ ] Verify title/body typing, cursor/selection, Markdown toolbar and preview.
- [ ] Verify attachments, drawing, linked tasks, color, revisions and restore.
- [ ] Test navigation away/back, app lifecycle interruption and draft recovery.
- [ ] Ensure all editor actions have error/loading feedback and persistence tests.

### 3. Search, tags, categories and organization — PARTIAL / VERIFY
- [ ] Verify FTS5 note/task search, category/tag filtering and empty/error states.
- [ ] Verify create/rename/delete/assign/unassign flows and referential cleanup.
- [ ] Record unsupported semantic search, nested notebooks, smart folders and graph features honestly.

### 4. Tasks and productivity — PARTIAL
- [ ] Verify task CRUD, due date, priority, completion and linked-note persistence.
- [ ] Add validation and tests for edge dates, invalid links and deleted notes.
- [ ] Reminders, recurrence, calendar, habits and project boards remain NOT IMPLEMENTED until local scheduling/storage and platform permission flows are designed and tested.

### 5. Templates, drawing and attachments — PARTIAL / VERIFY
- [ ] Verify built-in/custom template create/use/delete persistence.
- [ ] Verify drawing save-to-note, attachment metadata, file lifecycle and restore.
- [ ] Verify missing/corrupt attachment errors and backup integrity.
- [ ] Document unsupported template variables/import-export and audio/video capture/preview where applicable.

### 6. Backup, restore and revision history — IMPLEMENTED LOCALLY / VERIFY EDGE CASES
- [ ] Verify JSON archive versions, ZIP attachment bytes, SHA-256, safe paths and collision behavior.
- [ ] Test malformed archive, missing file, duplicate ID, interrupted restore and rollback.
- [ ] Verify revision limit, restore semantics and history cleanup.

### 7. App lock, settings and privacy — PARTIAL
- [ ] Verify PIN creation, salted hash, secure storage, retry lockout and lifecycle gate.
- [ ] Ensure UI clearly states this is an app access gate, not database/file encryption.
- [ ] Biometric unlock, PIN recovery and encrypted local database remain NOT IMPLEMENTED until designed and tested.
- [ ] Verify theme mode, AMOLED, accent, categories/tags, archive tools and settings navigation.

### 8. Insights, timeline and remaining routes — VERIFY
- [ ] Inventory all remaining routes including capture, tags, search, history, transfer, insights, timeline, developer notebook, drawing and about.
- [ ] Trace each visible control to a real callback and persisted/local result.
- [ ] Remove dead controls or clearly label unavailable functionality.
- [ ] Add route/widget interaction tests.

### 9. External integrations — BLOCKED / NOT IMPLEMENTED
- AI, cloud sync, collaboration, WebDAV/Nextcloud and multi-device conflict resolution require real providers, authentication, privacy controls and user configuration. Do not fake these features or transmit note contents without explicit consent.
- OCR/PDF indexing and biometric unlock require suitable platform/provider capability and dedicated tests.
- Ask the user when credentials, backend decisions, privacy policy or destructive migrations are required.

## Definition of done

- Every routed screen is inventoried and visually reviewed.
- Every advertised local feature has a complete tested action → provider → service/repository → persistence flow.
- No dead buttons or misleading placeholders remain.
- `dart format`, `flutter analyze`, all unit/widget tests and Android APK build pass on the same latest branch SHA.
- APK artifact and build metadata are verified.
- Actionable warnings are resolved or explicitly justified with evidence.
- Remaining external/backend/device QA blockers are disclosed; no unsupported 100% claim.


## Workflow action maintenance — 2026-11-13
- Updated all six workflow files to use `actions/checkout@v5`, `actions/setup-java@v6`, and `actions/upload-artifact@v6` where applicable.
- Official action documentation/release notes identify setup-java v1-v4 as deprecated and v6 as current; upload-artifact v6 uses Node 24. See the upstream action documentation and releases.
- The commits generated several intermediate workflow runs which were cancelled by the branch concurrency policy. The most recent observed run was for SHA `468f56dadec6ed49f90ffa5ad2d9c8ce937ece12`, not the latest branch SHA `25cc51d38b4e04b4d5a6783fd39af033b1a87531`. Therefore the action upgrades are NOT yet verified. A fresh complete validation on the exact latest SHA is required.
- CI baseline success on `a89a4a18074a72ceb6a0d0404a8b370af3e69955` remains valid only for that SHA; it does not validate subsequent workflow edits.


## Home display and theme contrast remediation — 2026-11-13

Implementation commit before documentation: `ad3f0265bd63bbb7d27d3a691e8b54d66bad3970`.

- [x] Make the Home `Recent Notes` heading use the active semantic text color.
- [x] Choose readable black/white note-card foregrounds from the actual card color luminance; remove reduced-opacity metadata/body text.
- [x] Use a distinct dark-mode note-card palette and high-contrast outline while retaining the reference palette in light mode.
- [x] Make the bottom dock surface, border and inactive labels follow the active theme; keep the Stats action routed directly to `/insights` using `go`.
- [x] Make the Flutter build-error fallback use the active theme and provide a Return to Home action. The fallback already logs the underlying exception and stack; the precise production exception still needs device logs to identify its originating widget.
- [x] Add semantic ColorScheme container/on-container pairs and consistent IconButton, TextButton, ElevatedButton, text-selection and input foreground styles.
- [x] Add contrast assertions and widget tests for Home rendering in both themes and Stats navigation to Archive Insights.
- [ ] Validate formatting, analyzer, widget/regression tests and APK build on the latest commit after this documentation update.
- [ ] Obtain device log/stack trace if the Home error fallback still appears; emulator/physical-device QA and phone screenshot comparison remain outstanding.

Research basis: Flutter Material 3 defines paired foreground/background color roles (for example `primary` / `onPrimary`) and recommends at least 4.5:1 contrast for text. Official references: Flutter `ColorScheme` API and Flutter theming cookbook. The chosen brand colors were retained, with theme-specific semantic pairings rather than relying on hard-coded black/white text across every surface.


## Feature acceptance test expansion — 2026-11-13

### Newly confirmed Home regressions (run 43406738374, SHA `9c2305f8866f856c1e2c338bcc6371932172bdd6`)
- Home note cards threw a Flutter assertion because `Material` received both `borderRadius` and `shape`. This was an application runtime defect, not merely a test harness issue.
- The Home bottom dock also overflowed vertically by 2 px in the widget-test viewport (RenderFlex at `home_screen.dart:515`).
- The test failed to find the saved note because the NoteCard build crashed; the Stats navigation assertion was consequently not a valid independent proof of navigation.
- The first test run also timed out while widget resources/streams remained mounted. Tests now explicitly unmount their widget trees and close their in-memory database, and use bounded frame pumps.
- Corrections committed after the failed run: remove the conflicting Material borderRadius while retaining the rounded shape; reduce bottom-dock icon/label/padding footprint; expand Home rendering coverage across 320x640, 360x800 and 412x915 viewports in both light and dark themes.
- These corrections are awaiting CI verification on the latest branch SHA. Do not mark the Home regression closed until the widget test passes.

### Current automated coverage inventory
Existing test files cover database CRUD/relations/revisions, task database operations, editor-provider autosave/reload, Markdown toolbar, search service, JSON and ZIP backup services, app-lock service/gate, startup, theme contrast, Home (new screen-level test), and user profile persistence.

### Screen-level acceptance matrix — pending unless explicitly evidenced by a passing test
| Area | Acceptance checks to add/verify |
|---|---|
| Home | Empty/loading/error/saved-note states; light/dark/AMOLED; 320/360/412 logical-pixel widths; note open; pin/favorite/archive/trash actions; categories/filters; Stats route; no overflow or uncaught exception |
| Editor | New and existing note; title/body typing; cursor/selection; Markdown formatting/preview; autosave debounce; save-before-exit; reload/recovery; attachment validation; share/export; category/color; linked task; revision/drawing routes |
| Tasks | Create/edit/delete; complete/uncomplete; priority; due date; linked note; invalid/empty title; completed filter; narrow screen; persistence after remount |
| Search | Title/body/task/tag/category; case/prefix/wildcard behavior; empty/no-result/error; deleted item exclusion; open selected result |
| Tags/categories | Create/rename/delete; assign/unassign; duplicate/empty names; detach references safely; persistence and filtering |
| Quick Capture | Draft restore after remount; title-only/body-only; empty validation; save and open editor; clear draft only after successful persistence |
| Templates | Built-in template creates note with exact starter content; custom create/edit/delete; malformed preferences; search/filter; persistence after restart |
| Drawing/attachments | Undo/redo/clear; empty drawing validation; PNG file written; attachment metadata points to file; restore/backup includes bytes; missing file failure |
| Archive transfer | JSON round-trip; version mismatch; malformed JSON; ID collisions; referential integrity; ZIP hash/path traversal/duplicate/missing attachment; interrupted restore/rollback |
| Revision history | Snapshot creation; order/limit; restore old content; deleted note/missing revision; route back to correct editor |
| Trash | Soft delete; restore; permanent-delete confirmation; attachments/revisions cleanup; deleted notes excluded elsewhere |
| Insights/timeline | Empty and populated archive; task counts; duplicate title/wikilink detection; date boundary; note navigation |
| Settings/profile | Theme mode, AMOLED, accent, display name/avatar, category management, archive tools route, settings persistence |
| Protector | Enable/change/disable PIN; invalid PIN; retry lockout; secure-store unavailable; app background/resume; disclose it is not data encryption |
| Developer notebook/About/Splash | All actions and links; empty/error states; startup route and first-run setup; no inert controls |
| Responsive/accessibility | 320/360/412/768 widths; large text scaling; keyboard insets; touch target/semantics; light/dark/AMOLED; contrast and overflow checks |

### Validation policy
- Run focused tests for each changed feature, then the complete `flutter test --reporter expanded` suite.
- Run `dart format --output=none --set-exit-if-changed .`, `flutter analyze`, and the Android APK build against the exact same SHA.
- Add route-level widget tests and UI interaction/persistence tests; service/database tests alone are not evidence that visible buttons work.
- Inspect logs for uncaught widget exceptions, RenderFlex overflow, asynchronous errors, database warnings and plugin channel failures. Never suppress a warning or loosen an assertion to obtain a green run.
- Keep emulator/physical-device acceptance as a separate required check. CI APK build success alone does not prove runtime behavior on a phone.
- Any feature requiring a real backend, provider, permission or platform capability must be marked blocked/not implemented until that dependency exists; do not replace it with fake success.


## Latest implementation and CI review — 2026-11-14

### Reviewed branch and commits

- Repository: `marufallammahim/MindVaultArchive`
- Branch: `feature/ultimate-all-in-one-mindvault`
- Source head before this workflow/roadmap synchronization: `1aaecefbf45ab9d9348ad804dc57c00b58050c03`
- Pre-format test-fix source: `882c5d19e4b3cbee8ee58f21a554fb36f04f2d7a`
- The Code Check workflow run `43570404964` completed successfully on `882c5d19`; `flutter analyze` reported `No issues found!`. Its format step changed `test/feature_ui_workflow_test.dart` and generated `lib/core/database/database.g.dart`, then committed those formatting changes as `1aaecefb`. Because the run created a new commit, it does not count as validation of `1aaecefb`.

### Required workflow state

| Workflow | Run | SHA | Result at review | Interpretation |
|---|---:|---|---|---|
| Feature Branch - Code Check | 43570404964 | 882c5d19 | PASS | Analyzer clean; formatter created a new commit, so rerun on the new head is required |
| Feature Branch - Regression Tests | 43570405016 | 882c5d19 | IN PROGRESS | No pass/fail conclusion available at review; cannot count as success |
| Feature Branch - Android APK Artifact | 43570405019 | 882c5d19 | IN PROGRESS | No artifact available for this run at review |
| Previous Regression Tests | 43425554560 | d6349918 | CANCELLED | Four widget tests reached the 10-minute test timeout; later `!inTest` errors were cascade failures |
| Previous Android APK Artifact | 43425554635 | d6349918 | PASS | Artifact `MindVaultArchive-debug-184`, 100,739,691 bytes; expires 2026-12-13. This is not the latest branch SHA |

### Regression-test investigation

Run `43425554560` logged:
- Quick Capture local-save widget test: `TimeoutException after 0:10:00`.
- Tasks create/update widget test: `TimeoutException after 0:10:00`.
- Home responsive render widget test: `TimeoutException after 0:10:00`.
- Drawing missing-note widget test: `TimeoutException after 0:10:00`.
- Tags persistence test wrote one tag to the database, but asserted the stream-rendered label before pumping the updated widget frame.
- The suite was cancelled at the 45-minute job limit. The follow-on `!inTest` assertions are consistent with a timed-out widget test leaving the binding active; they are not independent product failures.

Changes made on the feature branch before the formatter commit:
- Widget polling now pumps frames before awaiting conditions.
- Database and SharedPreferences reads in the affected widget tests use `tester.runAsync` so real asynchronous executor/plugin work can complete outside the fake-async zone.
- Home's initial database fixture and Drawing's persistence/error assertions were made explicitly bounded.
- Tags now pumps the stream frame after the database write before asserting the rendered tag.

These changes are diagnostic/remedial test-harness changes only. They are NOT accepted as fixes until the regression workflow passes on one exact latest SHA.

### Workflow reproducibility correction

The required workflows previously ran `dart fix --apply --code=migrate_design_widgets` in their working trees, while only Code Check could commit the resulting modifications. This meant Regression Tests and APK could validate a modified workspace rather than the exact checked-out commit. The Code Check workflow also auto-formatted and pushed a commit, which prevented the other workflows from automatically validating that new head.

The workflow files are being changed to:
- Make all required checks read-only (`contents: read`).
- Remove the already-applied design migration from CI.
- Verify generated Drift/Riverpod sources with `git diff --exit-code -- lib`.
- Check formatting with `dart format --output=none --set-exit-if-changed lib test`.
- Keep analysis, regression tests and APK build in their dedicated workflows.

A new push after this change must produce all three required runs on the same SHA. No workflow result from a different SHA may be combined into a final pass.

### Warning status

- Drift multiple-`AppDatabase` warning: tests create separate `NativeDatabase.memory()` executors and close their instances in test teardown. Drift's current warning implementation increments a counter by database runtime type rather than comparing executor identity; therefore the warning alone does not prove executor sharing. Do not suppress it globally. Confirm all test teardown and executor lifecycles before deciding whether a narrowly scoped test-only setting is justified. Upstream implementation: https://github.com/simolus3/drift/blob/develop/drift/lib/src/runtime/api/db_base.dart
- Riverpod generator warning on `test/feature_ui_workflow_test.dart`: still needs investigation.
- Shell portability: `tool/regenerate_platforms.sh` still uses `cp -Rn`; replace only after validating a portable no-overwrite equivalent.
- Kotlin/Gradle plugin warnings: inspect resolved `file_picker` and `share_plus` versions and AGP/Kotlin compatibility before any upgrade.
- GitHub action references already use checkout v5, setup-java v6 and upload-artifact v6; confirm the next clean logs for any remaining Node runtime deprecation warnings.

### Screen and feature acceptance state

The detailed 19-route inventory and source-level visual gaps are recorded in `docs/UI_FUNCTIONALITY_AUDIT.md` (2026-11-14 reference review). All screens remain subject to visual QA; no pixel-identical claim is made. Local features remain partial until each action → provider/controller → service/repository → persistence path has success, error, edge-case and remount tests. External provider/platform features remain blocked as specified above.


## CI follow-up — generated Drift binding and shell portability (2026-11-14)

Latest source head at investigation: `417d4a6d3a419e5e46120f6bd3198da861338b11`.

- Code Check run `43570818043` and Regression Tests run `43570818059` failed before formatting/analyzer/tests because `dart run build_runner build --delete-conflicting-outputs` regenerated only `lib/core/database/database.g.dart`. The GitHub job log's sole diff header was `diff --git a/lib/core/database/database.g.dart b/lib/core/database/database.g.dart`; the generated binding was stale relative to locked `drift_dev 2.21.2`. This is generated output, not a manually edited repository file.
- Android APK run `43570818099` failed at the same generated-source check before Gradle build or artifact upload. No APK was produced for SHA `417d4a6`.
- The Code Check workflow is being changed to format and commit only this one generated Drift binding on branch pushes, while rejecting any other generated-source mutation. Regression and APK workflows remain read-only and require the generated binding to be committed before they proceed. After the generated-file commit, create a new feature-branch commit to trigger all three checks on the new exact head; do not combine statuses from earlier SHAs.
- The APK log confirmed two portability warnings from `cp -Rn`: GNU `cp` warns that `-n` behavior is non-portable. `tool/regenerate_platforms.sh` is being changed to copy each missing scaffold file with an explicit existence check and portable `cp -pP`, preserving existing app files.
- The same build log emitted `riverpod_generator`'s analyzer compatibility warning: analyzer `6.4.1` language version `3.4.0` versus Dart SDK language version `3.14.0`; locked `riverpod_generator` is `2.3.10`. Do not add analyzer `14.7.0` alone without checking generator/linter constraints. A coordinated dev-toolchain update needs its own compatibility review.
- The APK job did not reach Gradle, so file_picker/share_plus Kotlin/Gradle warnings are not yet re-evaluated on this source head.


## Flutter 3.50 generated configuration follow-up — 2026-11-14

The failed Code Check log for run `43571130076` showed that `flutter pub get` explicitly printed `Upgrading analysis_options.yaml to exclude build and platform directories.` The resulting tracked-file change was therefore an expected Flutter SDK tooling migration, not an unexpected app-source edit. The generated-source diff also showed only `lib/core/database/database.g.dart`.

The Code Check workflow is now scoped to allow and commit exactly:
- `analysis_options.yaml` (Flutter's generated analyzer exclude configuration)
- `lib/core/database/database.g.dart` (Drift binding regenerated from the locked `drift_dev 2.21.2`)

Any other changed file still fails the scope guard. Regression and APK workflows now explicitly require the analyzer config and generated Drift binding to already be committed before running tests/build. The next Code Check run may create a generated-file commit; if it does, re-read the branch head and trigger a fresh three-workflow validation on that exact new SHA.


## Screen dependency and acceptance map — 2026-11-14

This map records the observed presentation-to-data dependencies. A route or provider reference alone is not acceptance evidence; each listed action still needs a passing success/failure/persistence test.

| Screen | Status | UI/controller and navigation | Data/service dependency | Required acceptance evidence |
|---|---|---|---|---|
| Splash | Partial | Splash state and GoRouter navigation to Home | AnimationController; startup route | Cold start, first frame, reduced motion, no stuck splash |
| Home | Partial | Home screen callbacks; routes to Search, Trash, Editor, Tasks, Insights, Settings | `databaseProvider` note/category streams; `userProfileProvider` profile preference | Empty/loading/error/populated; filters; note actions; responsive widths; theme modes |
| Editor | Partial | Title/body controllers; Markdown toolbar/preview; task, drawing, history and trash routes | `databaseProvider` notes, revisions, tasks and attachment metadata; local file services | Autosave/reload/recovery; save-before-exit; formatting; attachment errors; all visible actions |
| Tasks | Partial | Create/edit/delete/complete controls; linked-note navigation | `databaseProvider` tasks and notes | CRUD, priority, due date, invalid title, completed filter, remount persistence |
| Delete confirmation | Partial | Confirm/cancel route from Trash | `databaseProvider` note/trash lifecycle | Confirm deletes only selected note; cancel preserves note; attachment/revision cleanup |
| Drawing | Partial | Signature canvas and save/undo/redo/clear controls | `databaseProvider`; SignatureController; path_provider; PNG file I/O | Empty drawing; save; missing note; file-write failure; backup/restore bytes |
| Quick Capture | Partial | Title/body input and save/open-editor navigation | SharedPreferences draft keys; `databaseProvider` note save | Title-only/body-only; empty validation; draft remount; clear only after successful save |
| Search | Partial | Query field, result selection, task navigation | `ArchiveSearchService`; SQLite FTS5; `databaseProvider` tags/categories | Title/body/task/tag/category; empty/error; deleted exclusion; open correct result |
| Tags | Partial | Create/rename/delete controls | `databaseProvider` tags and note-tag join table | Duplicate/empty names; assign/unassign; filter; delete safely; remount persistence |
| Templates | Partial | Built-in/custom template selection and note creation | Local template preferences; `databaseProvider` note creation | Five built-ins; custom create/edit/delete; malformed preference recovery; exact starter content |
| Archive tools | Partial | Import/export/backup/restore controls | ArchiveTransferService; FullBackupService; FilePicker; SharePlus; filesystem | JSON v1-v5 round-trip; ZIP hashes; collision/path traversal; missing attachment; rollback |
| Revision history | Partial | Revision list and restore action | `databaseProvider` note_revisions and note content | Snapshot order/limit; restore and editor reload; deleted/missing note |
| Trash | Partial | Restore/permanent-delete actions | `databaseProvider` notes, revisions and attachment metadata/files | Soft delete; restore; permanent-delete confirmation; related-file cleanup |
| Settings | Partial | Theme/AMOLED/accent/profile/category/tag/archive/app-lock controls | themeModeProvider; amoledThemeProvider; accentColorProvider; userProfileProvider; `databaseProvider` | Preference persistence; invalid HEX; profile update; category/tag CRUD; navigation |
| App lock settings | Partial | PIN enable/change/disable and gate | AppLockService; FlutterSecureStorage; app lifecycle | Enable/change/disable; invalid PIN; lockout; storage unavailable; resume behavior |
| Insights | Partial | Metrics cards and local report views | `databaseProvider` note/task streams | Empty/populated counts; date boundaries; no duplicate counting |
| Timeline | Partial | Chronology list and note navigation | `databaseProvider` note timestamps | Empty/populated; ordering; date boundaries; open selected note |
| Developer notebook | Partial | Snippet create/open/editor navigation | `databaseProvider` local snippet/note data | Create/edit/delete; empty/error; persistence; open correct editor |
| About | Implemented static | Static information and links | No mutable persistence dependency | Links work; text scaling; contrast; responsive layout |

### External and platform boundaries

- App lock is a local PIN access gate, not database/file encryption; biometric unlock and PIN recovery remain unavailable.
- AI, cloud sync, collaboration, OCR/PDF indexing, calendar, reminders, recurrence and habits remain blocked until real providers, permissions, backend/authentication, privacy controls and product decisions exist.
- No feature may display a success state for an unavailable external operation.

## Latest generated-source milestone — 2026-11-14

- Code Check run `43571321476` completed successfully on source SHA `f18e112075fa4c3083d120a03cff2cf495a19bc2`: Drift/Riverpod generation, generated-file formatting, scope guard, Dart formatting and `flutter analyze` all passed.
- That run committed Flutter 3.50 analyzer configuration and the regenerated Drift binding in commit `218a05a5eb442387b0af182f8b091cd7a045c80e`. This new head is not yet validated by all three required workflows.
- Regression run `43571320690` and APK run `43571320735` on `f18e1120` stopped before tests/build because Flutter's `flutter pub get` updated `analysis_options.yaml` while Code Check was generating the commit. They are not product test or Gradle failures.
- The next push will trigger fresh Code Check, Regression Tests and Android APK Artifact runs on one exact head. Require all three to finish on that same SHA before claiming CI success.

## Toolchain warning assessment

- Flutter CI uses Flutter 3.50.0 / Dart 3.14.0. Locked versions include `file_picker 10.3.10`, `share_plus 10.1.4`, `riverpod_generator 2.3.10`, and `analyzer 6.4.1`.
- The successful older APK log still reports app/plugin Kotlin Gradle Plugin usage from the app module, `file_picker` and `share_plus`. This is a future compatibility warning, not a current build failure. The app module still applies `kotlin-android`.
- Flutter's built-in Kotlin migration requires Flutter 3.47+ for enabling the feature and requires every Android plugin to be compatible. `share_plus 13.3.1` documents built-in Kotlin support when enabled; `file_picker` 12.x moved to a federated Android plugin that reads the `android.builtInKotlin` flag. These newer majors also require Dart API migrations, so do not bump dependencies or AGP/Gradle in isolation. Review and test the coordinated upgrade after the current CI/test baseline is green:
  - Flutter guide: https://docs.flutter.dev/release/breaking-changes/migrate-to-built-in-kotlin/for-app-developers
  - share_plus changelog: https://pub.dev/packages/share_plus/changelog
  - file_picker changelog: https://pub.dev/packages/file_picker/changelog
  - file_picker built-in Kotlin behavior in 12.x: https://github.com/vicajilau/flutter_file_picker/issues/2200
- Riverpod generator still warns that analyzer 6.4.1 supports language version 3.4.0 while CI Dart SDK is 3.14.0. Do not add analyzer 14.7.0 alone until Riverpod generator/linter constraints are reviewed and a coordinated dev-toolchain update is tested.
- The shell scaffold-copy helper now uses explicit no-overwrite checks and `cp -pP` instead of `cp -Rn`. A local shell simulation verified that existing app files are preserved, missing files copied and symlinks retained. The next APK workflow must confirm the actual scaffold path is warning-free.
- No Node 20 deprecation message was found in the inspected logs. Checkout v5, setup-java v6 and upload-artifact v6 are in use; recheck future logs for transitive action warnings.


## CI workspace parity correction — 2026-11-14

Latest reviewed source head: `07ceaea7c7092e8617fbebffdd83eb706246de41`.

- Code Check run `43571583958` passed on `07ceaea7`, but it did not create a new commit.
- Regression run `43571583951` stopped before tests because `build_runner` output for `lib/core/database/database.g.dart` was not formatted before the generated-file diff check. Code Check already normalizes this generated binding before checking/committing it.
- APK run `43571583939` stopped before Gradle because `tool/regenerate_platforms.sh` created the missing iOS scaffold before `flutter pub get`; Flutter then upgraded `analysis_options.yaml` to exclude the newly present platform directories. Code Check and Regression had not generated the same platform scaffold, so their working trees were not equivalent.
- Corrective workflow change: all three workflows now run `bash tool/regenerate_platforms.sh` before `flutter pub get`; Regression and APK also run `dart format lib/core/database/database.g.dart` before comparing generated output. This makes platform files, Flutter's analyzer config migration and generated Drift formatting consistent across the three jobs.
- The tests have still not run on a fully synchronized SHA after the widget-test harness changes. The next three runs must complete on one exact head; no skipped test step counts as success.


## Current branch review — 2026-11-14

### Exact source and CI state

Latest branch head reviewed: 604b1d98fc2e32d2c1485c882ce9fa1745847ebc.

| Workflow | Run / SHA | Result | Interpretation |
|---|---|---|---|
| Format Dart Sources | 43574945773 / parent c3630a3b1c23bd43c9e4319061415ffb4d0472e4 | PASS | Formatter committed two required Dart formatting changes as latest SHA 604b1d98fc2e32d2c1485c882ce9fa1745847ebc. |
| Feature Branch - Code Check | 43574945899 / c3630a3b1c23bd43c9e4319061415ffb4d0472e4 | FAIL at format step | Build generation passed; format check found editor_screen.dart and markdown_toolbar.dart unformatted. Analyzer was skipped. |
| Feature Branch - Android APK Artifact | 43574945830 / c3630a3b1c23bd43c9e4319061415ffb4d0472e4 | FAIL at format step | Native scaffolding, dependencies and generation passed; APK build and upload were skipped. |
| Feature Branch - Regression Tests | Latest SHA | NOT RUN | Deliberately gated until all routed UI work is complete. |

The latest formatter commit was created by the workflow bot and did not trigger downstream Code Check/APK workflows. Validation on the exact latest SHA is still required. No test pass or APK artifact is claimed for this source state.

### Actionable warning review

- Scaffold copy portability: source now uses guarded copy_missing_tree with find -print0 and cp -pP, preserving existing app files and avoiding cp -n. Awaiting runner execution on the latest SHA.
- GitHub Actions runtimes: workflow references have been migrated to checkout v5, setup-java v6 and upload-artifact v6 where used. Latest-SHA validation and warning-log review remain pending.
- Riverpod generator/analyzer compatibility: build_runner reports analyzer language version 3.4.0 against SDK language version 3.14.0 and recommends analyzer 14.7.0. Do not pin analyzer alone: current Riverpod generator/lint stack is older and may constrain analyzer. Review a compatible Riverpod generator, riverpod_lint, custom_lint and analyzer upgrade as one dependency set after UI completion.
- Drift multiple-database warning: the full-backup test intentionally opens source and target databases with separate NativeDatabase.memory() executors and closes both in tearDown. This is a legitimate two-database restore test, not evidence of a shared executor. Confirm the remaining warning against a fresh regression log before changing lifecycle code.
- Kotlin/Gradle warnings: no broad Gradle/Kotlin upgrade was made. Reassess only from the next successful APK log and resolved plugin versions.

### Routed-screen implementation matrix

Status reflects source review, not screenshot/device QA. A screen remains partial until its visible controls and persistence paths have focused tests.

| Screen / route | Status | Evidence and remaining acceptance |
|---|---|---|
| Splash / | Partial | Branded cream/yellow entry; startup and first-run/device QA remain. |
| Home /home | Partial | Profile, search, filters, note cards and dock; home_screen_test.dart covers phone sizes and light/dark rendering; screenshot and all-action tests remain. |
| Editor /editor/:id | Partial | Autosave, Markdown toolbar, preview, attachment, linked tasks, revisions, color, drawing and Trash; editor/provider/toolbar tests exist; overflow actions and recovery edge cases remain. |
| Tasks /tasks | Partial | Local CRUD, due dates, priority, linked notes, completion and progress/calendar view; DB and feature workflow tests exist; date/time boundary and complete UI interaction tests remain. |
| Delete confirmation /delete/:id | Partial | Confirm/cancel plus two-hand/cable custom painter; route and destructive-flow tests remain. |
| Drawing /drawing/:id | Partial | PNG attachment save and undo/redo/clear controls; drawing screen test exists; corrupt/missing attachment and file cleanup tests remain. |
| Settings /settings | Partial | Theme, AMOLED, accent, profile, category/tag and archive links; theme/profile tests exist; full persistence/accessibility matrix remains. |
| About /about | Implemented static | Static app/privacy/developer details; link and responsive visual QA remain. |
| Trash /trash | Partial | Restore/permanent-delete DB operations; shared hero and branded empty/list states; attachment/revision cleanup tests remain. |
| Templates /templates | Partial | Five built-ins and custom local templates; Neo-Brutalist palette cards/hero; custom preference corruption and create/use/delete widget tests remain. |
| Quick Capture /capture | Partial | Local draft persistence and save/open-editor flow; feature workflow tests exist; process-restart and failure-path tests remain. |
| Tags /tags | Partial | Local create/rename/delete; feature workflow test exists; note assignment/filtering and error tests remain. |
| Revision History /history/:id | Partial | Drift snapshots and restore; DB/editor-provider tests exist; screen navigation and restore error tests remain. |
| Search /search | Partial | FTS5 note/task search with category/tag metadata; search service tests exist; result opening, empty/error/loading widget tests remain. |
| Protector /app-lock | Partial | Salted PIN hash, secure storage, cooldown and app gate; service/gate tests exist; biometric, PIN recovery and encryption are explicitly unavailable. |
| Archive Tools /archive-tools | Partial | Versioned JSON transfer and ZIP backup/restore; service tests exist; full UI import/export and rollback acceptance remains. |
| Insights /insights | Partial | Local note/task aggregates, duplicate title and broken wikilink checks; UI aggregate/date-boundary tests remain. |
| Timeline /timeline | Partial | Local note/task chronology and editor navigation; empty/date ordering widget tests remain. |
| Developer Notebook /developer-notebook | Partial | Snippet create/open using canonical note records; edit/delete and widget tests remain. |

### UI milestone recorded in this review

- [x] Shared FeatureHero is flat yellow with cyan icon tile, black keyline and hard offset shadow.
- [x] Home, Tasks and Splash use the reference palette and preserve existing callbacks/navigation.
- [x] Templates, Protector and Trash received a source-level Neo-Brutalist pass without changing their storage/service contracts.
- [x] Delete confirmation now paints the two-hand/cable motif instead of generic symbols.
- [x] Editor app-bar actions are grouped into an overflow menu; Markdown controls use the shared palette.
- [ ] Compare all 19 routed screens against the supplied images on an Android emulator/phone; no pixel-identical claim until this is done.
- [ ] Add focused tests for every new/changed visible control after UI implementation is complete.
- [ ] Finish remaining screen-by-screen redesign and responsive/text-scale/focus/pressed-state QA.

### Feature-level blockers

AI, cloud sync, collaboration, OCR/PDF extraction, biometric unlock, PIN recovery, encrypted database/files, reminders, recurrence, calendar and habits remain NOT IMPLEMENTED/BLOCKED pending actual provider, platform capability, credentials, privacy design or product decisions. The local foundation must remain usable without those integrations.


## 2026-11-15 secondary-screen UI milestone and validation snapshot

### Implementation commits
- `299477616deb0f77b7afae45ee76e41613b4f76c`: introduced the shared `NeoBrutalistPanel` and applied it to Archive Transfer, Search, Tags, Revision History, Insights, Timeline and Developer Notebook. Empty states were brought into the same hero/panel hierarchy; Search input now uses the shared input radius. Tag deletion errors are presented to the user.
- `add9b448ae32f0bb85c3860d2497245a9ff642b3`: corrected an extra closing delimiter in the Insights metric widget and removed duplicated archive-format guidance from Archive Transfer.
- `722fa155f3c0d6899b8db9c74ed56923d041c179`: formatter-generated commit after `dart format lib test` changed seven Dart files. This is the source head reviewed before this roadmap update.

### CI evidence and exact-SHA rules
- Formatter run `43690087164` succeeded on parent SHA `add9b448ae32f0bb85c3860d2497245a9ff642b3`; it formatted seven files and committed the result as `722fa155f3c0d6899b8db9c74ed56923d041c179`.
- Code Check run `43690087230` and Android APK run `43690087159` were started on `add9b448`, not on the formatter-created head `722fa155`; they do not validate the latest source SHA and must not be combined with results from another SHA.
- No Code Check, Regression Tests, or Android APK Artifact success is recorded for `722fa155` at this snapshot.
- Regression Tests were not dispatched because the routed-screen UI work remains incomplete and the workflow is intentionally manual. No test pass is claimed.
- The older SHA `a91d069faff541ad58709ca443ff41174701be32` did have Code Check run `43575879817` and Android APK run `43575879729` pass, but those results do not validate later UI commits.

### Verified older debug artifact
The APK artifact from run `43575879729` was downloaded and inspected:
- Artifact: `MindVaultArchive-debug-216-a91d069faff541ad58709ca443ff41174701be32`, ID `14106472916`, 100,764,366 bytes, not expired at inspection.
- ZIP contents: `MindVaultArchive-debug.apk`, `SHA256SUMS.txt`, `build-info.txt`.
- Build metadata: branch `feature/ultimate-all-in-one-mindvault`, commit `a91d069faff541ad58709ca443ff41174701be32`, version `1.0.0+1`, `build_type=debug`, `installable=true`.
- APK size: 182,394,365 bytes. APK SHA-256: `632025d7887b5b7c5fef74f47ceecb832e7291e39d63d8cbdc387f4d148cc1b8`.
- Artifact ZIP digest: `690e2babf345eab05c9c9ae8826ec628b8739a4d8427f90522fe2c1dd77d25f1`.
- This artifact belongs to `a91d069f`, not the latest UI code.

### Workflow and warning maintenance
- The formatter workflow is now configured to auto-run only on `main`; feature-branch formatting is enforced by Code Check. This prevents a formatter bot commit from racing and invalidating the Code Check/APK runs on the preceding feature-branch SHA. Manual `workflow_dispatch` remains available.
- On the older passing APK log, `tool/regenerate_platforms.sh` completed without the prior `cp -Rn` portability warning. The guarded copy helper remains in place.
- No Node 20 deprecation warning was found in the inspected current Code Check/APK logs; workflows use checkout v5, setup-java v6 and upload-artifact v6.
- The Riverpod generator warning remains: locked analyzer language version 3.4.0 versus Dart SDK language version 3.14.0. Do not upgrade analyzer alone; coordinate Riverpod generator/lint/analyzer compatibility.
- The APK log still reports Kotlin Gradle Plugin usage by the app module, `file_picker` and `share_plus`. A coordinated built-in-Kotlin migration is deferred until the resolved plugin majors and Dart API changes can be upgraded and validated together.
- Drift multiple-`AppDatabase` warnings were not re-evaluated on this latest UI source because Regression Tests were not run. The existing full-backup test creates separate in-memory executors for source/target and closes both in tearDown; keep this as a pending verification rather than marking the warning resolved.

### Remaining acceptance
- All 19 routed destinations still require final per-screen control/state review; the source-level inventory is not device visual QA.
- Settings, Protector, Trash, Drawing and the primary Home/Editor/Tasks/Splash routes still need a final shared-panel/interaction-state review where applicable.
- No emulator or physical-device screenshot comparison has been captured. Pixel-identical replication is not claimed.
- Regression tests, full local-feature success/failure/persistence acceptance, and Android artifact verification on the same latest commit remain outstanding.


## 2026-11-16 About and Drawing visual pass

### Source changes
- `adfa1b56be9cf7793148c051c4a1c1550f31df21`: redesigned About and Drawing using the shared Neo-Brutalist language.
- `0a087090637d3f54e35ada997aff3c2ec9a72e97`: added the missing FeatureHero test import before validation.
- `7256072b73e342c3c1a239398ae3f7c8dddf22dc`: temporarily enabled the existing formatter on the feature branch so the three changed Dart files could be formatted.
- Formatter run `43831982387` passed and created formatting commit `8c71bc6046a453c452c6a3ed57cca60f4ab72a85`. The formatter trigger is restored to main-only in the following documentation/CI maintenance commit to avoid permanent formatter-bot race conditions.

### UI implementation evidence
- **About**: the supplied app logo now sits in a yellow brand panel with a hard shadow; developer and GitHub details share an outlined information panel; privacy/local-storage messaging uses a cyan panel. The GitHub profile copy action now confirms success with a SnackBar. Static content remains local and no remote service is implied.
- **Drawing**: the signature canvas now sits inside a hard-shadow NeoBrutalistPanel; undo/redo/clear controls use outlined palette buttons. The drawing canvas and exported PNG now consistently use a light surface with dark ink so marks remain visible in both app themes.
- Drawing save behavior is unchanged: active-note validation -> PNG export -> app documents file -> Drift attachment row; a failed database insert removes the newly created file. Full ZIP backup already reads registered attachment files and stops if one is missing.
- Added About visual/interaction-presence coverage and expanded Drawing screen visual assertions. These tests have not been executed because routed UI implementation remains incomplete.

### Exact-SHA CI and artifact evidence
- Baseline source SHA `0371ed562efb60aa0d1065f6aef9c6aa39e069e7`: Code Check run `43690233240` PASS; Android APK Artifact run `43690233332` PASS.
- Artifact `MindVaultArchive-debug-219-0371ed562efb60aa0d1065f6aef9c6aa39e069e7`, ID `14151633313`, was downloaded and inspected. ZIP contains the debug APK, `build-info.txt`, and `SHA256SUMS.txt`. Metadata confirms branch `feature/ultimate-all-in-one-mindvault`, commit `0371ed562efb60aa0d1065f6aef9c6aa39e069e7`, version `1.0.0+1`, debug build, and `installable=true`. APK size is 182,396,341 bytes and SHA-256 is `93d10250e38dc269285b0ca6172be6d69e7c47ea3d827640ae6c5d2c9b37414f`.
- Code Check run `43831530062` on `0a087090637d3f54e35ada997aff3c2ec9a72e97` failed only at the Dart formatting gate; analyzer was skipped. Formatter run `43831982387` formatted the three files and passed on parent `7256072b73e342c3c1a239398ae3f7c8dddf22dc`, producing `8c71bc6046a453c452c6a3ed57cca60f4ab72a85`.
- Code Check/APK runs started on `7256072b73e342c3c1a239398ae3f7c8dddf22dc` do not validate the formatter-created SHA. A fresh Code Check and APK run on the post-roadmap latest SHA is required.
- Regression Tests remain intentionally undispatched until routed UI implementation is complete. No test-suite pass is claimed.

### Warning status
- Latest inspected successful Code Check/APK logs on `0371ed56` showed no Node 20 deprecation, setup-java v4, or `cp -n` portability warning.
- Riverpod generator still warns that locked analyzer 6.4.1 exposes language version 3.4.0 while the Flutter 3.50.0 SDK uses 3.14.0. Analyzer 14.7.0 is suggested, but a coordinated Riverpod generator/lint/analyzer compatibility upgrade is required; analyzer-only override is unsafe.
- Android build still warns that the app module, `file_picker`, and `share_plus` apply the Kotlin Gradle Plugin. Built-in Kotlin migration remains deferred until plugin support and Gradle compatibility are verified together.
- Drift multiple-database lifecycle warnings remain unverified because Regression Tests have not been run on the current UI state.

### Route matrix update
- About /about: **implemented static content; visual QA pending**. Branded panels, developer identity, privacy disclosure and GitHub copy feedback are present. Acceptance: run the new widget test, verify light/dark/text-scale rendering and inspect the copy SnackBar.
- Drawing /drawing/:id: **partial**. Shared panel and palette controls are present; attachment persistence and cleanup remain source-verified. Acceptance: execute the new widget test, test successful PNG/file/row persistence, empty canvas, missing/deleted note, file-write failure, database failure cleanup, and ZIP backup restore.

### Remaining UI work
Settings, Protector, Templates, Trash, Quick Capture, Home, Editor, Tasks, Splash, Delete Confirmation and the remaining secondary routes still need the final shared-style/control-state pass and/or screenshot comparison. All 19 routes still require final responsive/accessibility review. No emulator or physical-device screenshot comparison has been performed; pixel identity is not claimed.


## 2026-11-17 Settings UI milestone and exact-SHA CI snapshot

### Settings implementation
- Source commit `d30f7f35791de9164f8a8666d4f05b15eac6cdd0`: added the shared FeatureHero and NeoBrutalistPanel surfaces to Settings profile, appearance, category management, archive navigation and storage information.
- Accent palette controls now have 42px targets, accessible labels/tooltips, selected semantics and contrast-aware check marks.
- Category list now exposes loading, error and empty states; add/rename/delete still call the existing Drift database methods.
- Test commits `cff8da5057b6bdfc6baf681fa2b7c55f47d4e812` and `653f5699bd3ebee4361d78789c8cc64572670eb0` add `test/settings_screen_test.dart` for narrow-screen layout, panel presence, accent preference persistence and category create/rename/delete persistence. The test is not run until all routed UI implementation is complete.
- No database schema, migration, route or provider contract changed.

### Verified workflow state before this Settings milestone
Exact source SHA: `f2fae00276536124128d2ddfa4a0269507513f06`.
| Workflow | Run | Result | Evidence |
|---|---:|---|---|
| Feature Branch - Code Check | 43832286246 | PASS | All generation, generated-file checks, Dart format and `flutter analyze` steps completed successfully. |
| Feature Branch - Regression Tests | — | NOT RUN | Manual-only workflow; routed UI completion gate remains open. |
| Feature Branch - Android APK Artifact | 43832286259 | PASS | Debug APK build, metadata verification and upload all completed. |

Verified artifact from run 43832286259:
- Artifact: `MindVaultArchive-debug-223-f2fae00276536124128d2ddfa4a0269507513f06`, ID `14208684788`, ZIP size 100,767,273 bytes, not expired at inspection.
- Downloaded ZIP contains `MindVaultArchive-debug.apk`, `build-info.txt`, and `SHA256SUMS.txt`.
- Metadata confirms branch `feature/ultimate-all-in-one-mindvault`, commit `f2fae00276536124128d2ddfa4a0269507513f06`, version `1.0.0+1`, `build_type=debug`, `installable=true`.
- APK size: 182,397,685 bytes. APK SHA-256: `d5e4fa67c311f87634ad4811f1e3ae9b6663c5aa0461fd274d6555d307ecc1ba`.
- This artifact predates the Settings UI source and Settings test commits; it is not an artifact for the current branch head.

### Actionable warning status from the inspected successful logs
- No Node 20 deprecation, setup-java v4, or `cp -n` portability warning appeared in these two logs. Current workflows use checkout v5, setup-java v6 and upload-artifact v6.
- Riverpod generator still reports locked analyzer 6.4.1 language version 3.4.0 against the Dart 3.14 SDK and recommends analyzer 14.7.0. Do not upgrade analyzer alone; coordinate Riverpod generator/lint/analyzer compatibility.
- Android build still warns that the app module, `file_picker` and `share_plus` apply Kotlin Gradle Plugin. A coordinated built-in Kotlin migration remains pending plugin-major/Dart API compatibility review.
- Drift multiple-database warnings remain unverified on the current source because Regression Tests have not been dispatched. The full-backup test's separate source/target in-memory executors and tearDown must be confirmed by a future regression log.

### Current source and next validation
- Settings implementation and its focused test are committed through source SHA `653f5699bd3ebee4361d78789c8cc64572670eb0`.
- The documentation commits that follow this entry will change the branch head; Code Check and Android APK must be checked again against the final resulting SHA.
- Regression Tests remain intentionally unrun until all routed UI work is complete. A skipped/manual workflow is not a pass.
- Settings remains **partial** until the new test is executed, every visible control has success/failure/persistence coverage, and light/dark/text-scale/device visual QA is complete.


## 2026-11-17 Settings implementation, formatting correction and validation follow-up

### Source milestone
- `d30f7f35791de9164f8a8666d4f05b15eac6cdd0`: Settings FeatureHero/NeoBrutalistPanel redesign, accessible palette swatches, category loading/error/empty states, and preserved profile/theme/category actions.
- `cff8da5057b6bdfc6baf681fa2b7c55f47d4e812` plus `653f5699bd3ebee4361d78789c8cc64572670eb0`: added the Settings widget test for 320×640 rendering, panel presence, accent preference persistence, and category create/rename/delete persistence.
- Formatter run `44041214704` formatted the two changed Dart files and committed them as `ce7bd6a8eb60d4b8fd98354b4a54eb2a794e97a6`.
- The temporary feature formatter trigger was restored to main-only in commit `3ae6198d9871702b179aca02e4e543345ff491f2`. The formatter remains pinned to Flutter 3.50.0.

### CI failure and correction
- Code Check run `44040904050` on `118469b5eaf7646794be10aa0f8e6711b1380875` failed only at `dart format --output=none --set-exit-if-changed lib test`; `settings_screen.dart` and `settings_screen_test.dart` were the two files changed by the formatter. Analyzer was skipped.
- Android APK run `44040904104` on the same SHA failed at its generated-source/formatting gate; APK packaging and upload were skipped.
- Formatter run `44041214704` passed on `49fb569e2703a6b2dc3479a10cbda9822ef9235c` and produced the formatted commit `ce7bd6a8eb60d4b8fd98354b4a54eb2a794e97a6`.
- The workflow restoration commit and this roadmap/audit update produce a newer head; fresh Code Check and APK runs must be checked against the final resulting SHA before recording success.
- Regression Tests were not dispatched because the routed UI implementation gate is still open. The new Settings test is added but not executed.

### Current warning status
- Previous successful Code Check/APK logs on `f2fae00276536124128d2ddfa4a0269507513f06` show no Node 20 deprecation, setup-java v4, or `cp -n` portability warning. Checkout v5, setup-java v6 and upload-artifact v6 are in use.
- Riverpod generator/analyzer compatibility warning remains (locked analyzer 6.4.1, language version 3.4.0 vs SDK 3.14.0); coordinated dependency upgrade required.
- Kotlin Gradle Plugin warnings remain for app module, `file_picker`, and `share_plus`; coordinated built-in Kotlin migration remains pending.
- Drift multiple-database warnings remain unverified until Regression Tests are run after UI completion.

### UI and reference review
- Re-opened `Mind Vault UI.zip`; verified the six files and the Home, Editor, Tasks and Delete Confirmation references. No emulator/physical-device screenshot comparison is available, so no pixel-identity claim is made.
- Settings remains **partial**: source redesign and focused test source exist, but test execution, complete interaction/failure acceptance, and light/dark/text-scale/device visual QA remain.
- All other route statuses remain as recorded in the routed-screen matrix; UI implementation is not complete.


## 2026-11-18 App-lock gate visual/accessibility milestone

### Source and test changes
- `58141f375dc0bddb4e8d218ba89ec4f5114cabc7`: aligned the global `AppLockGate` unlock and secure-storage failure screens with the shared `FeatureHero` and `NeoBrutalistPanel` components. Both states are scroll-safe on short screens and retain the existing fail-closed behavior.
- The PIN field now accepts digits only and limits input to six characters before verification; busy state disables the field and unlock action.
- `cc5c7127c8cad87d9ce2137b769b75a9435ad7fb`: added widget assertions for the shared panels, six-digit filtering, and secure-storage retry. The retry test confirms that access stays blocked on a storage error and only reveals the child after secure storage becomes readable.
- No database schema, migration, PIN hashing, lockout policy, or route behavior changed.

### User-action trace and acceptance
- Unlock action -> PIN TextField formatter -> `AppLockGate._unlock` -> `AppLockService.verifyPin` -> secure value store -> success unlocks child; wrong PIN retains the gate and shows the existing error/lockout state.
- Secure-storage failure -> fail-closed gate -> Retry -> `AppLockGate._load` -> secure value store -> child is revealed only after a successful settings read.
- Focused coverage: `test/app_lock_gate_test.dart` now checks valid PIN unlock, filtered six-digit input, wrong PIN, visual component presence, and recovery after a transient secure-storage read failure. Tests have not been executed because the routed-screen UI completion gate remains open.

### Exact-SHA validation snapshot
- Prior baseline SHA `c0d454adb5d281165441061b722466460afd3f51`: Code Check run `44041444711` PASS; `flutter analyze` reported `No issues found!`; Dart format reported 56 files with 0 changes.
- The same baseline SHA: Android APK Artifact run `44041444663` PASS; debug APK built, metadata generated, and artifact `14309094295` uploaded.
- Baseline artifact `MindVaultArchive-debug-232-c0d454adb5d281165441061b722466460afd3f51`, ZIP digest `b5d1b8bb0efa72235b757d2d6773a10378d7ba3fe790ff64e0b8af96af8da6ca`, 100,763,226 bytes. Downloaded ZIP contains the APK, `build-info.txt`, and `SHA256SUMS.txt`. Metadata confirms branch `feature/ultimate-all-in-one-mindvault`, commit `c0d454adb5d281165441061b722466460afd3f51`, version `1.0.0+1`, debug build and `installable=true`. APK size 182,398,909 bytes; APK SHA-256 `81a24d0dc5d5470af245716176349aa3b7fa9ceff158a197430f68b5ed8f2ab3`.
- New source/test SHA `cc5c7127c8cad87d9ce2137b769b75a9435ad7fb`: Code Check run `44262696842` and Android APK run `44262696761` were in progress at the time of this entry. They are not recorded as passes. Regression Tests were not dispatched because UI work remains incomplete.

### Warning status and remaining work
- No Node 20 deprecation, setup-java v4, or `cp -n` warning appeared in the inspected baseline logs. Workflows use checkout v5, setup-java v6 and upload-artifact v6.
- Riverpod generator/analyzer language-version mismatch remains; resolve only with a coordinated compatible generator/lint/analyzer update.
- Android KGP warning remains for the app module, `file_picker` and `share_plus`; built-in Kotlin migration needs a coordinated plugin/Gradle compatibility change.
- Drift database lifecycle warnings remain unverified until the full regression suite runs after UI completion.
- Remaining UI acceptance: finish per-screen control/state and responsive/text-scale/focus review for all 19 routes, capture emulator/physical-device screenshots for reference comparison, and complete remaining local feature success/failure/persistence coverage. No pixel-identical claim is made. External AI, cloud sync, collaboration, OCR, biometrics, PIN recovery, encryption, reminders, recurrence, calendar and habits remain not implemented/blocked pending real providers, platform support, credentials or product/privacy decisions.


## 2026-11-19 app-lock test finder and formatting correction

- The previous Code Check run **44262874153** and APK run **44262874171**, both on SHA `95a09ae7060d4f3bb0cb21a4ea10f0f2cb2fb98e`, failed at the Dart formatting gate. Analyzer and APK packaging were skipped; this was not a source compile/build failure.
- Formatting was required in `lib/features/security/presentation/app_lock_gate.dart` and `test/app_lock_gate_test.dart`. The focused secure-storage retry test also used an incorrect finder (`Could not verify secure app-lock settings`) that did not match the screen's actual `Secure storage unavailable` title. Corrected it in `72f07675fa527a2d1cb4eea2808109e020fcd52b`.
- Temporarily enabled the feature branch on the existing formatter workflow; run **44482062847** completed successfully and generated formatter commit **207ff4aa19b7c1bc109234aea21869848b47bcf6**. Only the long FeatureHero subtitle and two test finder/expect lines were reformatted. Restored automatic formatting to main-only in **a5938f579d8c3cdbe82db25795e74443f112a620** to avoid recurring bot commits/races.
- Code Check **44482169331** and Android APK Artifact **44482169347** were queued for SHA `a5938f579d8c3cdbe82db25795e74443f112a620` at this snapshot. They are not passes until completed. The regression workflow `code-quality.yml` remains manual-only and was not dispatched because the routed-screen UI completion gate is still open.
- The secure-storage failure widget test now waits for the actual screen title and asserts the child remains blocked until retry succeeds. This test has **not been executed**. No regression pass is claimed.
- UI completion remains **PARTIAL**: all 19 routes are inventoried, but per-screen interaction/visual acceptance and emulator/physical-device screenshot comparison remain. The source feature specification continues to identify cloud/AI/OCR/biometric encryption/reminders/recurrence/calendar/habits as not implemented or externally blocked.
- Current actionable warnings: Riverpod generator/analyzer SDK language-version mismatch; Kotlin Gradle Plugin usage by app, `file_picker`, and `share_plus`; Drift database lifecycle warning not re-evaluated because the regression suite has not run.


## 2026-11-20 Trash UI consistency and action-safety milestone

### Source/test commits
- `b8b734e53fd46a9cdbcd47e58ec0cecfd137b46a`: Trash note cards and empty-state content use the reusable `NeoBrutalistPanel`. Restore and permanent-delete failures now show user feedback rather than an uncaught async error.
- `d4dd53cc1576c67709964fd8734a6432cc7877d8` and `0a5e5ab8046ce770b17dc2ff86dc1563677a5f29`: new `test/trash_screen_test.dart` covers empty state, restore persistence, confirmation cancellation, and permanent deletion cleanup of attachments metadata, note-tag links and revisions while detaching linked tasks. Test source has not been executed.
- Formatter run **44697750897** PASS generated `ca0f45ff0a37679795bdede4cd9893d3dced40e3`; automatic formatter was restored to main-only in `b084489a947f0805d4fbd3bf759760a943165040`.

### Verified CI and artifact snapshot
- SHA `d7b84891e00912b3d42a4086a49c86c7f40e28cd`: Code Check **44482220777** PASS; all formatting/analyzer steps successful, `flutter analyze` reported `No issues found!`.
- Same SHA: Android APK Artifact **44482220755** PASS. Artifact **14509431335** downloaded and inspected; contains APK, `build-info.txt`, and `SHA256SUMS.txt`. Metadata branch and commit match, version `1.0.0+1`, debug, installable. APK is 182,398,933 bytes; SHA-256 `40db0a03808698e852364849aaaacbbad2cf247f2789247ef8512539696d9423`.
- Latest code commits after this verified snapshot require fresh exact-SHA Code Check and APK validation. Regression Tests remain manual-only and intentionally undispatched because UI completion is not verified.

### Remaining
- Trash: test execution and visual QA pending. Permanent deletion removes database attachment metadata; filesystem cleanup is outside this screen's current service behavior and must not be implied.
- All 19 routes remain partial for final visual/interaction acceptance; no emulator/physical screenshot comparisons have been captured.
- Riverpod generator/analyzer language-version warning and Kotlin Gradle Plugin warnings for app module, `file_picker`, `share_plus` remain. Drift lifecycle warning is not re-evaluated until regression tests are run. No Node 20 deprecation, setup-java v4, or `cp -n` portability warning was seen in inspected logs.


## 2026-11-21 Trash-test analyzer cleanup and exact-SHA artifact snapshot

- Latest previous source SHA `837c8a862d16602c917041062ea7e6f17cea6114` had Code Check **44866980325** fail at static analysis: `test/trash_screen_test.dart:1:8 unused_import` for `package:drift/drift.dart`. Formatting, dependency resolution, generated-source verification and code generation had succeeded; analyzer found this single warning/error. Removed the unnecessary import in commit **9b8e8a166ba3f76c92c9b5a3712e322b01c244b4** after fetching and verifying the file's current SHA. No test logic was changed.
- On the same pre-fix SHA `837c8a862d16602c917041062ea7e6f17cea6114`, Android APK workflow **44866980372** passed all steps, including debug APK packaging, metadata verification and artifact upload. Artifact **14692756321**, `MindVaultArchive-debug-249-837c8a862d16602c917041062ea7e6f17cea6114`, was downloaded and inspected. ZIP includes APK, `build-info.txt`, and `SHA256SUMS.txt`; metadata matches the branch and commit, version `1.0.0+1`, debug, installable. APK size **182,399,753 bytes**; SHA-256 **8aa4013682490e72c3fedd7073d5b7688079b48569ba42edec9fc976c8961625**. This artifact is for SHA 837c8a86, not the import-fix commit.
- Fresh Code Check **44879767543** and Android APK Artifact **44879767535** started for the import-fix SHA `9b8e8a166ba3f76c92c9b5a3712e322b01c244b4`; both were in progress at the latest inspection, so neither is recorded as pass.
- Regression Tests have no run on the latest SHA. The workflow is manual-only; this runtime does not expose a workflow-dispatch action. It remains intentionally not run until routed UI completion is verified. The Trash widget tests, including restore/persistence, cancel-delete and linked-record cleanup, remain source-only/unexecuted.
- Current blockers/partial status unchanged: 19 routed screens still need individual visual/control-state acceptance and screenshot comparison; physical-device QA is unavailable. Riverpod analyzer compatibility and Android KGP warnings remain; Drift lifecycle warning remains unverified without the regression suite. No external functionality is claimed.


## 2026-11-22 Quick Capture redesign and draft-restoration race guard

### Source milestone
- Temporary formatter feature trigger: `038d7ddae6a103b5e734e98b731f64124f6a5433` (main-only trigger must be restored after formatting validation).
- UI commit: `ee2b1cfa693e58370ba2d994b093ea15d1558da2` — Quick Capture title/body moved into a shared cream Neo-Brutalist writing panel with black input borders and high-contrast text; green status panel communicates local draft state.
- Focused test commit: `7cdf48ed98d544f46b67d0923980c39c676ceafe` — test source checks the shared panel count, 320×640 layout, fields enabled after restoration, empty-save feedback, and no database note inserted.
- Restore guard: inputs and both Save actions remain disabled while SharedPreferences restoration is in flight; `_capture` exits if restoration is not complete. This closes the startup overwrite race where a user could type or save before draft restoration completed.
- Existing save, save-and-open-editor, draft restoration/remount, and generation-queue clearing behavior remains. No database/provider/migration changes.

### User-action/data-flow evidence
- Title/body input -> generation-queued SharedPreferences draft writes -> save -> `databaseProvider` -> `AppDatabase.saveNoteContent` transactional insert -> local archive; success clears the draft and either shows confirmation or navigates to `/editor/:id`.
- Empty capture remains rejected with SnackBar feedback and no insert.
- Existing workflow tests cover successful persistence, editor route transition, and draft restore after remount. The new focused test is not executed yet.

### CI and artifact snapshot at the start of this milestone
- Branch head `a1411f5d6d41e1b856ad19c4356e74525c4c8e63`: Code Check run **44879870769** PASS; all steps including `flutter analyze` succeeded, which reported `No issues found!`.
- Same SHA: Android APK run **44879870704** PASS; debug build, metadata verification and artifact upload succeeded. Artifact **14697640764**, `MindVaultArchive-debug-251-a1411f5d6d41e1b856ad19c4356e74525c4c8e63`, ZIP digest `137a4ee0e3b422af7cb4f541ed36dd4824ceb8790573da2886a7a54281613d33`, size 100,762,993 bytes. Metadata: branch matches, commit matches, version `1.0.0+1`, `build_type=debug`, `installable=true`. Regression workflow was not run (manual-only; UI gate not complete).
- These PASS results apply to the pre-Quick-Capture SHA only. Fresh Code Check/APK results must be inspected after final formatting and formatter-workflow restoration; pending/cancelled runs do not count.

### Warnings
- Code Check logs show Riverpod generator warning: analyzer language version 3.4.0 vs SDK 3.14.0. Coordinated Riverpod generator/annotation/lint/analyzer upgrade required; analyzer-only override is not safe.
- APK logs warn the app module, `file_picker`, and `share_plus` apply Kotlin Gradle Plugin, which future Flutter releases will reject. Coordinated Flutter/plugin/Kotlin migration remains unresolved.
- Package-resolution output reports 64 packages with newer versions incompatible with current constraints; do not broad-upgrade without compatibility review.
- No Node 20 deprecation, setup-java v4, or `cp -n` warning appeared in these logs; workflows use checkout v5, setup-java v6 and upload-artifact v6.
- Drift test database lifecycle warnings are unverified because the Regression Tests workflow has not run.

### UI acceptance
- Quick Capture remains **partial** until focused tests execute, visual checks are completed in light/dark themes with text scaling and keyboard/focus, and screenshots are compared on emulator/device.
- All 19 routes remain under final per-screen control-state/responsive QA. No emulator/physical-device screenshot comparison is available; pixel-identical replication is not claimed.
- External AI/cloud sync/collaboration/OCR/biometrics/encryption/reminders/recurrence/calendar/habits remain blocked or not implemented unless real providers/platform capability and consent are added.


## 2026-11-22 Quick Capture source UI gate closure and regression workflow activation

- Formatter trigger temporarily enabled for the feature branch in commit `038d7ddae6a103b5e734e98b731f64124f6a5433`; formatter run **44997131979** succeeded and committed Dart formatting as `484fc2651ba4f14f6bbaa6b3e1618091e2935483` (two files, formatting-only). Restored formatter to main-only in `d5bef19ea67ef0b20a2a7a772c0a9408e361f3d1`.
- Code Check **44997131953** on pre-format SHA `8c2c7c88254918ea515c8cea7efb978cb367c6dc` failed at Dart formatting; source and test were formatted by run 44997131979. Analyzer was skipped on that SHA. The APK workflow 44997132051 on that SHA was still in progress when superseded; it is not counted as success.
- Latest pre-activation SHA `d5bef19ea67ef0b20a2a7a772c0a9408e361f3d1`: Code Check **44997234454** and APK **44997234363** were queued/in-progress at inspection; not counted as passes.
- Source-level UI review across all 19 route files found no TODO/FIXME, placeholder, inert-null callback or unlabelled disabled-control patterns. Protector biometric, PIN recovery and encryption remain explicitly unavailable. This closes the source UI implementation gate for running the regression suite; screenshot/device QA remains a separately disclosed limitation.
- Activated Regression Tests on feature-branch pushes and pull requests while retaining manual dispatch. This will run the existing full suite `flutter test --concurrency=1 --reporter expanded`; no tests were weakened or removed.
- Current warning status: Riverpod generator analyzer language version 3.4.0 vs Dart SDK 3.14.0; app module, `file_picker`, and `share_plus` Kotlin Gradle Plugin warnings; package resolution reports 64 packages newer but incompatible with current constraints. These upgrades need a coordinated compatibility review. No Node 20 deprecation, setup-java v4, or `cp -n` portability warning appeared in latest logs. Drift lifecycle warning remains to be assessed by the newly activated regression suite.


- Trigger note: the workflow/audit/roadmap bundle commit `ba4d907aa83a4d496e7aa272d624f8aebd75b0c7` was created through Git Data API; no workflow runs were visible immediately. This follow-up contents commit is intended to produce the normal push event and is the validation target. The latest SHA and run IDs will be rechecked before reporting.


## Full-project repair request / latest CI checkpoint — 2026-11-22

User requested a complete source audit, repair, synchronization, feature review and completion. Work remains in progress; no 100% completion claim.

- Latest reviewed source SHA: `73c703d10a071f9fd9cd7f1d530110cc3cde6ab4`.
- Quick Capture reviewed at blob `80e480232729dd4879d21ab0e7caedb0db60d5a8`: restore gate disables editing/saving while SharedPreferences restoration runs; queued draft writes use generation guards; capture saves locally through Drift and clears draft. Widget workflow test file blob `173bd44f8ea639d442f5c7f0f4a078aaf0ea32ed` includes local persistence, editor-route, draft remount and narrow-screen coverage. No source edit made in this checkpoint.
- Router source blob `7340f09bf2e3b78692acc9adbb97433ec0a7f8c8` lists the routed screens; feature specification and UI audit were read at this SHA.
- **Code Check** run 44997343046: PASS on SHA 73c703d1. Formatting passed; `flutter analyze` reports `No issues found!` (log inspected).
- **Android APK Artifact** run 44997343020: PASS on SHA 73c703d1. Debug build, APK metadata verification and upload passed. Artifact ID 14744835632; size 100,770,953 bytes; artifact name `MindVaultArchive-debug-259-73c703d10a071f9fd9cd7f1d530110cc3cde6ab4`; digest `sha256:562f361faecdeb8d35e38ced74c2d75d81f704c85cfaf588222ffc3ed522de08`; expires 2026-12-22. These are exact-SHA results.
- **Regression Tests** run 44997343001 on SHA 73c703d1: still in progress at last check; Flutter setup, dependencies, codegen, generated-file verification and formatting passed; `Run all Flutter tests` remains in progress. No conclusion yet. Logs unavailable while running.
- The commit SHA for this roadmap-only update will require fresh workflow validation; prior results must not be represented as validating the new SHA.
- Remaining work: run/inspect full tests; review and fix failures; feature-by-feature persistence/error/edge tests; inspect warnings; route-level runtime UI acceptance; emulator screenshots and physical-device QA; validate all three workflows against the final same SHA. Known partial/external features remain per FEATURE_SPECIFICATION (e.g. encryption, biometrics, reminders/recurrence/calendar, OCR, cloud sync/collaboration/AI) and must not be misrepresented as implemented.


## Critical theme and native Kotlin requirement — 2026-11-22

User selected exactly four appearance presets, in order: **Light**, **Dark (normal, no high-contrast mode)**, **AMOLED**, **Monochrome OLED**. Remove the separate AMOLED toggle and make preset selection unified and persistent. Monochrome OLED must stay grayscale with OLED-black surfaces; Dark is a conventional dark palette, not pure black. No High Contrast preset/toggle. Critical audit targets: correct brightness-specific typography (the existing shared theme currently uses Typography.material2021().black even when dark), readable primary/secondary text, icon/outline, input, card, dialog, sheet, menu, snackbar, navigation, custom Neo-Brutalist surfaces, selection and disabled states, and all hardcoded color uses across routed screens. Add preset, persistence, brightness/color pairing and representative widget tests. Existing custom accent should not violate monochrome.

User also requests Kotlin alongside Dart as a main-engine technology. Architecture decision: Flutter/Dart stays the UI and shared cross-platform logic; Kotlin should be integrated as a native Android engine/platform layer only for measured, meaningful Android-only capabilities (native APIs, background/platform services, performance-sensitive implementation). Avoid duplicate business logic or arbitrary language mixing. Inspect Android source structure, establish a typed MethodChannel boundary only for justified functionality, test platform integration, and benchmark before claiming performance gains. No unsupported “100%” claim.

These requirements have been added to the recurring implementation task. Current branch head at this checkpoint: `afbd27acd2e317a8356f028c4b6818ae8da25a4f` (roadmap-only checkpoint; source not yet changed for theme work). Theme implementation and tests remain pending; do not report them as complete.


## Automation review — 2026-11-23

### Current branch checkpoint
- Latest source SHA before this documentation checkpoint: `0dbd7e5bbbc27413fb90534d0fb0bcd06483740f` (`style: simplify formatted widget test queries`). Branch remains `feature/ultimate-all-in-one-mindvault`; no new branch or main-branch merge was created by this run.
- Read the current `docs/FEATURE_SPECIFICATION.md`, `docs/UI_FUNCTIONALITY_AUDIT.md`, theme/provider/app/settings source and the relevant tests at this SHA.
- The four appearance presets are implemented in source: Light, Dark, AMOLED, Monochrome OLED. A single selector persists `theme_preset`; legacy mode/AMOLED preferences migrate. Dark uses conventional dark surfaces; AMOLED is OLED-black; Monochrome OLED uses grayscale and ignores the stored accent. `AppTheme._build` uses brightness-appropriate typography.
- Test-source evidence: `test/app_theme_test.dart` checks preset/brightness mapping, semantic contrast, OLED black/card surfaces and grayscale/accent independence; `test/theme_preset_provider_test.dart` checks migration/default/persistence/restoration; `test/settings_screen_test.dart` checks the one selector, all four options, no legacy mode/AMOLED control, monochrome selection persistence and accent-ignore text. **Execution on the current SHA is not verified.**

### CI evidence and limitation
- `fetch_commit_workflow_runs` and combined commit status returned no PR runs/status contexts for current SHA `0dbd7e5...`. The available GitHub connector exposes PR-associated runs but not a list of push-triggered workflow runs; therefore this run could not verify the required Code Check, Regression Tests or Android APK Artifact results for the exact current SHA. Do not treat empty results as PASS.
- Prior verified results remain tied to SHA `73c703d10a071f9fd9cd7f1d530110cc3cde6ab4` only: Code Check run `44997343046` PASS and APK run `44997343020` PASS/artifact `14744835632`; Regression run `44997343001` was still in progress at the recorded snapshot. They do not validate the latest source.
- Investigated Android Build run `44999917064` (job `137138969014`): failed during dependency/code generation before release APK/AAB build or upload. The log identifies checkout commit `b8a594ea514ff44cadb5342986c68b1eac6e22ed` and parser errors in `trash_screen.dart` (including an invalid `catch` token context). The commit SHA was not resolvable through the GitHub connector. The current branch source `lib/features/trash/presentation/trash_screen.dart` blob `ed86a9552335a049f03bc7211d2c081840081bbd` has a proper try/catch around restore, but a fresh exact-SHA run is needed to verify the correction.
- The Regression Tests workflow currently has push, pull-request and manual triggers. Its latest push-run ID/log is not accessible through the current connector; tests remain unverified for the latest SHA.

### Native Kotlin assessment
- Android Gradle applies `kotlin-android`, but repository search did not find a tracked app-owned `MainActivity.kt` or `FlutterActivity` source. `tool/regenerate_platforms.sh` generates native scaffolding in a temporary Flutter project and copies missing files; it is scaffolding, not a Kotlin application engine.
- No Android-only feature with a clear performance/native benefit was selected or integrated. Dart/Flutter remains the UI and local domain/database engine. Do not duplicate business logic in Kotlin or claim speed improvements. Kotlin platform integration remains pending a justified Android capability, boundary, tests and benchmark.

### Warning and acceptance status
- Known actionable warnings: Riverpod generator/analyzer language-version mismatch (3.4.0 vs Dart 3.14.0), app/plugin Kotlin Gradle Plugin warnings (`file_picker`, `share_plus`), and Drift multi-database lifecycle warning not confirmed by the full regression suite. No Node 20, setup-java v4 or `cp -n` warning was found in previously inspected logs; workflow references were upgraded but latest-SHA validation is missing.
- All 19 routes remain partial for runtime control/state, accessibility/text-scale, responsive and screenshot acceptance. No emulator/physical-device screenshots were captured; pixel-identical UI is not claimed.
- External cloud sync, AI, collaboration, OCR, biometrics, encryption, reminders, recurrence, calendar and habits remain not implemented/blocked until real providers/platform capability, consent and product decisions exist.
- This checkpoint is documentation-only and does not close completion criteria. Latest exact-SHA validation and full regression evidence remain outstanding.

## Theme contrast and CI follow-up — 2026-11-24

### Verified source changes
- The four-preset selector remains the single persisted appearance setting: Light, normal Dark, AMOLED and Monochrome OLED. Legacy theme_mode / amoled_theme_enabled values migrate to theme_preset; no separate AMOLED or high-contrast toggle is present.
- Shared typography uses Typography.material2021().black for Light and .white for dark-brightness presets, with semantic foreground colors applied.
- Corrected a light-theme navigation contrast defect: selected navigation icons/labels now use the saved accent only when it meets 4.5:1 contrast against the navigation surface; otherwise they fall back to the semantic foreground. Text cursor and progress-indicator accents use a 3:1 minimum and the same readable fallback.
- Light AppBar surfaces now use the configured ColorScheme.primary with onPrimary foreground, so custom dark/bright accents remain readable. The router's Page Unavailable state now uses the active scaffold background and semantic icon color instead of fixed dark/orange colors.
- test/app_theme_test.dart now asserts contrast for AppBar foreground/title/icons, input hints/labels, dialog title, popup menu, snackbar, bottom sheet, selected/unselected navigation icons/labels, progress indicator and text cursor across all four presets. It also checks dark and bright custom accent cases.
- Existing provider and Settings tests continue to cover legacy preference migration, persisted restore, one selector, four choices and Monochrome OLED accent independence.
- Source changes were committed on this branch; formatting-only commits include db9957cb50113f5c59e8689b96dc25419baf12fa, b8ac8b09d0bec0e45e2eb84c1b627ff2811b1a0d and 42761c63f827b275c5cce918f54775c2e692f0b3. The temporary feature-branch formatter trigger was restored to main-only in 2a92dfe72e91eadbd12965e9dc34236f3795fe9e; it is not left enabled on the feature branch.

### Exact-SHA CI findings
- Code Check run 45116434763, Regression Tests run 45116434616 and Android APK run 45116434676 all checked out SHA 0dbd7e5bbbc27413fb90534d0fb0bcd06483740f and failed at the Dart formatting gate. Their logs show the formatter changed lib/app/theme.dart, lib/features/settings/presentation/settings_screen.dart, test/app_theme_test.dart and test/settings_screen_test.dart; analyzer, Flutter tests and APK packaging were skipped. These are not test/build failures and are not PASS results.
- The latest source formatter commit is 42761c63f827b275c5cce918f54775c2e692f0b3; the branch head immediately before this roadmap update was 2a92dfe72e91eadbd12965e9dc34236f3795fe9e (formatter-trigger restoration only).
- The required Code Check, Regression Tests and Android APK workflows are configured for feature-branch pushes. The available GitHub connector exposes PR-associated workflow runs but not push-triggered run listings; combined commit status also does not expose the Actions check runs. Therefore exact-SHA run IDs, step logs and artifact metadata for the current push cannot be inspected through this connection. No current-head PASS is claimed. Verify all three workflows and their APK artifact in GitHub Actions before release.
- The previous formatting logs also reported a Riverpod generator/analyzer language-version mismatch (analyzer 3.4.0 vs Dart 3.14.0) and Kotlin Gradle Plugin warnings from file_picker / share_plus; the full regression suite has not yet established whether the Drift multiple-database warning is actionable. These warnings remain open pending current-head logs and compatibility review.

### Native Kotlin decision
- Android manifest and Gradle configuration were inspected. No tracked app-owned MainActivity.kt / FlutterActivity source was found; tool/regenerate_platforms.sh creates missing Flutter Android scaffolding in a temporary project.
- No current Android-only feature demonstrates a measurable performance or quality benefit from a Kotlin engine. Flutter/Dart remains the UI, shared domain and local database engine. No duplicate business logic or unbenchmarked MethodChannel was added; Kotlin integration remains deferred until a real Android platform feature is selected and can be tested.

### Remaining acceptance gates
- Run format verification, flutter analyze, the complete serial Flutter regression suite and debug APK build on one identical latest branch SHA; inspect all three job logs and artifact metadata/digest.
- Resolve or justify the Riverpod/analyzer and plugin Gradle warnings; inspect Drift database/executor lifecycle warnings after the full test run.
- Complete route-level runtime/error/empty/persistence and accessibility/text-scale checks. No emulator/physical-device screenshots were captured, so pixel-identical UI is not claimed.
- AI, cloud sync, collaboration, OCR/PDF indexing, biometrics, database encryption, reminders, recurrence, calendar and habits remain partial/not implemented until real provider/platform support and explicit privacy consent exist.
- This checkpoint does not close the definition of done and does not claim 100% completion.


## Latest branch validation review — 2026-11-25

- Branch head resolved from GitHub: `72aaede1ff499fad3c591a7dffdc3bb892573162` (commit: `style: fix Dart 3.14 theme test formatting`). Recent history includes theme assertion compatibility fixes, test color-channel getter updates, and roadmap metadata synchronization.
- Reviewed `docs/FEATURE_SPECIFICATION.md`, `docs/UI_FUNCTIONALITY_AUDIT.md`, this roadmap, current Home/Quick Capture/theme/provider/router/database source, and the corresponding widget/theme tests at this branch head.

### Required workflows on the same SHA

| Workflow | Run | Result | Evidence |
|---|---:|---|---|
| Feature Branch - Code Check | 45345527147 | PASS | Format step: 58 files, 0 changed. `flutter analyze`: `No issues found!` |
| Feature Branch - Regression Tests | 45345527095 | CANCELLED | Format gate passed; test execution started. Logs show Home saved-note assertion failure, Home Stats widget test timeout, and Quick Capture save-and-open test could not find the keyed action. The job was later cancelled by GitHub; it is not a pass. |
| Feature Branch - Android APK Artifact | 45345527158 | PASS | `assembleDebug`, APK verification/metadata and artifact upload all succeeded. |

APK artifact: `MindVaultArchive-debug-292-72aaede1ff499fad3c591a7dffdc3bb892573162`, artifact ID `14896989828`, 100,772,773 bytes, SHA-256 `1808b2bc21ee37eaee668ce3b911569df9aaefb832a61c38dd6940d729d5d6fd`, expires 2026-12-24. CI metadata marks it installable, but no device install was performed; the ZIP digest is the artifact archive digest, not a separately verified APK-file digest.

### Regression issues requiring source-level repair

- `test/home_screen_test.dart`: the seeded note is not visible to Home within the test's bounded pumps; inspect async database initialization/stream subscription and use deterministic test synchronization rather than loosening the assertion.
- `test/home_screen_test.dart`: the Stats navigation widget test exceeded its 10-minute test timeout. Investigate route/database stream teardown and ensure the test unmounts/disposes resources without hanging.
- `test/feature_ui_workflow_test.dart`: the “Quick Capture saves and opens the canonical editor route” test cannot find `quick-capture-save-edit` before calling `ensureVisible`. Inspect the remaining Quick Capture widget tree and correct the test's control lookup or the actual missing UI action based on rendered behavior.
- Regression logs reached 65 passed and 10 failed before cancellation, so this is a material unresolved acceptance gate. Do not infer the final suite count from the cancelled run.

### Kotlin and scope status

- Recursive repository tree inspection found no tracked `.kt` source under `android/`. No measured Android-only feature justifies introducing a Kotlin business-logic engine or an arbitrary MethodChannel. Keep Flutter/Dart as the application engine; revisit Kotlin only for a concrete platform capability with integration tests and measurable value.
- The feature specification and UI audit continue to classify AI, cloud sync, collaboration, OCR/PDF indexing, biometric unlock, database encryption, reminders, recurrence, calendar and habits as partial/not implemented. No mock success behavior was introduced.

### Next required work

- Repair the three concrete Home/Quick Capture widget-test failures above and investigate the remaining failed tests from the complete job log.
- Run the regression suite serially or with appropriate test isolation so it completes within the workflow limit; do not hide failures or increase timeouts without root-cause evidence.
- Re-run Code Check, Regression Tests and Android APK Artifact on one identical new branch SHA; inspect every step/log and the resulting artifact metadata.
- Continue route-by-route functionality and accessibility acceptance. Device screenshot and installation QA remain separate. No 100% completion or pixel-perfect claim is made.


## Exact-SHA validation and regression failure triage — 2026-11-25

- Latest branch head: `a94f61954abba087451ff593c386afddbc7d7898` (commit `docs: record exact-SHA CI and regression findings`; parent `72aaede1ff499fad3c591a7dffdc3bb892573162`). Recent commits inspected; this head is the validation target.
- Read the feature specification, UI functionality audit, roadmap, and affected Trash, Editor, Quick Capture, Home and test source at this SHA before making changes. No source files were modified in this checkpoint.

### Required workflows — identical SHA `a94f61954abba087451ff593c386afddbc7d7898`

| Workflow | Run ID | Conclusion | Job evidence |
|---|---:|---|---|
| Feature Branch - Code Check | 45549197381 | PASS | Job 138986014973: dependency/codegen checks, generated-source checks, Dart formatting and static analysis all succeeded. |
| Feature Branch - Regression Tests | 45549197325 | CANCELLED | Job 138986014922: setup, dependency/codegen and formatting passed; test step ran and was cancelled by GitHub after accumulated failures/timeouts. Not a pass. |
| Feature Branch - Android APK Artifact | 45549197475 | PASS | Job 138986015044: scaffolding, dependencies, codegen, formatting, assembleDebug, APK metadata verification and upload all succeeded. |

### Regression job failure evidence

Inspected full job log for job `138986014922`. At least these independent problems are evidenced:
- `test/trash_screen_test.dart:133`: expected confirmation dialog title `Delete permanently?` was not present after tapping the popup action; inspect popup menu selection and dialog timing/semantics. A later permanent-delete test timed out after 10 minutes, then produced a nested test-binding `!inTest` assertion as fallout.
- `test/editor_screen_test.dart:65`: a guarded `WidgetTester.pump` remained unfinished when the test called `expect`; the log points to pump at line 25. Investigate the Editor widget's initial async/database loading and test synchronization; do not paper over the guarded-function conflict.
- `test/home_screen_test.dart:61`: seeded saved note was not rendered at the bounded wait point.
- Home Stats dock test timed out after 10 minutes; subsequent `!inTest` assertion is likely cascading from timeout, not independent proof of a production defect.
- `test/feature_ui_workflow_test.dart:128`: finder for key `quick-capture-save-edit` returned no element at `ensureVisible`. The current Quick Capture source does define this key on the OutlinedButton, but it is conditional only through disabled `onPressed`; inspect actual test setup/rendered state and widget visibility before changing product UI.
- Test run reached 67 passes and 10 failures in the visible log before cancellation; this is not the final suite count.

The Trash source uses a live Drift stream and the test uses a popup menu followed by dialog interaction. The current Editor test polls database state using `tester.runAsync` while pumping the widget; this needs careful synchronization review. Quick Capture waits for SharedPreferences draft restoration before enabling controls; its key exists in source, so the test's missing finder may indicate restoration/pump sequencing or widget lifecycle. These are investigation leads, not confirmed root causes.

### APK artifact evidence

- Artifact listing for run `45549197475` was retrieved; see GitHub Actions run artifact metadata. The APK workflow's explicit verification and upload steps passed on this SHA.
- The artifact ZIP and APK checksums/metadata must be recorded from the returned artifact/metadata files before release; do not reuse the prior SHA's artifact digest.

### Warning status / outstanding work

- Drift multi-AppDatabase lifecycle warnings: still not resolved/verified; regression run does not complete.
- Riverpod generator language-version and Kotlin Gradle Plugin warnings: remain pending a coordinated compatibility review; this run's successful status does not prove warning-free logs.
- Node 20/setup-java/cp portability warnings: previous roadmap entries describe earlier upgrades, but inspect this exact run's logs before marking resolved.
- No Kotlin engine added: no measured Android-only capability justifies an arbitrary channel or duplicate domain logic.
- All route-level runtime/accessibility/screenshot acceptance and physical-device QA remain open. External sync/AI/collaboration/OCR/biometrics/encryption/reminders/calendar/recurrence/habits remain blocked or partial as previously specified.

### Next source-repair priority

1. Reproduce and fix the Trash dialog/action test without changing permanent-delete safety.
2. Correct Editor test pump/database synchronization and determine why initial editor render stalls.
3. Fix Home stream/test synchronization and investigate Stats navigation teardown.
4. Reconcile Quick Capture draft-restoration state with the missing keyed action in the widget test.
5. Run each failing test in isolation first, then full serial suite; only then run all three workflows on one new exact SHA and inspect all logs/artifact metadata.
- This checkpoint does not meet completion criteria and makes no 100% completion claim.


## Exact-SHA validation and regression investigation — 2026-11-26

Branch head inspected: `abfd8079e796c4f0d374b695b84d1d7630743a6a`
Parent: `a94f61954abba087451ff593c386afddbc7d7898`
Latest commit is documentation-only; it records the previous CI checkpoint.

### Required workflows on the same SHA

| Workflow | Run | Result | Verified evidence |
|---|---:|---|---|
| Feature Branch - Code Check | 45567745816 | PASS | Job 139046589107; generated sources verified committed, Dart format reports 58 files / 0 changed, `flutter analyze` reports `No issues found!` |
| Feature Branch - Regression Tests | 45567745797 | CANCELLED | Job 139046589030; test step started but the run was cancelled after long-running/failing tests. Not a pass. |
| Feature Branch - Android APK Artifact | 45567745955 | PASS | Job 139046589320; debug APK built, metadata marked `installable=true`, artifact upload succeeded. |

All three runs checked out exactly `abfd8079e796c4f0d374b695b84d1d7630743a6a`.

APK artifact: `MindVaultArchive-debug-294-abfd8079e796c4f0d374b695b84d1d7630743a6a`, ID `15001520785`, size 100,772,777 bytes, not expired at review time. Artifact ZIP SHA-256: `c1ecc5c55cddd05be447cd8c30cf27e15a398d2aad61661adb40a50e8737dfbb`. This is the uploaded ZIP digest, not the APK's standalone digest. The workflow verifies a non-empty APK and writes build metadata; no physical-device installation was performed.

### Regression evidence and next fixes

The regression job log shows:
- Editor title/body autosave widget test reached its 10-minute test timeout. The subsequent guarded-function conflict occurs in teardown while pumping the widget tree and should be treated as a teardown/lifecycle symptom, not as proof that the note write itself failed.
- Quick Capture save-and-open-editor test fails at `tester.ensureVisible` for the keyed `quick-capture-save-edit` action (test file `test/feature_ui_workflow_test.dart`). The source currently defines that key; investigate why the action is not visible/laid out at the test viewport and whether the widget tree is still in its restoring state.
- The run had recorded 67 passing and 10 failing tests by the visible log tail before GitHub cancelled the job. This is partial output, not a final suite count.
- Drift code generation emits a compatibility warning: analyzer 6.4.1 language version 3.4.0 while Dart SDK language version is 3.14.0. Dependency upgrade requires a coordinated review of build_runner, drift_dev, Riverpod generator/lint and lockfile compatibility; do not upgrade analyzer alone.
- Android build warns about Kotlin Gradle Plugin application in the app and transitive `file_picker` / `share_plus` plugins. APK still builds successfully. Check plugin releases and Flutter's built-in Kotlin migration compatibility before changing Android scaffolding.

### Source review performed

Reviewed the feature specification, UI audit, roadmap, editor provider/screen, Quick Capture screen, Home screen, database schema/migrations, provider/theme state, relevant widget tests, pubspec and Android app Gradle file. Current source confirms the four-preset theme and legacy preference migration. No source edit was made in this run because the regression causes need a controlled reproduction before changing application behavior or weakening assertions.

### Next execution priority

1. Reproduce the Editor test timeout with instrumentation around editor load, debounce timer, serialized save queue and widget disposal; make teardown deterministic without masking pending saves.
2. Diagnose Quick Capture button visibility/scroll constraints at the failing test size; preserve the save-and-open route assertion.
3. Re-run the complete regression workflow on a single exact branch SHA and inspect all failures, not only the final log tail.
4. Review Drift analyzer/build-generator compatibility and Kotlin Gradle Plugin migration warnings separately; retain Flutter/Dart as the app engine unless a concrete Android-only capability justifies Kotlin.
5. Continue route-by-route behavior/accessibility and physical-device screenshot QA. Do not claim pixel identity or release readiness until the definition of done above is met.


## Follow-up source inspection — 2026-11-26

The previous cancelled regression run was rechecked against its job log and the current source files on `feature/ultimate-all-in-one-mindvault`. This is a source-inspection checkpoint, not a repair or passing-test claim.

### Exact source snapshots inspected

| File | Blob SHA | Review note |
|---|---|---|
| `test/trash_screen_test.dart` | `36971eaa2fea62fbe3f46b6d5038d336d5a4ecdd` | Menu/dialog interaction and permanent-delete persistence assertions reviewed. |
| `lib/features/trash/presentation/trash_screen.dart` | `ed86a9552335a049f03bc7211d2c081840081bbd` | Confirmation dialog is invoked from the PopupMenuButton selection callback; deletion occurs only after an explicit true result. |
| `test/editor_screen_test.dart` | `096578b8ef7cba4f8cfceb4e2aee1a8db18dc203` | Test interleaves fake-clock pumping with asynchronous Drift reads while autosave is pending. |
| `lib/features/editor/presentation/editor_screen.dart` | `befb2046f6f5e9054a4d0b21f8254c15e34b2421` | Editor waits for its Riverpod state to load before constructing the text fields; provider and DB initialization remain the next dependency to inspect. |
| `test/home_screen_test.dart` | `40daf41b699546ffc1ab002313ebe678aa1e9078` | Seed note is written through `tester.runAsync` before the Home stream is mounted; test remounts the same database across viewport/theme cases. |
| `test/feature_ui_workflow_test.dart` | `bb265e83b2e7d562f012623cd20f1e8444781b5e` | Quick Capture action is searched immediately after the initial fixed-duration pumps. |
| `lib/features/capture/presentation/quick_capture_screen.dart` | `80e480232729dd4879d21ab0e7caedb0db60d5a8` | Save/edit key exists in source; both action and fields are disabled until asynchronous draft restoration finishes. |

### Confirmed observations, not assumed root causes

- The Trash UI does present a confirmation dialog only after its popup selection callback receives the delete value. The regression log's missing dialog means the test interaction path must be reproduced; it does not justify weakening or removing confirmation.
- Editor's initial loading is controlled by `editorProvider(noteId)`; the widget test's guarded-pump failure occurs while waiting for fields. Inspect provider initialization and the exact log context before changing either widget or test.
- Home's data source is a Drift `StreamBuilder` over non-deleted notes. The current test writes the seed before mounting that stream. The failed expectation is therefore not explained by a simple missing seed operation; inspect provider identity, database stream emission and test binding timing.
- Quick Capture's key is present in the fetched source. Its `onPressed` is null during draft restoration, so the test should await the restoration-ready state before trying to interact. Do not remove the loading guard to satisfy the test.
- The Stats dock destination is Archive Insights in the current route implementation. The 10-minute timeout and following `!inTest` assertion need isolation; the latter may be a cascading timeout artifact.

### CI state retained

The inspected run set belongs to validation commit `a94f61954abba087451ff593c386afddbc7d7898`:
- Code Check `45549197381`: PASS (job `138986014973`).
- Regression Tests `45549197325`: CANCELLED (job `138986014922`); the test step did not complete successfully.
- Android APK Artifact `45549197475`: PASS (job `138986015044`).

The GitHub connector's commit-runs wrapper only exposes pull-request-triggered runs, so it returned no run list for documentation commit `abfd8079e796c4f0d374b695b84d1d7630743a6a`. Consequently, the three results above must not be represented as validation of that documentation commit. A fresh workflow result set for one common newer branch head remains required.

### Next safe action

Reproduce each failure in isolation with the same app/provider setup and retain the existing user-visible behavior and data-safety guarantees. Then fix the first confirmed production or test-harness defect, rerun that focused test, and only afterward rerun the serial suite. No source code was changed in this inspection checkpoint.

## Scheduled validation — 2026-11-26 exact-head review

Reviewed branch head `aa1c52552688a16beb1682e2d8cf10b8bb8edb95` and the three push-triggered workflows attached to that exact SHA. No source files were changed during this review.

| Required workflow | Run ID | Result | Evidence |
|---|---:|---|---|
| Feature Branch - Code Check | 45774064574 | PASS | Job 139753334372; formatted 58 files with 0 changes; `flutter analyze` reported `No issues found!` |
| Feature Branch - Regression Tests | 45774064375 | CANCELLED | Job 139753334088; test step was cancelled after running for approximately 30 minutes. The suite is not green. |
| Feature Branch - Android APK Artifact | 45774064661 | PASS | Job 139753334641; assembleDebug, APK metadata and artifact upload all succeeded. |

### Regression log evidence (job 139753334088)

Before cancellation, the log showed 67 passed and 10 failed at the point of interruption; this is not a final suite count. Confirmed failures include:

- `test/trash_screen_test.dart`: cancelling permanent deletion failed; the subsequent confirmation/deletion test timed out and produced a Flutter test binding `!inTest` assertion. The safety confirmation must remain intact.
- `test/editor_screen_test.dart`: autosave widget test timed out. Flutter reported a guarded-function conflict: a pending `WidgetTester.pump` at line 25 overlapped an `expect` at line 65. This is a test synchronization defect to isolate before changing editor behavior.
- `test/home_screen_test.dart`: saved-note rendering assertion failed at line 61. Stats dock test later timed out and hit the same `!inTest` assertion.
- `test/feature_ui_workflow_test.dart`: Quick Capture canonical editor-route test failed because `ensureVisible` could not find the `quick-capture-save-edit` element at line 128. The production control is intentionally disabled during draft restoration; the test must wait for the restore state to finish before interacting.

### APK evidence

- Artifact ID: `15095023227`
- Artifact name: `MindVaultArchive-debug-296-aa1c52552688a16beb1682e2d8cf10b8bb8edb95`
- ZIP size: 100,772,769 bytes
- Artifact SHA-256: `1e7f4f6c21fd085abc1e5e5957f8b07d099002f12faac9eb15c5d196e7a91a39`
- Artifact is not expired; expiry shown by GitHub: 2026-12-26.
- Build log confirms Flutter 3.50.0, Java 17.0.21, `assembleDebug`, APK copy, SHA-256 manifest, branch/commit/version metadata and successful `actions/upload-artifact@v6`.
- The build log still warns that the app module and `file_picker` / `share_plus` apply Kotlin Gradle Plugin and will need Built-in Kotlin compatibility for future Flutter versions.

### Warning status after this exact-head run

- Drift multiple-`AppDatabase` lifecycle warning: NOT VERIFIED AS RESOLVED; regression suite was cancelled.
- GitHub Actions action versions: the checked workflow uses `actions/upload-artifact@v6`; setup-java/checkout compatibility should continue to be checked in workflow source and runner logs.
- Riverpod analyzer language mismatch and older dependency constraints: NOT RESOLVED; dependency resolution lists 64 packages with newer versions incompatible with current constraints. No broad dependency upgrade was attempted.
- Android Kotlin Gradle Plugin warning: STILL PRESENT for app module, file_picker and share_plus. No unsafe AGP 9 migration or plugin upgrade was attempted.
- Shell portability: previous `cp -n` remediation is recorded above, but no dedicated cross-shell/OS validation was performed in this run.

### Next repair order

1. Correct the editor widget test's outstanding asynchronous pump before assertions; preserve actual autosave and database behavior.
2. Wait for Quick Capture draft restoration explicitly in the workflow test; do not remove the production loading guard.
3. Trace Trash confirmation dialog state and test teardown/async work; retain confirmation and verify cancel leaves all records intact.
4. Inspect Home stream/provider identity and seeded database visibility; do not hide the saved-note assertion.
5. Run focused tests, then the full serial regression suite with a workflow timeout appropriate to the observed duration.
6. Re-run all three required workflows on one exact latest SHA and update this roadmap with their final results.

Completion remains blocked by regression tests, all-route runtime review, unresolved Android/Kotlin warnings and physical-device QA.


## Scheduled repair — 2026-11-28 Quick Capture workflow test

Latest branch source commit before this note: `2b34573b0420411fe817ecc126461f15181daced`.

### Confirmed source state

- The current branch version of `lib/features/trash/presentation/trash_screen.dart` is syntactically valid. Its list deliberately uses `itemCount: notes.length + 1` for a leading hero row and reads `notes[index - 1]`; the historical parser error reported against the older `dc5711...` merge snapshot is not present in the current branch file. No Trash source change was warranted.
- The permanent-delete flow still requires an explicit confirmation and the Trash widget tests verify cancellation and linked-record cleanup. That safety gate was preserved.
- Quick Capture's `quick-capture-save-edit` button is below the initial viewport inside a lazily built ListView. The test used `ensureVisible`, which cannot reveal a child that has not yet been built. The test now waits for asynchronous draft restoration to enable the input, then uses `scrollUntilVisible` before tapping the action. Production loading guards and save behavior are unchanged.

### Change committed

- `test/feature_ui_workflow_test.dart`: wait for the title field to become enabled after draft restoration; scroll the ListView until the save-and-edit action is built and visible.
- Commit: `2b34573b0420411fe817ecc126461f15181daced`.
- No database records, user data, secrets, or main-branch content were changed.

### Exact-SHA validation limitation

The GitHub connector can resolve the branch ref to the exact commit and fetch commit/status metadata. For this commit, the combined commit-status endpoint returned no status contexts, and the available commit-workflow-runs wrapper is explicitly limited to pull-request-triggered runs; it returned no push-run records. Therefore Code Check, Regression Tests, and Android APK results for `2b34573...` cannot be independently confirmed from the connected Actions interface in this run. Do not treat an empty status response as a pass.

### Next priority

1. Verify all three push-triggered workflows on the same latest branch SHA and inspect job steps/logs.
2. Run the focused Quick Capture test and then the full serial regression suite.
3. Continue isolating Editor autosave, Trash confirmation test teardown, Home saved-note stream and Stats navigation test issues without weakening assertions or removing safety confirmation.
4. Continue the route-by-route UI/functionality and accessibility review; physical-device screenshot QA remains separate.


## Scheduled implementation review — 2026-11-30

Branch ref resolution: `feature/ultimate-all-in-one-mindvault` → `98a13cc2567d27ca06a1c83c3cc293e17f5555f9`. The branch is 40 commits ahead of its merge base `dc5711c57895a13efc445c883c1eccb7e5d327a4`; the default branch is not the target and was not modified.

### Theme implementation and documentation reconciliation

The current source already implements the requested four persisted presets; this review did not add duplicate theme code:
- `AppThemePreset`: Light, Dark, AMOLED and Monochrome OLED.
- `ThemePresetNotifier`: persists `theme_preset`, migrates `theme_mode` and `amoled_theme_enabled`, then removes the legacy keys.
- Settings: one `Theme preset` dropdown. Monochrome OLED ignores the active accent while retaining the saved accent for other presets.
- `test/app_theme_test.dart`: checks preset mapping/brightness, semantic foreground contrast, AMOLED black canvas/card separation, grayscale independence, borders and representative Material component foregrounds.
- `test/theme_preset_provider_test.dart`: checks legacy migration, persistence and restoration.
- `test/settings_screen_test.dart`: checks one selector, all four options, removal of old toggles and Monochrome OLED selection.

The feature specification and UI audit already describe this implementation. Their theme inventory is aligned with source; the four-theme requirement is therefore present in code and source-level tests, not merely planned. However, test execution on this head is not verified, and bespoke hard-coded colors across every route still need a full audit.

### Editor autosave investigation

Current `EditorNotifier` loads the note asynchronously, debounces writes for 700 ms, serializes database writes with `_saveQueue`, and exposes `forceSave()`. Its synchronous `dispose()` cancels the debounce timer without awaiting a flush. The Editor screen has explicit force-save paths for navigation/exit and selected actions, so changing provider disposal alone could create unsafe asynchronous lifecycle behavior. The current widget test interleaves fake-clock pumps with `tester.runAsync` database reads; this synchronization pattern remains the first focused test-harness investigation. No production data-loss defect is established without reproducing a route/lifecycle path that bypasses save-before-exit.

### Other regression state

- Quick Capture's workflow test now waits for draft restoration and scrolls the lazy list to the save/edit control. This source change exists, but no successful focused/full regression execution is confirmed.
- Trash permanent deletion still requires explicit confirmation; its hero row offset is accounted for in the list index. Preserve cancel semantics and linked-record cleanup tests.
- Home saved-note stream and Stats navigation test failures remain open pending isolated reproduction.

### CI evidence for this head

The exact branch SHA was resolved, but the connected GitHub status endpoint returned no status contexts and the available commit-workflow-runs wrapper returned no push-triggered run records. Therefore Code Check, Regression Tests and Android APK Artifact have no verifiable run IDs/results for `98a13cc2567d27ca06a1c83c3cc293e17f5555f9` in this review. No older run or APK artifact is treated as evidence for this SHA.

### Kotlin decision

Flutter/Dart remains the shared UI/domain engine. No benchmark-supported Android-only workload has been established for this milestone, so no duplicate Kotlin engine or speculative MethodChannel was introduced.

### Next actions

1. Isolate Editor widget test timing and autosave completion without removing save-before-exit or weakening persisted title/body assertions.
2. Run Quick Capture and Trash focused tests, then Home saved-note/Stats tests.
3. Run the full serial regression suite and all three required workflows on one common latest SHA; inspect steps, full logs and APK metadata.
4. Continue the 19-route UI interaction, accessibility, semantic color and responsive audit. Physical-device install and screenshot comparison remain separate QA.

Project completion remains blocked. No release-ready, pixel-perfect or 100% claim is made.


## Scheduled CI repair — 2026-12-02

### Exact source checkpoint inspected

- Quick Capture theme-aware UI commit: `987db7d6040aaeba2ac4efef4ec190456846dfff`.
- Required workflows were inspected on that exact SHA:
  - Code Check run `46579015619`, job `142408589440`: formatting passed; `flutter analyze` failed on one actionable warning, an unused `app/theme.dart` import in `lib/features/capture/presentation/quick_capture_screen.dart:5`.
  - Regression run `46579015676`, job `142408589216`: cancelled. Before cancellation, Editor autosave hit a 10-minute timeout and a guarded-function conflict; Home saved-note rendering assertion failed; Stats dock timed out and caused a subsequent test-binding `!inTest` assertion. Quick Capture's two tests passed before cancellation (the canonical editor-route test was among the passing tests in this run).
  - Android APK run `46579015236`, job `142408587378`: PASS. `assembleDebug`, APK non-empty check, SHA-256 manifest, build metadata (`installable=true`) and artifact upload all succeeded.
- APK artifact: ID `15453354891`, name `MindVaultArchive-debug-303-987db7d6040aaeba2ac4efef4ec190456846dfff`, 100,767,814 bytes, ZIP digest `41444e839deabce625ea20a9e205e42799e7ba7e6d5f548d75eb8322f415d60e`, expiry 2026-12-31. This is the artifact ZIP digest, not a separately computed APK digest. No physical-device install test was performed.

### Safe analyzer repair

- Removed only the unused `package:mindvault_archive/app/theme.dart` import from `lib/features/capture/presentation/quick_capture_screen.dart`.
- Change committed as `108adad550a5316a7f88b4d3c5671cd666d3afcd`; no behavior or tests were changed.
- This new commit must receive fresh Code Check, Regression Tests and APK runs; the preceding SHA's results do not validate it.

### Regression repair priorities

1. Isolate Editor autosave test's fake-clock pump / `runAsync` database-read interaction. Preserve title/body persistence assertions and production save-before-exit behavior.
2. Reproduce Home seeded-note visibility independently; inspect stream/provider subscription and seed timing before changing production code.
3. Isolate Stats dock navigation timeout and ensure test teardown cannot continue with a still-running widget test.
4. Keep Quick Capture draft restoration and save flow tests; do not remove loading guards.
5. Run focused tests and then the complete serial suite. Regression is not passing until the full command completes successfully.

The source branch reference is readable, but the available GitHub connector does not expose a direct branch-ref SHA endpoint; its branch search only returns branch names, commit search index is stale, and the commit-workflow-runs wrapper filters to PR-triggered runs. The known source commit and its workflow head SHA above are exact; do not infer that no later commit exists from empty status contexts. Re-resolve the head before the next write.

Project remains incomplete: full regression, route-by-route interaction/accessibility QA, custom-color review, warning resolution and physical-device screenshots/install remain outstanding. External integrations remain partial/not implemented until real provider/platform capability and explicit consent exist.


## Scheduled regression repair — 2026-12-03

### Exact branch head and required workflow evidence

Resolved branch head before this repair: `8eceaca9a2f1edce9bff32d073f2d111a8dec011`. The exact-SHA push-triggered runs were fetched directly from GitHub Actions:

- Code Check: run `46813203374`, job `143228336884` — SUCCESS. Dependency resolution, Drift/Riverpod generation, generated-source checks, Dart formatting and static analysis all passed.
- Regression Tests: run `46813203324`, job `143228336073` — CANCELLED. Dependency/generation/format gates passed; full Flutter tests did not complete.
- Android APK Artifact: run `46813203352`, job `143228338127` — SUCCESS. Debug APK build, non-empty check, SHA-256 manifest, build metadata and artifact upload passed.
- APK artifact ID `15572500287`, name `MindVaultArchive-debug-306-8eceaca9a2f1edce9bff32d073f2d111a8dec011`, size 100,768,150 bytes, artifact ZIP digest `sha256:759234f910df74b64ca6d528f10631d2c72f6078ae4f36204d3e73108b8760ad`, expires 2027-01-01. Metadata says `installable=true`; no device install test was run. Digest is for the uploaded ZIP artifact, not a separately verified APK file.

### Regression log root causes confirmed

The regression job log showed 62 passing tests and 9 failures before cancellation:

- Trash cancellation test attempted to tap a popup menu item before its route transition finished. The hit-test result included `RenderIgnorePointer`; the subsequent confirmation dialog was therefore never opened. This is a test synchronization defect, not evidence that production deletion confirmation is absent.
- Editor autosave widget test repeatedly mixed 50 ms fake-clock pumps with `tester.runAsync` database queries while waiting for a 700 ms debounce. It timed out after 10 minutes; teardown then surfaced a guarded-pump conflict. Production provider still serializes writes and exposes save-before-exit. No production data-loss defect was established by this log.
- Home saved-note test failed to render its seeded note across the tested phone layouts. The route's default query filters active, non-archived, non-deleted notes and uses a Drift watch stream. The isolated cause is not yet established; do not weaken the assertion or change query semantics without reproduction.
- Stats dock navigation test also timed out; it requires isolated route/widget reproduction.
- The run was cancelled after these failures and did not finish the full suite.

### Safe test-harness corrections committed

- `test/editor_screen_test.dart`: advance the fake clock once beyond the provider's 700 ms debounce, then perform one real async database read. This removes repeated pump/runAsync polling while preserving exact persisted title/body assertions.
- `test/trash_screen_test.dart`: wait for popup-menu transition completion with `pumpAndSettle` before selecting Restore/Delete forever; wait for dialog transitions before checking confirmation/cancel outcomes. Permanent-delete confirmation and linked-record assertions remain intact.
- Editor test commit: `72ef257e5095c6dbe801e6769b8451724bb05900`.
- Trash test commit: `a8e56f02ec0f4eec4eee0ef63cfaa8f3c9ce25e3`.
- No production code, user data, secrets, or main-branch content changed by these test-only repairs.

### Validation still required

These test changes have not yet been executed by CI. The next source/doc head must receive all three workflows on the same exact SHA. Focus the next regression investigation on Home saved-note stream setup and Stats navigation timeout. Preserve all assertions, note deletion confirmation, save-before-exit and local persistence semantics.

Project remains incomplete: all-route interaction/accessibility acceptance, complete regression, current-head APK validation, custom hard-coded color audit and physical-device screenshot/install QA remain outstanding. External AI/cloud, collaboration, OCR, biometrics, encryption and scheduled productivity features remain partial/not implemented until real providers/platform behavior and explicit privacy consent exist. Flutter/Dart remains the app and domain engine; no benchmark-backed need for a duplicate Kotlin engine or speculative MethodChannel has been established.


## Exact-head CI and widget-harness repair — 2026-12-03

### Verified branch and CI at reviewed head

Branch ref resolved directly to `f4d7372a56c6552620e58aac3e4d86e721396f01`. The exact push-triggered runs for that SHA were queried from the Actions API:

- Code Check run `47038848352`, job `144021901802` — SUCCESS. Every setup, dependency, Drift/Riverpod generation, generated-source verification, Dart format and static-analysis step completed successfully.
- Regression Tests run `47038848119`, job `144021898553` — FAILURE. Setup, dependency resolution, source generation and formatting passed; `flutter test --concurrency=1` failed.
- Android APK Artifact run `47038848206`, job `144021812629` — SUCCESS. APK build, APK existence/metadata/checksum and artifact upload steps all completed.
- APK artifact `15686597405`, `MindVaultArchive-debug-309-f4d7372a56c6552620e58aac3e4d86e721396f01`, 100,768,152 bytes, digest `sha256:f9669b7a8aebb887e5c34db236059b03f7637bef26b150d1fe41e5e4a0f06c1b`, expires 2027-01-02. This digest is the ZIP artifact digest; no physical install was performed.

### Regression failure details

The full log for job `144021898553` reached 68 passes and 11 failures before exiting nonzero. Confirmed failures include:

- About screen privacy-copy assertion expected the complete sentence as one exact text node, while Flutter exposed no exact match. The production source contains the privacy statement. Test was changed to assert the distinctive sentence prefix with `find.textContaining`; production copy was not changed.
- Quick Capture workflow tests used a polling helper that called `tester.pump` and then awaited conditions which themselves called `tester.runAsync` for database/plugin reads. The route-save test timed out after 10 minutes; subsequent tests reported guarded-pump conflicts at helper line 24. This polluted several following Quick Capture, Tags and Tasks tests.
- The Quick Capture production code keeps its draft-restoration save guard. No production behavior was weakened.
- Earlier in the same suite, Home Stats navigation ended with a Flutter binding `!inTest` assertion. Home saved-note/Stats route behavior still needs isolated reproduction.
- Drift emitted its multiple-AppDatabase warning during full backup tests. Source/executor lifecycle remains to be traced; do not silence this warning without confirming independent executors and close order.

### Test-only changes made after the failed run

- `test/feature_ui_workflow_test.dart` blob before edit: `944cd9f00cad8bc64d5ae8abe53568b9f373c9f6`. Replaced async database/plugin polling inside the repeated widget-pump helper with synchronous UI predicates. Quick Capture save waits for its local-success snackbar; route navigation waits for the EditorScreen; Tags/Tasks wait for visible stream updates before a single persistence read. Draft-remount test explicitly waits for SharedPreferences writes using `tester.runAsync` before unmounting and verifies restored controls after remount. Persistence assertions remain.
- `test/about_screen_test.dart` blob before edit: `a5b3b9e39fd3849d43287aa4087b831893709dd4`. Privacy copy assertion now tolerates text-node wrapping without weakening the required local-privacy statement.
- Test-only commit sequence: `707b201fcdf3d4dd590bff0dcfab0153708b7a5e`, then `453946223da54ec7cec514b5d59873cbc3bc1cc9`.
- No production source, database schema, user data, secrets or main branch was modified.

### Validation on the new latest SHA

The current branch head is `453946223da54ec7cec514b5d59873cbc3bc1cc9`. New exact-head push runs were observed:
- Code Check `47059783436` — pending at last query.
- Regression Tests — pending at last query.
- Android APK Artifact `47059783450` — pending at last query.

These pending runs are not validation. Fetch their final job steps/logs and artifacts before recording success. If any workflow auto-formats and commits, resolve the branch head again and validate that new SHA.

Project remains incomplete. Home Stats navigation, all remaining regression failures, Drift executor lifecycle, full route-by-route interaction/accessibility review, Android/Kotlin warning remediation, and physical-device screenshot/install QA remain open. External sync/collaboration/AI/OCR/biometrics/calendar/reminders/recurrence/habits remain not implemented or blocked pending real provider/platform capability and privacy design.

## Exact-head CI format gate diagnosis — 2026-12-04

### Branch and workflow results

Resolved branch `feature/ultimate-all-in-one-mindvault` to exact head
`287aa60b9234b1433c8ccadf22b1a76930896866`. The three push-triggered workflows all checked out this same SHA:

- Code Check run `47059873849`, job `144092535622` — FAILURE at
  `Verify Dart formatting`; analyzer was skipped.
- Regression Tests run `47059873931`, job `144092518210` — FAILURE at
  `Verify Dart formatting`; all Flutter tests were skipped.
- Android APK Artifact run `47059873957`, job `144092433234` — FAILURE at
  `Verify generated sources and Dart formatting`; APK build, metadata and
  artifact upload were skipped.

Dependency resolution and Drift/Riverpod generation succeeded in all jobs.
Generated `lib/core/database/database.g.dart` was normalized successfully.
The remaining format command reported only
`test/feature_ui_workflow_test.dart` as changed. This is the direct common
failure; it is not an analyzer, regression assertion, or Android compilation
failure. The test file's blob at this head is
`18cc61b71dd209c8a59dcc7a9ae847affae35120`.

The exact workflow definitions were inspected:
`.github/workflows/android-ci.yml`,
`.github/workflows/code-quality.yml`, and the Android artifact workflow.
The gate is `dart format --output=none --set-exit-if-changed lib test`.
No formatter or test behavior was weakened.

### Warnings observed

Drift/Riverpod generation warns that resolved analyzer language version is
3.4.0 while Flutter 3.50.0 ships Dart language version 3.14.0. The dependency
solver reports 67 packages with newer versions outside current constraints.
Do not blindly upgrade the analyzer or all dependencies: inspect generator
compatibility and lockfile impact first.

### Next safe action

Fetch the current branch head and current blob for
`test/feature_ui_workflow_test.dart`, apply the Dart 3.14 formatter to that
file only, and commit only the formatter output. Then verify the branch head
and run all three workflows on the resulting exact SHA. Only after the format
gate passes can analyzer and the full serial regression suite provide new
evidence. Preserve every Quick Capture, Tags and Tasks persistence assertion.

No application source, database migration, user data, secret, or main-branch
content was changed in this diagnosis. Release acceptance remains blocked by
the unexecuted tests, incomplete route-by-route QA and physical-device install
and screenshot validation.


## Exact-head validation — 2026-12-04

- Verified target branch ref directly: `feature/ultimate-all-in-one-mindvault`.
- Exact head SHA: `1a1f4b5617c9735a8d6f428a0dbd8786f190bb6a` (commit message: `docs: diagnose exact-head formatting gate failure`; parent `287aa60b9234b1433c8ccadf22b1a76930896866`).
- Push-triggered workflows for this exact SHA:
  - Code Check run `47263883730`: **FAIL** at Dart formatting step. Drift/Riverpod generation succeeded; generated database binding normalization succeeded; formatting check reported `Changed test/feature_ui_workflow_test.dart` and exited 1. Static analysis was skipped, not passed.
  - Regression Tests run `47263883923`: **FAIL** at the same formatting gate. Test execution was skipped, not passed.
  - Android APK Artifact run `47263883697`: **FAIL** at combined generated-source/formatting gate. APK build, metadata verification and upload were skipped.
- All three runs checked out the same exact SHA. No artifact was produced for this SHA.
- Current `test/feature_ui_workflow_test.dart` blob SHA is `18cc61b71dd209c8a59dcc7a9ae847affae35120`; it is unchanged from parent `287aa60`. The formatter still reports this file as changed. The workflow also reformats generated `lib/core/database/database.g.dart` before checking the source diff; that normalization succeeds, while the remaining formatter delta is in the test file.
- Current generator warning: `riverpod_generator 2.3.10` resolves analyzer language version 3.4.0 against Dart SDK language version 3.14.0. Generation completes, but compatibility warning remains. Do not add an analyzer override without checking generator/analyzer compatibility.
- Dependency resolution reports 70 packages with newer versions incompatible with current constraints; no broad upgrade was attempted.
- No source/test edit was made in this review because the formatter's exact output is not available in the connected runtime (no Dart/Flutter SDK). A hand-guessed formatting edit would risk repeated failed commits. Next safe action: run `dart format test/feature_ui_workflow_test.dart` using Flutter 3.50.0/Dart 3.14.0, commit only its formatter-produced diff on this branch, then re-read the branch head and validate all three workflows on that new SHA.
- Existing roadmap inventory remains: local notes/search/tasks/tags/categories/templates/drawing/backup/revisions are implemented to the extents described in `docs/FEATURE_SPECIFICATION.md`; Protector is an app access gate, not encryption; cloud sync/collaboration/AI/OCR/biometrics/calendar/reminders/recurrence/habits remain not implemented or externally blocked. All 19 routed screens have been enumerated, but per-screen runtime/accessibility/device QA is incomplete. Physical-device QA and screenshot comparison remain outstanding.


## Scheduled CI investigation — 2026-12-05

### Exact branch head and required workflow outcomes

- Branch head resolved from the branch commit listing: `6706019a476287094fc567c811bf9cfcf2f39097` (parent `1a1f4b5617c9735a8d6f428a0dbd8786f190bb6a`).
- Push-triggered workflows all checked out that exact SHA:
  - Code Check run `47291550108`, job `144900912218`: **FAIL** at `Verify Dart formatting`; static analysis skipped.
  - Regression Tests run `47291550030`, job `144900912208`: **FAIL** at `Verify Dart formatting`; all Flutter tests skipped.
  - Android APK Artifact run `47291550071`, job `144900911958`: **FAIL** at `Verify generated sources and Dart formatting`; APK build, metadata verification and artifact upload skipped.
- Dependency resolution and Drift/Riverpod generation succeeded. CI formatted generated `lib/core/database/database.g.dart` in its temporary checkout, but `git diff --exit-code -- lib` passed; the remaining formatter gate failure is `test/feature_ui_workflow_test.dart`.
- Exact job logs confirm `dart format --output=none --set-exit-if-changed lib test` reports only that test file as changed and exits 1. No analyzer, regression assertion or Android compiler failure was reached on this SHA.

### Test and workflow source state

- Current `test/feature_ui_workflow_test.dart` was fetched from the branch; its content is unchanged by this investigation. It contains several multiline expressions that Dart 3.14 formatter normalizes. Do not hand-edit guessed whitespace or weaken its persistence assertions.
- Formatter workflow `.github/workflows/format-dart.yml` (blob `bf1623d33cab00733c9bbde1b861ac9b25b27615`) currently triggers on pushes to `main` and manual dispatch, not pushes to this feature branch. The connected GitHub actions tools do not expose a workflow-dispatch action, and this environment has no Dart/Flutter SDK. Therefore the exact formatter-produced diff cannot safely be generated in this run.
- The workflow's action itself uses Flutter 3.50.0 and `dart format lib test`, but its current trigger does not provide an automatic feature-branch formatting route. Do not alter triggers without confirming the intended branch behavior and repository default-branch workflow availability.

### Warning status

- Riverpod generator warns that analyzer language version 3.4.0 may not fully support Dart SDK language version 3.14.0. Generation succeeds; dependency compatibility review remains open. No analyzer override or broad dependency upgrade was applied.
- Pub reports 70 packages with newer versions outside current constraints; this is informational and is not a reason for an indiscriminate upgrade.
- Drift multiple-AppDatabase lifecycle warning was not observed in the captured tail of these three jobs; its prior test warning remains open pending full regression execution.

### Next safe action

Run `dart format test/feature_ui_workflow_test.dart` with Flutter 3.50.0/Dart 3.14.0 in a trusted Dart-enabled checkout, inspect the exact diff, commit only formatter output on this branch, then resolve the new branch head and validate all three required workflows on that same SHA. The connected execution here cannot perform that formatter step, so no source/test edit is claimed.

Project remains incomplete. Regression tests were skipped, no APK artifact was produced for this head, all-route interaction/accessibility acceptance and physical-device install/screenshot QA remain open, and external integrations remain not implemented/blocked as described above.


## Scheduled validation — 2026-12-06

### Exact branch head and required workflow outcomes

- Branch ref directly resolved: `feature/ultimate-all-in-one-mindvault`.
- Exact head at start of this run: `eece9bcffa186a2cabb6ac65c095efa3e6049933`, parent `6706019a476287094fc567c811bf9cfcf2f39097`.
- Push-triggered workflows for this exact SHA:
  - Code Check run `47495586742`, job `145597850910`: **FAIL** at `dart format --output=none --set-exit-if-changed lib test`; static analysis skipped.
  - Regression Tests run `47495586756`, job `145597851056`: **FAIL** at the same formatting gate; all Flutter tests skipped.
  - Android APK Artifact run `47495586807`, job `145597851258`: **FAIL** at combined generated-source/formatting verification; APK build, metadata verification and artifact upload skipped.
- All three jobs checked out the same exact head. Dependency resolution and Drift/Riverpod generation succeeded in all jobs. CI's generated Drift normalization succeeds and `git diff --exit-code -- lib` passes; Dart formatter reports only `test/feature_ui_workflow_test.dart` changed and exits 1.
- Current test file blob SHA: `18cc61b71dd209c8a59dcc7a9ae847affae35120`. The file was fetched and inspected in this run; no test or production source was modified.
- The route source confirms 19 GoRouter destinations. Feature Specification and UI audit were re-read; their documented limitations remain: app lock is not encryption; semantic search/OCR, biometric unlock, reminders/recurrence/calendar/habits, cloud sync, collaboration and AI provider integration are not implemented or externally blocked. Device/screenshot QA remains incomplete.

### Warning status

- Riverpod generator emits analyzer compatibility warning: analyzer language version `3.4.0` versus SDK language version `3.14.0`; generation succeeds but compatibility remediation is open.
- Drift multi-AppDatabase lifecycle warning has not been isolated because the regression suite is still blocked before test execution.
- No APK artifact exists for this SHA. Previous SHA artifacts must not be represented as current.
- The formatter workflow's branch trigger limitation and absence of a connected workflow-dispatch operation remain; the connected execution environment has no Dart/Flutter SDK. No hand-guessed formatting change was made.

### Next safe action

Run the exact formatter command using Flutter `3.50.0` / Dart `3.14.0` in a Dart-enabled checkout, inspect its produced diff, commit only that formatter output to this branch, then re-read the branch ref and require all three workflows to complete on the new identical SHA. Only after formatting passes can analyzer, regression tests and APK verification provide meaningful evidence.

No source, schema, user data, secrets or main-branch changes were made in this run. Project completion remains blocked by the formatter gate, unexecuted regression suite, missing same-head APK artifact, incomplete per-screen acceptance and physical-device QA.


## Scheduled validation — 2026-12-07

### Exact branch-head findings

- Branch head at start of this run: `c811e31af53400080e4ca2045a9e286e32a586d5` (parent `eece9bcffa186a2cabb6ac65c095efa3e6049933`). This supersedes the prior section's stale `eece9bc...` head reference for the latest run.
- Exact-SHA push workflow runs on `c811e31...`:
  - Code Check `47622041105`, job `145995072837`: **FAIL** at Dart formatting.
  - Regression Tests `47622041096`, job `145995072709`: **FAIL** at Dart formatting; Flutter tests were skipped.
  - Android APK Artifact `47622041099`, job `145995072647`: **FAIL** at generated-source/format verification; APK build, metadata and artifact upload were skipped.
- All three jobs checked out the same SHA. Dependency resolution, Drift/Riverpod generation, generated Drift normalization and generated/dependency committed-file checks succeeded.
- The failing command was `dart format --output=none --set-exit-if-changed lib test`. Each log identifies exactly one changed file: `test/feature_ui_workflow_test.dart`. It reports `Formatted 58 files (1 changed)`; no analyzer, test-suite or APK result can be inferred because those steps were skipped.
- Test file blob at the inspected head: `18cc61b71dd209c8a59dcc7a9ae847affae35120`. The Editor provider, Quick Capture screen, router, database source, three project documents and test source were fetched at the exact head. No guessed formatter edits were made.
- Formatter workflow configuration was safely changed in commit `3fee0c0d0668f334edbef0d76c5510b389a44d74` to include `feature/ultimate-all-in-one-mindvault` in its push trigger. Its formatter command and write scope remain unchanged (`dart format lib test`, commit only `lib test`). This lets the existing GitHub-hosted Flutter 3.50.0/Dart 3.14.0 runner produce the formatter output and commit it without manually guessing whitespace.
- The formatter commit itself has no run recorded at inspection time. The new workflow should run against the current feature branch; because it checks out the branch name, it will format the current branch tip. The formatter's resulting bot commit must be treated as a new SHA and all three validation workflows must be checked again on that identical SHA.

### Open warnings and acceptance

- Riverpod generator analyzer-language compatibility warning remains open (generator language 3.4.0 versus SDK language 3.14.0); generation currently succeeds.
- Drift multi-database lifecycle warning remains unverified because regression tests have not passed the formatting gate.
- No APK artifact exists for `c811e31...`; do not reuse older artifact metadata as current.
- Four persisted theme presets exist in source; complete custom-component contrast and physical-device checks remain open.
- The repository still requires all-route interaction/accessibility acceptance, deterministic Editor/Home/Stats/Trash regression verification, full tests, same-SHA APK artifact and physical-device/screenshot QA. External integrations remain blocked/not implemented as specified above.



## Scheduled run — 2026-12-07: formatter commit and exact-head validation handoff

### Branch state and formatter result

- Direct branch-ref lookup confirms head `f2ffa7e13f25522351e1d14b6edb63f3921d45af`.
- Recent commits:
  - `3fee0c0d0668f334edbef0d76c5510b389a44d74`: enabled formatter workflow push trigger for this feature branch.
  - `0d79a07c12b347de18aecf2fc1fcdd01a98cb28c`: documentation update which triggered formatting and downstream checks.
  - `f2ffa7e13f25522351e1d14b6edb63f3921d45af`: formatter bot commit, message `style: format Dart source and tests`.
- Formatter workflow run `47748893299` on `0d79a07...` completed SUCCESS. Its job `146396946363` completed dependency resolution, `dart format lib test`, and the formatting commit step successfully. The resulting branch head is `f2ffa7e...`.
- The formatter commit was authored by github-actions[bot]. GitHub does not start additional push-triggered workflows for a commit created using the repository's default `GITHUB_TOKEN`; consequently no required workflow run currently exists for `f2ffa7e...`. The formatter result does not validate analyzer, regression tests or APK.

### Downstream checks on the pre-format parent (not current-head validation)

The push-triggered workflows started on `0d79a07...` before the formatter bot commit landed:
- Code Check run `47748893257`, job `146396950707`: FAILURE at `Verify Dart formatting`; static analysis SKIPPED.
- Regression Tests run `47748893319`, job `146396950755`: FAILURE at `Verify Dart formatting`; full Flutter test step SKIPPED.
- Android APK Artifact run `47748893356`, job `146396945705`: FAILURE at `Verify generated sources and Dart formatting`; APK build, metadata verification and artifact upload SKIPPED.
- All three checked out `0d79a07...`, not the formatter result `f2ffa7e...`. These failures are expected from the pre-format checkout and must not be represented as failures of the formatted source itself. They also do not constitute successful validation of the new head.
- All setup, dependency resolution and Drift/Riverpod generation steps completed successfully. The formatter run itself completed successfully.

### Current source and remaining validation

- The formatted test file was fetched at `f2ffa7e...` (blob `117d9766f039e46e51d505668211157ce50ae9ad`). Its Quick Capture helper now uses synchronous widget predicates; save, editor navigation, draft restoration and database persistence assertions remain present.
- Feature Specification and UI Functionality Audit were re-read at this exact head. They document local notes/tasks/search/organization/templates/drawing/archive/revision foundations, while app lock remains an access gate rather than encryption. Semantic search/OCR, biometrics, reminders/recurrence/calendar/habits, cloud sync, collaboration and AI are not implemented or externally blocked.
- UI audit covers the routed screen inventory and prior shared visual pass, but all-route interaction/accessibility runtime QA and physical-device screenshot comparison remain incomplete.
- Next validation must run all three required workflows against one identical SHA after the formatter commit. Since the formatter bot commit did not trigger them, a normal feature-branch push is needed to trigger the three existing push workflows. Do not call any of the parent SHA runs PASS.
- Drift multi-AppDatabase lifecycle warning, Riverpod analyzer/Dart compatibility warning, Kotlin/Gradle warnings and full local-feature acceptance remain open. No broad dependency upgrade, production behavior change, schema migration or external provider integration was attempted in this run.

Project completion remains unverified; physical-device QA is separately outstanding.



## Scheduled run — 2026-12-08: formatted-head regression review and targeted UI fixes

### Exact head and workflow evidence

- Branch head at validation: `cf90610ddab9bb882b394155a24efca39ed6a4e9`.
- Recent history confirms formatter bot commit `f2ffa7e13f25522351e1d14b6edb63f3921d45af` (`style: format Dart source and tests`) is an ancestor of this head. The feature branch now has formatted Dart sources and tests.
- Exact-SHA workflows on `cf90610...`:
  - Code Check run `47769049715`, job `146460853613`: **SUCCESS**. Dependency resolution, Drift/Riverpod generation, generated-source verification, Dart formatting and `flutter analyze` all passed.
  - Regression Tests run `47769049710`, job `146460853614`: **FAILURE** in the full Flutter test command after formatting and generated-source checks passed.
  - Android APK Artifact run `47769049700`, job `146460853837`: **SUCCESS**. Debug APK build, installability metadata verification and artifact upload passed. Artifact `16037568695`, name `MindVaultArchive-debug-319-cf90610ddab9bb882b394155a24efca39ed6a4e9`, size 100,768,151 bytes, not expired.
  - Formatter run `47769049656`, job `146460853318`: **SUCCESS**.
- The regression log confirms the suite now gets past formatting and runs tests. It records at least these failures: About panel-count expectation; Home saved-note rendering; Home Stats navigation test timeout followed by test-binding `!inTest`; Tags persistence assertion; Tasks persistence assertion; and repeated small bottom-dock RenderFlex overflows at `tasks_screen.dart:828`. The log summary says eight failures, so remaining failures beyond the visible four-item summary still need full-log triage.
- No test assertion was weakened and no user data, secrets, database migration or main-branch content was changed.

### Targeted corrections committed after the failing validation

- `lib/features/tasks/presentation/tasks_screen.dart`: reduced the task bottom-dock vertical padding from 6 to 3 pixels. The 66-pixel dock's own vertical padding left a 52-pixel inner height, while the selected dock item's vertical padding plus icon, gap and label exceeded the constrained 35-pixel child height. This is a minimal layout correction; actions and navigation are unchanged.
- `test/about_screen_test.dart`: updated the expected NeoBrutalistPanel count from two to three, matching the current AboutScreen source, which has separate brand, developer-links and privacy panels. All text, clipboard, and privacy assertions remain.

Commits:
- `3fa2106dd498ca6506978599024db88e4f729a58` — task dock overflow correction.
- `854c8c3f4fa34981dd3381d7103d2f0cd366f917` — About screen panel-count test synchronization.

### Remaining regression investigation

- Home note test seeds a real Drift row but does not observe the expected note within its fake-clock polling loop. Inspect StreamBuilder delivery and native Drift executor scheduling; do not replace the persistence assertion with a weaker widget-only assertion.
- Stats dock test timed out despite the expected /insights route being configured. Inspect the Home bottom-navigation callback and route transition/test harness together.
- Tags and Tasks widget workflows find the entered item in the UI but their immediate database read returns an empty list. Trace dialog route completion, async save callbacks and database executor lifecycle; preserve end-to-end persistence assertions.
- Task dock overflow is now addressed in source, but needs a fresh exact-head test run.
- The complete regression log reports eight failures; fetch the full job log on the next pass and account for every failing test before declaring the suite healthy.

### Theme, platform and release acceptance

- Four persisted presets (Light, Dark, AMOLED, Monochrome OLED) and their source tests are present. The current Code Check validates analyzer only; the theme/widget tests still require successful regression execution.
- No Kotlin implementation is justified by a measured Android-specific workload or benchmark; Flutter/Dart remains the UI and shared domain engine.
- External AI, sync, collaboration, OCR, biometrics, encryption, reminders, recurrence, calendar and habits remain explicitly partial/not implemented pending real provider/platform support and privacy consent.
- All-route interaction/accessibility acceptance, physical-device installation and screenshot comparison remain outstanding. The APK workflow's installable metadata is not a substitute for physical-device QA.
- The three required workflows must be rechecked against the new branch head created by the targeted fixes and this roadmap update. Results from `cf90610...` do not validate later commits.

Project remains incomplete and is not release-ready.


## Scheduled run — 2026-12-08: exact-head regression and artifact verification

### Exact branch head and workflow results

- Branch ref directly resolved at start of this run: `b507c3f7774d9d2de82e645c031ac2b07b769a7d`; commit message: `docs: record exact-head CI and regression findings`.
- Recent history includes the task dock layout correction, About test synchronization, and the current roadmap commit. No changes were made to main or any other branch.
- Push-triggered workflows for this exact SHA:
  - **Feature Branch - Code Check** run `47990096623`, job `147220037435`: **SUCCESS**. Checkout, Java/Flutter setup, native scaffolding, dependency resolution, Drift/Riverpod generation, generated-source verification, Dart formatting and `flutter analyze` all completed. Analyzer result: `No issues found!`.
  - **Feature Branch - Regression Tests** run `47990096694`, job `147220031007`: **FAILURE**. Formatting and generated-source checks passed; `Run all Flutter tests` executed and ended with 71 passed / 8 failed.
  - **Feature Branch - Android APK Artifact** run `47990096699`, job `147220024817`: **SUCCESS**. Debug APK built, metadata generated and artifact uploaded.
  - Formatter run `47990096651`: **SUCCESS**.
- All three required workflows checked out the same exact head SHA. No queued or skipped result is being counted as success.

### Regression failures identified from the complete job log

The suite reached actual tests; the failures are not formatting-gate skips. Confirmed failing tests:

1. About screen panel-count assertion: expected three `NeoBrutalistPanel` widgets but only two were built at the current scroll position. The About source contains three panels in a lazily built ListView (brand, developer links, privacy); test must assert visible content after scrolling rather than assume all lazy children are mounted.
2. Settings shared-panel/accent/category workflow: RenderFlex overflowed by 85 pixels on the right. This is a real responsive UI defect to reproduce at the test's constrained viewport and fix in the Settings layout, not by suppressing the exception.
3. Trash empty-state test timed out.
4. Trash restore/persistence test timed out.
5. Home saved-note responsive test failed to find the seeded note. The test currently requires the note card to be mounted without scrolling a CustomScrollView; inspect stream delivery and lazy sliver visibility before changing production query behavior.
6. Home Stats dock navigation test timed out; the test binding then reported `!inTest` because the previous widget test exceeded the ten-minute test timeout. Verify route transition and teardown after fixing the preceding Home test.
7. Tags create/persistence test reached the DB assertion but read zero rows.
8. Tasks create/persistence test reached the DB assertion but read zero rows.

The regression log reports repeated Drift debug warnings that the same database executor appears to have been opened by multiple `AppDatabase` instances. Stack traces point to `test/trash_screen_test.dart` database construction (including line 147). This is actionable and still unresolved. Do not hide the warning; audit executor ownership, test setup/teardown and any shared executor reuse. Each test should own one isolated in-memory executor and close its database after unmounting its widgets.

### Source review at this head

- Re-read `docs/FEATURE_SPECIFICATION.md` and `docs/UI_FUNCTIONALITY_AUDIT.md`.
- Fetched and reviewed exact-head source for `home_screen.dart`, `tags_screen.dart`, `tasks_screen.dart`, `about_screen.dart`, `archive_insights_screen.dart`, `app/providers.dart`, `database.dart`, generated Drift source, and the affected About/Home/feature-workflow/Trash tests.
- Home uses a Drift `StreamBuilder` over active notes; note cards are inside a lazy `SliverList`. The Stats dock callback is `context.go('/insights')`, and Archive Insights app-bar title is `Archive insights`.
- Tags save callback awaits the dialog route completion then calls `databaseProvider.saveTag`; Tasks save callback awaits the dialog route completion then calls `AppDatabase.saveTask`. Database methods validate and write rows. The widget tests currently use route interaction and then query the DB; trace the actual dialog result and async save callback before modifying assertions.
- About source contains three `NeoBrutalistPanel` widgets in a lazily built ListView. The panel-count failure is likely a test viewport/lazy-child assumption, not evidence that the privacy panel was removed.
- Database schema remains version 6. No schema migration or user-data operation was performed.

### Current build artifact for this exact SHA

- Artifact ID: `16136402026`
- Artifact name: `MindVaultArchive-debug-322-b507c3f7774d9d2de82e645c031ac2b07b769a7d`
- Size: `100,768,069` bytes
- Artifact SHA-256 digest (uploaded ZIP): `07153aa5644464c627857e6d5d969b5d5a430e084824a923b234fbcc7bf4d2e8`
- Commit recorded in artifact metadata: `b507c3f7774d9d2de82e645c031ac2b07b769a7d`
- Build log confirms `assembleDebug`, non-empty APK check, `installable=true`, build-info generation and artifact upload all succeeded.
- [Artifact page](https://github.com/marufallammahim/MindVaultArchive/actions/runs/47990096699/artifacts/16136402026)

### Warning status

- **Riverpod/analyzer compatibility:** still emits warning during code generation. Resolved analyzer is 6.4.1 (generator language version 3.4.0) while Dart SDK language version is 3.14.0. `flutter analyze` itself is clean. Do not force analyzer 14.7.0 without checking compatibility with the pinned Riverpod generator/build_runner graph.
- **Drift multiple-AppDatabase warning:** reproduced in regression logs, traced to Trash test database construction; root cause not yet isolated.
- **Android Kotlin Gradle Plugin:** Flutter 3.50.0 warns that app module plus `file_picker` and `share_plus` apply KGP and may fail in future Flutter releases. APK currently builds. Check plugin release compatibility and migrate app to built-in Kotlin only as a coordinated, tested change.
- **Dependency constraints:** Pub reports 72 packages with newer versions incompatible with current constraints; no blanket upgrade attempted.
- **Actions/runtime and shell:** current APK job uses `actions/upload-artifact@v6`; inspect all workflow action versions and shell commands during the warning-remediation pass. Current artifact copy and checksum steps succeeded on the hosted Ubuntu runner; cross-platform shell portability has not yet been demonstrated.

### Next implementation order

1. Fix the two persistence workflows (Tags and Tasks) by tracing dialog completion and DB writes; keep persistence assertions.
2. Fix Trash test async polling and isolate each in-memory Drift executor; ensure widget unmount and DB close happen on every path, including failure.
3. Fix Home test's lazy sliver visibility and Stats route test teardown; confirm the actual production route remains correct.
4. Fix Settings' 85-pixel narrow-width overflow in production UI and add a regression assertion at the failing viewport.
5. Correct About test to verify the privacy panel after scrolling rather than counting unbuilt lazy children.
6. Re-run all tests and inspect full logs; only then consider Drift warning remediation complete.
7. Resolve Kotlin and Riverpod compatibility warnings in small dependency/platform steps.
8. Re-run all three required workflows on the new identical latest SHA and verify a new APK artifact; this current artifact only validates `b507c3f7774d9d2de82e645c031ac2b07b769a7d`.

Project remains incomplete. All-route accessibility/runtime acceptance, complete local-feature end-to-end coverage, actionable warning remediation, and physical-device install/screenshot QA remain open. External sync, collaboration, AI, OCR, biometrics, reminders, recurrence, calendar and habits remain not implemented/blocked as documented in the Feature Specification.
