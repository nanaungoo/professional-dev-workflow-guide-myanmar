# Module 5: Automation with CI/CD

# မော်ဂျူး ၅: CI/CD ဖြင့် အလိုအလျောက်လုပ်ဆောင်ခြင်း

> **Why this matters / ဘာကြောင့် အရေးကြီးလဲ:**
> Manual testing is human — humans forget, rush, and make mistakes. CI/CD runs your tests on every single push, catching bugs before they reach production. It's your automated safety net.
>
> Manual testing က လူ့အလုပ်ပါ — လူတွေမေ့တတ်တယ်၊ အလျင်စလိုလုပ်တတ်တယ်၊ မှားတတ်တယ်။ CI/CD က push တိုင်းမှာ tests ကို run ပေးပြီး production ရောက်ခင် bugs တွေကို ဖမ်းပေးပါတယ်။

---

## 5.1 GitHub Actions — For Rust Projects

## GitHub Actions — Rust Projects အတွက်

### Basic CI Configuration / အခြေခံ CI Configuration

**English:**
Create `.github/workflows/ci.yml` in your repository:

**မြန်မာ:**
Repository ထဲမှာ `.github/workflows/ci.yml` ဖန်တီးပါ:

```yaml
# .github/workflows/ci.yml
name: CI

# Run on every push and pull request to main
# main branch ကို push နှင့် pull request တိုင်းမှာ run ပါ
on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  CARGO_TERM_COLOR: always
  RUSTFLAGS: "-D warnings"  # Treat warnings as errors

jobs:
  # ==========================================
  # JOB 1: Lint and Format Check
  # ==========================================
  lint:
    name: Lint & Format
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust toolchain
        uses: dtolnay/rust-toolchain@stable
        with:
          components: rustfmt, clippy

      - name: Cache cargo registry and build
        uses: actions/cache@v4
        with:
          path: |
            ~/.cargo/registry
            ~/.cargo/git
            target
          key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.lock') }}

      - name: Check formatting
        run: cargo fmt --all -- --check

      - name: Run clippy lints
        run: cargo clippy --all-targets --all-features -- -D warnings

  # ==========================================
  # JOB 2: Test Suite
  # ==========================================
  test:
    name: Test
    runs-on: ubuntu-latest
    needs: lint  # Only test if lint passes
    strategy:
      matrix:
        rust: [stable, nightly]
    steps:
      - uses: actions/checkout@v4

      - name: Install Rust ${{ matrix.rust }}
        uses: dtolnay/rust-toolchain@master
        with:
          toolchain: ${{ matrix.rust }}

      - name: Cache cargo
        uses: actions/cache@v4
        with:
          path: |
            ~/.cargo/registry
            ~/.cargo/git
            target
          key: ${{ runner.os }}-cargo-${{ hashFiles('**/Cargo.lock') }}

      - name: Run tests
        run: cargo test --all-features --verbose

      - name: Run doc tests
        run: cargo test --doc

  # ==========================================
  # JOB 3: Security Audit
  # ==========================================
  security:
    name: Security Audit
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Install cargo-audit
        run: cargo install cargo-audit

      - name: Audit dependencies
        run: cargo audit
```

### Understanding Each Step / အဆင့်တိုင်းကို နားလည်ခြင်း

**English:**
Let's break down what each job does:

**မြန်မာ:**
Job တစ်ခုချင်းစီ ဘာလုပ်လဲ ခွဲခြမ်းကြည့်ပါ:

| Job | What it does / ဘာလုပ်လဲ | Why / ဘာကြောင့် |
|-----|------|------|
| `lint` | Runs `cargo fmt --check` and `cargo clippy` | Catches style issues and potential bugs before they merge |
| `test` | Runs `cargo test` on stable and nightly Rust | Ensures compatibility across Rust versions |
| `security` | Runs `cargo audit` | Finds known vulnerabilities in dependencies |

**Why cache? / Cache ဘာကြောင့်သုံးလဲ:**
Cargo downloads and compiles dependencies from scratch on every run without caching. On a ThinkPad X280, this could take 10+ minutes. Caching reduces it to ~30 seconds for unchanged dependencies.

Cache မသုံးရင် Cargo က dependency တွေကို run တိုင်း အသစ်ကနေ download ပြီး compile လုပ်ပါတယ်။ ThinkPad X280 ပေါ်မှာ ၁၀ မိနစ်ကျော်ကြာနိုင်ပါတယ်။ Cache သုံးရင် dependency မပြောင်းရင် ~၃၀ စက္ကန့်ပဲ ကြာပါတယ်။

---

## 5.2 GitHub Actions — For Python Projects

## GitHub Actions — Python Projects အတွက်

```yaml
# .github/workflows/python-ci.yml
name: Python CI

on:
  push:
    branches: [main, develop]
    paths: ['python/**', 'requirements*.txt']
  pull_request:
    branches: [main]
    paths: ['python/**', 'requirements*.txt']

jobs:
  test:
    name: Test Python
    runs-on: ubuntu-latest
    strategy:
      matrix:
        python-version: ['3.11', '3.12']
    steps:
      - uses: actions/checkout@v4

      - name: Set up Python ${{ matrix.python-version }}
        uses: actions/setup-python@v5
        with:
          python-version: ${{ matrix.python-version }}

      - name: Cache pip
        uses: actions/cache@v4
        with:
          path: ~/.cache/pip
          key: ${{ runner.os }}-pip-${{ hashFiles('requirements*.txt') }}

      - name: Install dependencies
        run: |
          python -m pip install --upgrade pip
          pip install -r requirements.txt
          pip install -r requirements-dev.txt

      - name: Lint with ruff
        run: |
          ruff check python/
          ruff format --check python/

      - name: Type check with mypy
        run: mypy python/ --ignore-missing-imports

      - name: Run tests with pytest
        run: |
          pytest python/ --cov=python --cov-report=xml -v

      - name: Upload coverage
        if: matrix.python-version == '3.12'
        uses: codecov/codecov-action@v4
        with:
          file: ./coverage.xml
```

