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

## ⚛️ Phase 3 — React + Node.js Build

### ✅ Completed
- Verified full-stack project structure (frontend + backend)
- Installed backend dependencies
- Identified build requirement before backend start
- Built backend using webpack (`server.bundle.js`)
- Validated backend running on port 3080
- Installed frontend dependencies
- Ran React frontend on `localhost:3000`
- Built production frontend (`build/` folder)
- Organized frontend artifact into `/artifacts/frontend`
- Organized backend artifact into `/artifacts/backend`

### 📚 Key Learning
- Full-stack apps contain separate frontend and backend pipelines
- Node backend may require bundling before execution
- React production artifact is the `build/` folder
- Multi-artifact systems require structured organization
- Different technologies produce different artifact formats

---

## 📦 Phase 5 — Nexus Artifact Repository (Docker)

### ✅ Completed
- Installed and ran Nexus Repository Manager using Docker
- Accessed Nexus UI via localhost
- Completed initial admin setup
- Created `raw-hosted-lab` repository
- Uploaded multiple artifact types:
  - Java `.jar`
  - Frontend build `.zip`
  - Backend bundle `.zip`
- Organized artifacts into structured directories inside Nexus

### 📚 Key Learning
- Difference between Maven vs Raw repositories
- Artifact storage strategies for mixed technologies
- Importance of packaging before uploading artifacts
- Using Docker to run enterprise DevOps tools locally

---

## 📸 Evidence

### Phase 1
- ![](docs/screenshots/phase-01/phase-01-02-vscode-workspace-open.png)

### Phase 2
- ![](docs/screenshots/phase-02/phase-02-02-maven-build-success-and-jar.png)

### Phase 3
- ![](docs/screenshots/phase-03/phase-03-10-frontend-run-success.png)

---

## 🚀 Next Steps

- Build React + Node.js application
- Package frontend and backend artifacts
- Introduce Nexus Repository Manager using Docker
- Upload and manage artifacts in Nexus