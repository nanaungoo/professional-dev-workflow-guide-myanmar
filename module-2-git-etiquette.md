# Module 2: Professional Git Etiquette

# မော်ဂျူး ၂: ပရော်ဖက်ရှင်နယ် Git အပြုအမူ

> **Why this matters / ဘာကြောင့် အရေးကြီးလဲ:**
> Your commit history is the story of your project. A messy history is like a novel with no chapters — impossible to navigate. Clean commits make debugging, code review, and collaboration dramatically easier.
>
> သင့်ရဲ့ commit history က project ရဲ့ ဇာတ်လမ်းပါ။ ရှုပ်ထွေးတဲ့ history က chapter မပါတဲ့ ဝတ္ထုလိုပါပဲ — navigate လုပ်လို့ မရပါဘူး။ သပ်ရပ်တဲ့ commits တွေက debugging, code review, နှင့် collaboration ကို အများကြီး ပိုလွယ်စေပါတယ်။

---

## 2.1 Conventional Commits — A Standard That Scales

## Conventional Commits — ချဲ့ထွင်နိုင်တဲ့ Standard

### The Problem / ပြဿနာ

**English:**
Consider these real commit messages from a hypothetical project:

```
fix stuff
update
WIP
asdfasdf
it works now
final final fix
```

Six months later, `git blame` tells you nothing. You can't find when a bug was introduced. You can't write an automated changelog.

**မြန်မာ:**
ဒီ commit messages တွေကို ကြည့်ပါ:

```
fix stuff
update
WIP
asdfasdf
it works now
final final fix
```

ခြောက်လကြာတဲ့အခါ `git blame` က ဘာမှ မပြပါဘူး။ Bug ဘယ်အချိန်မှာ ဖြစ်တာလဲ ရှာမရပါဘူး။ Automated changelog ရေးလို့ မရပါဘူး။

### The Solution: Conventional Commits / ဖြေရှင်းချက်: Conventional Commits

