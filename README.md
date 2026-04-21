# Playwright Setup

Complete guide to installing and configuring Playwright for cross-browser testing using Node.js.

---

## 🚀 Setup Instructions

Follow the steps below to set up Playwright in your project.

---

### 1️⃣ Initialize Playwright Project
Initializes a new Playwright project with default configuration and sample tests.

```bash
npm init playwright@latest
```

---

### 2️⃣ Install Dependencies
Installs all project dependencies listed in `package.json`.

```bash
npm install
```

---

### 3️⃣ Clean Install (Recommended for CI/CD)
Installs dependencies exactly as defined in `package-lock.json` for consistent and reliable builds.

```bash
npm ci
```

---

## ▶️ Running Tests

Run all tests:
```bash
npx playwright test
```

Run tests in headed mode (browser visible):
```bash
npx playwright test --headed
```

Show reports
```bash
npx playwright show-report
```

---

## 🎥 Record Tests (Codegen)

Generate test scripts by recording browser actions:

```bash
npx playwright codegen
```

---

## 📁 Project Structure

```
├── tests/
├── playwright.config.ts
├── package.json
└── package-lock.json
```

---

## 🛠️ Requirements

- Node.js (LTS version recommended)
- npm (comes with Node.js)
- VS Code (optional)

---

## 📌 Notes

- Ensure Node.js is added to system PATH  
- Use Command Prompt or properly configured terminal  
- If browsers are not installed, run:
  ```bash
  npx playwright install
  ```
