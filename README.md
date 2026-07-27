# Mobile CI/CD Security Pipeline

![Expo](https://img.shields.io/badge/Expo-000020?style=for-the-badge&logo=expo&logoColor=white)
![React Native](https://img.shields.io/badge/React_Native-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![Dependabot](https://img.shields.io/badge/Dependabot-025E8C?style=for-the-badge&logo=dependabot&logoColor=white)
![Snyk](https://img.shields.io/badge/Snyk-4C4A73?style=for-the-badge&logo=snyk&logoColor=white)
![EAS Build](https://img.shields.io/badge/EAS_Build-000020?style=for-the-badge&logo=expo&logoColor=white)
![Maestro](https://img.shields.io/badge/Maestro-FFC107?style=for-the-badge&logoColor=white)

---

# Project Overview

This project demonstrates how a DevOps/security engineer operates a mobile
app delivery pipeline: dependency security scanning, automated cloud builds,
and UI smoke testing, all wired together in CI.

It is a learning/portfolio project, not a production app — the mobile app
itself is deliberately minimal (a single screen with a counter) so the
focus stays on the pipeline around it, not the app's features.

Repo: https://github.com/iampryce/mobile-cicd-security-pipeline

---

# Architecture

```text
Developer
    ↓
git push (main or PR)
    ↓
GitHub Actions: CI workflow triggered
    ↓
Lint (ESLint)
    ↓
Dependency Security Scan (Snyk)
    ↓
EAS Build (Android, main only)
    ↓
Download build artifact (.apk)
    ↓
Maestro Cloud: smoke test against the APK on a real device
    ↓
[Conceptual] Store submission
```

Separately, **Dependabot** scans the npm manifest on a weekly schedule (or
on demand) and opens one pull request per outdated dependency, independent
of the push-triggered flow above.

---


# Engineering Decisions

## Dependabot for baseline dependency hygiene

Cheap, built into GitHub, no external account required. Catches "this is
behind" before anything catches "this is exploitable."

## Snyk for deeper vulnerability scanning

Scans the full transitive dependency tree, not just direct manifest
entries — catches issues nested several packages deep that Dependabot's
security alerts don't reach.

## CI gated on severity, not on zero findings

`security-scan` fails only on Critical-severity findings
(`--severity-threshold=critical`). Two known High-severity issues
(`image-size`, infinite loop) have no fix available upstream — gating on
"any finding" would fail every run permanently with nothing actionable to
do about it. Everything is still visible in the Snyk dashboard; only
Critical blocks the merge.

## EAS Build over local native builds

Compiles a real signed Android APK on Expo's cloud infrastructure — no
local Android SDK, emulator, or signing setup required on the developer's
machine or the CI runner.

## Maestro Cloud over a local/CI-hosted emulator

Runs the UI smoke test against a real device on Maestro's infrastructure,
the same way EAS Build offloads compilation — keeps CI fast and avoids
provisioning an Android emulator on the runner.

## Build + device test scoped to `main` only

EAS cloud builds take minutes and consume a limited free-tier quota.
Running that on every pull request would be slow and expensive; PRs get
the fast lint + Snyk gate, and the expensive build/test stage only runs
once code actually lands on `main`.

## SDK-version pinning as a recurring constraint

Expo Go's public app-store build lags behind the latest Expo SDK release
by weeks (SDK 57 was current, but only SDK 54 was actually installable via
the App Store at the time). This surfaced repeatedly — both Dependabot and
Snyk suggested `expo`/`react-native` upgrades that were declined for this
exact reason. Automated tools don't know about that external constraint;
a human has to apply it.

---

# Project Execution

## Phase 1: Dependency Update PR (Dependabot)

### Activities

* Added `.github/dependabot.yml` (npm ecosystem, weekly schedule)
* Intentionally pinned `axios@0.21.0` (known critical vulnerability) to
  give Dependabot a real finding
* Reviewed and merged the resulting PR

### Validation

```bash
# Repo -> Insights -> Dependency graph -> Dependabot -> "Check for updates"
```

![Dependabot PR merged](screenshots/dependabot-pr-merged.png)

## Phase 2: Dependency Vulnerability Scan (Snyk)

### Activities

* Connected the repo to Snyk
* Ran `snyk test` locally to see raw findings before wiring into CI
* Remediated one real finding: `postcss@8.4.49` (XSS + 2x Directory
  Traversal) forced to `8.5.23` via an npm `overrides` pin
* Added the Snyk GitHub Action to CI

### Validation

```bash
snyk test
```

![Snyk scan result](screenshots/snyk-scan-result.png)

## Phase 3: CI Orchestration (GitHub Actions)

### Activities

* Created `.github/workflows/ci.yml`
* Chained jobs with `needs:` — `lint` → `security-scan` → `build-and-test`
* Scoped `build-and-test` to push-to-`main` only

### Validation

```bash
gh run list --repo iampryce/mobile-cicd-security-pipeline --limit 1
```

![CI pipeline passing](screenshots/ci-workflow-passing.png)

## Phase 4: EAS Build (Android)

### Activities

* `eas build:configure` — linked the project to EAS, generated `eas.json`
* Set `android.package` explicitly in `app.json` (required for
  non-interactive CI builds)
* Ran a manual build, then wired an automated build into CI via a
  robot-user `EXPO_TOKEN`

### Validation

```bash
eas build:list --platform android --limit 1
```

![EAS build success](screenshots/eas-build-success.png)

## Phase 5: UI Smoke Test (Maestro)

### Activities

* Wrote `.maestro/smoke-test.yaml` — launch app, assert initial count,
  tap the button, assert count incremented
* Ran it locally against the EAS-built APK via `maestro cloud`
* Wired it into CI, running after every successful build against a real
  cloud-provisioned Android device

### Validation

```bash
maestro cloud <apk-path> .maestro/
```

![Maestro test passed](screenshots/maestro-test-passed.png)

## Phase 6: Release [Conceptual]

Not executed in this demo — `eas submit` would upload the signed build to
the Play Store / App Store, but that requires a paid Google Play developer
account and/or Apple Developer Program membership. The pipeline stops at
"verified, working build artifact," the natural handoff point to a release
manager or store-submission gate in a real pipeline.

---


# Key Concepts Demonstrated

* Automated dependency update management (Dependabot)
* Software composition analysis / vulnerability scanning (Snyk)
* Transitive dependency remediation via `overrides`
* CI/CD job orchestration and staged gating (`needs:`)
* Severity-based release gating vs. zero-tolerance gating
* Cloud-based native mobile builds (EAS Build)
* Cloud-based mobile UI/E2E testing (Maestro Cloud)
* Secrets management in CI (GitHub Actions repository secrets)
* SDK/dependency version-compatibility constraints across a toolchain

---

# Author

## Oluwatobi Ogundimu

GitHub: https://github.com/iampryce

LinkedIn: https://www.linkedin.com/in/oluwatobi-ogundimu-a1341a39b/
