# TACOSA Bookings — System Evolution Log

This log documents how system requirements, models, and technology choices changed across the lifecycle of **TACOSA Bookings**.

---

## 1. AI & Technology Stack Evolution
* **Early Planning (Phase 1):** Documented initial constraints around tooling and budget (such as Visual Studio 2022 Community Edition and a ChatGPT Plus line item in early budget estimates).
* **Current Technical Direction:** Aligned on **C#**, **.NET Framework**, **Microsoft SQL Server**, and the **Groq AI API** for AI assistant functionality.

---

## 2. Database Schema Refinements
* **Phase 3 Document Model:** Modeled `ACCBOOKINGS` and `ATTRACTIONBOOKINGS` separately with `TRANSACTIONS` linked via nullable booking foreign keys.
* **Latest SQL Server Model:** Introduced a unified `Bookings` table (`BookingID`, `TouristID`, `BookingType`, `BookingStatus`) connected to `AccBookings`, `AttractionBookings`, and `Transactions` (with `Commission`), and added `CountryOfOrigin`.

---

## 3. Scope, Schedule & Survey Context
* **Schedule & Feasibility:** Phase 1 noted a 7-month schedule alongside time and experience constraints, while Phase 2's feasibility evaluation scored a full custom build at `60%` for schedule feasibility (`8–10` months estimated).
* **Survey Sample Size:** Phase 2's questionnaire summary reflects an early pilot sample of **6 responses** used to identify user priorities around reviews, price comparison, and combined booking.
