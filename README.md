# ai-env-guard
Secure, monitor, and optimize your .env — with AI-powered smarts
** (Dual Mode + VS Code Extension + Offline ML + Online AI).
I’ve written it so you can drop it into your repo and it’s already npm/publishing ready.

---

````markdown
# 🛡️ AI Env Guard

> **AI-powered .env security scanner & lifecycle manager** — works **offline** with a local ML model or **online** with API-powered scanning.  
> Includes **VS Code extension** for real-time secret detection.

---

## 🚀 Features

✅ **Dual Mode AI** – Offline (local ML) & Online (API-based) scanning.  
✅ **Detects leaked API keys, secrets & tokens** in `.env` and code files.  
✅ **Real-time scanning in VS Code** via extension.  
✅ **Git pre-commit hook** to block committing secrets.  
✅ **Customizable rules** via `model.json`.  
✅ **Security score & detailed report**.  
✅ **Zero dependencies for offline mode** – no internet required.  

---

## 📦 Installation

```bash
npm install -g ai-env-guard
````

For local use (without global install):

```bash
npm install ai-env-guard --save-dev
```

---

## 🖥 Usage

### **Offline Scan (default)**

```bash
npx ai-env-guard scan
```

Example Output:

```
🔍 Scanning .env files...
📜 Report:
⚠ JWT_SECRET is too short
🚨 AI Warning for AWS_KEY: Likely sensitive value (offline ML)
Security Score: 85 %
```

---

### **Online Scan**

1. Get an API key from your AI provider (OpenAI, Gemini, Claude, etc.).
2. Set environment variables:

```bash
export AI_ENV_GUARD_MODE=online
export AI_ENV_GUARD_API_KEY="your-api-key"
```

3. Run:

```bash
npx ai-env-guard scan
```

---

### **Install Git Hook**

```bash
node -e "import('./src/hooks.js').then(m => m.installGitHook())"
```

Blocks commits if secrets are detected.

---

## 🧠 Offline ML Model

* Uses a lightweight **`model.json`** ruleset.
* Detects common secret patterns:

  * API keys
  * JWT tokens
  * AWS keys
  * Anything long & random

Edit `src/ml/model.json` to customize detection.

---

## 🛠 VS Code Extension

The extension scans `.env` and code files **as you type**.

### Install Locally:

```bash
cd vscode-extension
npm install
code --install-extension ai-env-guard.vsix
```

### Features:

* Highlights suspicious values in `.env` files.
* Warnings appear in Problems panel.
* Uses **offline ML mode** for instant detection.

---

## 📌 Roadmap

* [ ] Auto `.env.example` generator
* [ ] Type-safe config builder for TS projects
* [ ] Secret rotation suggestions
* [ ] Cloud secret vault sync

---

## 🤝 Contributing

1. Fork the repo.
2. Create a feature branch:

   ```bash
   git checkout -b feature-name
   ```
3. Commit changes & push:

   ```bash
   git push origin feature-name
   ```
4. Create a Pull Request.

---