**English:**
[Conventional Commits](https://www.conventionalcommits.org/) is a specification for commit messages that makes them machine-readable and human-understandable.

**Format:**
```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

**မြန်မာ:**
Conventional Commits က commit messages အတွက် specification တစ်ခုဖြစ်ပြီး machine-readable နှင့် human-understandable ဖြစ်အောင် လုပ်ပေးပါတယ်။

### The Types / အမျိုးအစားများ

| Type | When to Use / ဘယ်အခါသုံးမလဲ | Example |
|------|------|---------|
| `feat` | New feature / feature အသစ် | `feat(auth): add Google OAuth login` |
| `fix` | Bug fix / bug ပြင်ခြင်း | `fix(parser): handle empty input gracefully` |
| `docs` | Documentation only / documentation သက်သက် | `docs(readme): add installation steps for Ubuntu` |
| `style` | Formatting, no code change / formatting, code မပြောင်း | `style: apply rustfmt to all source files` |
| `refactor` | Code restructuring, no behavior change | `refactor(core): extract validation into module` |
| `chore` | Build, tooling, dependencies / build, tooling | `chore(deps): update tokio to 1.35` |
| `test` | Adding/fixing tests / tests ထည့်/ပြင်ခြင်း | `test(auth): add integration test for token refresh` |
| `perf` | Performance improvement / performance တိုးတက်ခြင်း | `perf(query): add index on users.email column` |
| `ci` | CI/CD changes | `ci(github): add Rust clippy lint step` |
| `build` | Build system changes | `build(cargo): enable link-time optimization` |

### Good vs. Bad Examples / ကောင်းတာ vs မကောင်းတာ ဥပမာများ

#### ❌ Bad / မကောင်းတာ

```
fix stuff
update readme
WIP: trying to fix the thing
asdfasdf
it works now!!!
FINAL FIX (for real this time)
```

**Why these are bad / ဘာကြောင့် မကောင်းလဲ:**
- **No type** — Can't filter by category (what's a feature vs. a fix?)
- **No scope** — Can't find changes related to a specific module
- **Vague** — "fix stuff" tells nobody what was fixed or why
- **Emotional** — "it works now!!!" conveys frustration, not information
- **No body** — Complex changes need context (what was the bug? what's the fix?)

**မြန်မာ:**
- **Type မပါ** — Category အလိုက် filter လုပ်လို့ မရ
- **Scope မပါ** — Module တစ်ခုနဲ့ ဆိုင်တဲ့ changes ရှာလို့ မရ
- **မရှင်း** — "fix stuff" က ဘာပြင်တာလဲ ဘာကြောင့်ပြင်တာလဲ ဘယ်သူမှ မသိ
- **ခံစားချက်ပါ** — "it works now!!!" က frustration ပြတာပါ information မဟုတ်
- **Body မပါ** — ရှုပ်ထွေးတဲ့ changes တွေက context လိုပါတယ်

#### ✅ Good / ကောင်းတာ

```
fix(auth): resolve token expiration race condition

The previous implementation checked token expiry before the
refresh callback completed, causing intermittent 401 errors
under high concurrency.

Fixes #234
```

```
feat(parser): add support for TOML v1.0

- Parse inline tables and dotted keys
- Handle multiline strings with proper escaping
- Add 47 new test cases from the TOML spec

Closes #89
```

```
docs(readme): add bilingual installation guide

Added Myanmar and English instructions for setting up the
development environment on Ubuntu 24.04 with Rust and Python.
```

**Why these are good / ဘာကြောင့် ကောင်းလဲ:**
- **Clear type and scope** — Instantly tells you what category and which module
- **Imperative mood** — "add", "resolve", "fix" (not "added", "resolving")
- **Body explains WHY** — Not just what changed, but the reasoning
- **References issues** — `Fixes #234` auto-closes GitHub issues
- **Under 72 chars on first line** — Renders properly in all Git tools

**မြန်မာ:**
- **Type နှင့် scope ရှင်းတယ်** — ဘယ် category နှင့် ဘယ် module လဲ ချက်ချင်းသိရ
- **Imperative mood** — "add", "resolve", "fix" (မဟုတ် "added", "resolving")
- **Body က ဘာကြောင့်လဲ ရှင်းပြတယ်** — ဘာပြောင်းတာသာမက ဘာကြောင့်ပြောင်းတာလဲပါ
- **Issues ကို reference လုပ်တယ်** — `Fixes #234` က GitHub issues ကို auto-close လုပ်ပေး
- **ပထမစာကြောင်း 72 chars အောက်** — Git tools အားလုံးမှာ ကောင်းကောင်း ပြ

### Commit Message Template / Commit Message Template

```bash
# Set up a commit template globally
# Global commit template သတ်မှတ်ပါ
git config --global commit.template ~/.gitmessage

# Create the template
cat > ~/.gitmessage << 'EOF'
# <type>(<scope>): <subject>  ← Keep under 72 chars
#
# Why this change is needed:
# - 
#
# What this change does:
# - 
#
# Fixes #
EOF
```

---

## 2.2 Interactive Rebase — Editing History Professionally

## Interactive Rebase — History ကို ပရော်ဖက်ရှင်နယ်ပုံစံ ပြင်ဆင်ခြင်း

### When to Use / ဘယ်အခါသုံးမလဲ

**English:**
Use interactive rebase to clean up messy local commits **before** pushing to a shared branch. Never rebase commits that others have already pulled.

**မြန်မာ:**
Shared branch ကို push မလုပ်ခင် ရှုပ်ထွေးတဲ့ local commits တွေကို သပ်ရပ်အောင် ပြင်ဖို့ interactive rebase ကို သုံးပါ။ တစ်ခြားသူတွေ pull လုပ်ပြီးသား commits တွေကို ဘယ်တော့မှ rebase မလုပ်ပါနဲ့။

```bash
# Squash the last 5 commits into one clean commit
# နောက်ဆုံး commit ၅ ခုကို တစ်ခုတည်း clean commit အဖြစ် squash လုပ်ပါ
git rebase -i HEAD~5

# In the editor that opens:
# ဖွင့်လာတဲ့ editor မှာ:
pick abc1234 feat(auth): add login endpoint     # Keep this one
squash def5678 WIP: halfway done                 # Merge into above
squash ghi9012 fix the login thing               # Merge into above
squash jkl3456 forgot a semicolon                # Merge into above
pick mno7890 docs(api): add auth documentation   # Keep this one

# Result: Two clean commits instead of five messy ones
# ရလဒ်: ရှုပ်ထွေးတဲ့ commit ၅ ခုအစား clean commit ၂ ခု
```

---

## 2.3 Git Aliases — Speed Up Your Workflow

## Git Aliases — Workflow ကို အရှိန်မြှင့်ခြင်း

```bash
# Set up useful aliases
# အသုံးဝင်တဲ့ aliases သတ်မှတ်ပါ
git config --global alias.st "status -sb"
git config --global alias.co "checkout"
git config --global alias.br "branch"
git config --global alias.cm "commit"
git config --global alias.lg "log --oneline --graph --decorate --all"
git config --global alias.unstage "reset HEAD --"
git config --global alias.last "log -1 HEAD"
git config --global alias.amend "commit --amend --no-edit"

# Usage:
# git st    → short status
# git lg    → beautiful log graph
# git cm -m "feat: add feature"  → quick commit
# git amend → fix the last commit without changing message
```

---

## Module 2 Summary / မော်ဂျူး ၂ အနှစ်ချုပ်

| Practice | လုပ်ဆောင်ချက် | Benefit / အကျိုး |
|----------|----------------|------|
| Conventional Commits | Standardized message format | Machine-parseable history |
| Imperative mood | "add feature" not "added feature" | Consistent with Git's own messages |
| Body + Footer | Explain why + reference issues | Context for future developers |
| Interactive rebase | Clean up before sharing | Professional PR history |
| Git aliases | Shortcuts for common commands | Speed and muscle memory |

---

**Next: [Module 3 — Modern Branching Strategy →](module-3-branching-strategy.md)**
