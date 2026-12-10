# Software Requirements Specification (SRS) — v1.0
## Project #7: Travel & Tourism — Travel Booking Platform

### Document Revision History
| Version | Date | Author(s) | Summary of Changes |
| :--- | :--- | :--- | :--- |
| v1.0 | 2026-12-01 | Ritu (Member 4) | Initial SRS baseline: Scope, User Classes, Core FR/NFRs, and initial interface overview. |

## 1. Introduction
- **Purpose:** Define functional, non-functional, and third-party API integration requirements for the unified Travel Booking Platform.
- **Scope:** Flight, hotel, and bundled holiday package search, booking, payment, PNR/voucher confirmation, and cancellation.

## 2. User Classes
- **Traveller:** Searches, books holiday packages, pays online, views/cancels bookings.
- **Agent:** Manages curated tour packages and assists customer bookings.
- **Hotel Partner:** Updates room inventory/rates and confirms reservations.
- **Airline API:** Supplies live schedules, seat holds, and PNR issuance.

## 3. Functional Requirements
- **FR-01 (User Registration & Login):** Travellers and Agents shall register and authenticate using email/password with role-based access control (RBAC).
- **FR-02 (Unified Search & Filtering):** Users shall search flights, hotels, and holiday packages by destination, dates, travellers, budget, and ratings.
- **FR-03 (Holiday Package Details):** The system shall display bundled flight segments, hotel room details, inclusions, total price breakdown, and cancellation terms.
- **FR-04 (Inventory Hold & Booking):** Upon initiating 'Book Holiday Package', the system shall place a 15-minute hold on flight seats and hotel rooms prior to charging payment.
- **FR-05 (Payment Processing):** The platform shall process payments via a PCI-DSS compliant gateway and store only masked references/transaction IDs.
- **FR-06 (Confirmation & PNR Issuance):** After payment approval, the system shall confirm both airline PNR and hotel voucher and email a unified itinerary.
- **FR-07 (Cancellation & Refund):** Travellers and Agents shall cancel eligible bookings according to partner policies and trigger automated payment refunds.
- **FR-08 (Agent Package Management):** Agents shall create, update, publish, and archive curated holiday packages with configurable markup/commission.

## 5. Third-Party API Integration Requirements (Mamoon — Member 3)
- *Pending Sprint 1 Review: Detailed REST contracts, auth, timeouts, and Saga rollback rules.*
