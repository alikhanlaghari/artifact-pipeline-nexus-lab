# Artifact Pipeline Lab (DevOps Project)

## 📌 Overview
This project demonstrates a structured DevOps workflow for building and managing application artifacts using multiple technologies:

- Java (Maven)
- Node.js / React
- Artifact organization
- Nexus Repository Manager (upcoming)

---

## 🏗️ Architecture Flow

Source Code → Build → Artifact → Organized Storage → Nexus (next phase)

---

## ⚙️ Tools Used

- Git & GitHub
- VS Code
- Java (JDK 17)
- Maven
- Node.js & npm
- Docker Desktop
- WSL2 (Windows Subsystem for Linux)

---

## 📦 Phase 1 — Environment Setup

### ✅ Completed
- Structured lab workspace
- Integrated multiple repositories
- Installed and configured toolchain
- Fixed WSL + Docker backend issue

### 📚 Key Learning
- Environment setup is critical before builds
- Docker depends on WSL on Windows
- Difference between CLI tools vs backend services

---

## ☕ Phase 2 — Java Maven Build

### ✅ Completed
- Verified Maven project structure
- Built Java application using Maven
- Generated `.jar` artifact
- Executed artifact for validation
- Organized artifact into `/artifacts/java`

### 📚 Key Learning
- `pom.xml` controls build lifecycle
- `.jar` is the deployable unit
- Build output vs artifact distinction
- Artifact organization best practices

---

## 📸 Evidence

### Phase 1
- ![](docs/screenshots/phase-01/phase-01-02-vscode-workspace-open.png)

### Phase 2
- ![](docs/screenshots/phase-02/phase-02-02-maven-build-success-and-jar.png)

---

## 🚀 Next Steps

- Build React + Node.js application
- Package frontend and backend artifacts
- Introduce Nexus Repository Manager using Docker
- Upload and manage artifacts in Nexus