<!-- RELEASE REPO (change here if the repo name differs): https://github.com/abraarlabs/husk -->
# husk

`husk <image>` tells you whether a container image is ready for production. It gives a **PASS**, **WARN** or **FAIL** verdict and lists the reasons.

It is one binary. It does not need Docker, and it does not call other tools. It checks:

- **Vulnerabilities**: it builds an SBOM (Syft) and matches it against a vulnerability database (Grype).
- **Hardening**: a shell, a package manager, a root user, download tools, compilers and setuid files.
- **Exploitability**: whether a CVE is in the CISA KEV list, and its EPSS score.
- **Vendor VEX**: statements from image vendors (OpenVEX or CSAF) that remove false positives.
- **Signatures**: cosign / Sigstore signature verification, with a key or keyless.

Reports come as a table, JSON or SARIF. Every scan also writes a CSV file. Exit codes are made for CI.

This repository holds the release binaries only. Windows support means the `husk.exe` program runs on Windows. It scans Linux images, not Windows container images.

## Contents

- [Install](#install)
- [Quick start](#quick-start)
- [Options and commands](#options-and-commands)
- [Exit codes](#exit-codes)
- [Reports and CSV](#reports-and-csv)
- [Policy file](#policy-file)
- [Vendor images: VEX and --distro](#vendor-images-vex-and---distro)
- [Signatures](#signatures)
- [Offline and air-gapped use](#offline-and-air-gapped-use)
- [CI examples](#ci-examples)
- [Troubleshooting](#troubleshooting)
- [License](#license)

## Install

Each release has a plain binary per platform, the same binaries in archives (with the license files), and `checksums.txt` listing the SHA-256 of every file.

| Platform | Binary | Archive |
| --- | --- | --- |
| Linux x86-64 | `husk_linux_amd64` | `husk_<version>_linux_amd64.tar.gz` |
| Linux ARM64 | `husk_linux_arm64` | `husk_<version>_linux_arm64.tar.gz` |
| macOS Intel | `husk_darwin_amd64` | `husk_<version>_darwin_amd64.tar.gz` |
| macOS Apple silicon | `husk_darwin_arm64` | `husk_<version>_darwin_arm64.tar.gz` |
| Windows x86-64 | `husk_windows_amd64.exe` | `husk_<version>_windows_amd64.zip` |
| Windows ARM64 | `husk_windows_arm64.exe` | `husk_<version>_windows_arm64.zip` |

The binary names carry no version, so `https://github.com/abraarlabs/husk/releases/latest/download/<binary>` always gets the newest release.

### Linux and macOS

```sh
BASE=https://github.com/abraarlabs/husk/releases/latest/download
FILE=husk_linux_amd64        # or husk_linux_arm64, husk_darwin_amd64, husk_darwin_arm64
curl -fLO "$BASE/$FILE"
curl -fLO "$BASE/checksums.txt"

# Verify the checksum (macOS: use "shasum -a 256 -c -" instead of "sha256sum -c -")
grep " $FILE\$" checksums.txt | sha256sum -c -

chmod +x "$FILE"
sudo mv "$FILE" /usr/local/bin/husk      # or any folder on your PATH
husk version
```

On macOS, if Gatekeeper blocks the binary, run `xattr -d com.apple.quarantine /usr/local/bin/husk` once. This only applies to a file downloaded with a browser; `curl` does not set the flag.

### Windows (PowerShell)

```powershell
$Base = "https://github.com/abraarlabs/husk/releases/latest/download"
$File = "husk_windows_amd64.exe"          # or husk_windows_arm64.exe
Invoke-WebRequest "$Base/$File" -OutFile $File
Invoke-WebRequest "$Base/checksums.txt" -OutFile checksums.txt

# Verify the checksum: the two values must be equal
(Get-FileHash $File -Algorithm SHA256).Hash
(Select-String -Path checksums.txt -Pattern " $File$").Line

New-Item -ItemType Directory -Force "$env:LOCALAPPDATA\husk" | Out-Null
Move-Item $File "$env:LOCALAPPDATA\husk\husk.exe" -Force
# Add the folder to your user PATH (open a new terminal afterwards)
[Environment]::SetEnvironmentVariable("Path", "$([Environment]::GetEnvironmentVariable('Path','User'));$env:LOCALAPPDATA\husk", "User")
```

Open a new terminal, then run `husk version`.

### Windows (cmd)

`curl` ships with Windows 10 and later.

```bat
set BASE=https://github.com/abraarlabs/husk/releases/latest/download
curl -fLO %BASE%/husk_windows_amd64.exe
curl -fLO %BASE%/checksums.txt

rem Verify: the hash printed here must match the line for this file in checksums.txt
certutil -hashfile husk_windows_amd64.exe SHA256
findstr husk_windows_amd64.exe checksums.txt

mkdir "%LOCALAPPDATA%\husk"
move husk_windows_amd64.exe "%LOCALAPPDATA%\husk\husk.exe"
```

Then add `%LOCALAPPDATA%\husk` to your user PATH. Do not use `setx PATH`: it cuts PATH at 1024 characters and copies the system PATH into your user PATH. Either run this one line (it calls PowerShell from cmd):

```bat
powershell -NoProfile -Command "[Environment]::SetEnvironmentVariable('Path', [Environment]::GetEnvironmentVariable('Path','User') + ';' + $env:LOCALAPPDATA + '\husk', 'User')"
```

or add the folder in System Properties > Environment Variables > User variables > Path. Open a new window, then run `husk version`.

### Archives instead of the bare binary

Each archive holds the `husk` binary (`husk.exe` on Windows), `LICENSE`, `NOTICE`, this README and a `third_party_licenses/` folder. `<version>` is the release number without a leading `v` (for example `1.0.0`); find it on the [releases page](https://github.com/abraarlabs/husk/releases).

```sh
VERSION=1.0.0
BASE=https://github.com/abraarlabs/husk/releases/latest/download
curl -fLO "$BASE/husk_${VERSION}_linux_amd64.tar.gz"
curl -fLO "$BASE/checksums.txt"
grep " husk_${VERSION}_linux_amd64.tar.gz\$" checksums.txt | sha256sum -c -
tar -xzf "husk_${VERSION}_linux_amd64.tar.gz" husk
sudo mv husk /usr/local/bin/husk
```

On Windows, `Expand-Archive husk_<version>_windows_amd64.zip` (PowerShell) or `tar -xf` (cmd) unpacks the zip.

### Verifying a release

- **Checksums**: available now. `checksums.txt` lists the SHA-256 of every binary and archive (see the commands above).
- **Signature verification of the releases themselves**: coming. Release signing is not set up yet, so there is nothing to verify with `cosign verify-blob` today. This section will be updated when it is.

There is no self-update command yet. To upgrade, download the new binary and replace the old one. `husk version` prints the version, the commit and the build date.

## Quick start

```sh
husk nginx:latest
```

On the first run husk downloads the vulnerability database into its cache directory (see `--db-dir`). Later runs reuse it and refresh it when it is more than a few days old.

While it works, husk writes one progress line per step to **stderr**, ending with the verdict. The report goes to **stdout**, so `husk <image> --format json > report.json` stays clean. Use `-q` to hide the progress.

Example: an image with a busybox shell, no `USER` and a Debian package with a fixable high CVE (the CVE ids come from a test database and are made up):

```
$ husk docker-archive:app.tar --offline --db-dir ./db
husk: policy: built-in defaults
husk: vulnerability database: using cached database (offline)
husk: vulnerability database: ready (built 2026-12-10) [0.0s]
husk: image: docker-archive:app.tar
husk: image: linux/amd64, Debian GNU/Linux 12 (bookworm), 1 package [0.6s]
husk: signature: not-checked - archive input; no registry to look up signatures [0.0s]
husk: hardening: 2 findings
husk: vulnerabilities: 2 found, 1 fixable, 1 known exploited, 0 likely exploitable [0.0s]
husk: report saved: /home/me/work/husk-reports/husk-docker-archive_app.tar-20261211T143547Z.csv
husk: verdict: FAIL (3 reasons) in 0.6s
VERDICT: FAIL
Image:    docker-archive:app.tar
Digest:   sha256:8a5879e6b1e32fcbbbb8b5030194d34ca8e1ecdae052fce4245a703780a15540
Platform: linux/amd64
DB built: 2026-12-10
Distro: Debian GNU/Linux 12 (bookworm)
Distroless: no (Shell present)
Signature: not-checked - archive input; no registry to look up signatures
Exploitability: exploited (1 vulnerability on CISA's Known Exploited Vulnerabilities list)

Findings (2)
RULE            SEVERITY  TITLE               EVIDENCE
HUSK-ROOT-001   high      Image runs as root  no USER set (defaults to root)
HUSK-SHELL-001  high      Shell present       /bin/busybox, /bin/sh -> busybox

Vulnerabilities (2)
VULNERABILITY  ALIAS  PACKAGE      VERSION  FIXED IN  SEVERITY  EXPLOIT
CVE-2099-1001         huskfixture  1.0-1    1.2-1     high      exploited
CVE-2099-1002         huskfixture  1.0-1    -         medium    unlikely

Reasons
  - HUSK-ROOT-001  Image runs as root: no USER set (defaults to root) (high)
  - HUSK-SHELL-001  Shell present: /bin/busybox, /bin/sh -> busybox (high)
  - HUSK-VULN-001  CVE-2099-1001 in huskfixture 1.0-1: high, known exploited, fix 1.2-1
```

The exit code of that run is `1`. Without `--offline` the database line reads `checking for updates...`, and `downloaded` instead of `ready` when it fetched a new database.

How to read the table:

- `VULNERABILITY` is the CVE when the match names exactly one, else the advisory ID. `ALIAS` is the advisory ID (for example `GHSA-...`) when the CVE is shown in its place.
- `Distro` is the name the image gives itself. With `--distro` it reads like `alpine 3.20 (set by --distro; image reports myos 1)`.
- `Signature` and `Exploitability` carry a short explanation. The JSON report has the full signature detail, including digests.
- Every reason reads `<RULE-ID>  <message>`.

### What you can scan

- A registry reference: `nginx:latest`, `ghcr.io/your-org/app:1.2`.
- `docker-archive:<tar>` (from `docker save`), `oci-archive:<tar>`, a bare tar path, or an OCI layout directory.

A registry-style name is looked up in the local Docker, Podman and containerd daemons first, and only then pulled from the registry. A local image with that name wins over the registry copy.

For a multi-arch image husk scans your host platform and prints which one. Pick another with `--platform linux/arm64`.

## Options and commands

Usage: `husk <image> [flags]`. This table matches `husk --help`.

| Flag | Meaning |
| --- | --- |
| `--format table\|json\|sarif` | report format: table, json or sarif (default "table") |
| `--policy <file>` | policy file (default: ./.husk.yaml if it exists, else the built-in policy) |
| `--fail-on fail\|warn` | lowest verdict that exits 1: fail, or warn to fail on warnings too (default "fail") |
| `--platform <os/arch>` | platform of a multi-platform image to scan, e.g. linux/arm64 (default: this machine's) |
| `--offline` | do not download or update the vulnerability database; use the cached one |
| `-q`, `--quiet` | hide progress messages (errors are still shown) |
| `--csv-dir <dir>` | folder for the CSV report saved with each scan (default "husk-reports") |
| `--no-csv` | do not save a CSV report |
| `--sbom-out <file>` | also save the image's SBOM (package list) to this file |
| `--sbom-format cyclonedx-json\|spdx-json` | SBOM format: cyclonedx-json or spdx-json (default "cyclonedx-json") |
| `--vex <file>` | vendor VEX file (OpenVEX or CSAF); vulnerabilities it marks not_affected or fixed are suppressed (repeatable) |
| `--distro <name>:<version>` | treat the image as this Linux distribution, name:version, e.g. alpine:3.20 (default: what the image says) |
| `--verify-key <file>` | verify the image's cosign signature with this public key file (cosign.pub) |
| `--verify-identity <regexp>` | verify a keyless cosign signature: regular expression that must match the whole signer identity (an email or URL); needs --verify-issuer |
| `--verify-issuer <url>` | verify a keyless cosign signature: the signer's exact OIDC issuer URL; needs --verify-identity |
| `--trusted-root <file>` | Sigstore trusted_root.json for keyless verification (default: the one saved by "husk trust import", else downloaded from Sigstore unless --offline) |
| `-v`, `--version` | print the version, commit and build date |
| `--db-dir <dir>` | vulnerability database folder (default: $HUSK_DB_DIR, else husk/db in your user cache folder) |
| `-h`, `--help` | help for husk |

### Commands

| Command | What it does |
| --- | --- |
| `husk version` | Print the husk version, commit and build date |
| `husk db update` | Download the vulnerability database, or update it if it is out of date |
| `husk db export <file>` | Save the cached database to a `.tar.gz` file for an offline machine |
| `husk db import <file>` | Install a database file made by `husk db export` (Grype database archives work too) |
| `husk vex import <file>` | Check an OpenVEX or CSAF file and save it for every scan |
| `husk trust import <trusted_root.json>` | Check a Sigstore `trusted_root.json` and save it for keyless signature checks |
| `husk completion <shell>` | Print a shell completion script (bash, zsh, fish or powershell) |

Run `husk <command> --help` for examples.

## Exit codes

| Code | Meaning |
| --- | --- |
| `0` | PASS (or WARN, unless you pass `--fail-on warn`) |
| `1` | Policy failure (verdict FAIL, or WARN with `--fail-on warn`) |
| `2` | Tool or runtime error, for example `--offline` with no database, an unreachable registry, or an unreadable VEX file. An error is never reported as a PASS |

## Reports and CSV

**Table** is the default. **JSON** and **SARIF** (`--format json|sarif`) suit machines and code-scanning tools. `--sbom-out` also writes the SBOM.

**CSV**: every scan writes `./husk-reports/husk-<image>-<UTC timestamp>.csv` and prints its path on stderr. Change the folder with `--csv-dir`, or turn it off with `--no-csv`. A CSV problem is only a warning; it never changes the exit code. There is one row per vulnerability and one per finding, and every row repeats the scan columns, so the file opens straight in a spreadsheet. `kind` is `vuln` or `finding`.

Columns: `scanned_at, husk_version, db_built, image, image_digest, platform, distro, distro_version, distro_source, vendor, distroless, signature, verdict, image_exploitability, kind, id, cve, aliases, package, version, package_type, fixed_in, severity, kev, epss, exploitability, suppressed, suppress_reason, rule_id, title, evidence`.

**Exploitability** is given for each vulnerability:

| Label | Meaning |
| --- | --- |
| `exploited` | In CISA's Known Exploited Vulnerabilities (KEV) list |
| `likely` | EPSS score at or above `epss_likely_threshold` (default 0.10) |
| `unlikely` | Neither of the above |
| `not-affected` | A vendor VEX statement says the image is not affected |

The image-level label is the highest one among the vulnerabilities that are not suppressed.

**SARIF**: image facts (digest, distro, vendor, distroless, signature, exploitability, VEX sources) are in `runs[0].properties`. Each vulnerability result has `cve`, `aliases`, `kev`, `epss` and `exploitability` properties. A vulnerability that fails the scan is level `error`, whatever its severity. A `HUSK-SIGN-001` result appears when `require_signature` fails the scan.

**JSON**: each vulnerability has `"gating": true` when it fails the scan.

## Policy file

By default husk **fails** on:

- critical or high vulnerabilities that have a fix available,
- any vulnerability in the CISA KEV list (at any severity, with or without a fix),
- a shell, a package-manager binary, or a root user (no `USER` set counts as root).

It **warns** on download tools (curl, wget), compilers, and setuid/setgid files.

To change this, put a `.husk.yaml` in the folder you run husk from, or pass `--policy <file>`. Unknown keys, unknown rule IDs and bad dates are errors (exit `2`).

```yaml
# Severities that fail the scan. Default: [critical, high]
vuln_fail_severity: [critical, high]

# Only fail on vulnerabilities that have a fixed version. Default: true
require_fix: true

# Fail on a known-exploited (CISA KEV) CVE even without a fix. Default: true
fail_on_exploited: true

# EPSS score (0 to 1) at or above which a CVE is labeled "likely". Default: 0.10
epss_likely_threshold: 0.10

# Fail unless the image signature verified. Default: false
require_signature: false

# Distro for matching when --distro is not given ("name:version").
distro_override: debian:12

# Override the severity of a hardening rule. Valid severities:
# critical, high, medium, low, negligible, unknown, warn, info
rules:
  HUSK-NETTOOL-001: info      # stop caring about curl/wget
  HUSK-COMPILER-001: high     # treat compilers as a failure

# Suppress specific CVEs until a date. After that date the CVE is enforced again.
allow_cves:
  - id: CVE-2024-12345
    reason: not reachable, vulnerable code path unused
    expires: 2027-03-31       # YYYY-MM-DD, required

# Paths whose hardening findings are ignored. Exact paths or glob patterns
# ('*' does not cross '/'). Does not apply to HUSK-ROOT-001.
allow_paths:
  - /usr/bin/curl
  - /usr/local/bin/*
```

### Rules

| Rule ID | Checks for | Default |
| --- | --- | --- |
| `HUSK-SHELL-001` | A shell (sh, bash, ash, dash, zsh, ksh, fish, or a busybox/toybox binary), including one reachable only as a busybox applet link | FAIL |
| `HUSK-PKGMGR-001` | A package-manager binary (apt, apk, yum, ...) | FAIL |
| `HUSK-ROOT-001` | The image runs as root | FAIL |
| `HUSK-NETTOOL-001` | Download tools (curl, wget, ...) | WARN |
| `HUSK-COMPILER-001` | Compilers | WARN |
| `HUSK-SETUID-001` | setuid / setgid files | WARN |
| `HUSK-VULN-001` | Vulnerabilities. Controlled by `vuln_fail_severity`, `require_fix` and `fail_on_exploited`, not by `rules` | FAIL |
| `HUSK-SIGN-001` | The image signature, when `require_signature` is true. Not settable under `rules` | FAIL |

The checks look at the final (squashed) filesystem, so a file deleted by a later layer is not reported.

How a severity turns into a verdict: `critical` and `high` give FAIL; `medium`, `low` and `warn` give WARN; `info`, `negligible` and `unknown` are ignored. The overall verdict is the worst one.

Two examples. Fail on critical only, even without a fix:

```yaml
vuln_fail_severity: [critical]
require_fix: false
```

Allow a shell in a debug image:

```yaml
rules:
  HUSK-SHELL-001: info
  HUSK-PKGMGR-001: info
```

## Hardened and minimal images: VEX and --distro

Hardened and minimal base images often backport fixes, so a plain version match can report CVEs the image vendor has already fixed. Image vendors publish this as VEX.

- Pass the vendor's OpenVEX or CSAF file with `--vex <file>` (repeatable), or store it once with `husk vex import <file>`. Stored files apply to every scan.
- `not_affected` and `fixed` statements keep the match in the report, marked suppressed with the reason and the file name, and it no longer counts towards the verdict.
- If another file says `affected` or `under_investigation` for the same match, the vulnerability stays unsuppressed and a `vex conflict:` line is printed.
- An unreadable or invalid VEX file is an error (exit `2`).

If the image's os-release names a distribution husk does not know and the image has OS packages, husk exits `2` rather than skip them. Name the distribution it is built on:

```sh
husk --distro alpine:3.20 registry.example.com/vendor/app:latest
```

The name must fit the image's package family (deb, apk or rpm). A wrong guess is an error, not a quiet miss.

Notes:

- The vulnerability feeds cover the common distribution families (Debian, Ubuntu, Alpine, RHEL and others), including several hardened-image distributions. husk names the vendor in the report when the image's os-release identifies a known one.
- Language packages (npm, pip and so on) inside a hardened image are matched against language advisories. They keep showing advisories unless the vendor's VEX covers them. If the vendor publishes no VEX, allow-list the CVE in the policy with a reason and an expiry.
- If your image's distribution is not recognized: run `cat /etc/os-release` inside the image, check which package manager database it ships (`apk`, `dpkg` or `rpm`), pass `--distro` naming the distribution it is built on, and ask the image vendor for VEX so backported fixes are honored.

## Signatures

For a registry image, husk looks for cosign signatures stored as Sigstore bundles attached to the image as OCI referrers (cosign v3, or v2 with `--new-bundle-format`). The result in the report is one of:

| Status | Meaning |
| --- | --- |
| `verified` | A signature was found and verified with your `--verify-*` options |
| `invalid` | A signature was found but did not verify |
| `signed-unverified` | A signature exists, but you gave no `--verify-*` option |
| `unsigned` | No signature found |
| `not-checked` | husk could not check: archive or OCI-directory input, a local-daemon image with no known registry digest, a lookup error, an old-format (`.sig` tag) cosign signature, or keyless verification with `--offline` and no trusted root |

The signature only affects the verdict when the policy sets `require_signature: true`. Then anything other than `verified` fails the scan (exit `1`).

```sh
# With a public key
husk --verify-key cosign.pub ghcr.io/your-org/app:1.2

# Keyless (both options are required)
husk --verify-identity 'https://github\.com/your-org/app/.*' \
     --verify-issuer https://token.actions.githubusercontent.com \
     ghcr.io/your-org/app:1.2
```

`--verify-identity` must match the whole certificate identity, not part of it.

Old-format signatures (a `sha256-<digest>.sig` tag) are reported as `not-checked`. Re-sign with cosign v3, or v2 with `--new-bundle-format`.

## Offline and air-gapped use

The vulnerability database is not inside the binary. It is downloaded and cached. For hosts without internet:

On a connected machine:

```sh
husk db update
husk db export husk-db.tar.gz
# for keyless signature checks, also get a trusted_root.json
# (for example from `cosign trusted-root create`)
```

Copy the `husk` binary, `husk-db.tar.gz`, any vendor VEX files and `trusted_root.json` to the air-gapped host. There:

```sh
husk db import husk-db.tar.gz
husk vex import vendor.openvex.json          # optional
husk trust import trusted_root.json          # optional, for keyless verification
husk --offline docker-archive:app.tar
```

Create the image tarball with `docker save` (or `skopeo copy`) on the connected side. `oci-archive:<tar>` works for OCI layouts.

With `--offline` husk makes no database download and skips the database age check. If no database was imported it exits `2`. Refresh the export regularly, because an old database misses new CVEs.

Imported VEX files and the trusted root are kept in the database directory and survive `husk db update` and `husk db import`.

## CI examples

husk exits non-zero on a policy failure or an error, so any CI system fails the step without extra code. Download the release binary in the job instead of building anything.

### GitHub Actions

Scans an image, uploads SARIF to code scanning and keeps the CSV.

```yaml
name: image-scan
on: [push, pull_request]

env:
  IMAGE: ghcr.io/your-org/your-app:latest
  HUSK_VERSION: "1.0.0"        # a release version, without a leading "v"
  HUSK_DB_DIR: ${{ github.workspace }}/.husk-db

jobs:
  husk:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      security-events: write
    steps:
      - uses: actions/checkout@v4

      - name: Install husk
        run: |
          base=https://github.com/abraarlabs/husk/releases/download/v${HUSK_VERSION}
          file=husk_linux_amd64
          curl -fLO "$base/$file"
          curl -fLO "$base/checksums.txt"
          grep " $file\$" checksums.txt | sha256sum -c -
          chmod +x "$file"
          sudo mv "$file" /usr/local/bin/husk

      - name: Cache vulnerability DB
        uses: actions/cache@v4
        with:
          path: ${{ env.HUSK_DB_DIR }}
          key: husk-db-${{ github.run_id }}
          restore-keys: husk-db-

      - name: Scan
        id: scan
        run: |
          set +e
          husk "$IMAGE" --format sarif > husk.sarif
          echo "code=$?" >> "$GITHUB_OUTPUT"
          exit 0

      - uses: github/codeql-action/upload-sarif@v3
        # exit 2 means no report (husk.sarif is empty): skip, the last step fails
        if: always() && steps.scan.outputs.code != '2'
        with:
          sarif_file: husk.sarif

      - uses: actions/upload-artifact@v4
        if: always()
        with:
          name: husk-reports
          path: husk-reports/
          if-no-files-found: ignore

      - name: Fail on policy failure or error
        if: steps.scan.outputs.code != '0'
        run: exit ${{ steps.scan.outputs.code }}
```

Pinning `HUSK_VERSION` keeps CI on a known release; the binary name itself has no version. This example assumes release tags are named `v<version>`. Adjust the `download/v...` part if your tags differ.

### GitLab CI

```yaml
husk-scan:
  stage: test
  image: alpine:3.20
  variables:
    IMAGE: registry.example.com/group/app:latest
    HUSK_VERSION: "1.0.0"
    HUSK_DB_DIR: $CI_PROJECT_DIR/.husk-db
  cache:
    key: husk-db
    paths:
      - .husk-db/
  before_script:
    - apk add --no-cache curl
    - |
      base=https://github.com/abraarlabs/husk/releases/download/v${HUSK_VERSION}
      file=husk_linux_amd64
      curl -fLO "$base/$file"
      curl -fLO "$base/checksums.txt"
      grep " $file\$" checksums.txt | sha256sum -c -
      chmod +x "$file"
      mv "$file" /usr/local/bin/husk
  script:
    - husk "$IMAGE" --format json > husk.json
  artifacts:
    when: always
    paths:
      - husk.json
      - husk-reports/
```

Notes for CI:

- The report goes to stdout and progress to stderr, so redirecting stdout is safe.
- Add `--fail-on warn` to also fail on WARN.
- A `.husk.yaml` in the working directory is picked up automatically.
- Cache the database folder (`HUSK_DB_DIR`) between runs to save the download.

## Troubleshooting

- **The first run is slow.** husk downloads the vulnerability database once. Later runs reuse it.
- **`image "..." not found locally or in its registry`.** Check the name and tag.
- **`image "..." not found in its registry, or it is private`.** The registry refused to serve the image without a login. Docker Hub and GHCR answer this way for a repository that does not exist, too. Check the name, or run `docker login <registry>` if the image is private.
- **The error lists each source (Docker, Podman, containerd, registry) with a reason.** The image could not be fetched, for example because of a network problem. Daemons that are not running are listed as "not running or not reachable"; that alone is not a problem.
- **`file "..." not found`.** The image argument looks like a file path (it starts with `./`, `/` or a drive letter, or ends in `.tar`), but there is no such file. husk does not look it up in a registry.
- **`--offline` exits 2.** There is no database in the cache. Run `husk db import <file>` first (see [Offline use](#offline-and-air-gapped-use)).
- **Exit code 2 and "unknown distribution".** The image's os-release is missing or unknown and it has OS packages. Use `--distro <name>:<version>`.
- **Signature shows `not-checked` for a registry on a private IP** (for example `10.0.0.5:5000/app:1`). The image is pulled, but husk never looks up signatures over plain HTTP except to `localhost`, `127.0.0.1` and `::1`, so credentials are not sent in clear text. Give the registry a DNS name and a TLS certificate.
- **Signature shows `not-checked` for a local image.** Images read from a local Docker, Podman or containerd daemon have no registry digest unless the daemon recorded one. Scan the registry reference on a machine that did not build it, or pass an archive.
- **Docker credential helpers.** husk reads registry credentials from `~/.docker/config.json` (or `$DOCKER_CONFIG`). If that file names a `credsStore` or `credHelpers` entry, husk runs the matching `docker-credential-<name>` program. `--offline` stops database and Sigstore downloads, but scanning a registry image still contacts the registry and can run those helpers. On an air-gapped machine, scan an archive or remove the helper entries.
- **The wrong platform was scanned.** Pass `--platform linux/arm64` (or another `os/arch`).
- **Unexpected `husk-reports/` folder.** That is the per-scan CSV. Use `--no-csv` or `--csv-dir`.

## License

husk is licensed under the Apache License 2.0. See `LICENSE`. `NOTICE` and the `third_party_licenses/` folder in each release archive list third-party components and their licenses.
