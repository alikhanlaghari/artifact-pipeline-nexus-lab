# Artifact Pipeline Lab (DevOps Project)

## 📌 Overview
This project demonstrates a structured DevOps workflow for building and managing application artifacts using multiple technologies:

- Java (Maven)
- Node.js / React
- Artifact organization
- Nexus Repository Manager (Docker)

---

## 🏗️ Architecture Flow

Source Code → Build → Artifact → Organized Storage → Nexus Repository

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
- Integrated repositories
- Installed required tools
- Fixed WSL + Docker backend issue

### 📚 Key Learning
- Environment setup is critical
- Docker depends on WSL (Windows)
- CLI tools vs backend services

---

## ☕ Phase 2 — Java Maven Build

### ✅ Completed
- Verified Maven project structure
- Built Java application
- Generated `.jar` artifact
- Executed `.jar` for validation
- Organized into `/artifacts/java`

### 📚 Key Learning
- `pom.xml` controls build lifecycle
- `.jar` = deployable unit
- Artifact vs build output

---

## ⚛️ Phase 3 — React + Node.js Build

### ✅ Completed
- Verified full-stack structure
- Installed backend dependencies
- Built backend (`server.bundle.js`)
- Ran backend on port 3080
- Installed frontend dependencies
- Ran frontend on `localhost:3000`
- Built production frontend (`build/`)
- Organized artifacts:
  - `/artifacts/frontend`
  - `/artifacts/backend`

### 📚 Key Learning
- Frontend & backend pipelines differ
- React → build folder
- Node → bundle or runtime
- Multi-artifact structure is essential

---

## 📂 Phase 4 — Artifact Organization & Cleanup

### ✅ Completed
- Created structured artifact directories:
  - `/artifacts/java`
  - `/artifacts/frontend`
  - `/artifacts/backend`
- Cleaned unnecessary files
- Standardized naming convention
- Organized screenshots into phase folders
- Updated README paths

### 📚 Key Learning
- Clean structure = real DevOps practice
- Artifact clarity improves maintainability
- Naming conventions matter in teams

---

## 📦 Phase 5 — Nexus Artifact Repository (Docker)

### ✅ Completed
- Pulled Nexus Docker image
- Ran Nexus container locally
- Accessed UI (`localhost:8081`)
- Completed admin setup
- Created `raw-hosted-lab` repository
- Uploaded artifacts:
  - Java `.jar`
  - Frontend `.zip`
  - Backend `.zip`
- Verified artifact storage in Nexus

### 📚 Key Learning
- Raw repo = best for mixed artifacts
- Maven repo = strict structure (lesson learned)
- Docker simplifies enterprise tools
- Artifact storage is core DevOps skill

---

## 📸 Evidence

### Phase 1
- ![](docs/screenshots/phase-01/phase-01-02-vscode-workspace-open.png)

### Phase 2
- ![](docs/screenshots/phase-02/phase-02-02-maven-build-success-and-jar.png)

### Phase 3
- ![](docs/screenshots/phase-03/phase-03-10-frontend-run-success.png)

### Phase 4
- ![](docs/screenshots/phase-04/phase-04-01-artifacts-overview.png)

### Phase 5
- ![](docs/screenshots/phase-05/phase-05-08-jar-uploaded-to-nexus.png)

---

## 🚀 Next Steps

- Automate build using CI/CD 
- Push artifacts automatically to Nexus
- Dockerize applications
- Deploy from Nexus artifacts