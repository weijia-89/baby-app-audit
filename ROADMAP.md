# Roadmap

## Capture-fidelity sprint  -  Current (opened 2026-11-08)

**Source:** the stage 4 decision canon, `stage4_reconcile_20261108_ingest.md`, kept outside this repo. The IDs below (CLM-S4-*, G1 to G10, W1 to W9, LM-01 to LM-15) point into that file. Where this roadmap and the canon disagree, the canon wins.

**Goal:** stop printing negatives that the stored records cannot support, and build the records that could support one.

**Rules from the canon charter:**

- **R1** is a PCAPdroid per-UID capture with no app filter. It is the completeness record.
- **R2** is a host-side emulator `-tcpdump` capture on API 28 or 29, or an in-guest root tcpdump on api29 only. The app cannot skip it.
- **R3** is mitm decryption, used only where the app trusted the test certificate. Never use the PCAPdroid mitm addon in a lockdown window.
- **R4** is `FA-SVC` logcat for analytics that Google Play services sends.
- Verdict classes: V1 decrypted body, V2 TLS to a named host, V3 session or unattributed, V4 static only, V1-GMS a decoded Google upload that names the app. A V3 row is never an app finding.
- A negative needs all ten gates (G1 to G10) to pass, with the flags stored in the verdict file. Until then the public word is untested or inconclusive. Never print "sent nothing", "no data was exchanged", or "silent".

**Already measured (operator, 2026-11-08). Do not reopen:**

- W1 is done. Both 2026-08-14 Clarity captures (BabyCenter, What to Expect) send User-Agent `Dalvik/2.1.0` with "Android 10", which is API 29. Neither User-Agent contains `; wv)`. Both send `Accept: application/x-clarity-gzip`. BabyCenter: 4 Accept, 6 plus 1 JSON Content-Type, 6 User-Agent lines. What to Expect: 3 Accept, 6 plus 2 JSON Content-Type, 1 `application/octet-stream`, 7 User-Agent lines.
- `assets/clarity.js` in both APKs is clarity-js `0.7.1`, sha256 `b6e09b37ffa51fbc3ccb38da7f0d10e72b7f5501a6dd16baeff15a246c684c41`.
- `Amila-silence-tcpdump.pcap` does not store its command. It is Ethernet, snaplen 262144, on the emulator NAT network 10.0.2.0/24 (guest 10.0.2.16, second address 10.0.2.20). That shape matches a host-side emulator `-tcpdump` capture, not PCAPdroid. Its only ping is ICMP echo from 10.0.2.16 to 8.8.8.8: four requests, four replies.
- No production script calls `evaluate_silence`. `tests/test-firebase-silence.sh` is the only caller and passes the flags as literals. The two 2026-08-25 verdict files do not store the flags. Any flag value read from their reason text is an inference, not a stored flag.
- Pull request 82 made `scripts/scan-analytics-pii.sh` match both `upload-asset` and `upload/asset` (line 250). Slice B2 does not repeat that match. B2 owns the marker-body decoder.
- Slice A re-counted the 2026-08-14 Clarity headers and they match the lines above. The What to Expect body is 2,753 bytes. `file` reports a PNG, 71 by 71. The URL path contains `upload-asset`. It does not contain `upload/asset`. `results/adtest-on-scan.json` records one `adtest=on` hit in each of two Baby+ captures, and 0 in every other file it read. A hit count is not a privacy verdict. Pull request 84.

**Prompt vs canon:** the sprint prompt put W4 with the live emulator windows. The canon defines W4 as a search of raw captures already on disk, so W4 runs offline in slice A.

**Prompt vs canon (session 2):** this prompt forbids installing protoc, and canon gate G7 names `gunzip+protoc_raw`. A protobuf body is decoded with the Python standard library, or counted unscannable.

**Prompt vs canon (D2):** the D2 prompt names the What to Expect body as 2,753 bytes, a 71 by 71 PNG. The 2026-11-08 Clarity rule still permits only "content not decoded" and forbids a screen-image claim. This report states the file type and does not say the screen was recorded.

### Slices

One pull request per slice. The operator merges. No slice pushes to main.

