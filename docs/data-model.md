# Data model

This document describes the entities, their fields and the relationships
between them for a winter stadium with two ice rinks (one main and one
smaller). It was written before any reservation code, so that everyone
agrees on what is stored before stage 2 (reservations and preventing
double booking) starts.

## Assumptions (business rules)

The stadium is fictional, so these rules are our own assumptions and not
taken from a real stadium.

- One time slot belongs to exactly one reservation. Two reservations cannot
  share the same time slot on the same rink.
- A customer or an organization can reserve a rink for a minimum of
  30 minutes. Longer reservations grow in steps of 30 minutes
  (60, 90, 120, 180 minutes, ...).
- A reservation can start every 15 minutes (:00, :15, :30, :45).
- After every reservation the rink is blocked for 15 minutes for ice
  resurfacing. The next reservation can start only after this time.
- The price is 50 € per 30 minutes for the main rink and 30 € per
  30 minutes for the small rink.
- The deposit is 30 % of the total price.
- With these prices and a 30 % deposit, the deposit is always a whole number
  of euros. If the deposit is not a whole number of euros, it is rounded up
  to the next whole euro.
- All money amounts are stored as whole cents (`int`), for example 15,00 € is
  stored as `1500`. Columns that hold money end with `_cents`. Amounts are
  converted to euros only when they are shown to the user.
- When an admin types a price, both a comma and a dot are accepted as the
  decimal separator (`49,9`, `49,90` and `49.90` are all stored as `4990`).
  At most two decimal places are allowed. Input with spaces or thousands
  separators (`1 250,50`, `1.250,50`) is rejected with an error message.
- The deposit is not refunded when a reservation is cancelled.
- The customer pays either the deposit or the full amount when
  reserving, and the remainder can be paid at the stadium or online later.
- A reservation goes through these states: `pending_payment`, `confirmed`,
  `cancelled` and `expired`.
- A new reservation starts as `pending_payment`. The time slot is held for
  15 minutes (`expires_at`).
- When the deposit or the full amount is paid, the reservation becomes
  `confirmed`.
- If nothing is paid before `expires_at`, the reservation becomes `expired`
  and the time slot is free again.
- If a payment arrives after the reservation has expired (for example the
  customer finishes paying at 14:17 but the hold ended at 14:15), the
  reservation is confirmed if the time is still free on that rink. If someone
  else has reserved it in the meantime, the payment is refunded in full. This
  is not a cancellation by the customer, so the rule about the non-refundable
  deposit does not apply.
- A `confirmed` reservation can become `cancelled`. An `expired` or
  `cancelled` reservation never becomes `confirmed` again. A new reservation
  must be created.
- Every payment is stored as a separate row in `payment` with a type:
  `deposit`, `remainder` or `full`.
- The remaining amount is calculated as `total_price_cents` minus the sum of all
  paid payments. The reservation is fully paid when the remaining amount is 0.
- The public schedule never shows the customer's name. It shows only the
  `public_label` that the customer filled in themselves, otherwise "Reserved".

## Out of scope

- Invoices (the `invoice` entity, numbering, VAT calculation).
- Matches and public skating (blocking the schedule without a customer).
- Recurring reservations (e.g. a club every Tuesday).
- Refunds and cancellation policy beyond "deposit is not refunded".

## Entities

### PAYMENT

| Field | Type | Null | Description |
|---|---|---|---|
| id_payment (PK) | int | no | Unique identifier of the payment |
| id_reservation_FK | int | no | Reservation this payment belongs to |
| payment_type | enum | no | deposit / remainder / full |
| payment_status | enum | no | pending / paid / failed |
| method | enum | no | online / cash / card_on_site |
| amount_cents | int | no | Amount of this payment in cents, e.g. `3000` = 30,00 € deposit for a 100,00 € reservation |
| provider_payment_id | text | yes | Unique payment ID from the payment gateway, used to match its webhook to this row; empty for `cash` and `card_on_site` |
| created_at | timestamp | no | When the payment was created, also for `pending` and `failed` payments |
| paid_at | timestamp | yes | When the payment was made; empty until paid |

### RESERVATION

| Field | Type | Null | Description |
|---|---|---|---|
| id_reservation (PK) | int | no | Unique identifier of the reservation |
| public_label | text | yes | Text shown to everyone on the public schedule (e.g. club name); if empty, the schedule shows "Reserved" |
| reservation_status | enum | no | pending_payment / confirmed / cancelled / expired |
| expires_at | timestamp | no | Deadline of the temporary hold (created_at + 15 min); kept after the reservation is confirmed |
| created_at | timestamp | no | When the reservation was created |
| cancelled_at | timestamp | yes | When the reservation was cancelled; empty if not cancelled |
| total_price_cents | int | no | Total price of the reservation in cents, e.g. `10000` = 100,00 € for 60 minutes on the main rink |
| token | text | no | Unique random code encoded in the QR/bar code, used by the cashier |
| ice_resurfacing | int | no | Minutes reserved after the booking for ice resurfacing |
| id_customer_FK | int | no | Person who made the reservation |
| id_organization_FK | int | yes | Club or company, only if invoicing an organization |
| id_rink_FK | int | no | Rink being reserved |
| id_time_slot_FK | int | no | Booked date and time |

