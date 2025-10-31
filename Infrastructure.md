# Infrastructure

## Overview

This document describes the infrastructure, tooling, and support systems for the InduDoc Transformer project.

---

## 1. Version Management

### Package Manager
- **[uv](https://docs.astral.sh/uv/)**: Fast Python package and project manager
  - Manages dependencies via `pyproject.toml`
  - Creates and manages virtual environments automatically
  - Provides reproducible builds with `uv.lock`

### Python Version
- **Python 3.13+** (minimum required version)
- Version specified in `pyproject.toml` and `.python-version`

### Dependency Management
- **Production dependencies**: Core libraries (PyMuPDF, pandas, NiceGUI, etc.)
- **Development dependencies**: Testing, linting, type checking tools
- **Dependency groups**:
  - `dev`: Development tools (pytest, ruff, mypy, jupyterlab)
  - `test`: Testing frameworks (pytest, pytest-timeout)

### Version Control
- **Git** with GitHub repository
- Branch strategy:
  - `master`: Main production branch
  - `dev`: Development branch
  - Feature branches: Created from issues (e.g., `77-continuous-improvement-of-ui`)

---

## 2. Documentation Systems

### Primary Documentation
- **README.md**: Project overview, installation, usage instructions
- **Wiki**: GitHub Wiki for:
  - Requirements specifications.
  - User Guides.
  - Architecture diagrams.
  - Team roles and planning

### Code Documentation
- **Docstrings**: Inline Python documentation
- **Type hints**: Static type annotations throughout codebase

---

## 3. Build Management

### Build Targets

1. **CLI Executable** (Windows)
   - Single-file console application
   - Built with PyInstaller
   - Output: `InduDoc-CLI-Windows.exe`

2. **GUI Applications** (Multi-platform)
   - Built with `nicegui-pack`
   - Platforms: Windows, Linux, macOS
   - Includes bundled static files and configuration
   - Native window mode support

3. **Docker Image**
   - Python 3 slim base image
   - UV package manager integration
   - Exposed on port 8080
   - Frozen dependencies for reproducibility

### Docker Support
- **Dockerfile**: Multi-stage build with uv
- **docker-compose.yml**: Container orchestration

---

## 4. Defect Tracking

### Issue Management

- **GitHub Issues**: Primary defect and feature tracking system [https://github.com/EPDF-Extractor/indu-doc-transformer/issues](https://github.com/EPDF-Extractor/indu-doc-transformer/issues)

### Project Board

- **GitHub Projects**: Team planning and sprint management
- Location: [[text](https://github.com/orgs/EPDF-Extractor/projects/5)](https://github.com/orgs/EPDF-Extractor/projects/5)

---

## 5. CI/CD Infrastructure

### GitHub Actions Workflows

![alt text](resources/python-app-wf.png)

#### **Test Pipeline**

- **Triggers**: Push to `master`/`dev`, PRs, version tags (`v*`)
- **Environment**: Ubuntu 22.04
- **Steps**:
  1. Install system dependencies
  2. Setup UV package manager
  3. Install Python dependencies
  4. Run pytest with coverage (`--cov=src/indu_doc`)
  5. Generate coverage reports (XML + HTML)
  6. Upload coverage artifacts

#### **Build Pipeline**

**CLI Build** (Windows 2025):

- Builds Windows console executable
- Artifact: `InduDoc-CLI-Windows.exe`

**GUI Build** (Multi-platform):

- Matrix strategy: Windows, Ubuntu, macOS
- Uses NiceGUI pack with static files

#### **Release Pipeline**

- **Trigger**: Version tags (e.g., `v1.0.0`)

#### **Dependency Review**

- Makes sure dependencies are compatible with the project's MIT license.
- Checks for security vulnerabilities in dependencies
- Runs on pull requests

### Code Quality Checks

- **CodeQL**: Static code analysis for security and quality, Triggers on PRs
- **Ruff**: Python linter and formatter
- **MyPy**: Static type checking
- **Flake8**: Style guide enforcement
- **Pytest**: Unit and integration testing.
- **Coverage**: Minimum coverage tracking with reports
  