| Slice | Outcome a reader can see | Done when | Stop rule | Files | Risk | Runs beside others? | Wave | State | PR |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R | This plan is in the repo | Banned-vocabulary check and deai scan pass on `ROADMAP.md` | Plan only. No code, no verdict change | `ROADMAP.md` | Low | No. Merged. The orchestrator is the only later writer of `ROADMAP.md` | 0 | Done. Merged | https://github.com/weijia-89/baby-app-audit/pull/79 |
| D | `FINAL-REPORT.md` and `README.md` print one verdict table. Each printed claim has its own axis. No unsupported negative and no Clarity sentence past what the bytes show | A new test fails when the two tables differ or when a forbidden sentence appears. `bash scripts/run-tests.sh --check` passes. Each item in the canon reclassification checklist is done or marked already done with the commit that did it | No new negative. Firebase sentences use the canon interim wording ("RTDB hosts only; flags not stored") until slice C lands. Session traffic is never an app finding | `FINAL-REPORT.md`, `README.md`, `results/RESULTS-20260803.json`, `results/RESULTS-20260803.md`, `tests/test-results-artifacts.sh`, one new report-sync test | High: public verdicts change | No. Merged. Slice D2 is the next writer of the report files | 1 | Done. Merged | https://github.com/weijia-89/baby-app-audit/pull/81 |
| B1 | Each committed network-log row is one request shape. It keeps the package header, response-less flows, query names, and an unscannable flag | A failing test comes first for each pipeline-checklist item: flow key, `no_response`, query names with redacted values, fail on a missing package, `body_decoder` and `unscannable`, the `har_dump.py` sidecar and `queryString`, and both asset path forms. Logs are rebuilt only from raw captures on disk. The pull request shows row count and origin split before and after for each rebuilt log (W3) | No new negative from the rebuild. A log without a raw capture stays as it is, and the pull request names it | `scripts/build-network-logs.sh`, `scripts/har_dump.py`, `scripts/scan-analytics-pii.sh`, `results/network-log.schema.json`, `results/network-log-*.json`, `results/analytics-pii*.json`, `tests/test-har-dump.sh`, `tests/test-network-log-redaction.sh`, `tests/test-analytics-pii.sh` | Medium: counts the report cites can change (slice D2 picks them up) | No. Merged | 1 | Done. Merged. `results/analytics-pii-20260803.json` counts 507 request shapes. The report names that count | https://github.com/weijia-89/baby-app-audit/pull/82 |
| C | The Amila and Nubo 2026-08-25 Firebase verdicts come from a saved script that stores its flags and record hashes | A failing test comes first: a data hit with `control_seen` false or `window_profile_done` false returns `not_silent`. The verdict JSON stores both flags, record sha256 values, and the caller path and version. The script also checks Firestore and Storage hosts. New verdict files sit next to the old ones | Use no control host other than the 8.8.8.8 ping unless the records show one. These windows have no per-UID record, so gate G3 fails. The re-derived verdict is untested | `scripts/firebase_silence.py`, one new caller script, `tests/test-firebase-silence.sh`, the Firebase section of `METHODOLOGY.md`. The two rederived verdict files are committed | Medium | No. Merged | 1 | Done. Merged | https://github.com/weijia-89/baby-app-audit/pull/80 |
| A | `METHODOLOGY.md` states what the raw captures show: the Clarity API floor reading (W1), clarity-js 0.7.1, the type of the What to Expect asset upload body (H-4), and whether `adtest=on` appears (W4) | Each fact names its source file and command. The W4 result is committed as sanitized JSON with a tested scanner. No web-view upload claim. The API 28 floor stays untested | No raw bytes committed. A body that does not decode is written as "not decoded" | `METHODOLOGY.md` (Clarity and emulator-condition parts), one new scanner and its test, one new results JSON | Low | No. Merged | 2 | Done. Merged | https://github.com/weijia-89/baby-app-audit/pull/84 |
| B2 | Each marker-scan report says which decoder read each body and how many bodies it could not read | A failing test comes first: a gzip body sent with `Accept: application/x-clarity-gzip` is decoded and a planted marker is found. A protobuf body is decoded raw with the standard library or counted unscannable. The strict checker rejects a negative without the count | No new tool install. The eight committed reports are regenerated only to add the fields. Their verdict strings stay the same. Do not repeat the asset-path match from pull request 82 | `scripts/scan-synthetic-baby-data.sh`, `scripts/har_postdata.py`, `scripts/check-marker-scans.py`, `results/synthetic-baby-data.schema.json`, `results/marker-scans/*.json`, `tests/test-synthetic-baby-data.sh`, `tests/test_har_dump_postdata.py` | Medium | No. Merged | 2 | Done. Merged | https://github.com/weijia-89/baby-app-audit/pull/85 |
| E | Every new capture window writes a manifest next to it. Older windows get a backfilled manifest that says `unknown` where no record holds the value | A failing test comes first: the harness writes every canon manifest field. A schema validates the manifests. Each backfilled value names the record it came from, such as a captured User-Agent. `run-tests.sh --check` validates the manifests | No emulator run. No invented field. Does not edit `RESULTS-20260803.json` or CI workflow files | `scripts/run-tests.sh`, one new manifest schema, `results/capture-manifests/*.json`, one new test, the manifest parts of `APK_PRIVACY_TEST_HARNESS.md` and `METHODOLOGY.md` | Medium | No. Merged | 2 | Done. Merged | https://github.com/weijia-89/baby-app-audit/pull/86 |
| D2 | The report, README, changelog, and method carry the results of slices A, B1, B2, C, and E, including the 507 request-shape count | Same tests as slice D, re-run after those merges | This is the only docs pull request for the wave. No new negative. No axis change | CHANGELOG.md, README.md, FINAL-REPORT.md, METHODOLOGY.md, ROADMAP.md, CONTEXT.md, APK_PRIVACY_TEST_HARNESS.md | Medium | No. Merged | 3 | Done. Merged | https://github.com/weijia-89/baby-app-audit/pull/88 |
| F | Live windows W5 to W9 | See the table below | One window at a time on a visible emulator. Never in parallel. Shut the emulator down when the window ends | Evidence tree only | High: device state | No | Operator | Not run | - |

**Merge order and conflicts:** R, D, B1, A, B2, E, C, and D2 are merged. Code slices do not edit the changelog or the other shared docs. Do not rebase a pushed branch and do not force-push. Changelog versions stay D 4.7.0, B1 4.7.1, C 4.7.2, A 4.7.3, B2 4.7.4, E 4.7.5, D2 4.7.6.

### Live windows (slice F)  -  Not run

| Window | What it settles | Blocker | Smallest unblock |
| --- | --- | --- | --- |
| W5 API 29 control batch (R1, R2, R3 over SOCKS5, R4, lockdown on, `captive_portal_mode 0`) | Firebase upload delay on this AVD, the R4 line format, the G5 allow-list, lockdown with R3 | PCAPdroid is not installed. Installing a new third-party APK needs operator approval of its source and hash | Approve a PCAPdroid build and a control app |
| W6 API 28 host `-tcpdump` control | Whether R2 is valid on the Play image (G2 for API 28) | Needs `apk-test-play` restarted in a visible window with `-tcpdump`, then one request from the guest to a unique host | Operator time at the emulator. No new install |
| W7 dart:io trust control on api29 | Whether a dart:io app trusts the system CA (Dart doc vs OWASP) | No Flutter test app and no toolchain chosen | Pick or build a small dart:io test app |
| W8 Pebbi full R1 window on api29 | A Pebbi verdict that passes or fails the gate | Needs W5 to prove R1 on api29 first | W5 |
| W9 platform Cronet proxy behavior | The Cronet leg of the falsifier | The canon says API 29. Android documents platform `HttpEngine` from API 34, so neither AVD may have it (not checked on these images) | Check the API 29 image for `android.net.http.HttpEngine`, or choose a newer image |

MimiLog stays closed until the operator clears the Google account review on the test account.

## Sprint 1  -  Done

- Live data collection pipeline with schema-valid output
- Harness restructure with FOSS tags
- App expansion to 16+ candidates with skeleton entries
- Research prompts and shared output schema

## Sprint 2  -  Done

- Tier 1 app full test runs with live captures
- Automated schema enforcement in CI
- FOSS path validation for BabyBuddy

## Sprint 3  -  Done

- Wearable ecosystem deep-dive (Owlet)
- Dark pattern detection automation - archived; no longer part of the current plan
- Cross-app data comparison

## Sprint 4  -  Done  -  Testing Phase

**Goal:** Systematically test all candidate apps in bursts, applying Sprint 3 criteria to both new and previously tested apps.

### Burst 1  -  Done
- Re-audit original 4 apps (Nurture Lock, Nubo, Pebbi, Baby Buddy) with new Sprint 3 criteria
- Validate harness on known targets before expanding
- Archived static dark-pattern scans: nurture-lock (2), nubo (3), pebbi (2). No new dark-pattern search is planned.
- Decode traffic reports generated for all native apps
- Cross-app comparison: comparison-burst-1.json

### Burst 2  -  Partial (3 of 5 apps tested, 2 backburner)
- Tier 1 apps: BabyTrack (backburner), Amila (done), Wachanga (dropped: wrong category)
- Privacy-first batch 1: Baby Daybook (done), Baby+ (done), Cradle (backburner)
- Archived static dark-pattern scans: amila (3), baby-daybook (2), baby-plus (3). No new dark-pattern search is planned.
- Cross-app comparison: comparison-burst-2.json (3 apps, 0 shared trackers, shared mechanism: Firebase)
- Baby+ tested with older v2.0.10 (current v3.2 ships armeabi_v7a-only, incompatible with arm64 emulator)

