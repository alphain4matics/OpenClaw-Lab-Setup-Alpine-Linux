# 🚀 OpenClaw Lab Setup (Alpine Linux)

This repository provides a streamlined, one-shot setup for **OpenClaw** on Alpine Linux. It is designed for rapid lab deployment and testing environments.

> [!CAUTION]
> **SECURITY WARNING:** The configuration below disables authentication and origin checks. Use this **ONLY** in a private, firewalled lab environment. Do not expose this setup to the public internet.

---

## 📺 Video Guide
For a step-by-step visual walkthrough and more informatics content, check out the official channel:
👉 **[AlphaIn4matics on YouTube](https://www.youtube.com/@alphain4matics)**

---

## ⚡ One-Command Installation
Copy and paste the entire block below into your Alpine terminal to automate the installation, configuration, and launch:

```bash
# 1. Update and Install Dependencies
apk update && apk upgrade && \
apk add --no-cache nodejs-current npm git && \

# 2. Install OpenClaw globally
npm install -g openclaw@latest && \

# 3. Initialize Daemon
openclaw onboard --install-daemon && \

# 4. Apply Lab-Only Security Overrides
openclaw config set gateway.controlUi.dangerouslyAllowHostHeaderOriginFallback true && \
openclaw config set gateway.controlUi.dangerouslyDisableDeviceAuth true && \
openclaw config set gateway.controlUi.allowInsecureAuth true && \
openclaw config set gateway.auth.token "123456-123456-123456" && \

# 5. Launch the Gateway
echo "Starting OpenClaw Gateway on port 12345..." && \
openclaw gateway --port 12345 --bind lan --allow-unconfigured --force --verbose
