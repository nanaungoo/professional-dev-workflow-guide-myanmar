# Module 4: Effective Documentation

# မော်ဂျူး ၄: ထိရောက်သော Documentation

> **Why this matters / ဘာကြောင့် အရေးကြီးလဲ:**
> Your code is a conversation with future developers — including future you. Documentation is the context that makes that conversation intelligible. A project without a README is a building without a sign: technically functional, practically invisible.
>
> သင့် code က အနာဂတ် developer တွေနဲ့ စကားပြောတာပါ — အနာဂတ်က သင့်ကိုယ်သင်လည်း ပါဝင်ပါတယ်။ Documentation က ဒီစကားပြောဆိုမှုကို နားလည်အောင် ကူညီပေးတဲ့ context ပါ။ README မပါတဲ့ project က ဆိုင်းဘုတ်မပါတဲ့ အဆောက်အဦးနဲ့ တူပါတယ်။

---

## 4.1 The Anatomy of a Great README

## ကောင်းမွန်တဲ့ README ရဲ့ ဖွဲ့စည်းပုံ

### The Structure / ဖွဲ့စည်းပုံ

A great README answers these questions in order:
ကောင်းမွန်တဲ့ README က ဒီမေးခွန်းတွေကို အစဉ်လိုက် ဖြေပေးပါတယ်:

1. **What is this?** — One-sentence description
2. **Why should I care?** — The problem it solves
3. **How do I install it?** — Step-by-step setup
4. **How do I use it?** — Quick start examples
5. **How do I contribute?** — Guidelines for contributors
6. **What license?** — Legal terms

### The Template / Template

```markdown
# Project Name

> One-line description of what this project does and why it exists.

[![Build Status](https://img.shields.io/github/actions/workflow/status/OWNER/REPO/ci.yml?branch=main)](https://github.com/OWNER/REPO/actions)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## 🚀 Overview

2-3 sentences explaining the project. What problem does it solve?
Who is it for? What makes it different from alternatives?

## ✨ Features

- Feature one — what it does
- Feature two — what it does
- Feature three — what it does

## 📋 Prerequisites

Before you begin, ensure you have:

- **OS:** Ubuntu 24.04 (or similar Linux distribution)
- **Rust:** 1.75+ (install via [rustup](https://rustup.rs/))
- **Python:** 3.11+ 
- **Git:** 2.40+
- **RAM:** 4GB minimum (8GB recommended)

## 🔧 Installation

### From Source / Source ကနေ

```bash
# Clone the repository
git clone https://github.com/OWNER/REPO.git
cd REPO

# Build the project
cargo build --release

# Run tests
cargo test
```

### Using Package Manager / Package Manager သုံးခြင်း

```bash
# For Python components
pip install -r requirements.txt

# For Rust CLI tool
cargo install --path .
```

## 📖 Usage

### Basic Example / အခြေခံ ဥပမာ

```bash
# Run the application
./target/release/myapp --config config.toml

# Expected output:
# Server running on http://localhost:8080
```

### API Example / API ဥပမာ

```python
from myapp import Client

client = Client("http://localhost:8080")
result = client.process("input data")
print(result)  # {"status": "ok", "output": "..."}
```

### Rust Library Example / Rust Library ဥပမာ

```rust
use myapp::Processor;

fn main() -> Result<(), Box<dyn std::error::Error>> {
    let processor = Processor::new("config.toml")?;
    let result = processor.run("input")?;
    println!("{}", result);
    Ok(())
}
```

## ⚙️ Configuration

| Variable | Description / ဖော်ပြချက် | Default | Required |
|----------|------|---------|----------|
| `APP_PORT` | Server port | `8080` | No |
| `APP_HOST` | Bind address | `0.0.0.0` | No |
| `DATABASE_URL` | PostgreSQL connection string | — | Yes |
| `LOG_LEVEL` | Logging verbosity | `info` | No |

## 🤝 Contributing

We welcome contributions! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'feat: add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Setup / Development Setup

```bash
# Install development dependencies
cargo install cargo-watch cargo-tarpaulin

# Run with auto-reload
cargo watch -x run

# Run tests with coverage
cargo tarpaulin --out Html
```

### Code Style / Code Style

- **Rust:** Run `cargo fmt` and `cargo clippy` before committing
- **Python:** Follow PEP 8, use `black` for formatting
- **Commits:** Follow [Conventional Commits](https://www.conventionalcommits.org/)

## 📄 License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [Library Name](https://github.com/...) — what it does for this project
- [Tool Name](https://github.com/...) — what it does for this project
```

---

## 4.2 Bilingual README Template (Myanmar-English)

## နှစ်ဘာသာ README Template (မြန်မာ-အင်္ဂလိပ်)

**English:**
For projects targeting Myanmar developers, provide a bilingual README. Use a language toggle at the top.

**မြန်မာ:**
မြန်မာ developer တွေကို ရည်ရွယ်တဲ့ project တွေအတွက် နှစ်ဘာသာ README ပေးပါ။ အပေါ်ဆုံးမှာ language toggle ထားပါ။

