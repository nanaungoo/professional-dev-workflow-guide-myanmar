# Module 1: Secrets Management & Security

# မော်ဂျူး ၁: Secrets စီမံခြင်းနှင့် လုံခြုံရေး

> **Why this matters / ဘာကြောင့် အရေးကြီးလဲ:**
> A single leaked API key can cost thousands of dollars in cloud bills overnight. GitHub scans every public commit for secrets. If yours is found, services like AWS will auto-rotate your keys — and you'll be locked out.
>
> API key တစ်ခုတည်း ပေါက်ကြားရုံနဲ့ တစ်ညတည်း cloud bill ဒေါ်လာထောင်ချီ ကုန်ကျနိုင်ပါတယ်။ GitHub က public commit တိုင်းကို secrets အတွက် scan လုပ်ပါတယ်။ သင့် key တွေ့ရင် AWS လို service တွေက auto-rotate လုပ်ပြီး သင့်ကို lock out လုပ်ပါလိမ့်မယ်။

---

## 1.1 The .gitignore File — Your First Line of Defense

## .gitignore ဖိုင် — သင့်ရဲ့ ပထမဆုံး ကာကွယ်ရေးလိုင်း

### What is .gitignore? / .gitignore ဆိုတာ ဘာလဲ?

**English:**
`.gitignore` is a plain text file that tells Git which files and directories to **never track**. It prevents sensitive files, build artifacts, and dependencies from being committed to your repository.

**မြန်မာ:**
`.gitignore` က plain text ဖိုင်တစ်ခုဖြစ်ပြီး Git ကို ဘယ်ဖိုင်တွေနှင့် directory တွေကို **ဘယ်တော့မှ track မလုပ်ရ** ဆိုတာ ပြောပြပါတယ်။ Sensitive files, build artifacts, နှင့် dependencies တွေကို repository ထဲကို commit ဖြစ်ခြင်းမှ ကာကွယ်ပေးပါတယ်။

### Creating a .gitignore for a Rust/Python/Node Project

**English:**
When your project mixes Rust (systems), Python (scripting/tooling), and JavaScript (web frontend), you need to cover all ecosystems.

**မြန်မာ:**
Rust, Python, နှင့် JavaScript ရောနှောသုံးတဲ့ project မှာ ecosystem အားလုံးကို cover လုပ်ဖို့ လိုပါတယ်။

```gitignore
# ============================================
# ENVIRONMENT & SECRETS — ဘယ်တော့မှ commit မလုပ်ပါနဲ့
# ============================================

# .env files contain API keys, database passwords, tokens
# .env ဖိုင်တွေမှာ API keys, database passwords, tokens တွေ ပါဝင်ပါတယ်
.env
.env.local
.env.production
.env.*.local

# IDE and editor configs (personal preference, not project code)
# IDE နှင့် editor configs (ကိုယ်ပိုင် preference, project code မဟုတ်ပါ)
.vscode/
.idea/
*.swp
*.swo
*~

# OS-generated files
.DS_Store
Thumbs.db

# ============================================
# RUST
# ============================================

# The target/ directory is where Rust compiles your code.
# It can be MASSIVE (hundreds of MB). Never commit it.
# target/ directory က Rust က code compile လုပ်တဲ့နေရာပါ။
# အရမ်းကြီးနိုင်ပါတယ် (MB ရာချီ)။ ဘယ်တော့မှ commit မလုပ်ပါနဲ့။
/target/
**/*.rs.bk
Cargo.lock  # Remove this line for library crates

# ============================================
# PYTHON
# ============================================

# Virtual environments — isolate dependencies per project
# Virtual environments — project အလိုက် dependencies ခွဲထားခြင်း
venv/
.venv/
env/
__pycache__/
*.py[cod]
*.egg-info/
dist/
build/
.pytest_cache/
.mypy_cache/

# ============================================
# NODE.JS / JAVASCRIPT
# ============================================

# node_modules/ can contain THOUSANDS of files.
# It's regenerated from package.json + lock file.
# node_modules/ မှာ ဖိုင်ပေါင်းထောင်ချီ ပါနိုင်ပါတယ်။
# package.json + lock file ကနေ ပြန် generate လုပ်လို့ရပါတယ်။
node_modules/
npm-debug.log*
yarn-debug.log*
yarn-error.log*

# Build outputs
dist/
build/
.next/
out/
```

