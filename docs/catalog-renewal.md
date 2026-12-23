# Renewing the language catalog

The published catalog (`catalog.aklc`) is valid for a window. A client refuses it
outside `issued_at <= now < expires_at`, and online language installation stops
until a valid one is published again. The revision 5 catalog expired on
2026-09-26 and was replaced by revision 6 on 2026-10-03, followed by revision 7 on
2026-10-11 (see the next section).
This page is the runbook for every renewal. The background is in
[`package-release-catalog.md`](package-release-catalog.md); the key is described
in [`package-signing-key.md`](package-signing-key.md).

**Two steps need the owner's explicit approval at the moment they are done:**
signing with the release key, and replacing a published release asset. Nothing in
this repository, no script and no agent does either on its own. The commands
below are what the owner runs; reading them authorizes nothing.

## Last catalog: revision 10, 2026-12-23

A renewal of revision 9 with the owner's approval, following the steps below. Revision 9 had
expired on 2026-11-24, so online language installation did not work until this one was published.

| | |
|---|---|
| Candidate | `catalog-r10.unsigned.json`, SHA-256 `98f79e7a04a952f75ef06579358f1a88eaba57c889e2eed6d21d763d85ea5e09` |
| Content | the 13 package records of revisions 8 and 9, unchanged; revision 10 |
| Window | 21 days: `issued_at` 2026-12-23 09:44:26 UTC, `expires_at` 2027-01-13 09:44:26 UTC |
| Signer | `sign-language-package.exe` built from `37d7636`, SHA-256 `bfabd9747c8e70d4554707a0ec9c94fff2dda1feabb44211a1d9fae89d0d731f` |
| Published | `catalog.aklc`, SHA-256 `d0eb87f406d376a74cd12856f697597447453ea38455cb74fbcf8902f590fa15`, signed by `pkg-20260912-01`, in the release `v0.1.2` (the Latest release) |
| Checked | offline (`verify_release_catalog`: 13 packages; `check_catalog_expiry`: 501 hours left; `check_catalog_candidate.py` against revision 9), then without credentials from the Latest URL: same bytes, and all 13 packages downloaded from their URLs match the catalog |
| Replaced | revision 9, SHA-256 `e954faef8108ec8ddad5e29226f8cc2af93e2dd53e4eb8ce024ecbfdf90ea8a6` (valid until 2026-11-24 16:11:56 UTC) |

## Renewal before it: revision 9, 2026-11-03

A renewal of revision 8 with the owner's approval, following the steps below.

| | |
|---|---|
| Candidate | `catalog-r9.unsigned.json`, SHA-256 `2fd54a03f7d585244570bca9d998f6a7c45c3320bdad1d11fd8cfa6a27ee4ec3` |
| Content | the 13 package records of revision 8, unchanged; revision 9 |
| Window | 21 days: `issued_at` 2026-11-03 16:11:56 UTC, `expires_at` 2026-11-24 16:11:56 UTC |
| Signer | `sign-language-package.exe` built from `6a874c8`, SHA-256 `7bde53ee3ec3ffcd3f4f6e2daf34246193bfb89f15d73d3ab6c13a3af141765a` |
| Published | `catalog.aklc`, SHA-256 `e954faef8108ec8ddad5e29226f8cc2af93e2dd53e4eb8ce024ecbfdf90ea8a6`, signed by `pkg-20260912-01`, in the release `v0.1.2` (the Latest release), whose notes record it |
| Checked | offline (`verify_release_catalog`: 13 packages; `check_catalog_expiry`: 502 hours left; `check_catalog_candidate.py` against revision 8), then without credentials from the Latest URL: same bytes, and all 13 package URLs match the catalog |
| Replaced | revision 8, SHA-256 `733f6a4c93bf69bceeb4c90f994e14093db15508b3fd9cab67a1e976e17e3815` (valid until 2026-11-15 03:58:38 UTC) |

## Package release before it: revision 8, 2026-10-25

Revision 8 is not a renewal: it lists 13 new package revisions (`ru-RU` 5, `et-EE` 3, the other
eleven 2) and came with the 0.1.2 release, so `check_catalog_candidate.py` rejected it as expected
for its changed package records; the revision, the 21-day window and every record against the
signed files were checked instead ([`release-0.1.2.md`](release-0.1.2.md)).

| | |
|---|---|
| Candidate | `catalog-r8.unsigned.json`, SHA-256 `138ad2ea21cf44448f6f9b89baff55fa169c32f84ef9ce9abf21a6a0e5f277bb` |
| Window | 21 days: `issued_at` 2026-10-25 03:58:38 UTC, `expires_at` 2026-11-15 03:58:38 UTC |
| Signer | `sign-language-package.exe` built from `59b4257`, SHA-256 `93ccbcbeef5dd69eb686e9380e7775ce167cb3acbdc96902d2ca68ce6ad6f4ca` |
| Published | `catalog.aklc`, SHA-256 `733f6a4c93bf69bceeb4c90f994e14093db15508b3fd9cab67a1e976e17e3815`, signed by `pkg-20260912-01`, in the release `v0.1.2` (the Latest release) with the 13 packages |
| Checked | offline (`verify_release_catalog`: 13 packages; `check_catalog_expiry`: 502 hours left), then without credentials from the Latest URL: same bytes, and all 13 package URLs match the catalog |
| Replaced | revision 7, SHA-256 `5556daaab37f4c6ca7a8fa177c58cfcc55bd579d043f46bf1e69f5d5bdf3508d` (in the release `lang-r5-20260919`, valid until 2026-11-01 15:19:48 UTC) |