### Burst 3  -  Dropped (no privacy/offline claims)
- All 5 Tier 2 apps (NighP, Milli, Baby Connect, SNUGL, Talli Baby) dropped: none make privacy or offline promises

### Burst 4  -  Partial (1 of 2 apps tested, 1 backburner)
- MimiLog (tested): the listing says fully offline, no ads, no signup. The kept launch capture holds one unattributed measurement call. The offline claim is untested under the 2026-11-08 canon (CLM-S4-04)
- Dymn Baby (backburner): APK not on APKPure or F-Droid; pending GitHub release
- Dropped: LunaTracker (WebDAV/cloud), Sara Baby Tracker (Firebase sync)

### Burst 5  -  Done
- Nara (complete privacy, no data sold)
- Heartful Baby (HIPAA-compliant, never sell data)
- Pixy (bank-level encryption, HIPAA compliant)
- Dropped: BabyLog (iOS only), Nestling (iOS only), Nurture Lock variant (already tested in Burst 1)

### Burst 6  -  Dropped (no privacy/offline claims)
- All 5 wearable/IoT apps (Owlet Sock, Owlet Cam, Nanit, Miku, Snuza) dropped: none make privacy or offline promises

### Backburner  -  Play Store-only or unavailable apps
Apps that make privacy/offline claims but cannot be acquired via APKPure or F-Droid. Require Google account on emulator or manual APK download to test.
- **BabyTrack** (com.sociodigitals.babytrack): claims offline, encrypted, no ads. 0+ downloads. Solo dev (Indonesia). Not indexed by AppBrain or AppStoreSpy.
- **Cradle** (com.creatorlane.cradle): claims privacy-first, encrypted at rest, no data sold. 130 total downloads (8/month). Brand-new app (Aug 2026).
- **Dymn Baby** (com.dymnstudio.dymn-baby): MIT license, fully offline. APK not on APKPure or F-Droid. Pending GitHub release download.

**General rule:** Any future app that can only be acquired from the Play Store (not on APKPure, F-Droid, or other mirrors) goes to backburner. The operator must either (a) add a Google account to the emulator, or (b) manually download the APK from a browser and place it in `apks/`. Neither option blocks the rest of the testing pipeline - only APK acquisition.

### Final Report and Publication  -  Planned
- Synthesize all burst findings into final report
- Publish methodology and open-source the tool

## Network capture sufficiency audit - 2026-08-15

**Goal:** Verify raw network capture exists for every app in the testing plan.

**Findings:**
- Apps with raw .mitm captures present: Pregnancyplus, Nanit, Heartful Baby, Bellybloom, Nara, Pixy, WhatToExpect, Babycenter.
- Apps with only decode-level evidence, no raw capture: Nurture Lock, Nubo, Pebbi, Baby Buddy, Amila, Baby Daybook, Baby+, MimiLog.
- Evidence inventory warns: decode-traffic files for nurture-lock, nubo, pebbi, baby-daybook, mimilog are rotted with empty flow list; raw captures are gone.
- Synthetic baby-data transmission test cannot be completed for apps without raw captures. The scan tool requires raw local capture.

**Action:**
- Later captures covered the apps on this 2026-08-15 list except Baby Buddy and MimiLog. See Sprint 5.
- Do not rerun capture for apps that already have a non-zero `.mitm` and `evidence_source` `raw-replay`.

## Current next step - Synthetic baby data and analytics fanout

**Goal:** Test whether fictional baby data leaves the device and scan every captured analytics or tracking call for PII indicators.

### Analytics and PII fanout (done)

- `scripts/scan-analytics-pii.sh` scans every committed network log, keeps unclassified hosts, and records every sent call with its data categories and assessment limit.
- `results/analytics-pii-20260803.json` is the machine-readable inventory for all 16 apps. Field `calls_scanned` is 507 request shapes. That count is not 507 transmissions.
- High-risk findings (screen capture, screen-image upload, contact data, auth tokens, device identifiers) are bolded in the Final Report.

### Synthetic baby-data transmission test (in progress)

**Goal:** Prove or disprove that entered baby data leaves the device, and to which recipient.

- Fictional profile is fixed: "Privatia Rigatoni", born 2026-03-14 at 6 lbs 8 oz, with sentinel feeding (482 mL), sleep (777 min), and diaper (1234 g) values. The profile and its marker strings are in `results/synthetic-baby-profile.json`.
- `scripts/scan-synthetic-baby-data.sh` greps the raw local capture (`.mitm` or `decode-traffic-*.json`) for the marker strings and reports which fictional values appear in a request body, a response body, or a request URL, with the recipient host, path, method, and status. It emits no adjacent body content, so the report is safe to commit. Commit that report as `results/marker-scans/<name>.json`. `scripts/check-marker-scans.py` rejects an absolute path. `results/synthetic-scan-*.json` stays off git. A `no_transmission_detected` row means the markers were not observed in that window under that scan. It does not mean the app never sends the value.
- The committed marker-scan inventory is 12 files under `results/marker-scans/`: `amila-20260817.json`, `amila-20260825.json`, `baby-daybook-20261004.json`, `baby-plus-20260816.json`, `baby-plus-20260819.json`, `baby-plus-20260821.json`, `baby-plus-20260825.json`, `mimilog-20261004.json`, `nubo-20260818.json`, `nurture-lock-20261004.json`, `pebbi-20261004.json`, and `pebbi-profile-20261004.json`. PR 66 committed the five 2026-10-04 reports. Pull request 89 committed four reports from captures on disk. The other three committed files are `amila-20260825.json`, `baby-plus-20260816.json`, and `baby-plus-20260821.json`.
- The committed, sanitized network logs are NOT searched: their bodies are redacted, so the fictional values would be invisible there. Only the raw local capture can show exfiltration.
- Procedure is documented in `METHODOLOGY.md` (Synthetic baby-data transmission test).

**Backfilled inject and limited options (rule, 2026-08-24):** When we return to an app for a later inject, re-scan, or article picture pass, follow the same bar as a first pass:

1. Prefer profile sentinel values when the UI accepts them.
2. When a field only offers a short list (chips, pickers, units), pick from those options. If the preferred sentinel will not stick, keep the value that sticks.
3. Write the exact number or unit that was saved into `FINAL-REPORT.md` (and this roadmap row when it is the live note).
4. Scan the raw capture for that exact string as well as the usual profile markers. Say whether those strings left the device.
5. A fixed target (for example Nubo formula-per-click 90) is not required for a finished inject. Missing a preferred chip is not an unfinished test when the stuck value is recorded and scanned.
6. Pairip CLOSE, Play stub blocks, and native Pairip crashes stay environment blockers. They are never privacy PASS or FAIL.

Example: Nubo 2026-08-23 entered formula-per-click **15** (90 did not stick). That value is what to name and search for. Backup Now finished on 2026-08-24 (last backup time `08/24/2026 18:49:05` after GMS Continue).

