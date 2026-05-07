# Module 3: Modern Branching Strategy

# မော်ဂျူး ၃: ခေတ်သစ် Branching Strategy

> **Why this matters / ဘာကြောင့် အရေးကြီးလဲ:**
> Working directly on `main` is like performing surgery without a safety net. One bad commit breaks production for everyone. Branches let you experiment safely and merge only when ready.
>
> `main` ပေါ်မှာ တိုက်ရိုက်အလုပ်လုပ်တာက safety net မပါဘဲ ခွဲစိတ်တာနဲ့ တူပါတယ်။ Commit တစ်ခု မကောင်းရင် လူတိုင်းအတွက် production ပျက်ပါတယ်။ Branches တွေက safe ဖြစ်အောင် experiment လုပ်ခွင့်ပေးပြီး အဆင်သင့်ဖြစ်မှ merge လုပ်ပါ။

---

## 3.1 The Branch Model / Branch Model

### Branch Naming Convention / Branch အမည်ပေးပုံ

**English:**
Use prefixes to categorize branches by purpose:

**မြန်မာ:**
Branch တွေကို ရည်ရွယ်ချက်အလိုက် ခွဲခြားဖို့ prefixes သုံးပါ:

```
main                    ← Production-ready code, always deployable
├── develop             ← Integration branch (optional for small teams)
├── feature/<name>      ← New features
├── fix/<name>          ← Bug fixes (non-urgent)
├── hotfix/<name>       ← Urgent production fixes
├── docs/<name>         ← Documentation changes
└── chore/<name>        ← Maintenance tasks
```

### Real-World Examples / လက်တွေ့ ဥပမာများ

```bash
# Feature branch for adding user authentication
# User authentication ထည့်ဖို့ feature branch
git checkout -b feature/user-auth

# Hotfix for a critical login bug
# Login bug အရေးကြီးအတွက် hotfix
git checkout -b hotfix/login-crash

# Documentation update
# Documentation အပ်ဒိတ်
git checkout -b docs/api-reference

# Dependency update
# Dependency အပ်ဒိတ်
git checkout -b chore/update-tokio
```

---

## 3.2 The Feature Branch Workflow

## Feature Branch Workflow

### Step by Step / အဆင့်ဆင့်

```bash
# 1. Start from the latest main
# main ရဲ့ နောက်ဆုံး version ကနေ စပါ
git checkout main
git pull origin main

# 2. Create a feature branch
# Feature branch ဖန်တီးပါ
git checkout -b feature/user-auth

# 3. Work on your feature — make small, focused commits
# Feature ပေါ်မှာ အလုပ်လုပ်ပါ — သေးသေး focused commits လုပ်ပါ
# ... edit files ...
git add src/auth.rs
git commit -m "feat(auth): implement JWT token generation"

# ... more work ...
git add src/auth.rs tests/auth_test.rs
git commit -m "test(auth): add unit tests for token validation"

# 4. Keep your branch up to date with main
# Main နဲ့ branch ကို နောက်ဆုံးဖြစ်အောင် ထားပါ
git fetch origin
git rebase origin/main
# Resolve any conflicts if they arise
# Conflicts ရှိရင် ဖြေရှင်းပါ

# 5. Push your branch
# Branch ကို push လုပ်ပါ
git push origin feature/user-auth

# 6. Open a Pull Request / Merge Request
# Pull Request / Merge Request ဖွင့်ပါ
# (Platform-specific — see section 3.3)
```

---

## 3.3 Pull Requests (GitHub) vs Merge Requests (GitLab/Codeberg)

## Pull Requests (GitHub) vs Merge Requests (GitLab/Codeberg)

### GitHub Pull Request / GitHub Pull Request

**English:**
GitHub uses the term "Pull Request" (PR). You're requesting that the maintainer **pull** your changes into their branch.

**မြန်မာ:**
GitHub က "Pull Request" (PR) ဆိုတဲ့ ဝေါဟာရကို သုံးပါတယ်။ Maintainer ကို သင့် changes တွေကို သူ့ branch ထဲ **pull** လုပ်ပေးဖို့ request လုပ်တာပါ။

```bash
# Using GitHub CLI (recommended)
# GitHub CLI သုံးခြင်း (အကြံပြုထားသော)
gh pr create \
  --title "feat(auth): add JWT authentication" \
  --body "## What this does
- Implements JWT token generation and validation
- Adds /login and /refresh endpoints
- Includes comprehensive unit tests

## Why
The application currently has no authentication layer.
This adds the foundation for all protected routes.

## Testing
\`\`\`bash
cargo test auth -- --test-threads=1
\`\`\`

Fixes #42" \
  --base main \
  --head feature/user-auth
```

### GitLab Merge Request / GitLab Merge Request

**English:**
GitLab uses "Merge Request" (MR). You're requesting to **merge** your branch into the target.

**မြန်မာ:**
GitLab က "Merge Request" (MR) ကို သုံးပါတယ်။ သင့် branch ကို target ထဲ **merge** လုပ်ဖို့ request လုပ်တာပါ။

