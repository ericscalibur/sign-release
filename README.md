# sign-release

One script. Drop it in any git repo. Get a GPG-signed release archive, detached signature, SHA256 checksum, and ready-to-paste verification instructions for your release notes.

Zero dependencies beyond `gpg` and `git`.

---

## Why

If you distribute software, people should be able to verify it actually came from you — not a compromised mirror, not a supply chain attack, not someone who got into your GitHub account. GPG-signed releases make that possible. This script makes that easy.

---

## Setup (one time)

**1. Get a GPG key**

If you use Keybase:
```bash
keybase pgp export -s | gpg --import
```

Or generate one directly:
```bash
gpg --full-generate-key
```

**2. Find your key ID**
```bash
gpg --list-secret-keys --keyid-format LONG
```
You'll see something like `sec rsa4096/ABC123DEF456` — that last part is your key ID.

**3. Configure git to use it**
```bash
git config --global user.signingkey YOUR_KEY_ID
```

**4. Optionally set your public key URL** (shown in verification instructions):
```bash
git config --global user.pgpkeyurl https://keybase.io/yourname/pgp_keys.asc
```

---

## Usage

```bash
./sign-release.sh [version] [files/dirs to include...]
```

**Examples:**
```bash
./sign-release.sh v1.0.0 src/ README.md requirements.txt
./sign-release.sh v2.1.3 dist/ LICENSE docs/
```

If you omit the version, it auto-detects from your latest git tag (falls back to `v0.0.1`).

---

## Output

Everything lands in a `releases/` directory:

```
releases/
  myproject-v1.0.0.tar.gz        ← the archive
  myproject-v1.0.0.tar.gz.asc    ← detached GPG signature
  myproject-v1.0.0.tar.gz.sha256 ← SHA256 checksum
```

The script also prints ready-to-paste markdown for your GitHub release notes:

```markdown
## Verifying authenticity

Import the signing key:
\`\`\`bash
curl https://keybase.io/yourname/pgp_keys.asc | gpg --import
\`\`\`

Verify the signature:
\`\`\`bash
gpg --verify myproject-v1.0.0.tar.gz.asc myproject-v1.0.0.tar.gz
\`\`\`

Verify the checksum:
\`\`\`bash
shasum -a 256 -c myproject-v1.0.0.tar.gz.sha256
\`\`\`

A message of "Good signature from..." confirms the release is authentic.
```

---

## How verification works

Anyone downloading your release can confirm it came from you:

```bash
# Import your public key (once)
curl https://keybase.io/yourname/pgp_keys.asc | gpg --import

# Verify the release
gpg --verify myproject-v1.0.0.tar.gz.asc myproject-v1.0.0.tar.gz
```

A `Good signature from "Your Name"` response means the file is authentic and unmodified.

> **Note:** "WARNING: This key is not certified with a trusted signature" is normal for first-time verification. It means the file is correctly signed — the user just hasn't personally vouched for your key yet. Publishing your key fingerprint on your website or Keybase profile lets users independently confirm the key belongs to you.

---

## License

MIT — use it, copy it, ship it.