### CUSTOMER

| Field | Type | Null | Description |
|---|---|---|---|
| id_customer (PK) | int | no | Unique identifier of the customer |
| first_name | text | no | First name of the person who reserves |
| last_name | text | no | Last name of the person who reserves |
| phone | text | no | Contact phone number, including country code |
| email | text | no | Contact email address |

### ORGANIZATION

| Field | Type | Null | Description |
|---|---|---|---|
| id_organization (PK) | int | no | Unique identifier of the organization |
| organization_name | text | no | Official name used on invoices |
| ico | text | no | Company registration number |
| dic | text | yes | Tax identification number |
| ic_dph | text | yes | VAT identification number, only for VAT payers |
| address | text | no | Registered address of the organization |
| billing_email | text | no | Email where invoices are sent |

### RINK

| Field | Type | Null | Description |
|---|---|---|---|
| id_rink (PK) | int | no | Unique identifier of the rink |
| name | text | no | Display name of the rink |
| size_type | enum | no | main / small |
| price_per_half_hour_cents | int | no | Price in cents for 30 minutes on this rink, e.g. `5000` = 50,00 € for the main rink |

### TIME_SLOT

| Field | Type | Null | Description |
|---|---|---|---|
| id_time_slot (PK) | int | no | Unique identifier of the time slot |
| time_slot_date | date | no | Day of the booking |
| time_slot_start | time | no | Start time |
| time_slot_end | time | no | End time (ice resurfacing time is not included) |

## Constraints

Important rules are enforced by the database, so they hold even if some code
forgets to check them. The application may check them too, to show a clear
error message, but the database is the final guard.

### Enforced by the database

- `NOT NULL` on every field with `no` in the Null column.
- `UNIQUE` on `reservation.token`, `organization.ico` and
  `payment.provider_payment_id` (empty values are allowed more than once,
  for payments without a gateway).
- `CHECK` that money amounts are positive: `payment.amount_cents > 0`,
  `reservation.total_price_cents > 0` and `rink.price_per_half_hour_cents > 0`.
- `FOREIGN KEY` on every `_FK` field.
- Preventing double booking: to be added after we agree on the reservation
  time model.

### Enforced by the application

- A reservation starts every 15 minutes and lasts in steps of 30 minutes.
- Allowed state changes of a reservation (for example `expired` never becomes
  `confirmed`).
- Rounding of the deposit and what happens when a payment arrives after the
  reservation has expired.

## Relationships

- RESERVATION 1:N PAYMENT
- CUSTOMER 1:N RESERVATION
- ORGANIZATION 1:N RESERVATION
- RINK 1:N RESERVATION
- RESERVATION 1:1 TIME_SLOT

An organization is optional: a reservation of a private person has no organization.

## ER diagram

```mermaid
erDiagram
    CUSTOMER ||--o{ RESERVATION : makes
    ORGANIZATION |o--o{ RESERVATION : "is invoiced for"
    RINK ||--o{ RESERVATION : hosts
    RESERVATION ||--|| TIME_SLOT : occupies
    RESERVATION ||--o{ PAYMENT : "is paid by"

    CUSTOMER {
        int id_customer PK
        text first_name
        text last_name
        text phone
        text email
    }

    ORGANIZATION {
        int id_organization PK
        text organization_name
        text ico
        text dic
        text ic_dph
        text address
        text billing_email
    }

    RINK {
        int id_rink PK
        text name
        enum size_type
        int price_per_half_hour_cents
    }

    TIME_SLOT {
        int id_time_slot PK
        date time_slot_date
        time time_slot_start
        time time_slot_end
    }

    RESERVATION {
        int id_reservation PK
        text public_label
        enum reservation_status
        timestamp expires_at
        timestamp created_at
        timestamp cancelled_at
        int total_price_cents
        text token
        int ice_resurfacing
        int id_customer_FK FK
        int id_organization_FK FK
        int id_rink_FK FK
        int id_time_slot_FK FK
    }

    PAYMENT {
        int id_payment PK
        int id_reservation_FK FK
        enum payment_type
        enum payment_status
        enum method
        int amount_cents
        text provider_payment_id
        timestamp created_at
        timestamp paid_at
    }
```
