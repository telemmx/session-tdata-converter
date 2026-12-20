# Session <-> TData Converter & OTP Tool

[中文](README.md)

A **completely free, single-binary, zero-dependency** Telegram account converter, OTP receiver, and batch toolkit for **Windows, macOS, and Linux**. No Python runtime required.

> **Free to Use**: This tool is **100% free** — no fees, no license key, no account/activation required, and no feature limits. The store links below are separate services unrelated to using this tool.

---

## Features

- **Single-file and ready to run**: After you pick a language on first launch, matching `config.yaml` and `proxy.txt` are created next to the binary (existing files are never overwritten).
- **Chinese / English UI**: The choice is saved; press `L` in the main menu to switch and write it back to config.
- **Single instance**: Only one process can run at a time. The lock is released automatically if the process exits unexpectedly.
- **Core features**:
  1. **Proxy Check** — Reads `proxy.txt` (`#` comments supported), tests concurrently (HTTPS exit IP first, falls back to Telegram DC TCP `OK/TCP`), and masks credentials.
  2. **`session -> tdata`** — Single `.session` file or `.zip` archive (single or multi-account batch conversion; extracted to a temp folder and deleted automatically when done; e.g. `phone/xxx.session` + `phone/xxx.json`). Reads the exact same-name `<name>.json` in the same folder:
     - `app_id == 2040`: packs `tdata` offline directly (fetches `user_id` online only when missing) and verifies it automatically.
     - `app_id != 2040`: logs in with the original session and `.json` fingerprint, signs into a fresh `2040` Desktop session via the Telegram in-app code (`777000`, never triggers SMS resend), handles 2FA, and outputs an independent `tdata`.
  3. **`tdata -> session`** — Single `tdata` folder or `.zip` archive (single or multi-account batch extraction; extracted to a temp folder and deleted automatically when done; e.g. `phone/tdata/` + `phone/2fa.txt`). Offline extraction (supports passcode and multi-account `tdata`), infers the phone number from the **immediate parent folder name** (falls back to the `.zip` filename only for single-account zips), reads 2FA and companion metadata from **sibling files next to `tdata`**, and writes Telethon v7 SQLite `.session` + `.json` (preserving extra fields from any companion `.json`).
  4. **Session OTP Login** — Accepts a single `.session` or a `.zip` archive (multi-account `.zip` logs in **concurrently** with per-account log prefixes). Waits for new `777000` codes (push + polling fallback, ignores old messages), disconnects each account locally as soon as its code arrives (without calling server-side `AuthLogOut`), prints a final summary, and removes the temp directory.
  5. **Classify by country** — Splits an account zip by calling code, e.g. `+86中国-5.zip`, `+1美国-3.zip`.
  6. **Change 2FA** — Logs in, updates the Telegram cloud password, writes the new secret to the output copy of `.json` / `2fa.txt`, and packs a new zip.
  7. **Hide phone number** — After login, sets “Who can see my phone number” to nobody.
  8. **Clear profile** — Deletes avatars, clears bio, and sets a randomly generated first name.
  9. **Extract sessions** — Moves every `.session` and same-name `.json` to the zip root.
  10. **Extract phones** — Writes all phone numbers from the zip into a txt file.
  11. **Screen accounts** — Splits accounts into contacts-ok / restricted / unchecked zips and writes a txt report.
  12. **Bidirectional check** — After receiving an account zip, queries `@SpamBot` automatically, then packs results and writes a report.
- **Read-only and privacy**: Original `.session` / `tdata` / uploaded zip files are not rewritten; feature 6 only updates the output copy. The terminal never prints proxy passwords, `auth_key`, or 2FA secrets.

---

## Download and Run

Download the binary for your OS/architecture from the **repository root** or **Releases**, and place it in its own folder. See `VERSION` for the current release, or run `-v` / `--version`:

| OS | Architecture | Filename |
|---|---|---|
| Windows | 64-bit (x64) | `session-tdata-windows-amd64.exe` |
| Windows | ARM64 | `session-tdata-windows-arm64.exe` |
| macOS | Apple Silicon (M1/M2/M3/M4) | `session-tdata-macos-arm64` |
| macOS | Intel | `session-tdata-macos-amd64` |
| Linux | 64-bit (x64) | `session-tdata-linux-amd64` |
| Linux | ARM64 | `session-tdata-linux-arm64` |

### Windows
1. Double-click the `.exe`.
2. After you choose a language, `config.yaml` and `proxy.txt` are created next to the program.
3. Path prompts accept dragged files or folders.

> If Windows Defender or antivirus warns about an unknown publisher (the binary is not commercially signed), verify it with `SHA256SUMS.txt` before trusting it.