## Earlier renewal: revision 7, 2026-10-11

Done with the owner's approval, following the steps below.

| | |
|---|---|
| Candidate | `catalog-r7.unsigned.json`, SHA-256 `c8b4ff22ae541de53bc3b8c323b629a3a53432b8c210d75d8ab9259cd3eea776` |
| Content | the 13 package records of revisions 5 and 6, unchanged; revision 7 |
| Window | 21 days: `issued_at` 2026-10-11 15:19:48 UTC, `expires_at` 2026-11-01 15:19:48 UTC |
| Signer | `sign-language-package.exe` built from commit `1bed8d8`, SHA-256 `7e49518128ada6d1c199856365f3ba4c3c53658a52d6ca8ecfdd9aadc3c1296b` |
| Published | `catalog.aklc`, SHA-256 `5556daaab37f4c6ca7a8fa177c58cfcc55bd579d043f46bf1e69f5d5bdf3508d`, signed by `pkg-20260912-01`, uploaded to the release `lang-r5-20260919` (the Latest release) |
| Checked | offline (`verify_release_catalog`: 13 packages; `check_catalog_expiry`: 502 hours left; `check_catalog_candidate.py` against revision 6), then anonymously from the Latest URL: same bytes, and all 13 package URLs match the catalog |
| Replaced | revision 6, SHA-256 `be12be43683069b4d543cb2bdadff6b050d23c6d00ed54f4c46807ed3325ceda` (signed 2026-10-03 by a signer built from `ef2146b`, valid until 2026-10-24 14:39:10 UTC) |

Revision 5, SHA-256 `b0e1d636bd7057e6bdb0393cf77d3f8d1cbf7d9ebffd478ea70d0c340c1ea503`, is kept as
`tests/fixtures/mutation-seed-catalog.aklc`.

