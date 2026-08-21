# R1·M1·M2·T සිග්නල් ස්කෑනර් — Setup මාර්ගෝපදේශය

Binance USDT-M Perpetual futures scan කර, නව සිග්නලයක් හොයාගත්තොත් Gmail alert එකක් යවන automated trading scanner.

- **Web UI** → GitHub Pages හරහා ඕනෑම phone/browser එකෙන් බලන්න
- **Background scanner** → GitHub Actions හරහා හැම මිනිත්තු 5කටම run වෙනවා
- **Email alerts** → නව confirmed signal එකක් ආවාම Gmail alert එකක් ලැබෙනවා
- **Phone off** වුණත් scanner run වෙනවා — cloud server run කරනවා

---

## ගොනු ලැයිස්තුව

| ගොනුව | කරන දේ |
|-------|---------|
| `index.html` | Scanner web app (GitHub Pages) |
| `scanner.js` | Background scanner (GitHub Actions) |
| `package.json` | Node.js dependencies |
| `.github/workflows/scanner.yml` | Scheduled workflow (හැම මිනිත්තු 5කටම) |

---

## පියවර 1 — GitHub Repository හදාගන්න

1. [github.com](https://github.com) → Sign up / Login
2. **New repository** click කරන්න
3. Repository name: `binance-scanner` (ඕනෑ නමක් දෙන්න)
4. **Public** select කරන්න ✓ (GitHub Pages free plan සඳහා Public ඕනෑ)
5. **Create repository** click කරන්න

---

## පියවර 2 — Files Upload කරන්න

ZIP extract කළාට පස්සේ files ඔක්කොම GitHub එකට upload කරන්න.

### Phone/Browser හරහා (GUI method)

**සාමාන්‍ය files (index.html, scanner.js, package.json, README.md):**

1. Repo page → **Add file** → **Upload files**
2. Files drag කරන්න / select කරන්න
3. **Commit changes** click කරන්න

**`.github/workflows/scanner.yml` file** (folder structure ඕනෑ):

1. Repo page → **Add file** → **Create new file**
2. File name field එකට type කරන්න:
   ```
   .github/workflows/scanner.yml
   ```
   (slash type කළාම folders auto-create වෙනවා)
3. `scanner.yml` file එකේ content paste කරන්න
4. **Commit new file** click කරන්න

### Git command line හරහා

```bash
git clone https://github.com/YOUR_USERNAME/binance-scanner.git
cd binance-scanner
# ZIP extract කළ files ඔක්කොම folder ඇතුළට copy කරන්න
git add .
git commit -m "Initial scanner setup"
git push
```

---

## පියවර 3 — GitHub Pages Enable කරන්න

1. Repo → **Settings** tab
2. Left sidebar → **Pages**
3. **Source** → **Deploy from a branch** select කරන්න
4. Branch: **main** · Folder: **/ (root)**
5. **Save** click කරන්න
6. මිනිත්තු 1-2 බලන්න → URL ලැබෙනවා:
   ```
   https://YOUR_USERNAME.github.io/binance-scanner/
   ```
7. ඒ link එක phone browser එකෙන් open කරන්න → Scanner app load වෙනවා ✓

---

## පියවර 4 — Gmail Alert Setup කරන්න

Scanner Gmail **App Password** එකක් use කරනවා — ඔයාගේ normal password නෙවෙයි.

### 4a — Gmail 2-Step Verification Enable කරන්න

1. [myaccount.google.com/security](https://myaccount.google.com/security) open කරන්න
2. **2-Step Verification** enable කරන්න (already on නම් skip)

### 4b — App Password හදාගන්න

1. [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords) open කරන්න
2. App name field: `binance-scanner` type කරන්න
3. **Create** click කරන්න
4. 16-character password copy කරන්න (e.g. `abcd efgh ijkl mnop`)
   ⚠️ ඒ password එක safe තැනක save කරන්න — once only show කරනවා

### 4c — GitHub Secrets Add කරන්න

1. Repo → **Settings** → **Secrets and variables** → **Actions**
2. **New repository secret** click කරලා මේ 3 secrets add කරන්න:

| Secret Name | Value |
|-------------|-------|
| `GMAIL_USER` | ඔයාගේ Gmail address (e.g. `yourname@gmail.com`) |
| `GMAIL_APP_PASS` | Step 4b ගත් 16-char App Password |
| `ALERT_EMAIL` | Alert යවන email (same Gmail හෝ වෙන email) |

---

## පියවර 5 — Workflow Verify කරන්න

1. Repo → **Actions** tab
2. **Binance Signal Scanner** list වෙනවා
3. හැම මිනිත්තු 5කටම auto-run වෙනවා
4. ඕනෑ වෙලාවක manual trigger: **Run workflow** → **Run workflow** button

---

## Multi-Timeframe Scanning Logic

Workflow හැම මිනිත්තු 5කටම run වෙනවා. ඒ run එකේදී කොයි timeframe candles close වෙලාද ඒ timeframes scan කරනවා:

| Time (UTC) | Scan කරන Timeframes |
|------------|---------------------|
| 09:05 | 5m |
| 09:10 | 5m |
| 09:15 | 5m + 15m |
| 09:30 | 5m + 15m + 30m |
| 10:00 | 5m + 15m + 30m + 1h |
| 12:00 | 5m + 15m + 30m + 1h + 2h + 3h |

**ප්‍රතිඵලය:**
- 5m signals → හැම මිනිත්තු 5කටම check
- 15m signals → හැම මිනිත්තු 15කටම check
- 30m signals → හැම මිනිත්තු 30කටම check
- ඒ වගේමයි 1h, 2h, 3h

---

## Email Alert Example

```
Subject: 🚨 BTCUSDT 15M — New Signal (Method 3)

R1:      Aug 10, 03:30 AM UTC
M1:      Aug 10, 08:15 PM UTC
M2:      Aug 10, 09:30 PM UTC
T:       Aug 11, 05:30 PM UTC

FIBONACCI
Price 1:    65,482.70
Price 2:    63,788.00
Fib 0.5:   62,940.65   ← entry level
Fib 0.382: 62,740.68
Fib 0.618: 62,455.97   ← stop loss

Status: Awaiting return to Fib 0.5
```

**Alert යවන situations:**
- නව confirmed signal → **NEW SIGNAL** email
- Fib 0.5 touch → **ENTRY TRIGGERED** email
- Stop loss hit → **SL HIT** email

---

## Default Settings

| Setting | Value |
|---------|-------|
| M1 → M2 Max Distance | **5 candles** |
| 4H EMA50 Confirmation | **Disabled** |
| Strategy Method | **Method 3 only** |

Settings panel (⚙ Settings button) හරහා M1→M2 distance change කරන්න පුළුවන්.

---

## Troubleshooting

| ප්‍රශ්නය | විසඳුම |
|---------|---------|
| Pages 404 error | Enable කරලා මිනිත්තු 2-3 wait කරන්න, hard refresh |
| Email නොලැබේ | Spam folder check; App Password verify; Actions log check |
| Workflow run නොවේ | `.github/workflows/scanner.yml` commit වෙලා තියෙනවාද check |
| Actions tab හිස් | Repo → Actions → "I understand my workflows" enable කරන්න |

---

## Free Tier Limits

- GitHub Actions: Public repo → **unlimited minutes** ✓
- GitHub Pages: Public repo → **free** ✓
- Binance API: **No API key required** ✓
- Gmail: App Password → **free** ✓
