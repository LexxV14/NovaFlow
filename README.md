<div align="center">

# NovaFlow

![Tampilan](design\mockup\adminDashboardDark.png)

**Campus organization management system.**
Membership, activities, attendance, finance, archives, and reporting in one flow.

![Status](https://img.shields.io/badge/status-design%20phase-blue)
![Modules](https://img.shields.io/badge/modules-10-8A2BE2)
![Use Cases](https://img.shields.io/badge/use%20cases-73-success)
![License](https://img.shields.io/badge/license-TBD-lightgrey)

[Design](#design) · [Features](#features) · [Getting Started](#getting-started) · [Roadmap](#roadmap) · [Contributing](#contributing)

</div>

---

## Table of Contents

- [About](#about)
- [Features](#features)
- [User Roles](#user-roles)
- [Design](#design)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Usage](#usage)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Team](#team)
- [License](#license)
- [Acknowledgments](#acknowledgments)

## About

Student organizations usually run on scattered chats, spreadsheets, and shared folders. Member records get lost between terms, proposals stall without a clear approval path, and reports take days to compile.

NovaFlow brings the whole organization into one system with role-based access, so every officer, member, and advisor works from the same source of truth.

The project is a final assignment for the Software Engineering course (2026). It is modeled with UML and designed in Figma before implementation.

## Features

| Module | Highlights |
| --- | --- |
| **1. Authentication & Accounts** | Registration with email verification, login, password reset, temporary lockout, role-based permissions |
| **2. Membership** | Member records and history, organization structure, open recruitment, term handover, alumni |
| **3. Activity Management** | Tiered proposal approval, calendar, committees, QR tickets and check-in, feedback, accountability reports |
| **4. Attendance** | Meeting scheduling, dynamic QR attendance, leave requests, attendance recap, meeting minutes |
| **5. Finance** | Cash in and out, budget requests, member dues, budget vs. actual, period closing |
| **6. Archives** | Document upload and classification, search, access restriction, retention, access logs |
| **7. Correspondence** | Incoming and outgoing letters, digital signature, templates, dispositions |
| **8. Communication & Collaboration** | Announcements, task board, polls, suggestions and complaints, notification center |
| **9. Dashboard & Reporting** | Per-role dashboards, performance reports, activity points, PDF and Excel export |
| **10. System** | Audit trail, backup and restore, system settings, bulk import and export |

## User Roles

| Role | Focus |
| --- | --- |
| Public / Prospective Member | Browse information, register, track application status |
| Admin | Accounts, permissions, terms, master data, system health |
| Chair & Advisor | Proposal approval, performance monitoring, mentoring |
| Treasurer | Cash, budgets, dues, financial reports |
| Secretary | Letters, archives, minutes, attendance recap |
| Member & Division Head | Activities, attendance, tasks, personal profile |
| Alumni | Alumni profile and directory |

## Design

- **System models** (draw.io): use case diagrams per module, activity diagrams with swimlanes, and sequence diagrams for each use case.
- **User interface** (Figma): screens for every role in Dark and Light themes, with expanded and collapsed sidebar states, plus Desktop, Tablet, and Mobile layouts. See the [Figma file](https://www.figma.com/design/NOSLrLMOtGJfpBhgWJFemg/RPL).

<!-- Replace with real screenshots once exported from Figma -->
<!--
<p align="center">
  <img src="docs/screenshots/dashboard-dark.png" width="48%" />
  <img src="docs/screenshots/dashboard-light.png" width="48%" />
</p>
-->

## Tech Stack

> The stack has not been finalized. Fill this in once the team decides.

| Layer | Choice |
| --- | --- |
| Frontend | React |
| Backend | TBD |
| Database | TBD |
| Deployment | TBD |

## Project Structure

```text
novaflow/
├── design/          # Use case, activity, sequence diagrams and UI references
├── docs/            # Modeling document and screenshots
├── intent/          # Per-feature intent, spec, and plan files
├── AGENTS.md        # Project rules for AI coding agents
├── REVIEW.md        # Code review rules
├── lessons.md       # Bug notes and lessons learned
└── README.md
```

## Getting Started

> Application code is not in the repository yet. The steps below are a template to complete once implementation starts.

### Prerequisites

- Git
- Runtime and package manager for the chosen stack (TBD)
- A database server (TBD)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/YOUR_USERNAME/novaflow.git
cd novaflow

# 2. Install dependencies
# TBD

# 3. Configure environment variables
cp .env.example .env

# 4. Run the development server
# TBD
```

## Usage

Once running, sign in with an account that matches your role. Each role lands on its own dashboard, and the sidebar shows only the modules that role can access.

## Roadmap

- [x] Requirements and use case modeling (10 modules, 73 use cases)
- [x] Activity and sequence diagrams
- [ ] UI design in Figma (in progress)
- [ ] Finalize tech stack and database schema
- [ ] Authentication and role-based access
- [ ] Membership and recruitment
- [ ] Activities, attendance, and finance
- [ ] Archives, correspondence, and reporting
- [ ] Testing and deployment

## Contributing

Contributions are welcome.

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m "feat: add your feature"`
4. Push the branch: `git push origin feature/your-feature`
5. Open a pull request

Each feature starts with an `intent.md`, then a `spec.md` and `plan.md` under `intent/<feature-name>/`, and is reviewed against `REVIEW.md` before merging.

## Team

Built by **NEXORA TEAM**.

## License

License to be decided. Add a `LICENSE` file and update the badge above.

## Acknowledgments

- Software Engineering course
- [draw.io](https://www.drawio.com/) and [Figma](https://www.figma.com/) for modeling and interface design
- [Shields.io](https://shields.io/) for badges
