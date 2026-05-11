# 🛡️ GhostVault: Isolated Disaster Recovery Engine

![Project Status](https://img.shields.io/badge/Status-Stable-success)
![Security](https://img.shields.io/badge/Security-RSA--2048-blue)
![Isolation](https://img.shields.io/badge/Environment-Chroot--Jail-orange)

An advanced **DevOps-integrated** automation project designed to provide a secure, air-gapped recovery environment for sensitive data. This system orchestrates a professional disaster recovery lifecycle using process isolation and asymmetric encryption.

---

## 🛠️ Tech Stack & Tools

### 💻 Operating Systems
- ![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
- ![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=for-the-badge&logo=ubuntu&logoColor=white)
- ![Debian](https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white)

### 📦 Virtualization & Isolation
- ![Chroot](https://img.shields.io/badge/Chroot-Jail-blue?style=for-the-badge)
- ![LXC](https://img.shields.io/badge/LXC-Gray?style=for-the-badge&logo=linuxcontainers&logoColor=white)

### 🔐 Cryptography & Cloud
- ![GnuPG](https://img.shields.io/badge/GnuPG-0093DD?style=for-the-badge&logo=gnupg&logoColor=white)
- ![Rclone](https://img.shields.io/badge/Rclone-Cloud_Sync-orange?style=for-the-badge)

---

## 🏗️ Project Architecture

The system is built on four core layers of protection:

1.  **Isolation Layer**: Execution inside a pristine **Chroot Jail** to decouple recovery from host OS risks.
2.  **Encryption Layer**: Data is sealed using asymmetric **RSA-2048** keys generated within the secure environment.
3.  **Transport Layer**: Encrypted blobs are dispatched to geo-redundant storage (Dropbox) via **Rclone**.
4.  **Automation Layer**: A unified Bash engine for the lifecycle: **Compress ➔ Encrypt ➔ Dispatch ➔ Wipe**.

---

## ⚙️ How It Works

1.  **Code Integrity**: Validates environment and initializes security daemons like `gpg-agent`.
2.  **Build Phase**: Compiles artifacts and generates cryptographic vaults within the isolated container.
3.  **Deployment**: Automated transfer of verified, encrypted code to secure cloud repositories.

---

## 🚀 Key Challenges Overcome
* **Headless Auth**: Bypassed GUI requirements for Cloud OAuth2 flows in terminal environments.
* **Daemon Management**: Resolved socket communication between host and isolated jail for encryption agents.
* **Zero-Footprint**: Designed for high-security environments with minimal local trace.

---

> **📋 Note on Security**: This repository focuses on the architecture and deployment logic. All private keys, tokens, and sensitive scripts have been omitted to maintain the **Zero-Footprint** security principle.
