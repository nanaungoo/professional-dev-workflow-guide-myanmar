# Professional Software Development Workflow for Modern Engineers

# ခေတ်သစ် အင်ဂျင်နီယာများအတွက် ပရော်ဖက်ရှင်နယ် ဆော့ဖ်ဝဲဖွံ့ဖြိုးရေး Workflow

> **Target Audience / ရည်ရွယ်ထားသော စာဖတ်သူ**: Intermediate developers on Ubuntu 24.04 (ThinkPad X280, 8GB RAM) working with Rust, C, and Python
>
> **Language / ဘာသာစကား**: Myanmar (မြန်မာ) + English — နှစ်ဘာသာပြန်

---

## Table of Contents / မာတိကာ

| # | Module / မော်ဂျူး | Page |
|---|---|---|
| 1 | [Secrets Management & Security](module-1-secrets-management.md) | 🔐 |
| 2 | [Professional Git Etiquette](module-2-git-etiquette.md) | 📝 |
| 3 | [Modern Branching Strategy](module-3-branching-strategy.md) | 🌿 |
| 4 | [Effective Documentation](module-4-documentation.md) | 📖 |
| 5 | [Automation with CI/CD](module-5-ci-cd.md) | ⚙️ |
| 6 | [Terminal-Centric Workflow](module-6-terminal-workflow.md) | 💻 |

---

## Prerequisites / ကြိုတင်လိုအပ်ချက်များ

**English:**
Before starting, ensure you have the following installed on your Ubuntu 24.04 system:

```bash
sudo apt update && sudo apt install -y git curl build-essential python3 python3-pip
# Install Rust via rustup
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
```

**မြန်မာ:**
ဒီ tutorial ကို မစတင်ခင် သင့်ရဲ့ Ubuntu 24.04 စနစ်မှာ အောက်ပါ tools တွေ ထည့်သွင်းထားပါ:

```bash
sudo apt update && sudo apt install -y git curl build-essential python3 python3-pip
# Rust ကို rustup မှတစ်ဆင့် ထည့်သွင်းခြင်း
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
```

**Why this matters / ဘာကြောင့် အရေးကြီးလဲ:**
These tools form the foundation of your development environment. Git tracks your code history, the build tools compile your programs, and Rust's toolchain gives you memory safety without a garbage collector — critical for the systems-level work this tutorial targets.

ဒီ tools တွေက သင့်ရဲ့ development environment ရဲ့ အခြေခံ foundation ပါ။ Git က code history ကို track လုပ်ပေးပြီး build tools တွေက program တွေကို compile လုပ်ပေးပါတယ်။ Rust ရဲ့ toolchain က garbage collector မလိုဘဲ memory safety ကို ပေးပါတယ်။

---

## How to Use This Tutorial / ဒီ Tutorial ကို ဘယ်လို အသုံးပြုမလဲ

1. **Read sequentially** — Each module builds on the previous one.
2. **Practice alongside** — Type every command yourself. Don't copy-paste blindly.
3. **Adapt to your project** — The examples use Rust/C/Python repos. Apply the patterns to your own code.

တစ်ခုချင်းစီ အစဉ်လိုက်ဖတ်ပါ — တစ်ခုချင်းစီ module တွေက ရှေ့ module ပေါ်မှာ အခြေခံထားပါတယ်။ Command တွေကို ကိုယ်တိုင်ရိုက်ပြီး လေ့ကျင့်ပါ။ မကိုယ်တိုင် copy-paste မလုပ်ပါနဲ့။

---

*Let's begin. / စတင်ကြပါစို့။*
