# semantic-release-auto-tag

A lightweight GitHub Actions utility by **[@NabeelYousafPasha](https://github.com/NabeelYousafPasha)** to **automatically generate and push Git tags** on every push to specific branches.  
It enables consistent, collision-free, and human-error–free release tagging.

---

## 🚀 Why use this?

Manual tagging is error-prone and inconsistent. This automation:

- Eliminates manual version tagging
- Prevents duplicate or conflicting tags
- Enforces a predictable versioning format
- Supports multiple environments (production & staging)
- Works seamlessly with CI/CD pipelines

Perfect for teams that want **simple, reliable release automation** without complex tooling.

---

## 🏷️ Tagging Strategy

Tags are generated automatically based on:
- **Branch**
- **Date**
- **Incremental counter**

### Branch-based prefixes

| Branch | Tag Prefix |
|------|------------|
| `main` | `v` |
| `develop` | `staging-release-version-` |

### Tag format

<prefix>YYYY.MM.DD.<increment>

### Examples
- v2025.12.15.1 
- v2025.12.15.2 
- staging-release-version-2025.12.15.1
- staging-release-version-2025.12.15.2

**Key points:**
- Increment resets daily
- Tags are chronological
- Tags are annotated and pushed automatically

---

## ⚙️ Setup Guide

### 1️⃣ Add the GitHub Action

Create the following file in your repository:

`.github/workflows/auto-tag.yml`


Paste the provided workflow configuration into this file.

This workflow triggers on every push to:
- `main`
- `develop`

---

### 2️⃣ Enable write permissions for GitHub Actions

Go to:

`Repository → Settings → Actions → General`


Under **Workflow permissions**:
- Select **Read and write permissions**
- Save changes

This is required for pushing tags.

---

### 3️⃣ Push to a tracked branch

Once set up, simply push code:

```bash
git push origin develop
git push origin main
```

The action will automatically create and push a new tag based on the defined strategy.

---
## 📁 Repository Structure

```aiignore
.github/
├── workflows/
│   └── auto-tag.yml
├── CODEOWNERS
└── PULL_REQUEST_TEMPLATE.md

```