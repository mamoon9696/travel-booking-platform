# Software Requirements Specification (SRS) — v2.0
## Project #7: Travel & Tourism — Travel Booking Platform

### Document Revision History
| Version | Date | Author(s) | Summary of Changes |
| :--- | :--- | :--- | :--- |
| v1.0 | 2026-12-01 | Ritu (Member 4) | Initial SRS baseline: Scope, User Classes, Core FR/NFRs, and initial interface overview. |
| v1.1 | 2026-12-06 | Mamoon (Member 3) & Ritu (Member 4) | Post-Sprint 1 Review: Added complete Section 5 (Third-Party API Integration Requirements for Airline API, Hotel Partner API, and Payment Gateway), 15-min hold TTL, retry/circuit-breaker rules, and Agent cancellation policy. |
| v2.0 | 2026-12-10 | Ritu (Member 4) & Team | Post-Sprint 2 Review: Finalized 'Book Holiday Package' orchestration & rollback flow, added Acceptance Criteria, Requirements Traceability Matrix (JIRA + Draw.io), and final sign-off. |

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
- **FR-09 (Automatic Hold Rollback (Sprint 1 Review)):** If payment fails, times out, or one partner fails to confirm, the system shall automatically release all held seats/rooms and notify the Traveller.
- **FR-10 (Booking History & Audit Trail (Sprint 2 Review)):** All booking state transitions (PENDING -> HELD -> CONFIRMED / CANCELLED / REFUNDED) shall be logged with timestamps and correlation IDs.

## 5. Third-Party API Integration Requirements (Mamoon — Member 3)
- **Airline API:** REST/JSON over TLS 1.3, OAuth 2.0 Client Credentials, endpoints `/v2/flights/search`, `/v2/flights/hold`, `/v2/flights/ticket`, 4s/8s timeout, 2x backoff retry with Idempotency-Key.
- **Hotel Partner API:** REST/JSON + Webhooks, API Key + HMAC-SHA256, 15-min room hold TTL, endpoints `/v1/hotels/availability`, `/v1/rooms/hold`, `/v1/reservations/confirm`, `/v1/reservations/cancel`.
- **Payment Gateway API:** REST/JSON + Signed Webhooks, PCI-DSS tokenization, strict Idempotency-Key, 10s timeout, automated refund endpoint `/v1/refunds`.
- **Saga Orchestration & Rollback:** Hold flight + hotel (15 min) -> Authorize/Capture payment -> Confirm PNR & hotel voucher. On failure, release both holds and refund automatically.
- **Security:** Secrets stored in vault (never in Git), HMAC webhook verification with 5-min replay window, PII-redacted audit logs.

## 7. Acceptance Criteria & Traceability (Post-Sprint 2 Review)
- **Sprint 1:** User/Agent RBAC, Unified Search, Use Case & Class Diagrams, SRS v1.1.
- **Sprint 2:** 'Book Holiday Package' Saga flow, Third-Party API integration specs, Sequence Diagram, SRS v2.0 + Git revision history + JIRA Velocity Chart.
