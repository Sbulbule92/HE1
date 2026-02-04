# Ignition Project – Source Repository

## 📌 Overview
This repository contains the **source-controlled Ignition project** for the **[Project / Plant Name]** system.
It follows a **Git-based Dev → Test → Prod workflow** to ensure safe collaboration, traceability, and controlled deployment.

> **Important:**  
> This repository stores **project logic only** (views, scripts, tags, queries).  
> Gateway configuration and environment-specific settings are **not** stored in Git.

---

## 🏗 Repository Structure

```
Ignition-Project/
│
├── ignition-projects/
│   └── MyIgnitionProject/
│       ├── views/
│       ├── scripts/
│       ├── named-queries/
│       ├── tags/
│       ├── alarms/
│       ├── reports/
│       └── resources.json
│
├── sql/
│   ├── schema.sql
│   └── procedures.sql
│
├── docs/
│   ├── Ignition_Git_Process.docx
│   └── Deployment_SOP.pdf
│
├── releases/
│   └── v1.0.0.md
│
├── .gitignore
└── README.md
```

---

## 🔑 Core Principles

- Git is the **single source of truth** for Ignition project logic
- Developers **never work directly** on shared gateways
- Each developer uses a **local DEV gateway**
- TEST and PROD gateways are **deployment-only**
- ZIP exports are **never committed** to Git

---

## 🌍 Environments

| Environment | Purpose | Editable |
|------------|--------|----------|
| DEV | Local development gateway | ✅ Yes |
| TEST | Client validation / UAT | ❌ No |
| PROD | Live production system | ❌ No |

---

## 👨‍💻 Developer Workflow

### 1️⃣ Start of day
```bash
git pull origin develop
```

- Import project into **local DEV gateway**
- Open Designer connected to local gateway

---

### 2️⃣ Development
- Work only on assigned resources (views, queries, scripts, UDTs)
- Test changes locally

---

### 3️⃣ Share changes
1. Export project as **Project Folder (File System)**
2. Commit and push:
```bash
git add .
git commit -m "Feature: downtime entry screen"
git push origin develop
```

---

## 🔄 Receiving Changes from Others

1. Pull latest code:
```bash
git pull origin develop
```

2. Import updated project into local gateway  
3. Review and test new changes in Designer

---

## 🚀 Deployment Process

### TEST Deployment
- Import validated project from Git into TEST gateway
- Configure environment-specific settings manually
- Perform UAT

### PROD Deployment
- Only **tagged releases** are deployed
- Gateway backup is mandatory before deployment
- No direct development is allowed in PROD

---

## 🧬 Versioning & Releases

- Releases are tagged in Git:
```bash
v1.0.0
v1.1.0
```

- Each release has a corresponding note in:
```
/releases/
```

---

## 🚫 What is NOT in Git

The following are **never committed**:
- Database connections
- OPC / PLC connections
- Tag providers
- Identity providers & users
- Gateway settings
- Licenses
- Secrets / passwords

These are configured **per environment**.

---

## 📄 Documentation

- **Git Process:** `/docs/Ignition_Git_Process.docx`
- **Deployment SOP:** `/docs/Deployment_SOP.pdf`
- **SQL Scripts:** `/sql/`

---

## 🏁 Key Rule

> **Never edit shared gateways.  
> Never commit ZIP files.  
> Git stores logic, gateways store configuration.**

---

## 📞 Ownership

- **Project Lead:** [Your Name]
- **Team:** [Controls / MES Team]
- **Client:** [Client Name]
