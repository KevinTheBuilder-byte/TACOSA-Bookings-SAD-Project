# Phase 1: Scope Definition & Project Proposal

This document captures the initial planning, problem framing, constraints, scope, goals, proposed schedule, budget estimates, and stakeholder roles for **TACOSA Bookings** from **Phase 1**.

> **Context Note:** Phase 1 represents early project planning. Later phases and implementation work refined the scope, database design, and technology choices (including aligning on **C#**, **.NET Framework**, **Microsoft SQL Server**, and the **Groq AI API**). See [`04-system-evolution-log.md`](04-system-evolution-log.md) for changes over time.

---

## 1. Background
TACOSA is presented as a South African online platform helping users reserve accommodation, transportation, and tourist attractions in one place while promoting South African culture and visibility across destinations in the country.

---

## 2. Problem Statement
Fragmented booking across separate providers and channels slows down reservations and limits visibility for local destinations and smaller tourism businesses. Phase 1 establishes the need for a unified booking platform that improves booking efficiency while showcasing South African destinations and culture.

---

## 3. Project Constraints
Phase 1 identified four primary constraints:
* **Budget / Tooling:** Limited funds for expensive commercial tools, leading to the selection of **Visual Studio 2022 Community Edition**
* **Third-Party Dependencies:** Reliance on external booking services (hotels, transport providers, attractions), where availability, reliability, and response speed can limit system functionality
* **Team Experience:** Limited prior knowledge/experience building a system of this type
* **Schedule:** Tight timeline relative to scope (noted as a 7-month completion window in Phase 1)

---

## 4. Scope Definition
Phase 1 defined the initial functional areas in scope:
* Maintenance of users
* Maintenance of accommodation
* Maintenance of chatbot
* Maintenance of attractions
* Maintenance of transport
* Allowing users to request reports
* Interfacing with external service provider systems
* Interfacing with GPS services

---

## 5. Project Goals
Key goals highlighted in Phase 1 include:
* **Safety and Convenience:** Providing information about safe areas, reviews, and local South African cultural tips
* **Time and Cost Saving:** Helping users build a detailed itinerary
* **Promoting Local Business:** Surfacing smaller local restaurants, hotels, guides, and attractions that lack visibility or marketing budgets

---

## 6. Opportunities to Improve
Phase 1 identified several improvement opportunities:
* Supporting additional payment methods (such as EFT, mobile wallets, and international cards)
* Improving system security and reducing data breach risks, especially during funds transfer and financial data handling
* Making the platform mobile/cellphone-friendly so users do not always need a laptop
* Adding multilingual support (such as **isiZulu**, **Afrikaans**, and **Sotho**) to reflect South Africa's diversity and assist non-English-speaking tourists
* Suggesting bundled packages (such as safari + hotel + transport + restaurant)

---

## 7. Proposed Schedule & Milestones
Phase 1 recorded initial target dates/milestones across the project steps:
* **Scope Definition:** Proposed date `17-02-2026` (scope outlined in the project proposal document)
* **Problem Analysis:** Proposed date `17-02-2026` (problem identification, solution strategies, milestones, and financial viability)
* **Requirements Analysis:** Multi-user support, fast response times, and independent operation (`TBD` in Phase 1)
* **Logical Design:** UI, process, and database layers, plus input/output design (`TBD` in Phase 1)
* **Decision Analysis:** Selecting Visual Studio 2022 Community Edition and ASP.NET for authentication and role-based authorization (`TBD` in Phase 1)
* **Physical Design & Integration, Construction & Testing, and Installation:** Marked `TBD` in Phase 1

---

## 8. Initial Budget Estimates (Hardware, Software & Salaries)
Phase 1 included preliminary cost estimates (in ZAR) across a 7-user / 7-worker model:

| Category | Item / Line Description | Phase 1 Estimate (ZAR) |
| :--- | :--- | :--- |
| **Hardware** | Desktops / laptops (`7 × R18,000`) | R126,000 |
| **Hardware** | Monitors (`7 × R3,000`) | R21,000 |
| **Hardware** | Mice (`7 × R800`) | R5,600 |
| **Hardware** | UPS units (`7 × R2,500`) | R17,500 |
| **Hardware** | Printers and scanners | R6,000 |
| **Hardware** | Networking equipment | R8,000 |
| **Hardware** | Server | R70,000 |
| **Software & AI** | Microsoft Office 365 Business (1-year subscription, `7` users) | R17,418.52 / yr (~R2,488.36 / mo) |
| **Software & AI** | SQL Server Standard License (estimated) | R25,000 |
| **Software & AI** | Antivirus / security software (`7 × R800 / yr`) | R5,600 / yr |
| **Software & AI** | Windows 11 Pro licenses (`7 × R3,000`) | R21,000 |
| **Software & AI** | ChatGPT Plus for chatbot (`7 × R400 / mo` annual figure shown in deck) | R2,800 / yr |
| **Labor** | Worker salaries (`7` workers; base and optional overtime figures in deck) | R2,898,693 (base) / R13,020 (overtime)

> **Note:** Phase 1 budget numbers reflect early proposal assumptions—subsequent work moved toward a leaner academic/developer setup using **C# / .NET Framework**, **Microsoft SQL Server**, and the **Groq AI API**.

---

## 9. Internal Resources & Roles
Phase 1 identified the following roles:
* **System Owner / Sponsor:** Mrs. Linda Redelinghuys (Director)
* **Tourism Administrators:** Manage destinations, attractions, and bookings; update prices and availability
* **Customer Support Staff:** Handle booking queries and complaints; assist tourists with reservations