**Status:** Profile, scan tool, and unit test are committed. Twelve committed marker-scan reports exist under `results/marker-scans/`. Remaining launch-only windows stay operator runtime. PR 49 merged the limited-picker rule into `AGENTS.md`, `METHODOLOGY.md`, and the Nubo live notes.

**Success criterion:** Every app exercised with the fictional profile has a verdict in the Final Report: `transmission_observed` (a marker left the device, with recipient) or `no_transmission_detected` (the markers were not seen in that window). A `no_transmission_detected` result from a mitm-only window is untested as a negative until G1 to G10 pass (CLM-S4-04). When the entered amount or unit differs from the profile sentinel, the report also names that entered value and whether it left the device.

### Queue after PR 51 (2026-08-24)

| Slice | Scope | Status |
| --- | --- | --- |
| D | Pairip / Play stub tooling-only: docs and harness messaging so Pairip CLOSE and Baby Daybook native crash are never read as privacy PASS/FAIL. No fake verdicts. | Done (PR 50). |
| Nubo Backup Now | Optional live pass: finish or document GMS consent. Formula 90 optional; **15** already counts. Shut qemu when the pass ends. | Done (PR 51). Last backup time `08/24/2026 18:49:05`. |
| Sprint 5 | Legacy re-capture and evidence parity (see section below). | Done with two standing exceptions (2026-10-24). Baby Buddy and MimiLog stay `session-summary`. |

### Per-app injection flows (automated, in progress)

**Goal:** every app gets a reusable, committed flow (`scripts/inject-config/<package>.json`) that drives its onboarding to enter the synthetic profile and taps save so the markers actually transmit. Built from a **one-time UI/UX capture** so we never re-drive the app by hand.

**Repeatable workflow (wired into `run-tests.sh --live` via `inject-synthetic-profile.py`):**
1. **Baseline** - capture launch traffic with no data entered; build the sanitized network log. (`results/<slug>-test-<date>/artifacts/captures/<slug>.mitm` -> `network-log-<slug>.json`)
2. **UI/UX capture** - `scripts/capture-uiux.py <package>` walks the onboarding and records every screen's `uiautomator` dump + screenshot under `results/<slug>-test-<date>/artifacts/uiux/screenN.xml|.png`. One-time, reusable artifact.
3. **Build flow** - read the captured dumps/screenshots and write `scripts/inject-config/<package>.json` with a `steps` list (tap_text / fill / wait) that reaches the baby-profile form and taps save.
4. **Inject + capture + scan** - `run-tests.sh --live` runs the flow while mitmdump + proxy are live; `scan-synthetic-baby-data.sh` gives the real verdict.

**Per-app status (Batch 2 = pebbi, amila, baby-daybook, baby-plus, mimilog):** every `no_transmission_detected` cell below comes from a mitm-only window. Each is untested as a negative under the 2026-11-08 canon (CLM-S4-04, LM-01).

