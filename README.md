# 🚗 CampusRyde — Verified University Ride-Sharing & Companion Platform

> **A safer, smarter, and student-exclusive daily commute platform designed for university communities.**

[![Process](https://img.shields.io/badge/Methodology-Scrum%20(Agile)-blue)](#)
[![Design](https://img.shields.io/badge/UI%2FUX-Figma-F24E1E?logo=figma&logoColor=white)](https://www.figma.com/design/mqRB6Hi93WPWhPphFvuDd7/CampusRyde?node-id=0-1&t=appC00xmETNZiU8z-1)
[![Docs](https://img.shields.io/badge/Docs-Notion-000000?logo=notion&logoColor=white)](https://app.notion.com/p/CampusRyde-2a1fefab495f80f6a697e4a451f3ae62?source=copy_link)
[![Project Board](https://img.shields.io/badge/Board-Trello-0052CC?logo=trello&logoColor=white)](https://trello.com/invite/b/692ddbacbc137baa04a3132c/ATTIc3d293caff074d84038367b7daf587804EEF8137/campusryde)
[![Diagrams](https://img.shields.io/badge/UML-Draw.io-F08705?logo=diagramsdotnet&logoColor=white)](#)

---

## 📌 1. Project Overview

### The Problem
University students commuting daily in congested cities like Dhaka face a difficult trade-off:
* **Public Buses:** Affordable, yet overcrowded, slow due to frequent stops, and prone to theft/harassment—making students anxious about carrying laptops or valuables.
* **Commercial Ride-Sharing (Uber/Pathao):** Faster, but financially unsustainable on a student budget, while offering no campus-verified peer trust.

### Our Solution
**CampusRyde** connects verified students within the same university network to share daily commutes via bikes and cars. By restricting access strictly to university ID/email-verified students, CampusRyde builds a trusted, cost-sharing, and eco-friendly campus travel ecosystem backed by real-time GPS tracking, emergency SOS alerts, and university security oversight.

---

## 🔗 2. Project Artifacts & Links

| Artifact / Tool | Purpose | Link |
| :--- | :--- | :--- |
| **Notion Workspace** | Master PRD, SRS, User Stories, & Sprint Notes | [Open Notion Doc](https://app.notion.com/p/CampusRyde-2a1fefab495f80f6a697e4a451f3ae62?source=copy_link) |
| **Figma Design System** | Interactive Wireframes & Role-Based UI Prototypes | [Open Figma File](https://www.figma.com/design/mqRB6Hi93WPWhPphFvuDd7/CampusRyde?node-id=0-1&t=appC00xmETNZiU8z-1) |
| **Trello Board** | Product Backlog, Sprint Backlog & Task Tracking (`T-1` to `T-10`) | [Open Trello Board](https://trello.com/invite/b/692ddbacbc137baa04a3132c/ATTIc3d293caff074d84038367b7daf587804EEF8137/campusryde) |
| **Draw.io Diagrams** | Use Case, Class, and Activity UML Diagrams | Stored in `/docs/diagrams/` |

---

## 👥 3. Target User Roles

1. **Student (Passenger):** Searches rides, filters by gender/time, sends companion requests, splits fares, earns milestone discounts, and triggers SOS alerts.
2. **Student (Rider / Driver):** Registers bikes/cars, publishes recurring or one-off ride offers, approves passengers, logs GPS-verified trips, and tracks earnings.
3. **Platform Admin:** Approves student/vehicle verifications, configures discount tiers, monitors platform analytics, and manages user suspensions.
4. **University Admin & Campus Security:** Monitors live SOS emergency alerts, audits emergency ride logs, and generates campus safety compliance reports.
5. **Community Moderator:** Reviews post-ride ratings/reports, issues warnings for minor misconduct, and escalates severe violations.

---

## ✨ 4. Core System Scopes (10 Modules)

1. **User Verification System:** University email/ID registration, OTP two-step verification, and periodic re-verification.
2. **Companion Matching:** Route-based companion suggestions, profile/rating previews, gender filters, and block/report controls.
3. **Ride Creation & Management:** Origin/destination offers, seat availability, recurring weekly schedules, and live status tracking (`requested → accepted → ongoing → completed`).
4. **Discount & Reward System:** Progressive milestone discounts (e.g., 5 rides → 5% off, 10 rides → 10% off) redeemable as ride credits.
5. **Automatic Ride Tracking:** GPS-verified trip logging, distance/duration calculation, and anti-fraud reward validation.
6. **Rating & Feedback:** Bidirectional 5-star reviews, detailed comments, and anonymous safety reporting.
7. **Notification System:** Real-time alerts for ride requests, acceptances, cancellations, reminders, and reward milestones.
8. **Payment & Cost Management:** Transparent fare splitting, cash/mobile banking/in-app wallet support, and digital receipts.
9. **Safety Features:** One-tap SOS emergency button, live trip link sharing with family/security, and verified vehicle badges.
10. **Multi-Vehicle Support:** Separate fare models and multi-vehicle profile switching for both motorcycles and cars.

---

## 🛠️ 5. Software Engineering Methodology & Architecture

### Process Model: Scrum (Agile)
CampusRyde follows an iterative **Scrum** lifecycle with 2–4 week sprints:
* **Product Backlog & Sprint Planning:** Prioritized features tracked as tickets (`T-1` through `T-10`) on Trello.
* **Incremental Delivery:** High-risk safety and authentication features (`User Verification`, `SOS Alerts`) prioritized in early sprints.
* **Quality Assurance:** Documented test suites covering Black Box, Integration, UI, Security, and System Testing (`15+` structured test cases).

### System Design (UML)
* **Use Case Diagram:** Models actor-goal interactions across 5 roles with `<<include>>` and `<<extend>>` relationships.
* **Class Diagram:** Object-oriented domain model inheriting from an abstract `User` class into `StudentPassenger`, `StudentRider`, `Admin`, `CampusSecurity`, and `CommunityModerator`, composed with `Ride`, `Vehicle`, `RideRequest`, `Payment`, `Discount`, `Rating`, and `SOSAlert`.
* **Activity Diagram:** End-to-end ride booking, live GPS tracking, and emergency escalation workflows.

---

## 🌿 6. Git & GitHub Workflow

This repository follows a structured **multi-branch Git workflow** mapped directly to Trello feature tickets:

* `main` — Production-ready, stable releases and finalized documentation.
* `stage` — Pre-production testing and QA verification branch.
* `dev` — Active integration branch where completed feature branches merge via Pull Requests.
* `feature/T-<id>` — Short-lived task branches (e.g., `feature/T-1` for User Verification, `feature/T-5` for Campus Security, `feature/T-9` for Payment & Cost Sharing).

### Standard Contributor Flow
```bash
# 1. Sync with dev and create a feature branch matching the Trello ticket ID
git checkout dev
git pull origin dev
git checkout -b feature/T-9

# 2. Implement changes and commit using Conventional Commits
git add .
git commit -m "feat: implement Payment & Cost Sharing System (T-9)"

# 3. Push branch and open a Pull Request into `dev` for peer review & squash merge
git push -u origin feature/T-9