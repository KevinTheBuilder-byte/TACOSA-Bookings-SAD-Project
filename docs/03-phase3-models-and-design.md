# Phase 3: Use Cases, Process Models & Data Design

This document consolidates the **Phase 3** requirements/modeling artifacts and the **latest SQL Server physical data model** for **TACOSA Bookings**, showing how the system's scope, process flows, and database tables were structured.

---

## 1. Phase 3 Scope & Use Cases
Phase 3 organized the system scope around:
* Maintaining tourists, accommodations, attractions, and room types
* Maintaining accommodation bookings and attraction bookings
* Reviewing accommodations and attractions
* Receiving booking payments and commission percentages
* Reporting accommodations + attractions by rating per time period, top 5 accommodations per time period, and requesting reports

*(Add visual `docs/assets/phase3-use-case-diagram.png` to display the Phase 3 use case diagram.)*

---

## 2. Process Models & Data Flows
Phase 3 and the system process diagrams model core workflows and database interactions across entities and data stores:
* **Booking & Maintenance Flows:** Tourist requests for accommodation or attraction bookings and tourist/attraction maintenance interacting with accommodation, attraction, room type, and booking records
* **Payments, Commission & SQL Server Operations:** Tourist payment submission updating booking/transaction records, admin commission recording on transactions, and CRUD (`SELECT`, `INSERT`, `UPDATE`, `DELETE`) interactions with SQL Server tables (`Tourists`, `CountryOfOrigin`, `Bookings`, `AccommodationBookings`, `Accommodations`, `Transaction`)

*(Add visuals `docs/assets/phase3-process-models.png` and `docs/assets/latest-system-data-flows.png` if included.)*

---

## 3. Data Model Evolution (Phase 3 Doc vs. Latest SQL Server ER Diagram)

### Earlier Phase 3 Logical Model
In the Phase 3 document data model, `ACCBOOKINGS` and `ATTRACTIONBOOKINGS` were modeled as separate booking entities linked to `TOURISTS`, `TYPEOFROOM`, and `ATTRACTIONS`, with `TRANSACTIONS` referencing either `AccBookingID` or `AttractionBookingID` (mutually exclusive at a time).

### Latest Physical SQL Server ER Model
In the latest SQL Server diagram, the schema evolved to center bookings around a shared `Bookings` table:
* **`Tourists`:** `TouristID` (PK), `FirstName`, `LastName`, `DateOfBirth`, `CountryID` (FK -> `CountryOfOrigin`), `IdentificationDoc`, `TouristEmail`
* **`CountryOfOrigin`:** `CountryID` (PK), `CountryName`
* **`Bookings`:** `BookingID` (PK), `TouristID` (FK -> `Tourists`), `BookingType`, `BookingStatus`
* **`AccBookings`:** `BookingID` (PK, FK -> `Bookings`), `AccommodationID` (FK -> `Accommodations`), `RoomTypeName`, `TotalPriceCharged`, `NumOfPeople`, `CheckInDate`, `CheckOutDate`
* **`AttractionBookings`:** `BookingID` (PK, FK -> `Bookings`), `AttractionID` (FK -> `Attractions`), `BookingDate`, `NumOfPeople`, `TotalPriceCharged`
* **`Accommodations`:** `AccommodationID` (PK), `AccommodationName`, `AccommodationDescription`, `AccommodationLocation`, `AccommodationCellNumber`, `AccommodationEmail`, `PricePerNight`, `AccAvailableYN`, `Capacity`
* **`Attractions`:** `AttractionID` (PK), `AttractionName`, `AttractionDescription`, `AttractionLocation`, `AttractionAvailableYN`, `PricePerDay`, `AttractionCellNum`, `AttractionEmail`
* **`Transactions`:** `TransactionID` (PK), `BookingID` (FK -> `Bookings`), `Amount`, `PaymentDate`, `PaymentMethod`, `Status`, `Commission`

*(Add visual `docs/assets/latest-sql-server-er-diagram.png` to display the SQL Server ER diagram.)*