---

## 5.3 GitLab CI — Cross-Platform Alternative

## GitLab CI — Cross-Platform အခြားရွေးချယ်စရာ

```yaml
# .gitlab-ci.yml
stages:
  - lint
  - test
  - security

variables:
  CARGO_HOME: "${CI_PROJECT_DIR}/.cargo"

# Cache cargo between pipeline runs
# Pipeline runs ကြား cargo cache လုပ်ပါ
cache:
  key: "${CI_COMMIT_REF_SLUG}"
  paths:
    - .cargo/registry/
    - .cargo/git/
    - target/

# ---- LINT STAGE ----
rust-lint:
  stage: lint
  image: rust:latest
  before_script:
    - rustup component add rustfmt clippy
  script:
    - cargo fmt --all -- --check
    - cargo clippy --all-targets --all-features -- -D warnings

python-lint:
  stage: lint
  image: python:3.12
  before_script:
    - pip install ruff mypy
  script:
    - ruff check python/
    - ruff format --check python/
    - mypy python/ --ignore-missing-imports

# ---- TEST STAGE ----
rust-test:
  stage: test
  image: rust:latest
  script:
    - cargo test --all-features --verbose
  artifacts:
    reports:
      junit: target/debug/junit.xml
    when: always

python-test:
  stage: test
  image: python:3.12
  before_script:
    - pip install -r requirements.txt -r requirements-dev.txt
  script:
    - pytest python/ --cov=python --cov-report=xml --junitxml=report.xml
  artifacts:
    reports:
      junit: report.xml
    when: always

# ---- SECURITY STAGE ----
cargo-audit:
  stage: security
  image: rust:latest
  before_script:
    - cargo install cargo-audit
  script:
    - cargo audit
  allow_failure: true  # Don't block pipeline on advisory warnings
```

---

## 5.4 The Development Requirements File

## Development Requirements File

**English:**
Separate your development dependencies from production ones:

**မြန်မာ:**
Development dependencies တွေကို production dependencies တွေနဲ့ ခွဲထားပါ:

```txt
# requirements-dev.txt
# Development-only dependencies — not needed in production
# Development dependencies သာ — production မှာ မလိုပါ
pytest>=7.4
pytest-cov>=4.1
pytest-asyncio>=0.23
ruff>=0.3
mypy>=1.8
black>=24.0
pre-commit>=3.6
```

```bash
# Install for development
# Development အတွက် ထည့်သွင်းပါ
pip install -r requirements.txt -r requirements-dev.txt
```

---

## 5.5 Pre-commit Hooks — Local CI

## Pre-commit Hooks — Local CI

**English:**
Run the same checks locally before pushing. This saves CI minutes and catches issues faster.

**မြန်မာ:**
Push မလုပ်ခင် local မှာ အတူတူ checks တွေ run ပါ။ CI minutes ကုန်ကျမှု သက်သာပြီး issues တွေကို ပိုမြန်မြန် ဖမ်းပေးပါတယ်။

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-json
      - id: check-added-large-files
        args: ['--maxkb=500']

  - repo: https://github.com/astral-sh/ruff-pre-commit
    rev: v0.3.0
    hooks:
      - id: ruff
        args: [--fix]
      - id: ruff-format

  - repo: https://github.com/doublify/pre-commit-rust
    rev: v1.0
    hooks:
      - id: fmt
      - id: clippy
```

```bash
# Install pre-commit hooks
# Pre-commit hooks ထည့်သွင်းပါ
pip install pre-commit
pre-commit install

# Run on all files (first time)
# ဖိုင်အားလုံးပေါ် run ပါ (ပထမဆုံးအကြိမ်)
pre-commit run --all-files
```

---

## Module 5 Summary / မော်ဂျူး ၅ အနှစ်ချုပ်

| CI/CD Platform | Config File | Best For / အကောင်းဆုံး |
|----------------|-------------|------|
| GitHub Actions | `.github/workflows/*.yml` | Open source, GitHub-hosted repos |
| GitLab CI | `.gitlab-ci.yml` | Self-hosted, enterprise, GitLab.com |
| Pre-commit | `.pre-commit-config.yaml` | Local checks before push |

**Key principle / အဓိက နိယာမ:** CI should be fast. On a ThinkPad X280 with 8GB RAM, keep your pipeline under 5 minutes. Use caching aggressively, run jobs in parallel, and skip unnecessary steps for documentation-only changes.

CI က မြန်ရပါမယ်။ ThinkPad X280 8GB RAM ပေါ်မှာ pipeline ကို ၅ မိနစ်အောက် ထားပါ။ Cache ကို အပြည့်အဝ သုံးပြီး jobs တွေကို parallel run ပါ။

---

**Next: [Module 6 — Terminal-Centric Workflow →](module-6-terminal-workflow.md)**