| App | Package | Baseline | UI/UX | Flow | Verdict |
|-----|---------|----------|-------|------|---------|
| Pebbi | com.pebbi.android | done | 2026-08-17: Pairip CLOSE on cold start. Appium warm path: Welcome, units, Add New Baby (name EditText + date picker + icon gender). No WebView. 2026-10-10: on 4.4.1 the flow is Welcome -> Start Logging -> name -> wheel-picker Date & Time of Birth -> Boy/Girl -> Save Baby -> dashboard | 4.4.1 recipe proven step by step on the AVD (no config file yet): DEL-clears the field, "Privatia%sRigatoni" types with the space escape, DOB wheel drags down twice then taps the month row, day taps one row below the line | 2026-10-04 two windows: `no_transmission_detected`. 2026-10-10: profile saved with the sentinel DOB 2026-03-14 (OCR-verified); capture window on `apk-test-api29` after the store repair: mitm saw only Google/Play infrastructure (8 flows, zero Pebbi flows, sentinel markers absent), but a root tcpdump soak on the same AVD caught DNS and TLS to `app.pebbi.co` (the maker's own backend) plus `firebase-settings.crashlytics.com` lookups on cold start. The app ignores the system HTTP proxy, so the traffic is real and its contents stay unread (TLS, no decryption). Not a clean-silence claim |
| Amila | com.amila.parenting | done | 2 native EditText (Baby name, Birthday) + 16+ checkbox + Done | built + validated (`inject-config/com.amila.parenting.json`) | 2026-08-25 live recapture: `no_transmission_detected` (name on home; profile sync still login-gated). Recipe taps reported ok; form shots still showed the form until home opened. |
| Baby Daybook | com.drillyapps.babydaybook | done | 2 native EditText (same layout as Amila) + 16+ checkbox + Done | rewritten + validated 2026-10-04 (`inject-config/com.drillyapps.babydaybook.json`, 16 steps: profile form, Girl, save, sync, units, permissions, paywall close) | 2026-10-04 live capture: `no_transmission_detected` (profile in local SQLite; home shows **Privatia Rigatoni**) |
| Baby+ | com.hp.babyapp | done | Logged in. About You (2026-08-16 and 2026-08-21). About Baby name + Girl + DONE. Then MainActivity Important Update (GO TO PLAYSTORE). Gender TalkBack dump still has no Boy/Girl nodes; Girl is in a PopupWindow | Recipe taps spinner then Girl then `done_button` (`inject-config/com.hp.babyapp.json`) | `transmission_observed` on About You PUT (`firstName` to maker server) in both `Baby+-about-you.mitm` (2026-08-16, 1 flow) and `BabyPlus-about-you-full.mitm` (2026-08-21). Re-scan after HAR `postData` fix (2026-08-23). 2026-08-19 upgrade soak still `no_transmission_detected` (name only in a maker **response**; About You not on screen that day). Force-upgrade still blocks home. |
| MimiLog | com.mimiapp.mimilog | done | Native Flutter. Create profile then Dashboard. Labels in `content-desc`. No Google. Package has no `INTERNET`. | onboarded recipe `inject-config/com.mimiapp.mimilog.json` (Bottle 482 mL, `dismiss: false`) | no_transmission_detected on system HTTP proxy (0 flows). Play license is not a baby-profile upload. 2026-10-04: capture window held by the Play license gate; permission dump kept in `results/mimilog-test-20261004/artifacts/logs/`. 2026-10-10: the sideloaded v1.0.0 build fails the license check even with a working store; reinstalling through the store is blocked by Google's "Complete account setup / Review your account" hold on the fresh test account, so the window stays closed until the operator finishes that review |
| Nurture Lock | com.angry.shark.studio.nurturelock | done | 2026-10-04: full-screen hint, name form (default "Baby" cleared with key events), reminders declined, home | built 2026-10-06: `inject-config/com.angry.shark.studio.nurturelock.json` (focus field, DEL x6, fill name, hide keyboard, Let's go, Not now); revalidated on a fresh launch | 2026-10-04: `no_transmission_detected` on the 70-flow capture; home shows **Privatia Rigatoni** |
| Nubo | com.clicksie.nuboapp | done | 2026-08-17 create profile; 2026-08-18 home timers + Logs | built (`inject-config/com.clicksie.nuboapp.json`): start/stop milk L/R, sleep, pump; bottle/pee/poop taps; NoteActivity save | no_transmission_detected on 15-flow 2026-08-18 soak (emulator-wide proxy). 0-byte 2026-08-17 file kept. 2026-08-24 Backup Now finished in UI (Drive consent Continue); no new `.mitm` (proxy `:0`); not Firebase-silence |

**Validation result (2026-08-16):** the injector + per-app `steps` flows are proven end-to-end on Amila and Baby Daybook - they fill the baby name, check the 16+ box, tap Done, and the capture + scan report the correct `no_transmission_detected`. Those two apps keep the profile local and only sync after account login. A Google account is on the emulator. Baby+ Google login succeeded with the proxy off. Baby+ **DONE** (2026-08-19): Girl is not in the uiautomator dump. Open the spinner, tap the lower popup row, then DONE. Pebbi (2026-08-17) is native after Pairip, not WebView login. Cold start needs a real Play Store license, not the API 29 stub. Nurture Lock on this AVD is Pairip CLOSE only. Nubo 1.4 is installed from `apks/nubo.apk`. Profile saved 2026-08-17. Full activity inject 2026-08-18 (see table). MimiLog (2026-08-17) does not need Appium.

Note: the earlier generic heuristic injector still works for apps whose onboarding form is reachable from launch, but the per-app `steps` flows are what make the verdicts meaningful and repeatable (no re-driving the app by hand).

## Sprint 5  -  Done with two standing exceptions  -  Legacy re-capture and evidence parity

**Status (2026-10-24):** Done with two standing exceptions. Fourteen of sixteen apps are `raw-replay` on the capture each row names. Baby Buddy stays `session-summary`; the PASS is the Django web session. MimiLog stays `session-summary` until the Google account review on the test account clears. Keep zero-byte `.mitm` files.

**Goal:** Bring the apps that `results/RESULTS-20260803.json` still marks `session-summary` up to the same committed evidence depth as the `raw-replay` apps. After the 2026-08-25 overnight batch, five names remained: MimiLog, Nurture Lock, Pebbi, Baby Buddy, and Baby Daybook. After the 2026-10-04 Play-enabled recapture, two remain: Baby Buddy and MimiLog. This section names priorities. It does not invent a privacy PASS or FAIL.

**What is true on disk vs in RESULTS (2026-08-25, this machine):** Amila, Nubo, and Baby+ joined the `raw-replay` set today. Nubo was promoted by replaying its preserved 2026-08-03 launch capture. Baby+ was promoted after a live finished-profile recapture that needed a system-store mitm CA reinstall first (`-writable-system` boot; two 0-byte same-day attempts are kept). MimiLog hit a Pairip license dialog CLOSE-loop on cold start, for the installed build and an archived-build sideload test, so it stays `session-summary`.


### Strict Firebase-silence protocol + BLE pairing attempt  -  Run 2026-08-25
- New tooling: `scripts/firebase_silence.py` (tested, CI-wired) checks part of the METHODOLOGY bar. It checks RTDB hosts only, takes no UID, and trusts flags its caller passes in. No saved production caller computes those flags (CLM-S4-11). Slice C of the capture-fidelity sprint fixes this.
- **Nubo pair attempt** (`nubo-test-20260825`): drove Settings -> Devices -> Add a Nubo through both location permission dialogs (fine + background granted). Terminal state is the app's own "Pairing guide - press and hold Connect" screen: no physical device exists on the emulator. Capture: 27 flows including a NEW first-party host `appserver-prod.nubo.clicksie.io`; synthetic scan clean; zero Firebase endpoints in either record (verdict inconclusive-by-window, recorded).
- **Amila finished-profile window** (`amila-test-20260825-silence`): the verdict file says `silent_in_window` for Firebase DATA endpoints, with telemetry present (logging, measurement, config). The file stores no flags, and no saved script computed them, so the Amila Firebase negative is untested (CLM-S4-11). Slice C re-derives it.

### Full-depth class re-audits  -  Done 2026-08-25
- **Baby+** moved minor -> major (PR-pending): finished-profile replay shows Facebook Graph calls plus the SDK in the APK (87 dex hits), a Philips install register with installation ID, and Google ad hosts; the 2026-08-21 capture holds the one observed parent-name PUT.
- **Amila** stays minor at 95 confidence: all 13 flows are Google/Firebase endpoints, zero third-party vendors in the fanout, zero tracker strings across the archived APK's dex files, marker-clean.

### Play-store unlock slice  -  Done (flash 2026-09-20; recapture 2026-10-04)
- PR 55 merged the harness (2026-08-25): `scripts/gapps_state.py`, `scripts/playstore-setup.sh`, and both deterministic suites now run in CI.
- Flash done 2026-09-20: operator-supplied OpenGApps pico zip (local MD5 matched the published digest), Phonesky 30.3.21 pushed, privapp whitelist crafted from the real system_server crash message (PR 60). Pairip probe passed first try for all four apps.
- AVD fleet now has two test images: `apk-test-api29` (rootable, API 29, writable system; hosts the mitm system CA `c8750f0d.0`) and `apk-test-play` (API 28 `google_apis_playstore` image, boots only WITHOUT `-writable-system`, production build: no root, no system CA). api29's Play Store was restored 2026-10-10: the operator-supplied APKMirror Phonesky 30.3.21-21 APK was pushed to `/system/priv-app/Phonesky/` and re-enabled with `pm install-existing`, so the pure system store now passes the Pairip license for sideloaded apps (Pebbi 4.4.1 verified). Three traps recorded: (a) do NOT graft the api28 53.4.34 data-app store onto api29, its LicensingService crashes with `MANAGE_USERS` and the UI renders blank; (b) after any store uninstall run `pm install-existing --user 0 com.android.vending` so the system build wins again; (c) reboot api29 only with the HTTP proxy off, a reboot against a dead mitmdump breaks GMS check-in and license starts failing (fix: fresh `android_id` plus `pm clear com.google.android.gms`).
- Recapture done 2026-10-04: Baby Daybook full inject to home with the profile (recipe rewritten, 16 steps), Nurture Lock onboarding to home, Pebbi form reached (date-of-birth field took no input, profile not saved), MimiLog capture window held by the Play license gate (no Google account sign-in approved).
- 2026-10-10: Pebbi 4.4.1 installed from the real Play Store on `apk-test-play` (account `thebabyaudit@gmail.com` added on-device, payment prompt skipped). The date-of-birth wheel picker works and the full profile saved (Privatia Rigatoni, born 2026-03-14 18:30, Girl), OCR-verified at "All Set!". The APK was extracted to `apks/com.pebbi.android-4.4.1.apk` (gitignored). The transmission capture did not complete on that image (no system CA on api28, and the user-CA path is blocked by the device lock). It ran later the same day on api29 after the store repair. `pebbi-4.4.1-full.mitm` is 109 KB, 8 flows, all Google and Play, no Pebbi flows, no sentinel markers. The Play-image OCR time above is 18:30. Changelog 4.6.31 records the api29 inject as 22:25. A root tcpdump soak right after saw DNS and TLS to `app.pebbi.co` and a `firebase-settings.crashlytics.com` lookup on cold start. We did not read the TLS. The 115 KB license-only capture is still at `results/pebbi-test-20261010/artifacts/captures/pebbi.mitm`.
- Goal: pass the Pairip license check on MimiLog, Pebbi, Nurture Lock, and Baby Daybook by putting a real Google Play store on the rootable test emulator (operator approved 2026-08-25), while keeping root so captures stay readable.
- Scope guard: only the four blocked apps run on the playstore-enabled snapshot. No full retest of already-promoted apps; their verdicts describe captured sessions and stay valid. Any result from the new stack is tagged as captured on a playstore-enabled image.
- Safety: `scripts/playstore-setup.sh` refuses system changes without a `pre-gapps` snapshot, verifies zip checksums before install, and re-checks the mitm CA after reboot. Deterministic classifiers live in `scripts/gapps_state.py` with fixtures from real sessions (`tests/test-gapps-state.sh`, runs in CI).

| App | RESULTS `evidence_source` | Kept `.mitm` on this machine | Sprint 5 note |
| --- | --- | --- | --- |
| Nurture Lock | raw-replay (2026-10-04) | `nurture-lock-test-20261004` (`nurture-lock.mitm`, 70 flows); `nurture-lock-test-20260803` (136052 bytes) kept | Recaptured on the Play-enabled image: onboarding to home with the profile. RevenueCat is in the window. Log origin is session. Marker scan `no_transmission_detected`. |
| Nubo | raw-replay (2026-08-25) | Replay of `nubo-test-20260803` (94146, 11 flows). Soak `nubo-test-20260818-soak` (628913) kept. Zero-byte `Nubo.mitm` (2026-08-17) and `Nubo-backup-google.mitm` (2026-08-23) kept. | Promoted by replaying the preserved launch capture; Firebase Installations row has origin `app`. Backup Now finished in the app UI (PR 51). Not Firebase-silence. |
| Pebbi | raw-replay (2026-10-04) | `pebbi-test-20261004` (`pebbi.mitm` 51 flows, `pebbi-profile.mitm`); earlier `pebbi-test-20260816` and `pebbi-test-20260817` (largest `Pebbi-profile.mitm` 386435) kept. 2026-10-10 files are kept and are not the committed `flow_file` | 2026-10-04: date field took no input, profile not saved, marker scan `no_transmission_detected`. 2026-10-10: profile saved, mitm had no Pebbi flows, tcpdump saw `app.pebbi.co`, TLS unread. Class stays major on the 51-flow file. |
| Baby Buddy | session-summary | `baby-buddy-test-20260803` (2265 bytes) | Web PASS stays the Django capture. Companion pictures exist (PR 48). Not a new privacy capture. |
| Amila | raw-replay | `amila-test-20260825` (`Amila.mitm` 106226 bytes). Earlier `amila-test-20260816` and `amila-test-20260817` kept. | Live inject 2026-08-25. Name **Privatia Rigatoni** on home. Scan `no_transmission_detected`. Network log rebuilt. Not Firebase-silence. |
| Baby Daybook | raw-replay (2026-10-04) | `baby-daybook-test-20261004` (`baby-daybook.mitm`, 132 flows); earlier `baby-daybook-test-20260816` and `baby-daybook-test-20260817` kept | Full inject to home with the profile (recipe rewritten). Local SQLite holds the name. Marker scan `no_transmission_detected`. |
| Baby+ | raw-replay (2026-08-25) | `baby-plus-test-20260825` (`BabyPlus-final.mitm` 1373381, 40 flows). Zero-byte `BabyPlus.mitm` and `BabyPlus-retry.mitm` from 2026-08-25 kept; they predate the CA reinstall. Earlier `20260816`, `20260819`, `20260821` kept. | Live finished-profile recapture (name Privatia Rigatoni twice, gender Girl). Install register POST to Philips server plus Facebook and Google ad hosts. Name PUT not seen leaving today; the 2026-08-21 capture saw it once. Force-upgrade gate did not appear this run. |
| MimiLog | session-summary | `mimilog-test-20260816` (7771). Zero-byte 2026-08-17 files and 0-byte `MimiLog.mitm` from 2026-08-25 kept. | 2026-08-25: Pairip `LicenseActivity` shows "Something went wrong" and CLOSE-loops on cold start. Same on the archived xapk after a sideload test. Network log rebuilt from the kept capture; manifest declares no `INTERNET`. Pass mark unchanged, evidence text refreshed. |

Baby Buddy is still `session-summary`. The PASS is the Django web session. MimiLog is still `session-summary`. Changelog 4.6.31: store reinstall waits on "Complete account setup / Review your account". The package declares no `INTERNET`. The license dialog is an environment fact.

### Legacy re-capture
- 2026-10-04: Baby Daybook, Nurture Lock, and Pebbi moved to `raw-replay`. Network logs, the analytics fanout, and the Final Report blocks were rebuilt in that slice. Baby Buddy and MimiLog are still `session-summary`.
- If the MimiLog account hold clears, run the harness on that app. Keep `results/<app>-test-<date>/artifacts/captures/*.mitm`, including zero-byte files.
- Expected caveat: current APK versions differ from the tested builds (for example Baby+ v2.0.10). Record the tested APK hash in RESULTS and note version drift in the report. If archived APKs exist locally, prefer them for continuity.
- After each capture: run `scripts/build-network-logs.sh` to produce enriched network logs, then re-audit `privacy_class` at full depth. Amila and Baby+ can still change class after a full replay, the same way Nanit and Pregnancy+ did. That is a later change.
- After each capture: run `scripts/scan-analytics-pii.sh` to inventory analytics and PII-bearing calls, including unknown hosts.
- Update `RESULTS-20260803.json` `evidence_source` from `session-summary` to `raw-replay` only after that replay. Then refresh the Final Report blocks. Re-run unit tests, evidence inventory, and schema validation.
- Done when fourteen apps stay `raw-replay` on the capture each row already names, Baby Buddy stays the web session, and MimiLog stays `session-summary` until its window opens. Keep zero-byte `.mitm` files.

## Final sprint - operator sit-down

One session. Keep the windowed API 29 emulator (`emulator-5554`). Do not restart it headless. Google sign-in: proxy off, then restore `10.0.2.2:8080` before capture.

| Blocker | Why an operator is required | What to do |
| --- | --- | --- |
| Pebbi Play license / Pairip | Resolved 2026-09-20 (store) and 2026-10-10 (build and store repair). | 4.4.1 saved the profile. The api29 mitm file has no Pebbi flows. tcpdump saw `app.pebbi.co`. We did not read the TLS. |
| Nurture Lock Pairip | Resolved 2026-10-04. | Real Play store passed Pairip; onboarding reached home with the profile under the capture proxy. No operator step left. |
| Baby Daybook Pairip native crash | Resolved 2026-09-20 (real Play store) and 2026-10-04 (full inject). | None. |
| Baby+ About Baby gender | Done 2026-08-19. Dump still has no Boy/Girl nodes. PopupWindow frame `[63,971][1025,1219]`; Girl is the lower row. | Recipe updated. About You picture + capture done 2026-08-21 after app-data clear. Force-upgrade still blocks home after DONE. |
| Nubo capture+scan of finished use | Done 2026-08-18 (evening soak). New file only. 0-byte `results/nubo-test-20260817/artifacts/captures/Nubo.mitm` kept. 2026-08-23: Google login for backup with proxy off. Backup Now did not finish that day. Formula stayed at the chip that stuck (15). Preferred sentinel 90 did not stick. 2026-08-24: Backup Now finished after GMS Continue. | Ran inject on `com.clicksie.nuboapp`. The system HTTP proxy stayed up about 21 minutes. The new file has 15 flows and did not grow after 18:58. Those flows are the whole emulator proxy (Play, GMS, YouTube, host control), not Nubo-only. Scan: `no_transmission_detected` (no high/medium name or note marker in a request or URL). 2026-08-23: account picker completed with proxy `:0`. Backup Now then Yes left a spinner and `com.google.android.gms/.signin.activity.ConsentActivity`. 0-byte `results/nubo-test-20260823/artifacts/captures/Nubo-backup-google.mitm` kept. `wlan0` pcap 41518 bytes (no `eth0`). 2026-08-24: proxy `:0`; last backup `08/24/2026 18:49:05`; `wlan0` pcap 1339264 bytes. Entered formula-per-click **15** (90 chip would not stick). Record that value and whether it left the device; do not treat missing 90 as an unfinished inject. This is still not the Firebase-silence bar in METHODOLOGY.md. |

## Screenshots for every prior test

The later public article needs a picture of each step we actually ran, not only Nubo. Keep PNGs under `results/<app>-test-<date>/artifacts/uiux/` (binary `adb exec-out screencap`). Do not commit those files.

**Already on disk (Nubo 2026-08-18, this operator machine only):** `article-01-logs.png`, `article-02-chart.png`, `article-03-device.png`, `article-04-logs-again.png`, plus `after-inject.png` and `after-inject3.png`. These files were not overwritten.

**Captured this slice (gitignored PNGs; binary `adb exec-out screencap`):**

| App | Labeled PNG (under that app's `artifacts/uiux/`) | Notes |
| --- | --- | --- |
| Nubo | soak dir `nubo-test-20260818-soak` plus `nubo-test-20260823` plus `nubo-test-20260824`: `article-home.png`, `article-settings.png`, `article-backup.png`, `article-backup-now.png`, `article-backup-yes.png`, `article-backup-wait.png`, `article-backup-consent-scrolled.png`, `article-backup-consent-bottom.png`, `article-backup-after-gms.png`, `article-backup-done.png` | 2026-08-18 finished inject. 2026-08-23: Google login with proxy off; Backup Now hung on GMS spinner. 2026-08-24: GMS Continue, last backup time set. Formula stayed 15. |
| Amila | `article-home-done.png`, `article-form.png` (2026-08-17 copies). 20260825: `article-launch.png`, `article-after-inject.png`, `article-home-done.png`, `article-home-current.png`, `article-app-home.png` | 2026-08-25 live recapture. Home shows **Privatia Rigatoni**. |
| MimiLog | `article-bottle-save.png` | Copy of the 482 mL bottle log. |
| Baby+ | 20260816: `article-about-baby.png`, `article-launch.png`, `article-relaunch.png`. 20260819: `article-about-baby-girl.png`, `article-gender-required-dialog.png`, `article-gender-icons-unlabeled.png`, `article-gender-popup-boy-girl.png`, `article-upgrade-gate.png`. 20260821: `article-about-you.png`, `article-about-you-filled-full.png`, `article-gender-popup-full.png`, `article-about-baby-girl-full.png`, `article-upgrade-gate.png` | About You captured after `pm clear`. Girl + DONE. Force-upgrade again. |
| Pebbi | `article-pairip-close.png`, `article-form.png`, `article-pairip-close-relaunch.png` | Pairip CLOSE is not a privacy verdict. |
| Nurture Lock | `article-pairip-close.png`, `article-pairip-close-relaunch.png` | Pairip CLOSE is not a privacy verdict. |
| Baby Daybook | `article-pairip-crash.png`, `article-pairip-crash-relaunch.png` | "keeps stopping". Not a privacy verdict. |
| BabyCenter | `article-launch.png` | WelcomeActivity stayed on a white spinner. |
| BellyBloom | `article-launch.png`, `article-pairip-close.png` | Pairip CLOSE on this AVD. |
| Nanit | `article-launch.png` | Get started / Log in. |
| Pregnancy+ | `article-launch.png` | Welcome / account buttons. |
| What to Expect | `article-launch.png` | Stage picker. |
| Heartful Baby | `article-launch.png` | Sideload of `apks/heartful-baby.apk` then "keeps stopping". |
| Nara | `article-launch.png` | Sideload of `apks/nara.apk` then "keeps stopping". |
| Pixy | `article-launch.png` | Sideload of `apks/pixy.apk` then "keeps stopping". |
| Baby Buddy | 20260823: `article-launch.png`, `article-login-form.png` | Sideload of GitHub release `apks/babybuddy-for-android-v2.6.4.apk` (package `eu.pkgsoftware.babybuddywidgets`, version 2.6.4, MIT). First screen is "Login to Baby Buddy" (server URL, login name, password). We did not type a URL or log in. This companion is not the Django web app we audited. PASS still rests on the 2026-08-03 localhost web session. No new privacy verdict. |

**Captured 2026-10-04, Play-enabled recapture (gitignored PNGs; numbered names from confirmed screen flows):**

| App | PNG files (under that app's `artifacts/uiux/`) | Notes |
| --- | --- | --- |
| Baby Daybook | `01-welcome-add-baby.png`, `02-profile-form-empty.png`, `03-profile-form-filled-name.png`, `04-protect-and-sync.png`, `05-units-settings.png`, `06-permissions.png`, `07-premium-paywall.png`, `08-home-with-profile.png` | Full inject steps to home with the profile |
| Nurture Lock | `01-launch-screen.png`, `02-after-hint-screen.png`, `02b-after-hint-repeat.png`, `03-form-typing-attempt.png`, `04-next-screen.png`, `05-name-form.png`, `06-form-filled.png`, `07-reminders-prompt.png`, `08-home-with-profile.png` | Onboarding to home with the profile |
| Pebbi | `01-launch-screen.png`, `03-baby-form.png`, `05-play-store-error-screen.png`, `05b-current-screen.png`, `07-form-filled-name.png`, `08-after-setup.png`, `09-after-complete-setup.png` | Form reached; date field would not take input; profile not saved |
| MimiLog | `01-bottle-record-482ml.png`, `02-dashboard-with-record.png`, `03-feeding-482ml.png` | Offline bottle record before the captured Play-gated window |

**Success for this slice:** every FINAL-REPORT app has a labeled PNG. Baby+ has About You, About Baby, Girl, and upgrade-gate pictures.

**Verified 2026-08-25** with `scripts/uiux_inventory.py --results results --format markdown`: all 16 apps have at least one PNG on disk (258 total, 0 zero-byte). The tool is tested (`tests/test-uiux-inventory.sh`, runs in CI); run it locally for a current count. Backfill rule stays: every new capture session adds labeled PNGs for launch, form, saved state, and any blocker screen.

## App surface and sync-condition coverage (snapshot 2026-08-18)

This is a planning report, not a new privacy verdict. Percents are rough from screens we reached, not from line coverage.

**What most captures actually are:** a first-launch window of about one to five minutes through the system HTTP proxy. That window can show install, ads, and Firebase setup. It does not prove we waited as long as a delayed sync, and it does not prove we hit every button that starts a backup.

**Sync conditions we usually did not trigger on purpose:**

- Wait 15 to 60 minutes idle (many SDKs batch then).
- Background the app, lock the phone, or reconnect Wi-Fi.
- Tap Backup, Restore, Share, Collaborate, or Sign in (except Baby+ Google login for About You).
- Pair hardware (Nubo device, Nanit camera, and similar).
- A packet capture the app cannot skip (needed before any Firebase negative). See METHODOLOGY.md.

**Per-app snapshot**

| App | About how much of the app we used | Finished profile + activity? | Waited for a delayed sync? | Hit the usual sync buttons? |
| --- | --- | --- | --- | --- |
| Nubo | Home timers, Logs, saved note, Settings, Edit profile, Backup & Restore. 2026-08-23: Google account picked with proxy off. 2026-08-24: Backup Now finished after GMS Drive Continue (last backup `08/24/2026 18:49:05`). Chart/Device still from earlier pictures. Not BLE pair. Formula-per-click entered as **15** (preferred 90 did not stick; that is enough when recorded and scanned). | Yes. Inject plus about 21 minutes with the system HTTP proxy still on. The flow file did not grow after 18:58. | 2026-08-18 proxy stayed up. 2026-08-23: 0-byte HTTP-proxy file for backup; small `wlan0` pcap during hung consent. 2026-08-24: proxy `:0`; `wlan0` pcap 1339264 bytes during finished backup. | Opened Backup. Signed in with proxy off. 2026-08-24 Backup Now completed in the app UI. |
| MimiLog | Create profile (earlier), Dashboard Bottle 482 mL, nap 777, note. | Yes, local save. | No. Package has no `INTERNET`. | None. Play license is not a baby-data upload. |
| Amila | Name, birthday, 16+ box, Done. 2026-08-25 home showed **Privatia Rigatoni**. One bottle row appeared during the session (`5s, 8oz`). | Profile save, yes. Full feeding/sleep/diaper suite, no. | Short proxy window after inject (~20s observe plus flush). | Login/sync after account, no. |
| Baby+ | Google login (proxy off). About You parent name + CONTINUE (2026-08-21). About Baby name + Girl + DONE. Then force-upgrade gate. | About You + baby form saved; home blocked by upgrade. | Proxy up about 21 minutes on the upgrade screen after inject. File stayed 589,030 bytes (no growth after inject). | Play Store button not tapped. |
| Pebbi | 2026-08-18 snapshot: Welcome, units, Add New Baby. Complete Setup not saved. Pairip on cold start. 2026-10-04 recapture: form reached. The date-of-birth field took no input. The profile was not saved. 2026-10-10: profile saved on 4.4.1. | 2026-10-04: No. 2026-10-10: profile saved. | No. | No. |
| Nurture Lock | 2026-08-18 snapshot: Pairip CLOSE only. 2026-10-04: onboarding to home with the profile. Home shows **Privatia Rigatoni**. | Yes. 2026-10-04 home with the profile. | No. | No. |
| Baby Daybook | 2026-08-18 snapshot: Pairip native crash. No inject. 2026-10-04: full inject to home with the profile. Recipe rewritten, 16 steps. Local SQLite holds the name. Home shows **Privatia Rigatoni**. | Yes. 2026-10-04 full inject to home. | No. | No. |
| Baby Buddy | Django web audit (2026-08-03) plus Android companion first-launch pictures (2026-08-23). Companion stayed on the login form. Zero app-originated outbound in the web replay. | Synthetic inject not in the live batch. Companion: no server URL, no login. | No designed soak. | Self-hosted web app; no vendor sync by design. Companion would talk to a server you host; we did not connect one. |
| BabyCenter, BellyBloom, Nanit, Pregnancy+, What to Expect, Heartful Baby, Nara, Pixy | First-launch capture only. | No synthetic profile in those windows. | Launch window only, not a 15-60 min idle. | No account, camera, or backup flows in the live inject batch. |

**Final-sprint work from this report**

1. Baby Buddy first-launch pictures are on disk (2026-08-23): GitHub `babybuddy-for-android` v2.6.4 sideloaded on emulator-5554. Login screen only. Did not connect a server. PASS is still the Django web capture, not this companion.
2. Baby+ About You picture and capture are done (2026-08-21). Batch re-scan of preserved `.mitm` after HAR `postData` fix (2026-08-23): only Baby+ About You captures flip to `transmission_observed` (2026-08-16 and 2026-08-21). All other non-zero captures in the tree stayed `no_transmission_detected`. Force-upgrade still blocks home.
3. For Nubo: Google sign-in for backup is done (2026-08-23, proxy off). Backup Now finished 2026-08-24 after GMS Drive Continue (last backup `08/24/2026 18:49:05`). Formula-per-click entered as **15** (preferred 90 did not stick). That entered value is enough under the limited-options rule above; name it and scan for it. `wlan0` pcaps exist; `eth0` is missing on this AVD. The 2026-08-23 0-byte `.mitm` is still kept. Do not treat HTTP-proxy silence or a TLS pcap as Firebase silence.
4. Do not treat a 0-byte file, a 0-flow file, or a short emulator-wide HTTP-proxy file as a Firebase negative. See METHODOLOGY.md.
5. Slice D is merged (PR 50): Pairip CLOSE and Daybook crash are environment blockers, not privacy PASS/FAIL.
