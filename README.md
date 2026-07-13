# GAM 2.0

> Next Generation Medical Practice Management System

![Java](https://img.shields.io/badge/Java-21+-orange)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-3.x-brightgreen)
![React](https://img.shields.io/badge/React-19-blue)
![MariaDB](https://img.shields.io/badge/MariaDB-supported-blue)
![License](https://img.shields.io/badge/license-GPL_v3-blue)

---

## Overview

GAM (Geräte- und Administrationsmanagement) is a modular practice management platform originally developed over many years for a medical practice environment.

GAM 2.0 is a complete modernization of the original system while preserving the proven business concepts of GAM 1.0.

Current focus:

- Medical device management
- Billing
- Administration
- Workflow management
- Multi-language support
- Offline-first architecture

---

## Features

- Modular architecture
- Spring Boot backend
- React frontend
- MariaDB
- Multilingual UI
- ZUGFeRD invoices
- Integrated PDF generation
- TTS support
- REST API
- Role-based permissions
- Workflow engine

---

## Architecture

```mermaid
graph LR

Frontend --> Backend
Backend --> Database

Backend --> Billing
Backend --> Devices
Backend --> Administration
Backend --> Workflow
Backend --> Translation
```

---

## Documentation

The complete architecture documentation can be found here:

- 📖 Band 1 – History and Architecture
- 📖 Band 2 – Billing
- 📖 Band 3 – Medical Device Management
- 📖 Band 4 – Administration
- 📖 Band 5 – Data Model
- 📖 Band 6 – GAM 3.0 Vision
- 📖 Band 7 – Architecture Decisions

---

## Screenshots

*(coming soon)*

---

## Roadmap

- [x] GAM 1.0
- [x] Migration to Spring Boot
- [x] React Frontend
- [x] Modular Administration
- [ ] Complete Workflow Engine
- [ ] Modular Runtime
- [ ] GAM 3.0 Platform

---

## License

GNU GPL v3
