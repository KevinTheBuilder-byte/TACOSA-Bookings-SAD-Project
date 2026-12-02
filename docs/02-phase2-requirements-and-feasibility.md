# Phase 2: Requirements Analysis, Feasibility & Fact-Finding

This document summarizes the **Phase 2** requirements document for **TACOSA Bookings**, covering the project plan, definitions/acronyms, scope, functional and PIECES non-functional requirements, feasibility analysis matrix, use cases, and early user survey results.

---

## 1. Project Plan & Methodology
Phase 2 notes that the system will be developed and implemented using the **FAST Methodology**, with scheduled activities spanning Scope Definition, Problem Analysis, Requirements Analysis, Logical Design, Decision Analysis, Physical Design & Integration, Construction & Testing, and Installation (add visual `docs/assets/phase2-gantt-schedule.png` if included).

---

## 2. Definitions, Acronyms & Abbreviations
* **GUI:** Graphical User Interface
* **API:** Application Programming Interface (rules and protocols allowing software programs to communicate and exchange data)
* **PMS:** Property Management System (central software system of a hotel or attraction managing bookings, check-ins, and operations)
* **Channel Manager:** Tool enabling accommodation providers to manage room availability, rates, and bookings across multiple booking platforms from one place
* **LCT / EST:** Latest Completion Time / Earliest Start Time
* **GPS:** Global Positioning System
* **GERT Chart:** Graphical Evaluation and Review Technique chart

---

## 3. Project Description & Scope
Phase 2 frames TACOSA Bookings as a computerized platform for South Africa that manages tourists, accommodations, and attractions to streamline reservations, automate booking workflows, support reviews, generate period-based reports (by rating and attraction), surface the **top 5 accommodations per time period** based on visits, and charge affiliated businesses a **10% to 15% commission fee**.

### Functional Scope Areas
* Maintain tourists, accommodations, and attractions
* Book accommodations and attractions
* Receive tourist payments and client commissions
* Review accommodations and attractions
* Generate reports and present top 5 accommodations per time period based on visits

### GUI Areas Identified
* Login
* Maintain Tourists, Accommodations, and Attractions
* Reviewing accommodations and attractions
* Review Accommodations & Attractions Reporting

---

## 4. Functional Data, Requirements & Processes
Phase 2 specifies input data, processing rules, and outputs across core workflows:

* **Maintain Attractions (Add / Edit / Delete):** Validates required fields, data types, and unique `Attraction ID`; uses confirmation dialogs; on deletion, removes attraction bookings from the Attraction PMS and notifies affected tourists via email.
* **Maintain Tourists (Add / Edit / Delete):** Validates required fields, data types, and unique email/ID; assigns Tourist ID (national ID or passport number) and hashes passwords; on edit, updates prior PMS reservations if needed; on deletion, cancels/anonymizes booking history as specified.
* **Maintain Accommodations (Add / Edit / Delete):** Validates required fields, data types, and unique `Accommodation ID` (including accommodation type, location, pricing per night, room count, and facilities); on deletion, removes bookings from the Accommodation PMS and emails affected tourists.
* **Book Accommodations & Attractions:** Validates tourist ID, checks room capacity/date availability or attraction capacity/date/time slot, calculates totals, processes payment, stores booking records, and returns a booking reference/confirmation or error.
* **Payment Processing:** Validates user and payment details (card, EFT, etc.), authorizes payment, records the transaction with a transaction ID and receipt, and updates booking status.

---

## 5. Non-Functional Requirements (PIECES Framework)
* **Performance:** Load within two minutes of access, handle `1,000+` concurrent users without crashing, and process transactions within 10 seconds.
* **Information:** Accurate itinerary/booking reports, organized data storage across domain entities, and real-time updates when changes occur.
* **Economics:** Stay within budget and keep ongoing maintenance costs reasonable.
* **Control or Security:** Authenticated login (username and password), external verification of legitimate listings, encryption, transaction authentication, and activity accounting (AAA framework).
* **Efficiency:** Autofill for returning users and efficient search/sorting algorithms.
* **Service:** Accessibility for international tourists and price options across socio-economic segments.

---

## 6. Feasibility Analysis Matrix
Phase 2 compared three candidate solutions across weighted criteria (`100%` total):

| Criterion | Weight | Candidate 1: As-Is | Candidate 2: COTS (Booking.com-type) | Candidate 3: Custom TACOSA |
| :--- | :--- | :--- | :--- | :--- |
| **Technical Feasibility** | 20 | 20 | 50 | 80 |
| **Operational Feasibility** | 10 | 30 | 75 | 90 |
| **Risk Feasibility** | 20 | 15 | 30 | 90 |
| **Economic Feasibility** | 20 | 90% (est. R810k) | 75% (est. R1.4M) | 60% (est. R2.1M–R2.3M) |
| **Schedule Feasibility** | 10 | 80 (3–4 mos) | 90 (6–7 mos) | 60 (8–10 mos) |
| **Cultural Feasibility** | 10 | 80 | 95 | 70 |
| **Legal Feasibility** | 10 | 50 | 75 | 95 |
| **Weighted Total** | **100%** | **39%** | **63%** | **74.5%**

---

## 7. Use Cases & Fact-Finding Questionnaire
Phase 2 defined use cases covering login, maintaining attractions/tourists/accommodations, reviewing accommodations/attractions, generating reports, and presenting top 5 accommodations by visits over a time period (add visual `docs/assets/phase2-use-case-diagram.png` if included).

An initial questionnaire collected **6 responses** as an early pilot sample (add visual `docs/assets/phase2-survey-charts.png` if included). Notable patterns among those 6 respondents included:
* Most traveled occasionally (`50%`) or rarely (`33.3%`), with `16.7%` traveling very often (monthly)
* Half (`50%`) usually booked via online websites/apps, while `33.3%` booked directly through the business
* `66.7%` rated booking accommodations and attractions in one system `5` out of `5`
* Common booking pain points selected were lack of reliable reviews (`100%`, `6/6`), difficulty comparing prices (`66.7%`, `4/6`), payment issues (`33.3%`, `2/6`), and poor website/app design (`33.3%`, `2/6`)
* Top desired features included an easy/fast booking process (`83.3%`, `5/6`), price comparison (`83.3%`, `5/6`), and booking history tracking (`66.7%`, `4/6`).