```bash
# Using GitLab CLI (glab)
# GitLab CLI (glab) သုံးခြင်း
glab mr create \
  --title "feat(auth): add JWT authentication" \
  --description "## Changes
- JWT token generation and validation
- Login and refresh endpoints
- Unit tests

Closes #42" \
  --target-branch main \
  --source-branch feature/user-auth
```

### Codeberg (Gitea) / Codeberg (Gitea)

**English:**
Codeberg runs Gitea and uses "Pull Requests" like GitHub. The workflow is identical — push your branch, then open a PR via the web UI or API.

**မြန်မာ:**
Codeberg က Gitea ကို run ပြီး GitHub လိုပဲ "Pull Requests" ကို သုံးပါတယ်။ Workflow က အတူတူပါပဲ — branch ကို push ပြီး web UI ဒါမှမဟုတ် API ကနေ PR ဖွင့်ပါ။

```bash
# Push and create PR via Codeberg API
# Codeberg API ကနေ push ပြီး PR ဖန်တီးပါ
git push origin feature/user-auth

# Create PR using Gitea API
curl -X POST "https://codeberg.org/api/v1/repos/{owner}/{repo}/pulls" \
  -H "Authorization: token YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "title": "feat(auth): add JWT authentication",
    "head": "feature/user-auth",
    "base": "main",
    "body": "Implements JWT auth. Fixes #42"
  }'
```

---

## 3.4 Handling Merge Conflicts / Merge Conflicts ဖြေရှင်းခြင်း

### The Conflict / Conflict

**English:**
Conflicts happen when two branches modify the same lines. Git can't decide which version to keep — that's your job.

**မြန်မာ:**
Branch နှစ်ခုက စာကြောင်းတူတွေကို ပြင်တဲ့အခါ conflicts ဖြစ်ပါတယ်။ Git က ဘယ် version ကို ထားရမလဲ ဆုံးဖြတ်မပေးနိုင်ပါဘူး — ဒါက သင့်အလုပ်ပါ။

```bash
# During a rebase, you might see:
# Rebase အတွင်း ဒီလို တွေ့နိုင်ပါတယ်:
git rebase origin/main
# CONFLICT (content): Merge conflict in src/auth.rs

# The file will contain markers:
# ဖိုင်ထဲမှာ markers တွေ ပါလာပါမယ်:
<<<<<<< HEAD
    let token = generate_jwt(&user)?;
=======
    let token = create_token(&user, Duration::hours(1))?;
>>>>>>> origin/main

# Edit the file to keep what you want:
# လိုချင်တာကို ထားဖို့ ဖိုင်ကို ပြင်ပါ:
    let token = create_token(&user, Duration::hours(1))?;

# Mark as resolved and continue
# ဖြေရှင်းပြီးကြောင်း mark ပြီး ဆက်ပါ
git add src/auth.rs
git rebase --continue
```

---

## 3.5 Hotfix Workflow — Emergency Production Fixes

## Hotfix Workflow — အရေးပေါ် Production Fix

**English:**
When production is on fire, you need a fast-track path that bypasses the normal feature branch cycle:

**မြန်မာ:**
Production ပျက်နေတဲ့အခါ ပုံမှန် feature branch cycle ကို ကျော်ပြီး လျှင်မြန်စွာ fix လုပ်ဖို့ လိုပါတယ်:

```bash
# 1. Branch from MAIN (not from your feature branch)
# MAIN ကနေ branch ခွဲပါ (feature branch ကနေ မဟုတ်ပါ)
git checkout main
git pull origin main
git checkout -b hotfix/login-crash

# 2. Make the minimal fix
# အနည်းဆုံး fix လုပ်ပါ
# ... fix the crash ...
git add src/auth.rs
git commit -m "fix(auth): handle null user in token refresh

The token refresh endpoint crashed when the user session
expired during a concurrent request. Added null check.

Fixes #156"

# 3. Push and create PR targeting main (not develop)
# Push ပြီး main ကို target လုပ်တဲ့ PR ဖန်တီးပါ
git push origin hotfix/login-crash
gh pr create --title "fix(auth): handle null user in token refresh" \
  --base main --head hotfix/login-crash

# 4. After merge, tag the release
# Merge ပြီးရင် release tag တပ်ပါ
git checkout main
git pull origin main
git tag -a v1.2.1 -m "Hotfix: null user crash in token refresh"
git push origin v1.2.1
```

---

## Module 3 Summary / မော်ဂျူး ၃ အနှစ်ချုပ်

| Branch Type | အမျိုးအစား | Prefix | Target / ပန်းတိုင် |
|-------------|------|--------|------|
| Feature | New functionality | `feature/` | `main` or `develop` |
| Bug fix | Non-urgent fixes | `fix/` | `main` or `develop` |
| Hotfix | Urgent production fix | `hotfix/` | `main` directly |
| Docs | Documentation | `docs/` | `main` or `develop` |
| Chore | Maintenance | `chore/` | `main` or `develop` |

**Key Rule / အဓိက စည်းမျဉ်း:** Never commit directly to `main`. Always use a branch and a PR/MR. `main` ပေါ်မှာ တိုက်ရိုက် commit မလုပ်ပါနဲ့။ အမြဲတမ်း branch နှင့် PR/MR သုံးပါ။

---

**Next: [Module 4 — Effective Documentation →](module-4-documentation.md)**