```markdown
# 🌐 Project Name / Project အမည်

> [English](#english) | [မြန်မာ](#myanmar)

---

<a name="english"></a>
## 🇬🇧 English

### What is this?
A lightweight CLI tool for processing geospatial data on low-resource machines.

### Installation

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
cargo build --release
```

### Usage

```bash
./target/release/geotool process --input data.csv --output result.geojson
```

---

<a name="myanmar"></a>
## 🇲🇲 မြန်မာ

### ဒါက ဘာလဲ?
Low-resource machines တွေပေါ်မှာ geospatial data ကို process လုပ်ဖို့ lightweight CLI tool တစ်ခုဖြစ်ပါတယ်။

### ထည့်သွင်းခြင်း

```bash
git clone https://github.com/OWNER/REPO.git
cd REPO
cargo build --release
```

### အသုံးပြုပုံ

```bash
./target/release/geotool process --input data.csv --output result.geojson
```

### ဘယ်လို contribute လုပ်မလဲ?

1. Repository ကို fork လုပ်ပါ
2. Feature branch ဖန်တီးပါ (`git checkout -b feature/your-feature`)
3. Changes တွေကို commit လုပ်ပါ (`git commit -m 'feat: your feature description'`)
4. Branch ကို push လုပ်ပါ (`git push origin feature/your-feature`)
5. Pull Request ဖွင့်ပါ

### License / လိုင်စင်

MIT License — [LICENSE](LICENSE) ဖိုင်ကို ကြည့်ပါ။
```

---

## 4.3 Inline Documentation — Code Comments That Help

## Inline Documentation — ကူညီပေးတဲ့ Code Comments

### Rust Doc Comments / Rust Doc Comments

**English:**
Rust has built-in documentation support. Use `///` for public items and `//!` for module-level docs.

**မြန်မာ:**
Rust မှာ built-in documentation support ပါပါတယ်။ Public items အတွက် `///` နှင့် module-level docs အတွက် `//!` ကို သုံးပါ။

```rust
//! # Authentication Module
//!
//! This module handles JWT-based authentication for the API server.
//! It provides token generation, validation, and refresh capabilities.

/// Generates a JWT token for the given user.
///
/// # Arguments
///
/// * `user` - The user to generate a token for
/// * `duration` - How long the token should be valid
///
/// # Returns
///
/// A signed JWT token string, or an error if signing fails.
///
/// # Examples
///
/// ```rust
/// use auth::generate_token;
/// use chrono::Duration;
///
/// let user = User::find(1)?;
/// let token = generate_token(&user, Duration::hours(24))?;
/// assert!(token.starts_with("eyJ"));
/// ```
///
/// # Errors
///
/// Returns `AuthError::SigningFailed` if the JWT secret is not configured.
pub fn generate_token(user: &User, duration: Duration) -> Result<String, AuthError> {
    // Implementation here
}
```

### Python Docstrings / Python Docstrings

```python
def calculate_distance(
    lat1: float, lon1: float,
    lat2: float, lon2: float
) -> float:
    """Calculate the great-circle distance between two points.

    Uses the Haversine formula to compute the shortest distance
    over the earth's surface between two GPS coordinates.

    Args:
        lat1: Latitude of point 1 in decimal degrees.
        lon1: Longitude of point 1 in decimal degrees.
        lat2: Latitude of point 2 in decimal degrees.
        lon2: Longitude of point 2 in decimal degrees.

    Returns:
        Distance in kilometers.

    Raises:
        ValueError: If any coordinate is out of valid range.

    Example:
        >>> calculate_distance(16.8661, 96.1951, 21.9162, 95.9560)
        620.45
    """
    # Haversine implementation
    ...
```

---

## 4.4 Documentation Checklist / Documentation စစ်ဆေးရန် စာရင်း

| Item | ✅ | Description / ဖော်ပြချက် |
|------|---|------|
| README.md | ☐ | Project overview, install, usage |
| CONTRIBUTING.md | ☐ | How to contribute |
| LICENSE | ☐ | Legal terms |
| CHANGELOG.md | ☐ | Version history |
| API docs (rustdoc) | ☐ | `cargo doc --open` |
| Code comments | ☐ | Explain WHY, not WHAT |
| Examples directory | ☐ | Working code samples |

---

## Module 4 Summary / မော်ဂျူး ၄ အနှစ်ချုပ်

**မှတ်ချက်:** Documentation ဆိုတာ project ရဲ့ မျက်နှာပါ။ Code ကောင်းပေမယ့် documentation မကောင်းရင် ဘယ်သူမှ သုံးမှာ မဟုတ်ပါဘူး။ README ကို ရေးတဲ့အခါ "ဒါကို ဘယ်သူသုံးမလဲ" ဆိုတာကို စဉ်းစားပြီး ရေးပါ။

---

**Next: [Module 5 — Automation with CI/CD →](module-5-ci-cd.md)**