**The next renewal is due before about 2027-01-03**, when the daily check starts to
report fewer than 10 days (see [When to renew](#when-to-renew)). Revision 11 is the next
revision number.

The window starts when the candidate is made, not when it is signed. Every day
between the two shortens what the signed catalog is good for, so **make the
candidate on the day you sign** (step 1). The checker in step 2 refuses a
candidate whose window started more than three hours earlier.

## Steps

Run steps 1, 2 and 5 on any machine with this repository; steps 3 and 4 in the
Windows profile that owns the signing key. Replace the date in the directory
name with today's. The revision must be one higher than the catalog that is
published now (8 after revision 7); equal or lower revisions are refused by every
client that accepted the earlier one. Download the catalog that is published now
first (step 6): steps 2 and 5 compare the candidate with it.

```sh
TAG=v0.1.2                          # the release that holds the package files
REVISION=9
PACKAGES=target/release-0.1.2/signed             # the 13 package files
WORK=target/catalog-candidates-$(date -u +%Y%m%d)-0$REVISION
PREVIOUS="$WORK/rollback/catalog.aklc"           # the catalog published now (step 6)
```

### 1. Make the unsigned candidate

```sh
mkdir -p "$WORK"
cargo run --locked --features signing-tools --example prepare_release_catalog -- \
  "$PACKAGES" "$TAG" "$REVISION" "$WORK/catalog-r$REVISION.unsigned.json" 21
```

The last argument is the window in days (1 to 31, default 21). The tool backdates
`issued_at` by one hour, so a client whose clock is slightly behind accepts a
fresh catalog.

### 2. Review it

```sh
python3 tools/check_catalog_candidate.py "$PREVIOUS" "$WORK/catalog-r$REVISION.unsigned.json"
sha256sum "$WORK/catalog-r$REVISION.unsigned.json"
```

It must end with `CANDIDATE_OK`. It checks that the revision is exactly the
previous one plus one, that every package record (id, revision, size, SHA-256,
tag, asset) is identical to the previous catalog, that the window is exactly 21
days and has just started. Write the SHA-256 down. If the package list should
change (a new language or a new package revision), this is a different kind of
release: do not use this runbook unchanged.

### 3. Build the signer (key owner's Windows profile)

```powershell
cargo build --release --locked --features signing-tools --bin sign-language-package
Get-FileHash -Algorithm SHA256 target\release\sign-language-package.exe
```

The signer holds no key. It loads the encrypted key of the release signer listed in
`data/package-signing/public-key.json` from
`%LOCALAPPDATA%\AutoKeyboardLayot-Signing\<signer>\private.pkcs8.dpapi` and works
only in the profile that created it. Do not distribute it.

### 4. Sign (needs the owner's approval; uses the release key)

```powershell
$work = 'target\catalog-candidates-YYYYMMDD-08'   # the directory of step 1, with today's date
$exe  = (Resolve-Path target\release\sign-language-package.exe).Path
$in   = (Resolve-Path "$work\catalog-r8.unsigned.json").Path
$exeHash = (Get-FileHash -Algorithm SHA256 $exe).Hash.ToLowerInvariant()
$inHash  = (Get-FileHash -Algorithm SHA256 $in).Hash.ToLowerInvariant()
# $inHash must equal the value written down in step 2.
$out = Join-Path (Split-Path $in) 'catalog.aklc'
powershell -ExecutionPolicy Bypass -File tools\sign-package.ps1 -Kind catalog `
  -Executable $exe -ExecutableSha256 $exeHash -InputFile $in -InputSha256 $inHash -OutputFile $out
```

`tools/sign-package.ps1` refuses a different executable or input than the hashes
you pass, refuses to overwrite an existing output, gives the signer 15 seconds
and prints the output's SHA-256 as JSON. Any failure is final: inspect, do not
retry blindly. The signer validates the whole catalog again before it signs and
verifies its own output before it writes it.

### 5. Verify the signed file offline

```sh
cargo run --locked --example verify_release_catalog -- "$WORK/catalog.aklc" "$PACKAGES"
cargo run --locked --example check_catalog_expiry -- "$WORK/catalog.aklc"
python3 tools/check_catalog_candidate.py "$PREVIOUS" "$WORK/catalog.aklc" --max-age-hours 24
```

The first command checks the signature against the trust list that is compiled in
and every referenced package against the 13 files in `$PACKAGES`; the second
needs at least 240 hours (10 days) of validity left; the third shows that the
signed catalog still has exactly the reviewed content.

### 6. Keep the catalog that is published now

```sh
mkdir -p "$WORK/rollback" && gh release download "$TAG" --repo woffko/AutoKeyboardLayot \
  --pattern catalog.aklc --dir "$WORK/rollback"
sha256sum "$PREVIOUS"
```

Run this before step 1. For revision 7 these bytes have the SHA-256
`5556daaab37f4c6ca7a8fa177c58cfcc55bd579d043f46bf1e69f5d5bdf3508d` (see the table above).

### 7. Publish (needs the owner's approval; replaces a published asset)

```sh
gh release upload "$TAG" "$WORK/catalog.aklc" --clobber --repo woffko/AutoKeyboardLayot
```

`https://github.com/woffko/AutoKeyboardLayot/releases/latest/download/catalog.aklc`
resolves to the `catalog.aklc` of the release marked **Latest**, so that release
must be `$TAG` (check the releases page). If a newer release has been marked
Latest since, upload to that release instead and keep the package tag in the
catalog unchanged.

### 8. Check what users will get

```sh
curl --fail --location --proto '=https' --proto-redir '=https' --max-time 120 --max-filesize 1048576 \
  https://github.com/woffko/AutoKeyboardLayot/releases/latest/download/catalog.aklc --output published.aklc
sha256sum published.aklc "$WORK/catalog.aklc"        # the two lines must match
cargo run --locked --example check_catalog_expiry -- published.aklc
gh workflow run catalog-freshness.yml --repo woffko/AutoKeyboardLayot
```

Then, on a real desktop, open Settings, Input languages, Add language, refresh the
catalog, and check that the installer's language page lists Russian and Estonian
(checklist item M7 in [`audit-remediation-2026-09.md`](audit-remediation-2026-09.md)).

## Rollback

- **A wrong file was uploaded and nobody has loaded it yet:** upload the file from
  step 6 again with `--clobber`. That only helps while the old catalog is still
  inside its window; revision 5 is expired, so rolling back to it restores the
  outage.
- **Clients that already accepted revision N refuse every lower revision, and
  refuse revision N again with different content.** A bad revision 6 is replaced
  by a corrected revision 7 (repeat the steps with `REVISION=7`), never by
  revision 5 or by another revision 6.
- Keep every signed catalog and its SHA-256 in the release notes of the release
  that holds it.

## When to renew

`catalog-freshness.yml` runs daily and opens or updates an issue when fewer than
10 days (240 hours) of validity are left. A 21-day window therefore gives about
11 days of margin; renew as soon as the issue appears. Each renewal needs the key
owner, so put the next date in a calendar when you publish.

GitHub runs scheduled workflows from the default branch (`main`) only. The
10-day threshold and the alert issue above are on `main` since PR #1 was merged on
2026-10-24. With revision 8 (valid until 2026-11-15 03:58 UTC) the issue appears
around 2026-11-05.

Changing the workflow on a feature branch has no effect on the schedule; check
the schedule's runs in the Actions tab, which name the branch they ran from.