### How to Apply / ဘယ်လို အသုံးပြုမလဲ

```bash
# Create the .gitignore in your project root
# Project root မှာ .gitignore ဖန်တီးပါ
cd your-project/
touch .gitignore

# Then paste the content above using your editor
# ပြီးရင် editor သုံးပြီး အပေါ်က content ကို paste လုပ်ပါ

# Check which files Git is ignoring
# Git ဘယ်ဖိုင်တွေကို ignore လုပ်နေလဲ စစ်ဆေးပါ
git status
```

**Pro tip / အကြံပြုချက်:**
If you've already committed a file that should be ignored, you need to remove it from tracking first:

```bash
# Remove from Git tracking but keep the file on disk
# Git tracking ကနေ ဖျက်ပါ၊ disk ပေါ်မှာ ဖိုင်ကျန်နေပါမယ်
git rm --cached .env
git rm --cached -r node_modules/
git commit -m "chore: remove tracked secrets and dependencies"
```

---

## 1.2 git-secrets — Automated Leak Prevention

## git-secrets — အလိုအလျောက် Leak ကာကွယ်ခြင်း

### Why .gitignore Alone Isn't Enough / .gitignore တစ်ခုတည်း ဘာကြောင့် မလုံလောက်လဲ

**English:**
`.gitignore` only prevents **untracked** files from being added. If you accidentally paste an API key directly into a source file (e.g., `config.rs`), `.gitignore` won't save you. That's where `git-secrets` comes in — it scans your **staged changes** before every commit.

**မြန်မာ:**
`.gitignore` က **track မလုပ်ရသေးတဲ့** ဖိုင်တွေကိုပဲ ထည့်ခြင်းမှ ကာကွယ်ပေးပါတယ်။ Source file (ဥပမာ `config.rs`) ထဲကို API key ကို တိုက်ရိုက် paste မိရင် `.gitignore` က ကယ်မပေးနိုင်ပါဘူး။ ဒါကြောင့် `git-secrets` လိုပါတယ် — commit မတိုင်ခင် **staged changes** တွေကို scan လုပ်ပေးပါတယ်။

### Installation / ထည့်သွင်းခြင်း

```bash
# Clone and install git-secrets
# git-secrets ကို clone ပြီး ထည့်သွင်းပါ
git clone https://github.com/awslabs/git-secrets.git /tmp/git-secrets
cd /tmp/git-secrets
sudo make install

# Verify installation
# ထည့်သွင်းမှု စစ်ဆေးပါ
git secrets --help
```

### Setting Up for Your Project / Project အတွက် Setup လုပ်ခြင်း

```bash
cd your-project/

# Initialize git-secrets for this repo
# ဒီ repo အတွက် git-secrets ကို initialize လုပ်ပါ
git secrets --install

# Add AWS key patterns (common leak source)
# AWS key patterns ထည့်ပါ (ပျံ့နှံ့တတ်တဲ့ leak source)
git secrets --add --allowed 'test'  # Allow "test" to not trigger false positives
git secrets --add 'AKIA[0-9A-Z]{16}'  # AWS Access Key pattern

# Add generic API key/token patterns
# Generic API key/token patterns ထည့်ပါ
git secrets --add '[A-Za-z0-9]{32,}'  # Generic long tokens (adjust as needed)
git secrets --add 'PRIVATE KEY'       # Private key headers
git secrets --add 'password\s*='      # Password assignments

# Add GitHub personal access token pattern
# GitHub personal access token pattern ထည့်ပါ
git secrets --add 'ghp_[A-Za-z0-9]{36}'

# Add generic base64-encoded secrets
# Generic base64-encoded secrets ထည့်ပါ
git secrets --add '[A-Za-z0-9+/]{40,}={0,2}'
```

### How It Works in Practice / လက်တွေ့မှာ ဘယ်လို အလုပ်လုပ်လဲ