### macOS
```bash
chmod +x session-tdata-macos-arm64
# If Gatekeeper blocks the binary, clear the quarantine flag once:
xattr -d com.apple.quarantine session-tdata-macos-arm64
./session-tdata-macos-arm64
```
(On Intel Macs, replace the filename with `session-tdata-macos-amd64`.)

### Linux
```bash
chmod +x session-tdata-linux-amd64
./session-tdata-linux-amd64
```

### Verify Checksum
After downloading `SHA256SUMS.txt` for the same version:
- **macOS / Linux**: `shasum -a 256 -c SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\session-tdata-windows-amd64.exe -Algorithm SHA256`

---

## Configuration

### `config.yaml`

Created on first launch. Edit as needed:

```yaml
# UI language: zh (Chinese) / en (English); leave empty to ask at startup
language: "en"

# Telegram Desktop (2040) credentials (required when converting a non-2040 account to tdata)
desktop:
  app_id: 2040
  app_hash: ""
  device_model: "Desktop"
  system_version: "Windows 10"
  app_version: "7.2.5 x64"
  lang_code: "en"
  system_lang_code: "en-US"
  lang_pack: "tdesktop"

# Proxy and timeouts
network:
  proxy_file: "proxy.txt"
  check_concurrency: 10
  check_timeout_sec: 15
  connect_timeout_sec: 45
  code_timeout_sec: 120

# 2FA lookup order (comma-separated, case-insensitive, earlier items win)
# - without ".": read that field from the same-name xxx.json (or the only json) in the folder
# - with ".": read that filename in the folder (for tdata, parent folder first, then inside tdata); first non-empty line
two_fa_fields: "twoFA,two_fa,password,2FA.txt"
```

### `proxy.txt`

One proxy per line. Empty lines and lines starting with `#` are comments. Trailing ` # remark` or `|country|remark` is supported:

```text
# Supported formats:
socks5://user:pass@1.2.3.4:1080 # US node
socks5://1.2.3.4:1080
http://user:pass@1.2.3.4:8080|SG|Singapore
1.2.3.4:1080:user:pass
```

After menu `1. Proxy Check`, healthy proxies are loaded into the pool. Online features (`2`, `4`, `6`, `7`, `8`, `11`, `12`) use them round-robin. When re-signing the same account, the old and new clients are forced onto the same proxy.

---

## Output Layout

All results are written under `output/` next to the program:

```text
output/
├── <phone>/                              # Features 2 / 3
│   ├── tdata/                            # session -> tdata (existing non-empty dir is backed up as tdata.bak.*)
│   ├── 2fa.txt                           # written when 2FA is found
│   ├── <phone>.session                   # tdata -> session (Telethon SQLite v7)
│   └── <phone>.json
├── country_<time>/                       # Feature 5: +86中国-5.zip, etc.
├── 2fa_<time>/updated-2fa.zip            # Feature 6
├── extract_session_<time>/sessions.zip   # Feature 9
├── phones_<time>/phones.txt              # Feature 10
├── screen_<time>/                        # Feature 11: contacts-ok / restricted / unchecked + report.txt
└── bidirect_<time>/                      # Feature 12: not-limited / limited / unchecked + report.txt
```

---

## Notes

- **Do not run the same `auth_key` twice**: `app_id == 2040` direct conversion and `tdata -> session` reuse the original `auth_key`. Do not keep the old session and the new `tdata` **online at the same time**, or Telegram may revoke both with `AUTH_KEY_DUPLICATED`.
- **Non-2040 re-sign**: Only in-app Telegram codes (`SentCodeTypeApp`) are accepted; SMS resend is never triggered automatically. Errors such as `RECAPTCHA`, `UPDATE_APP_TO_LOGIN`, `SEND_CODE_UNAVAILABLE`, and `AUTH_KEY_UNREGISTERED` fail that account and continue.
- **OTP login**: Feature `4` only disconnects locally after a code arrives. It does **not** call `AuthLogOut`, so the original session stays valid.
- **Batch tools**: Features `5`–`12` accept an account `.zip` or a folder that contains `.session` files. The original archive is not rewritten.
- **Proxy advice**: Prefer clean proxy IPs that match the account’s usual region. When processing multiple accounts with no proxy, or fewer proxies than accounts, the tool shows a shared-IP risk warning and waits for confirmation.
- **Secrets**: Do not publish or share `config.yaml`, `proxy.txt`, `output/`, `.session`, `tdata`, or `2fa.txt`.

---

## Links

- Shopping Bot: `@w3martbot`
- Official Store: https://2026188.xyz
