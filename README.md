# Session <-> TData Converter & OTP Tool

[中文](#功能特性) | [English](#english)

**完全免费、单文件、零依赖**的 Telegram 账号格式转换与接码工具，支持 **Windows / macOS / Linux**，无需安装 Python 或其他运行环境。

> **免费说明**：本工具**永久免费使用**，无任何收费项、无需卡密/激活码、无需注册登录、无功能限制。下方商城与机器人仅为作者提供的独立增值服务，与本工具免费使用无关；请勿从任何渠道付费购买本工具。

---

## 功能特性

- **单文件即开即用**：首次启动选择语言后，自动在程序同目录生成对应语言的 `config.yaml` 与 `proxy.txt`（已有文件绝不覆盖）。
- **中 / 英双语**：首次选择后自动保存，后续直接进入；主菜单随时按 `L` 切换并写回配置。
- **单实例保护**：同一时间只允许运行一个实例，进程异常退出后系统自动释放锁。
- **核心功能**：
  1. **代理检测**：读取 `proxy.txt`（`#` 开头为备注），并发检测连通性；优先经代理隧道 HTTPS 取出口 IP，失败自动退化为 Telegram DC TCP 检测（标记 `OK/TCP`），输出自动隐藏账密。
  2. **`session -> tdata`**：支持单个 `.session` 文件或 `.zip` 压缩包（支持单号或多号批量顺序转换；自动临时解压，处理完成后立即删除临时目录；支持 `号码/xxx.session + 号码/xxx.json` 结构），自动读取同目录精确同名的 `<文件名>.json`：
     - `app_id == 2040`：直接离线打包 `tdata`（缺少 `user_id` 时联网补全），写入后自动反解校验。
     - `app_id != 2040`：原 session 还原 `.json` 指纹上线，新起 `2040` 客户端通过 Telegram 应用内通知（`777000`）接码登录生成全新独立 `tdata`（绝不自动触发短信重发；需要 2FA 时自动读取配置或提示输入）。
  3. **`tdata -> session`**：支持单个 `tdata` 文件夹或 `.zip` 压缩包（支持单号或多号批量顺序解包；自动临时解压，处理完成后立即删除临时目录；支持 `号码/tdata/ + 号码/2fa文件` 结构）；纯离线解包（支持无密码与本地锁屏密码），从 `tdata` **直接上级目录名**猜测手机号（单号 zip 不足时从 `.zip` 文件名兜底），从 **`tdata` 同级文件**读取 2FA 等信息，输出标准 Telethon v7 SQLite `.session` 与 `.json`（若同级已有配套 `.json`，自动保留扩展字段）。
  4. **`session` 接码登录**：支持单个 `.session` 或 `.zip` 压缩包（多号 `.zip` 将**同时并发**上线监听官方 `777000` 新验证码，日志带账号前缀区分）；每个账号收到验证码后打印并**立即断开本地连接**（不会注销服务端 session），全部结束后输出验证码汇总并自动清理临时目录。
  5. **按国家分类**：按手机号区号拆分账号包，输出如 `+86中国-5.zip`、`+1美国-3.zip`。
  6. **修改 2FA**：登录后修改 Telegram 两步验证密码，同步更新本地 `.json` / `2fa.txt`，再打包为新 zip。
  7. **隐藏手机号**：登录后将「谁可以看到我的手机号」设为不允许任何人。
  8. **清除资料**：批量删除头像、清空简介，姓名改为随机生成的新名字。
  9. **提取 session**：把全部 `.session` 与同名 `.json` 提到 zip 第一层。
  10. **提取号码**：把 zip 内手机号全部提取到 txt。
  11. **筛料**：按 `通讯录正常` / `账号受限` / `未能检测` 分包，并生成 txt 报告。
  12. **双向检查**：收到账号 zip 后自动向 `@SpamBot` 检查是否双向/受限，并分包与出报告。
- **只读与隐私保护**：原始 `.session` / `tdata` / 上传 zip 不会被改写；功能 6 只改输出副本。终端不打印代理密码、`auth_key` 与 2FA 密码明文。

---

## 下载与运行

可直接从**本仓库根目录**或 **Releases** 页面下载对应系统架构的文件，放入任意单独文件夹（当前最新版本号见 `VERSION` 文件，也可在终端执行 `-v` / `--version` 查看）：

| 系统 | 架构 | 文件名 |
|---|---|---|
| Windows | 64 位（x64，常见 PC） | `session-tdata-windows-amd64.exe` |
| Windows | ARM64 | `session-tdata-windows-arm64.exe` |
| macOS | Apple Silicon（M1/M2/M3/M4） | `session-tdata-macos-arm64` |
| macOS | Intel | `session-tdata-macos-amd64` |
| Linux | 64 位（x64） | `session-tdata-linux-amd64` |
| Linux | ARM64 | `session-tdata-linux-arm64` |

### Windows
1. 双击 `.exe` 运行。
2. 选择语言后，程序同目录自动生成 `config.yaml` 与 `proxy.txt`。
3. 路径输入支持直接把文件或文件夹拖进窗口。

> 如 Windows Defender 或杀软首次运行提示未知发布者（未做商业签名），请结合 `SHA256SUMS.txt` 校验后添加信任。

### macOS
```bash
chmod +x session-tdata-macos-arm64
# 如系统提示“无法验证开发者”，执行一次去隔离属性：
xattr -d com.apple.quarantine session-tdata-macos-arm64
./session-tdata-macos-arm64
```
（Intel 芯片请将文件名替换为 `session-tdata-macos-amd64`。）

### Linux
```bash
chmod +x session-tdata-linux-amd64
./session-tdata-linux-amd64
```

### 校验文件完整性
下载同版本的 `SHA256SUMS.txt` 后执行：
- **macOS / Linux**：`shasum -a 256 -c SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**：`Get-FileHash .\session-tdata-windows-amd64.exe -Algorithm SHA256`

---

## 配置说明

### `config.yaml`

首次运行自动生成，按需修改：

```yaml
# 界面语言：zh（中文）/ en（English）；留空则启动时询问
language: "zh"

# Telegram Desktop (2040) 应用凭据（非 2040 账号接码转 tdata 时必填）
desktop:
  app_id: 2040
  app_hash: ""
  device_model: "Desktop"
  system_version: "Windows 10"
  app_version: "7.2.5 x64"
  lang_code: "en"
  system_lang_code: "en-US"
  lang_pack: "tdesktop"

# 代理与超时设置
network:
  proxy_file: "proxy.txt"
  check_concurrency: 10
  check_timeout_sec: 15
  connect_timeout_sec: 45
  code_timeout_sec: 120

# 2FA 密码查找顺序（逗号分隔，不区分大小写，排在前面的优先）
# - 不含 "."：从同目录同名 xxx.json（或唯一 json）中按字段名读取
# - 含 "."：从同目录按文件名读取（tdata 时先父目录后 tdata 内），取第一行非空内容
two_fa_fields: "twoFA,two_fa,password,2FA.txt"
```

### `proxy.txt`

每行一条代理，空行和 `#` 开头的行为备注；支持行尾 ` # 备注` 或 `|国家|备注`：

```text
# 支持格式：
socks5://user:pass@1.2.3.4:1080 # 美国节点
socks5://1.2.3.4:1080
http://user:pass@1.2.3.4:8080|SG|新加坡
1.2.3.4:1080:user:pass
```

执行菜单 `1. 代理检测` 后，可用代理会自动载入代理池，在功能 `2` 和 `4` 中按序号轮询使用（同一账号重签时新旧客户端强制走同一条代理）。

---

## 输出目录结构

所有转换结果统一输出到程序同目录下的 `output/`，不污染原目录：

```text
output/
└── <手机号>/
    ├── tdata/                # session -> tdata 生成（已存在非空目录时自动备份为 tdata.bak.*）
    ├── 2fa.txt               # session -> tdata 读到 2FA 时自动附带写出
    ├── <手机号>.session      # tdata -> session 生成（Telethon SQLite v7）
    └── <手机号>.json         # tdata -> session 生成（保留原 json 扩展字段）
```

---

## 注意事项

- **切勿双开同一 `auth_key`**：`app_id == 2040` 直转以及 `tdata -> session` 均复用原 `auth_key`。转出后请勿让原 session 与新 `tdata` **同时在线**，否则可能触发 `AUTH_KEY_DUPLICATED` 两边一起掉线。
- **非 `2040` 重签**：仅接受 Telegram 应用内验证码（`SentCodeTypeApp`），不会自动触发短信重发；如遇 `RECAPTCHA`、`UPDATE_APP_TO_LOGIN`、`SEND_CODE_UNAVAILABLE`、`AUTH_KEY_UNREGISTERED` 等会直接报错并跳过。
- **接码登录**：功能 `4` 收到验证码后仅断开本地连接，**不会**调用 `AuthLogOut`，原 session 保持有效。
- **代理建议**：尽量使用与账号注册地/常用地一致的干净代理 IP，避免异地登录触发风控；批量处理多号时若未配置代理或代理数量少于账号数，程序会弹出**同 IP 风险提示**并需确认后才会继续。
- **凭据安全**：切勿公开或分享你的 `config.yaml`、`proxy.txt`、`output/`、`.session`、`tdata` 或 `2fa.txt`。

---

## 相关链接

- 优质数字商品机器人：`@w3martbot`
- 官方商城：https://2026188.xyz

---

## English

A **completely free, single-binary, zero-dependency** Telegram `session <-> tdata` converter and OTP receiver for **Windows, macOS, and Linux**. No Python runtime required.

> **Free to Use**: This tool is **100% free** — no fees, no license key, no account/activation required, and no feature limits. The store links below are separate services unrelated to using this tool.

### Features

1. **Proxy Check** — Reads `proxy.txt` (`#` comments supported), tests concurrently (HTTPS exit IP first, falls back to Telegram DC TCP `OK/TCP`), masks credentials.
2. **`session -> tdata`** — Single `.session` file or `.zip` archive (supports single or multi-account batch conversion; extracted to a temp folder and deleted automatically when done; e.g. `phone/xxx.session` + `phone/xxx.json`); reads the exact same-name `<name>.json` in the same folder:
   - `app_id == 2040`: packs `tdata` offline directly (fetches `user_id` online only when missing) and verifies it automatically.
   - `app_id != 2040`: logs in with the original session and `.json` fingerprint, signs into a fresh `2040` Desktop session via the Telegram in-app code (`777000`, never triggers SMS resend), handles 2FA, and outputs an independent `tdata`.
3. **`tdata -> session`** — Single `tdata` folder or `.zip` archive (supports single or multi-account batch extraction; extracted to a temp folder and deleted automatically when done; e.g. `phone/tdata/` + `phone/2fa.txt`); offline extraction (supports passcode & multi-account `tdata`), infers phone number from the **immediate parent folder name** (falls back to `.zip` filename only for single-account zips), reads 2FA and companion metadata from **sibling files next to `tdata`**, writes Telethon v7 SQLite `.session` + `.json` (preserving extra fields from any companion `.json`).
4. **Session OTP Login** — Accepts a single `.session` or a `.zip` archive (multi-account `.zip` logs in **concurrently** with per-account log prefixes); waits for new `777000` codes (push + polling fallback, ignores old messages), disconnects each account locally as soon as its code arrives (without calling server-side `AuthLogOut`), prints a final summary, and removes the temp directory. When running multiple accounts with no proxy or fewer proxies than accounts, the tool displays a shared-IP risk warning and asks for confirmation before proceeding.
5. **Classify by country** — Splits an account zip by phone calling code, e.g. `+86中国-5.zip`.
6. **Change 2FA** — Logs in, updates the cloud password, writes the new secret back to local `.json` / `2fa.txt`, and packs a new zip.
7. **Hide phone number** — After login, sets phone-number privacy to nobody.
8. **Clear profile** — Deletes avatars, clears bio, and sets a randomly generated first name.
9. **Extract sessions** — Moves every `.session` and same-name `.json` to the zip root.
10. **Extract phones** — Writes all phone numbers from the zip into a txt file.
11. **Screen accounts** — Splits accounts into contacts-ok / restricted / unchecked zips and writes a txt report.
12. **Bidirectional check** — After receiving an account zip, automatically queries `@SpamBot` and packs the results.
13. **Single-File & Single-Instance** — Auto-generates localized `config.yaml` and `proxy.txt` next to the binary on first launch; allows only one running instance at a time.

### Quick Start

1. Download the binary for your OS/architecture directly from the **repository root** or **Releases** (see table above and `VERSION`; run with `-v` / `--version` to print the binary version), and place it in its own folder.
2. **Windows**: double-click the `.exe` to run.  
   **macOS / Linux**: run `chmod +x <binary>` then `./<binary>` (on macOS, run `xattr -d com.apple.quarantine <binary>` if blocked by Gatekeeper).
3. Select your language on first launch; `config.yaml` and `proxy.txt` will be created automatically.
4. Outputs are written to `./output/<phone>/`.

### Verify Checksum

- **macOS / Linux**: `shasum -a 256 -c SHA256SUMS.txt --ignore-missing`
- **Windows (PowerShell)**: `Get-FileHash .\session-tdata-windows-amd64.exe -Algorithm SHA256`

### Links

- Shopping Bot: `@w3martbot`
- Official Store: https://2026188.xyz