```bash
# Imagine you accidentally write this in src/config.rs:
# src/config.rs ထဲမှာ ဒီလို ရေးမိတယ် ထားပါ:
echo 'const API_KEY: &str = "AKIAIOSFODNN7EXAMPLE";' >> src/config.rs

# Stage and try to commit
# Stage လုပ်ပြီး commit ကြိုးစားပါ
git add src/config.rs
git commit -m "feat: add config"
# ❌ BLOCKED! git-secrets catches it:
# [ERROR] Matched one or more prohibited patterns
```

**What happens / ဘာဖြစ်မလဲ:**
Git-secrets acts as a **pre-commit hook** — a script that runs automatically before every commit. If it detects a pattern match, it **blocks the commit entirely**. You must fix the file before you can commit.

git-secrets က **pre-commit hook** အဖြစ် အလုပ်လုပ်ပါတယ် — commit တိုင်းမတိုင်ခင် အလိုအလျောက် run တဲ့ script ပါ။ Pattern match တွေ့ရင် **commit ကို အပြည့်အဝ ပိတ်ပါတယ်**။

### Handling False Positives / False Positives ကိုင်တွယ်ခြင်း

```bash
# If a legitimate string triggers the filter, whitelist it:
# တကယ်လိုအပ်တဲ့ string က filter ကို trigger လုပ်ရင် whitelist ထည့်ပါ:
git secrets --add --allowed 'your-legitimate-pattern'

# Example: allow test fixtures
# ဥပမာ: test fixtures ကို ခွင့်ပြုခြင်း
git secrets --add --allowed 'EXAMPLE'
git secrets --add --allowed 'test-.*-key'
```

### Global Setup (All Repositories) / Global Setup (Repository အားလုံး)

```bash
# Apply to ALL future repos (recommended)
# Repo အားလုံးအတွက် သုံးပါ (အကြံပြုထားသော)
git secrets --install ~/.git-templates/git-secrets
git config --global init.templateDir ~/.git-templates/git-secrets

# Now every `git init` or `git clone` will have git-secrets enabled
# အခု `git init` ဒါမှမဟုတ် `git clone` တိုင်းမှာ git-secrets enable ဖြစ်ပါမယ်
```

---

## 1.3 Practical Exercise / လက်တွေ့ လေ့ကျင့်ခန်း

**English:**
Try this in a test repository:

**မြန်မာ:**
Test repository တစ်ခုမှာ စမ်းကြည့်ပါ:

```bash
mkdir test-security && cd test-security
git init
git secrets --install

# Create a file with a fake secret
# Fake secret ပါတဲ့ ဖိုင်ဖန်တီးပါ
echo 'API_KEY="sk-1234567890abcdef1234567890abcdef"' > config.env

# Try to commit
git add config.env
git commit -m "add config"
# Expected: BLOCKED ✅

# Fix it — move the secret to .env and reference it
# ပြင်ပါ — secret ကို .env ထဲထည့်ပြီး reference လုပ်ပါ
echo 'config.env' >> .gitignore
echo '.env' >> .gitignore
git config.env --cached  # Remove from staging
echo 'API_KEY=sk-1234567890abcdef1234567890abcdef' > .env
echo 'import os; API_KEY = os.getenv("API_KEY")' > config.py

git add .gitignore config.py
git commit -m "feat: load config from environment variable"
# Expected: SUCCESS ✅
```

---

## Module 1 Summary / မော်ဂျူး ၁ အနှစ်ချုပ်

| Practice | လုပ်ဆောင်ချက် | Why / ဘာကြောင့် |
|----------|----------------|------|
| `.gitignore` | Prevents tracking of sensitive/build files | First defense line / ပထမဆုံး ကာကွယ်ရေး |
| `git-secrets` | Scans staged changes for secret patterns | Catches what .gitignore misses |
| Global templates | Applies rules to all repos automatically | Consistency across projects |
| `--cached` removal | Untracks already-committed files | Fixes past mistakes |

**မှတ်ချက်:** လုံခြုံရေးက layer ပေါင်းများစွာ လိုပါတယ်။ `.gitignore` တစ်ခုတည်းနဲ့ မလုံလောက်ပါဘူး။ `git-secrets` ကို ထပ်ထည့်ပြီး defense-in-depth approach ကို သုံးပါ။

---

**Next: [Module 2 — Professional Git Etiquette →](module-2-git-etiquette.md)**
