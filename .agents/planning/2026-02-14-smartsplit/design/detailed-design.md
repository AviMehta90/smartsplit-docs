# SmartSplit -- Detailed Design Document

**Version:** 1.0
**Date:** 2026-02-14
**Status:** Draft

---

## Table of Contents

1. [Overview](#1-overview)
2. [Detailed Requirements](#2-detailed-requirements)
3. [Architecture Overview](#3-architecture-overview)
4. [Components and Interfaces](#4-components-and-interfaces)
5. [Data Models](#5-data-models)
6. [Error Handling](#6-error-handling)
7. [Testing Strategy](#7-testing-strategy)
8. [Environment Configuration & Deployment](#8-environment-configuration--deployment)
9. [Appendices](#9-appendices)

---

## 1. Overview

### What is SmartSplit?

SmartSplit is a web-based expense-sharing application that turns real-world receipts into accurate, itemized group splits. Users photograph a receipt, the app extracts line items via OCR, and participants tap to claim the items they ordered. Tax and tip are split equally. The app tracks balances across expenses and minimizes the number of payments needed to settle up.

### Vision

Most expense-splitting tools force users to manually calculate and enter totals. SmartSplit flips this: users think in terms of "who ordered what," and the app handles the math. AI (receipt OCR) removes the manual work; human judgment stays in control of the decisions.

### Scope — P0 / P1 Split

#### P0 (MVP)

The minimum viable product delivers receipt-based expense splitting with core functionality:

- Google OAuth (sign in with Google)
- Receipt scanning via Azure Document Intelligence OCR
- Manual expense entry (fallback when no receipt)
- Tap-to-assign item UI with "shared by everyone" option
- Equal tax/tip splitting among participants
- Simplified debt minimization (minimize number of payments)
- Read-only confirmation screen (go back to assignment screen to edit)
- Dashboard: recent expenses feed, balances overview, quick action buttons
- Add existing registered users to expenses (search by email)

#### P1 (Post-MVP)

Features that enhance the experience but are not required for initial launch:

- PWA support (service worker, offline receipt queuing, installable)
- Invitations by email/link (currently participants must already have accounts)
- Editable confirmation screen (inline editing of assignments and amounts)
- Settlement tracking (mark debts as paid)

#### Out of Scope (all versions for now)

Payment processing, wallet/auto-settlement, Splitwise integration, budgeting/analytics, behavioral suggestions, item normalization, description generation, multi-provider auth, guest/non-registered participation.

---

## 2. Detailed Requirements

### 2.1 Authentication `P0`

| Requirement | Detail |
|---|---|
| Provider | Google OAuth only (v1) |
| Frontend library | `@react-oauth/google` -- Google Sign-In SDK returns an ID token directly to the browser |
| Backend verification | FastAPI verifies the Google ID token using the `google-auth` Python library |
| Session management | FastAPI issues its own JWT pair: access token (30 min) + refresh token (30 days) |
| Token storage | Refresh token in httpOnly secure cookie; access token in httpOnly cookie or memory |
| Security | CORS restricted to Next.js domain, CSRF protection on mutations, HTTPS required, refresh token rotation |

### 2.2 Groups and Participants `P0` (Invitations: `P1`)

| Requirement | Detail | Priority |
|---|---|---|
| Group creation | Ad-hoc groups created per expense (not persistent reusable groups) | P0 |
| Adding participants | Search existing users by email and add to expense | P0 |
| Invitations | Invite by email or shareable link | P1 |
| Accounts required | All participants must have a SmartSplit account -- no guest participation | P0 |
| Group membership | Tracked per expense; a user can appear in many expense groups | P0 |

### 2.3 Receipt Scanning (OCR) `P0`

| Requirement | Detail |
|---|---|
| Primary OCR provider | Azure Document Intelligence -- prebuilt receipt model |
| Free tier | 500 receipts/month (perpetual F0 SKU) |
| Structured output | Merchant name, date, line items (name, quantity, price), subtotal, tax, tip, total |
| Image capture | `<input type="file" accept="image/*" capture="environment">` -- opens native camera, no permissions prompt |
| Client-side processing | Compress/resize images before upload (target < 2 MB) |

### 2.4 Expense Creation `P0`

**Receipt-based flow (primary):**
1. User captures or uploads a receipt photo.
2. Image is sent to the backend, which calls Azure OCR.
3. Extracted items are displayed in the assignment UI.
4. User assigns items to participants via tap-to-assign.
5. Tax and tip are split equally among all participants.
6. User reviews the read-only confirmation screen. (P1: editable inline)
7. User confirms -- expense is saved. (To edit, user goes back to assignment screen.)

**Manual entry flow (fallback):**
1. User enters expense title, total amount, and date.
2. User optionally adds line items manually.
3. User assigns items or splits the total equally.
4. Same confirmation screen and flow as receipt-based.

### 2.5 Item Assignment `P0`

| Requirement | Detail |
|---|---|
| Interaction model | Tap-to-assign: tap an item, then tap the person(s) who had it |
| Shared items | "Shared by everyone" button assigns an item equally to all participants |
| Multiple assignees | An item can be split among any subset of participants |
| Reassignment | Items can be reassigned at any point before confirmation |

### 2.6 Tax and Tip Splitting `P0`

| Requirement | Detail |
|---|---|
| Method | Equal split among all participants |
| Scope | Tax and tip are divided evenly regardless of item totals |
| Display | Each person's share of tax/tip shown separately on confirmation screen |

### 2.7 Balances and Settlement (Balances: `P0`, Settlement: `P1`)

| Requirement | Detail | Priority |
|---|---|---|
| Balance model | Simplified debts -- minimize the number of payments needed | P0 |
| Algorithm | Greedy debt simplification: net each person's total owed/owing, then match largest creditor with largest debtor iteratively | P0 |
| Settlement | Manual only -- users mark debts as "paid" | P1 |
| No payment integration | Does not connect to Venmo, PayPal, or any payment processor | — |

### 2.8 Dashboard `P0`

| Requirement | Detail |
|---|---|
| Recent expenses | Feed of expenses the user participates in, newest first |
| Balances overview | Summary of who the user owes and who owes the user |
| Quick actions | Prominent "Scan Receipt" and "New Expense" buttons |

### 2.9 Confirmation Screen (Read-only: `P0`, Editable: `P1`)

| Requirement | Detail | Priority |
|---|---|---|
| Itemized view | Each item, who it is assigned to, and the per-person cost | P0 |
| Tax/tip breakdown | Shows each person's share of tax and tip | P0 |
| Final totals | Per-person total (items + tax/tip share) | P0 |
| Validation | Total of all person shares must equal the receipt total (with rounding tolerance) | P0 |
| Back to edit | "Back" button returns to assignment screen for changes | P0 |
| Inline editing | Reassign items, adjust amounts, override splits directly on confirmation screen | P1 |

### 2.10 PWA `P1`

| Requirement | Detail |
|---|---|
| Library | Serwist (`@serwist/next`) for service worker |
| Manifest | Standard PWA manifest with app name, icons, `display: "standalone"` |
| Caching | Precache app shell; stale-while-revalidate for pages; network-first for API calls |
| Offline storage | IndexedDB via `idb` library for pending receipts (photo blob + metadata) |
| Offline sync | On app focus (required for iOS which lacks Background Sync); Background Sync API on Android |
| Camera | `<input type="file" accept="image/*" capture="environment">` |
| Install experience | In-app banner with instructions; iOS-specific share-button guidance |

---

## 3. Architecture Overview

### 3.1 System Architecture

```mermaid
graph TB
    subgraph Client ["Browser"]
        UI["Next.js + React Frontend<br/>(Shadcn/ui + Tailwind CSS)"]
        SW["Service Worker<br/>(Serwist) [P1]"]
        IDB["IndexedDB<br/>(idb library) [P1]"]
    end

    subgraph Backend ["FastAPI Backend"]
        API["FastAPI Application<br/>(Poetry-managed)"]
        AuthSvc["Auth Service"]
        OCRSvc["OCR Service"]
        ExpenseSvc["Expense Service"]
        BalanceSvc["Balance Service"]
    end

    subgraph External ["External Services"]
        Google["Google OAuth<br/>(ID Token Verification)"]
        Azure["Azure Document Intelligence<br/>(Receipt OCR)"]
    end

    DB[("PostgreSQL")]

    UI -->|"REST API (JWT auth)"| API
    SW -.->|"Cache + Offline Queue [P1]"| IDB
    UI -.->|"Offline Receipts [P1]"| IDB
    API --> AuthSvc
    API --> OCRSvc
    API --> ExpenseSvc
    API --> BalanceSvc
    AuthSvc -->|"Verify ID Token"| Google
    OCRSvc -->|"Receipt OCR"| Azure
    API -->|"Read/Write"| DB
```

### 3.2 Request Flow

All client requests go through the Next.js frontend to the FastAPI backend. The frontend is a single-page app (SPA) with client-side routing. The backend is a stateless REST API. Authentication uses JWT tokens issued by FastAPI after verifying Google credentials.

### 3.3 Receipt Scanning Data Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Next.js Frontend
    participant BE as FastAPI Backend
    participant AZ as Azure Doc Intelligence
    participant DB as PostgreSQL

    U->>FE: Capture receipt photo
    FE->>FE: Compress image client-side
    FE->>BE: POST /api/receipts/scan (image)
    BE->>AZ: Submit receipt image
    AZ-->>BE: Structured JSON (items, tax, tip, total)
    BE->>DB: Store raw OCR result
    BE-->>FE: Extracted items + metadata
    FE->>U: Display items in assignment UI
    U->>FE: Assign items to participants
    U->>FE: Review and confirm
    FE->>BE: POST /api/expenses (full expense data)
    BE->>DB: Save expense, items, assignments, compute debts
    BE-->>FE: Expense created (with balances)
```

### 3.4 Authentication Flow

```mermaid
sequenceDiagram
    participant U as User
    participant FE as Next.js Frontend
    participant G as Google OAuth
    participant BE as FastAPI Backend
    participant DB as PostgreSQL

    U->>FE: Click "Sign in with Google"
    FE->>G: Google Sign-In SDK
    G-->>FE: ID token (JWT signed by Google)
    FE->>BE: POST /api/auth/google {token}
    BE->>G: Verify ID token (google-auth library)
    G-->>BE: Token valid (sub, email, name, picture)
    BE->>DB: Find or create user
    BE-->>FE: Access token + Refresh token (httpOnly cookie)
    FE->>FE: Store access token, use for API calls
```

---

## 4. Components and Interfaces

### 4.1 Frontend Pages and Components

```mermaid
graph TB
    subgraph Pages
        Login["/login"]
        Dashboard["/dashboard"]
        NewExpense["/expenses/new"]
        ScanReceipt["/expenses/scan"]
        AssignItems["/expenses/assign"]
        ConfirmExpense["/expenses/confirm"]
        ExpenseDetail["/expenses/:id"]
        SettleUp["/settle [P1]"]
    end

    subgraph SharedComponents ["Shared Components"]
        NavBar["NavBar"]
        BalanceCard["BalanceCard"]
        ExpenseCard["ExpenseCard"]
        PersonChip["PersonChip"]
        ItemRow["ItemRow"]
        ReceiptUploader["ReceiptUploader"]
    end

    Dashboard --> BalanceCard
    Dashboard --> ExpenseCard
    ScanReceipt --> ReceiptUploader
    AssignItems --> ItemRow
    AssignItems --> PersonChip
    ConfirmExpense --> ItemRow
    ConfirmExpense --> PersonChip
```

#### Page Descriptions

| Page | Purpose |
|---|---|
| `/login` | Google Sign-In button. Redirects to dashboard on success. |
| `/dashboard` | Main landing page. Shows balances overview, recent expenses feed, quick action buttons. |
| `/expenses/new` | Manual expense entry form (title, amount, date, optional line items). |
| `/expenses/scan` | Receipt photo capture/upload. Sends image to backend for OCR. Shows loading state while processing. |
| `/expenses/assign` | Displays extracted (or manually entered) items. Tap-to-assign interface: tap item, then tap person(s). "Shared by everyone" button. |
| `/expenses/confirm` | Read-only confirmation screen (P0). Full itemized breakdown per person. Tax/tip per person. Final totals. Back button + Confirm button. Inline editing in P1. |
| `/expenses/:id` | Read-only expense detail view. Shows items, assignments, per-person totals. |
| `/settle` | **P1.** View all outstanding debts. Mark individual debts as paid. |

#### Key Component Details

**ReceiptUploader:** Wraps `<input type="file" accept="image/*" capture="environment">`. Handles image compression (using `browser-image-compression` or canvas resize). Shows preview. Triggers upload.

**ItemRow:** Displays a single receipt item (name, quantity, price). Shows assigned person chips. Tap to select for assignment on the assignment screen. Read-only display on confirmation screen (P0); editable on confirmation screen in P1.

**PersonChip:** Small avatar + name badge. Tappable to assign/unassign from selected item. Visual state: unassigned (gray), assigned (colored).

**BalanceCard:** Shows a single balance relationship ("You owe Alice $12.50" or "Bob owes you $8.00"). Tap to view related expenses or settle.

### 4.2 API Endpoints

All endpoints are prefixed with `/api/v1`. Authentication required unless noted.

#### Auth

| Method | Endpoint | Description | Auth |
|---|---|---|---|
| `POST` | `/auth/google` | Receive Google ID token, verify, return JWT pair | No |
| `POST` | `/auth/refresh` | Exchange refresh token for new access token | Cookie |
| `POST` | `/auth/logout` | Clear refresh token cookie | Yes |
| `GET` | `/auth/me` | Get current user profile | Yes |

#### Users

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/users/search?email={email}` | Search users by email (for adding to expenses) |
| `GET` | `/users/{id}` | Get user profile |
| `PATCH` | `/users/me` | Update current user's display name |

#### Receipts

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/receipts/scan` | Upload receipt image, trigger OCR, return extracted items |
| `GET` | `/receipts/{id}` | Get stored OCR result for a receipt |

#### Expenses

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/expenses` | Create an expense (with items, assignments, participants) |
| `GET` | `/expenses` | List expenses for current user (paginated) |
| `GET` | `/expenses/{id}` | Get expense detail (items, assignments, per-person totals) |
| `PATCH` | `/expenses/{id}` | Update expense (before settlement) |
| `DELETE` | `/expenses/{id}` | Delete expense (only by creator, only if unsettled) |

#### Balances

| Method | Endpoint | Description |
|---|---|---|
| `GET` | `/balances` | Get simplified debts for current user |
| `GET` | `/balances/with/{user_id}` | Get balance between current user and a specific user |

#### Settlements `P1`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/settlements` | Mark a debt as paid (debtor or creditor can confirm) |
| `GET` | `/settlements` | List settlement history |

#### Invitations `P1`

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/invitations` | Create invitation (by email or generate a link) |
| `GET` | `/invitations/{code}` | Get invitation details (for link-based invites) |
| `POST` | `/invitations/{code}/accept` | Accept an invitation |

### 4.3 Service Layer

The backend is organized into service modules, each responsible for a domain:

```mermaid
graph LR
    subgraph API ["API Layer (Routers)"]
        AuthRouter["auth_router"]
        ExpenseRouter["expense_router"]
        ReceiptRouter["receipt_router"]
        BalanceRouter["balance_router"]
        SettlementRouter["settlement_router [P1]"]
    end

    subgraph Services ["Service Layer"]
        AuthService["AuthService"]
        UserService["UserService"]
        OCRService["OCRService"]
        ExpenseService["ExpenseService"]
        BalanceService["BalanceService"]
        SettlementService["SettlementService [P1]"]
    end

    subgraph Repository ["Repository Layer"]
        UserRepo["UserRepository"]
        ExpenseRepo["ExpenseRepository"]
        BalanceRepo["BalanceRepository"]
    end

    AuthRouter --> AuthService
    AuthRouter --> UserService
    ReceiptRouter --> OCRService
    ExpenseRouter --> ExpenseService
    BalanceRouter --> BalanceService
    SettlementRouter --> SettlementService

    AuthService --> UserRepo
    ExpenseService --> ExpenseRepo
    ExpenseService --> BalanceService
    BalanceService --> BalanceRepo
    SettlementService --> BalanceRepo

    UserRepo --> DB[("PostgreSQL")]
    ExpenseRepo --> DB
    BalanceRepo --> DB
```

#### Service Responsibilities

**AuthService:** Verify Google ID tokens, issue/refresh/revoke JWTs, manage sessions.

**UserService:** Create users on first login, search users by email, update profiles.

**OCRService:** Accept receipt images, call Azure Document Intelligence, parse the response into the internal format, store raw results.

**ExpenseService:** Create expenses with items and assignments, validate totals, compute per-person shares (item costs + equal tax/tip split), trigger balance recalculation.

**BalanceService:** Compute simplified debts using greedy debt minimization. Recalculate when expenses are created, updated, or deleted. Return net balances between user pairs.

**SettlementService (P1):** Record manual "paid" confirmations, update balances accordingly.

### 4.4 OCR Response Schema

The OCRService parses Azure's response into an internal schema:

```python
# Internal OCR result schema (Pydantic model)
class OCRItem(BaseModel):
    name: str
    quantity: float = 1.0
    unit_price: float
    total_price: float

class OCRResult(BaseModel):
    merchant_name: str | None
    date: date | None
    items: list[OCRItem]
    subtotal: float | None
    tax: float | None
    tip: float | None
    total: float | None
    raw_response: dict  # full Azure response for debugging
    confidence: float  # overall confidence 0.0 - 1.0
```

---

## 5. Data Models

### 5.1 ER Diagram

```mermaid
erDiagram
    users {
        uuid id PK
        varchar google_sub UK "Google subject ID"
        varchar email UK
        varchar display_name
        varchar avatar_url
        timestamp created_at
        timestamp updated_at
    }

    expenses {
        uuid id PK
        uuid created_by FK "users.id"
        varchar title
        date expense_date
        decimal total_amount "receipt total"
        decimal tax_amount
        decimal tip_amount
        varchar receipt_image_url
        uuid ocr_result_id FK "ocr_results.id (nullable)"
        varchar status "draft | confirmed | settled"
        timestamp created_at
        timestamp updated_at
    }

    expense_participants {
        uuid id PK
        uuid expense_id FK "expenses.id"
        uuid user_id FK "users.id"
        decimal items_subtotal "sum of assigned items"
        decimal tax_share "equal share of tax"
        decimal tip_share "equal share of tip"
        decimal total_share "items + tax + tip"
    }

    expense_items {
        uuid id PK
        uuid expense_id FK "expenses.id"
        varchar name
        decimal quantity
        decimal unit_price
        decimal total_price
        int sort_order
    }

    item_assignments {
        uuid id PK
        uuid item_id FK "expense_items.id"
        uuid user_id FK "users.id"
        decimal share_amount "user's portion of item cost"
    }

    debts {
        uuid id PK
        uuid debtor_id FK "users.id"
        uuid creditor_id FK "users.id"
        decimal amount "net simplified amount"
        timestamp updated_at
    }

    settlements {
        uuid id PK
        uuid debt_id FK "debts.id"
        uuid from_user_id FK "users.id"
        uuid to_user_id FK "users.id"
        decimal amount
        timestamp settled_at
        uuid confirmed_by FK "users.id (who marked it paid)"
    }

    ocr_results {
        uuid id PK
        uuid uploaded_by FK "users.id"
        varchar provider "azure"
        jsonb raw_response
        jsonb normalized_result
        float confidence
        timestamp created_at
    }

    invitations {
        uuid id PK
        uuid expense_id FK "expenses.id"
        uuid invited_by FK "users.id"
        varchar invite_email "nullable"
        varchar invite_code UK "for link-based invites"
        varchar status "pending | accepted | expired"
        timestamp created_at
        timestamp expires_at
    }

    users ||--o{ expenses : "creates"
    users ||--o{ expense_participants : "participates in"
    users ||--o{ item_assignments : "assigned to"
    users ||--o{ debts : "owes (debtor)"
    users ||--o{ debts : "is owed (creditor)"
    users ||--o{ settlements : "settles"
    users ||--o{ ocr_results : "uploads"
    users ||--o{ invitations : "sends"

    expenses ||--o{ expense_participants : "has participants"
    expenses ||--o{ expense_items : "has items"
    expenses o|--o| ocr_results : "from scan"
    expenses ||--o{ invitations : "has invitations"

    expense_items ||--o{ item_assignments : "assigned to users"

    debts ||--o{ settlements : "settled by"
```

### 5.2 Table Descriptions

**users:** Stores registered users. Created on first Google sign-in. The `google_sub` field is the unique Google account identifier used during token verification.

**expenses:** The core entity. Each expense has a creator, a total, optional tax/tip, and a status. The `receipt_image_url` points to the stored receipt photo (cloud storage or local path). The `ocr_result_id` links to the OCR scan if the expense was created from a receipt.

**expense_participants:** Junction table linking users to expenses. Stores computed per-person totals (items subtotal + tax share + tip share). This is denormalized for read performance -- the values are computed when the expense is confirmed and updated if the expense is edited.

**expense_items:** Individual line items on an expense. These come from OCR extraction or manual entry. The `sort_order` preserves the order they appeared on the receipt.

**item_assignments:** Links items to users. An item can be split among multiple users. The `share_amount` is the user's portion: if a $10 item is split between 2 people, each has a `share_amount` of $5.00.

**debts:** Simplified net debts between user pairs. These are recomputed whenever an expense involving those users changes. Debt simplification runs across all unsettled expenses between users who share expenses.

**settlements (P1):** Records of manual "mark as paid" actions. A settlement reduces or zeroes out a debt.

> **Design note on denormalization:** The settlements table includes both `debt_id` and redundant `from_user_id` / `to_user_id` fields. This is intentional:
> 1. **Audit trail**: If the debt record is later deleted or recalculated, the settlement history remains intact with the original participants.
> 2. **Query performance**: Listing "all settlements involving user X" doesn't require joining through the debts table.
> 3. **Historical accuracy**: Debts are live, mutable records that get recalculated when expenses change. Settlements are immutable snapshots of payment events.
>
> The tradeoff: slight data redundancy vs. preserving complete settlement history even if underlying debts are modified or removed.

**ocr_results:** Stores the raw and normalized OCR response for every scanned receipt. Useful for debugging, re-processing, and auditing.

**invitations (P1):** Tracks email and link-based invitations to join an expense.

### 5.3 Indexing Strategy

Key indexes for query performance:

| Table | Index | Purpose |
|---|---|---|
| `users` | `UNIQUE(google_sub)` | Fast lookup during auth |
| `users` | `UNIQUE(email)` | User search by email |
| `expenses` | `(created_by, created_at DESC)` | Dashboard: user's recent expenses |
| `expense_participants` | `(user_id, expense_id)` UNIQUE | Fast participant lookup; prevent duplicates |
| `expense_participants` | `(expense_id)` | List participants for an expense |
| `item_assignments` | `(item_id, user_id)` UNIQUE | Prevent duplicate assignments |
| `item_assignments` | `(user_id)` | Look up items assigned to a user |
| `debts` | `(debtor_id, creditor_id)` UNIQUE | One debt record per user pair |
| `debts` | `(creditor_id)` | Look up who owes a user |
| `invitations` (P1) | `UNIQUE(invite_code)` | Fast invite link lookup |

### 5.4 Debt Simplification Algorithm

Given all unsettled expenses among a set of users, the simplified debts are computed as:

1. For each user, calculate `net_balance = total_owed_to_them - total_they_owe`.
2. Separate users into creditors (positive net balance) and debtors (negative net balance).
3. Sort creditors descending by amount, debtors descending by absolute amount.
4. Greedily match the largest debtor with the largest creditor. The payment amount is `min(debtor_owes, creditor_owed)`. Reduce both balances. Repeat until all balances are zero.

This produces the minimum number of transactions to settle all debts.

---

## 6. Error Handling

### 6.1 API Error Response Format

All API errors return a consistent JSON structure:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description of what went wrong.",
    "details": {}
  }
}
```

Standard error codes:

| HTTP Status | Error Code | When |
|---|---|---|
| 400 | `VALIDATION_ERROR` | Invalid request body, missing fields, bad format |
| 400 | `EXPENSE_TOTAL_MISMATCH` | Item assignments don't sum to expense total |
| 401 | `TOKEN_EXPIRED` | Access token has expired (client should refresh) |
| 401 | `TOKEN_INVALID` | Token is malformed or signature invalid |
| 401 | `GOOGLE_TOKEN_INVALID` | Google ID token failed verification |
| 403 | `FORBIDDEN` | User does not have permission for this action |
| 404 | `NOT_FOUND` | Resource does not exist |
| 409 | `ALREADY_EXISTS` | Duplicate (e.g., user already in expense) |
| 422 | `OCR_EXTRACTION_FAILED` | OCR could not extract items from receipt |
| 429 | `RATE_LIMITED` | Too many requests |
| 500 | `INTERNAL_ERROR` | Unhandled server error |
| 502 | `OCR_PROVIDER_ERROR` | Azure API returned an error |
| 503 | `OCR_UNAVAILABLE` | Azure OCR is down or rate limited |

### 6.2 OCR Failure Handling

Receipt scanning has the highest failure potential. The strategy is layered:

1. **Client-side validation:** Check image file size (reject > 10 MB before upload), check file type (JPEG, PNG, HEIC). Show clear error if invalid.

2. **Azure OCR failure:**
   - If Azure returns an error or timeout (> 30s), automatically retry once.
   - If retry fails, return `OCR_UNAVAILABLE` to the client.
   - Frontend shows: "We couldn't read this receipt. You can try again or enter items manually."
   - Offer the manual entry flow as an immediate alternative.
   - Log the failure for monitoring.

3. **Partial extraction:**
   - If OCR returns items but is missing tax/tip/total, present what was extracted and let the user fill in the gaps.
   - If OCR returns a total but no line items, show the total and let the user add items manually or do a simple equal split.

5. **Low confidence:**
   - Items with low confidence scores are visually flagged in the UI (e.g., yellow highlight) so users know to double-check them.

### 6.3 Auth Error Handling

| Scenario | Client Behavior |
|---|---|
| Access token expired (401 + `TOKEN_EXPIRED`) | Automatically call `/auth/refresh`. If refresh succeeds, retry the original request. If refresh fails, redirect to login. |
| Refresh token expired | Redirect to login page. Clear any stored tokens. |
| Google sign-in popup closed/cancelled | Show "Sign in cancelled" message. No error state -- user can try again. |
| Google sign-in returns invalid token | Show "Sign in failed. Please try again." Log the error. |
| User's Google account is deactivated | Auth verification fails. Treat as invalid token. |

### 6.4 Offline Sync Conflict Handling `P1`

Offline support introduces the possibility of conflicts when receipts queued in IndexedDB are synced after going back online.

| Scenario | Resolution |
|---|---|
| Receipt queued offline, uploaded on sync | Process normally. Show notification: "Pending receipt uploaded successfully." |
| Receipt upload fails on sync (server error) | Keep in IndexedDB queue. Retry on next sync cycle. Show persistent badge: "1 receipt pending upload." |
| User creates expense offline that references another user who deleted their account | Server rejects on sync. Notify user to remove the participant and resubmit. |
| Duplicate submission (same receipt uploaded twice due to sync race) | Server deduplicates by image hash. Return the existing OCR result. |

### 6.5 Validation Rules

**Expense creation:**
- At least 2 participants required.
- Every item must be assigned to at least one person.
- Sum of all `share_amount` for an item must equal the item's `total_price` (within rounding tolerance of +/- $0.01).
- Sum of all participant `total_share` must equal `expense.total_amount` (within rounding tolerance of +/- $0.01 * number of participants).
- Rounding is handled by assigning any remainder (due to division) to the last participant alphabetically (deterministic).

---

## 7. Testing Strategy

### 7.1 Unit Tests

**Backend (Python):**
- **Framework:** pytest
- **Coverage target:** 80%+ for service and repository layers
- **Key areas:**
  - Debt simplification algorithm (edge cases: 2 people, 10 people, circular debts, zero balances)
  - Tax/tip equal split calculation (rounding edge cases)
  - Item share calculation (split among N people, single assignee, shared by all)
  - OCR response parsing (Azure format, partial data, missing fields)
  - JWT creation, verification, and expiry
  - Google ID token verification (mock Google's response)
- **Mocking:** Use `unittest.mock` for external services (Azure, Mindee, Google). Use `pytest-asyncio` for async tests.

**Frontend (TypeScript):**
- **Framework:** Vitest + React Testing Library
- **Key areas:**
  - Item assignment state management (assign, unassign, shared by all)
  - Confirmation screen total calculations
  - Balance display logic
  - Form validation
- **Mocking:** MSW (Mock Service Worker) for API calls.

### 7.2 Integration Tests

**Backend:**
- **Framework:** pytest with `httpx.AsyncClient` (TestClient for FastAPI)
- **Database:** Use a test PostgreSQL database (Docker container via `testcontainers-python` or a dedicated test DB)
- **Key flows:**
  - Full auth flow: Google token -> user creation -> JWT issuance -> authenticated request
  - Full expense flow: scan receipt -> create expense -> assign items -> confirm -> verify balances
  - Settlement flow (P1): create debt -> settle -> verify balance updated
  - Invitation flow (P1): create invite -> accept -> verify participant added
- **Data setup:** Factory functions using `factory_boy` or simple fixture functions.

**Frontend:**
- **Framework:** Vitest + MSW
- **Key flows:**
  - Login flow (mock Google SDK + mock backend)
  - Receipt upload and OCR result display
  - Item assignment interaction sequence
  - Confirmation screen edit and submit

### 7.3 End-to-End Tests

- **Framework:** Playwright
- **Scope:** Critical user journeys only (keep the suite small and fast)
- **Key scenarios:**
  1. Sign in with Google -> land on dashboard
  2. Upload receipt -> see extracted items -> assign items -> confirm -> see expense on dashboard
  3. Create manual expense -> assign -> confirm
  4. (P1) View balances -> settle a debt -> confirm balance updated
- **Environment:** Run against a local Docker Compose setup (Next.js + FastAPI + PostgreSQL) with seeded test data.
- **CI:** Run on every PR merge to main. Skip on draft PRs.

### 7.4 Test Infrastructure

| Tool | Purpose |
|---|---|
| pytest | Backend unit and integration tests |
| pytest-asyncio | Async test support |
| pytest-cov | Coverage reporting |
| Vitest | Frontend unit tests (fast, Vite-native) |
| React Testing Library | Component testing |
| MSW | API mocking in frontend tests |
| Playwright | E2E browser tests |
| Docker Compose | Local test environment |
| testcontainers-python | Disposable PostgreSQL for integration tests |
| factory_boy | Test data factories |

---

## 8. Environment Configuration & Deployment

### 8.1 Secrets Management

**Sensitive credentials that must be kept secure:**

| Secret | Purpose | Storage Location |
|---|---|---|
| `GOOGLE_CLIENT_ID` | OAuth 2.0 client ID | Environment variable |
| `GOOGLE_CLIENT_SECRET` | OAuth 2.0 client secret | Environment variable (never committed) |
| `JWT_SECRET_KEY` | Sign and verify auth tokens | Environment variable (generated per environment) |
| `DATABASE_URL` | PostgreSQL connection string | Environment variable |
| `REDIS_URL` | Redis connection string | Environment variable |
| `AZURE_DI_ENDPOINT` | Azure Document Intelligence endpoint | Environment variable |
| `AZURE_DI_KEY` | Azure Document Intelligence API key | Environment variable |
| `AWS_ACCESS_KEY_ID` | S3 image storage (if using AWS) | Environment variable |
| `AWS_SECRET_ACCESS_KEY` | S3 image storage (if using AWS) | Environment variable |

**Storage strategy:**
- **Local development**: `.env.local` file (gitignored, template provided as `.env.example`)
- **Production**: Cloud provider secrets manager (e.g., Vercel Environment Variables, Railway Secrets, AWS Secrets Manager)
- **Never commit secrets to git** - use `.env.example` with placeholder values

### 8.2 Environment-Specific Configuration

**Three environments:**

| Config | Development | Staging | Production |
|---|---|---|---|
| **Backend URL** | `http://localhost:8000` | `https://api-staging.smartsplit.app` | `https://api.smartsplit.app` |
| **Frontend URL** | `http://localhost:3000` | `https://staging.smartsplit.app` | `https://smartsplit.app` |
| **Database** | Local PostgreSQL or Docker | Managed PostgreSQL (Railway/Supabase) | Managed PostgreSQL (production tier) |
| **Redis** | Local or Docker | Managed Redis | Managed Redis (production tier) |
| **CORS Origins** | `http://localhost:3000` | `https://staging.smartsplit.app` | `https://smartsplit.app` |
| **Azure DI Tier** | F0 (free) | F0 or S0 (paid) | S0 (paid, higher rate limits) |
| **OAuth Redirect URI** | `http://localhost:3000/auth/callback` | `https://staging.smartsplit.app/auth/callback` | `https://smartsplit.app/auth/callback` |
| **Debug Mode** | `True` | `False` | `False` |
| **Log Level** | `DEBUG` | `INFO` | `WARNING` |

### 8.3 Required Environment Variables

**Backend (FastAPI) - `.env` template:**

```bash
# Database
DATABASE_URL=postgresql://user:password@localhost:5432/smartsplit

# Redis
REDIS_URL=redis://localhost:6379/0

# Auth
JWT_SECRET_KEY=your-secret-key-here  # Generate with: openssl rand -hex 32
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30

# Google OAuth
GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com
GOOGLE_CLIENT_SECRET=your-client-secret

# Azure Document Intelligence
AZURE_DI_ENDPOINT=https://your-region.api.cognitive.microsoft.com/
AZURE_DI_KEY=your-azure-key

# AWS S3 (optional, if using S3 for images)
AWS_ACCESS_KEY_ID=your-access-key
AWS_SECRET_ACCESS_KEY=your-secret-key
S3_BUCKET_NAME=smartsplit-receipts

# CORS
CORS_ORIGINS=http://localhost:3000,https://smartsplit.app

# App Config
ENVIRONMENT=development  # development | staging | production
DEBUG=True
```

**Frontend (Next.js) - `.env.local` template:**

```bash
# API
NEXT_PUBLIC_API_URL=http://localhost:8000

# Google OAuth (public client ID)
NEXT_PUBLIC_GOOGLE_CLIENT_ID=your-client-id.apps.googleusercontent.com

# App Config
NEXT_PUBLIC_ENVIRONMENT=development
```

### 8.4 Local Development Setup

**Prerequisites:**
- Node.js 20+
- Python 3.11+
- PostgreSQL 15+
- Redis 7+

**Option A: Docker Compose (Recommended)**

```bash
# Start all services (PostgreSQL, Redis, backend, frontend)
docker-compose up -d

# Backend runs on http://localhost:8000
# Frontend runs on http://localhost:3000
```

**Option B: Manual Setup**

```bash
# 1. Start PostgreSQL and Redis
brew services start postgresql@15
brew services start redis

# 2. Backend setup
cd backend
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
alembic upgrade head  # Run migrations
uvicorn app.main:app --reload

# 3. Frontend setup (separate terminal)
cd frontend
npm install
npm run dev
```

**Initial data setup:**
```bash
# Create test user (optional)
python scripts/seed_data.py
```

### 8.5 Deployment

**Backend deployment:**
- **Platform**: Railway, Render, or AWS ECS
- **Build command**: `pip install -r requirements.txt`
- **Start command**: `uvicorn app.main:app --host 0.0.0.0 --port $PORT`
- **Health check**: `GET /health`

**Frontend deployment:**
- **Platform**: Vercel (recommended for Next.js)
- **Build command**: `npm run build`
- **Start command**: `npm start`
- **Environment variables**: Set in Vercel dashboard

**Database migrations:**
```bash
# Run before deploying new backend version
alembic upgrade head
```

---

## 9. Appendices

### Appendix A: Technology Choices

#### Frontend: Next.js + React

| Pros | Cons |
|---|---|
| Dominant React meta-framework with strong ecosystem | Complexity of App Router (RSC, server actions) may be unnecessary for an SPA-like app |
| SSR/SSG capabilities for SEO if needed later | Bundle size overhead compared to Vite + React |
| Built-in routing, image optimization, API routes | Tight coupling to Vercel for optimal deployment |
| First-class PWA support via Serwist | |
| Massive community, abundant learning resources | |

**Decision rationale:** Next.js is the stated preference. The App Router provides a modern React architecture. Even if the app is mostly client-rendered (SPA-like), Next.js offers benefits for initial page loads, SEO for public pages, and future flexibility.

#### Backend: FastAPI + Poetry

| Pros | Cons |
|---|---|
| High performance (async, Starlette-based) | Python's GIL limits true CPU parallelism (not an issue for I/O-bound API work) |
| Automatic OpenAPI docs (Swagger UI) | Smaller deployment ecosystem than Node.js for serverless |
| Pydantic for request/response validation | Team must be comfortable with Python type hints |
| Excellent async support for calling OCR APIs | |
| Poetry provides deterministic dependency management | |

**Decision rationale:** FastAPI is the stated preference. Its async capabilities align well with calling external OCR APIs. Pydantic models provide strong validation. Poetry ensures reproducible builds.

#### Database: PostgreSQL

| Pros | Cons |
|---|---|
| Robust relational database with ACID transactions | Requires managed hosting or self-management |
| Excellent support for JSONB (storing OCR raw responses) | More operational overhead than managed services like Supabase |
| Strong ecosystem (pgAdmin, extensions) | |
| Free and open source | |

**Decision rationale:** PostgreSQL is the stated preference. The relational model fits the expense/item/assignment data well. JSONB handles semi-structured OCR results without a separate document store.

#### UI: Shadcn/ui + Tailwind CSS

| Pros | Cons |
|---|---|
| Shadcn/ui components are copy-pasted, not imported -- full ownership and customization | No automatic updates; manual effort to pull in component improvements |
| Tailwind provides utility-first styling with no runtime CSS overhead | Utility class strings can be verbose |
| Accessible by default (built on Radix UI primitives) | Requires Tailwind knowledge |
| Consistent design system out of the box | |

**Decision rationale:** Stated preference. Shadcn/ui provides well-designed, accessible components without the lock-in of a traditional component library.

#### OCR: Azure Document Intelligence

| Pros | Cons |
|---|---|
| 500 free receipts/month (perpetual) | Vendor lock-in to Azure for OCR |
| Prebuilt receipt model returns structured JSON | 500/month may be tight at scale |
| No custom parsing required | Azure account setup required |
| High accuracy on US receipts | |

**Decision rationale:** Best combination of free tier generosity, structured receipt parsing, and accuracy. Single provider keeps the architecture simple.

#### Auth: Google OAuth via @react-oauth/google

| Pros | Cons |
|---|---|
| Simplest auth flow -- no server-side OAuth callbacks | Google-only in v1 (no email/password, no other providers) |
| Google handles consent UI | Dependency on Google's Identity Services SDK |
| ID token is cryptographically verifiable | Users without Google accounts cannot use the app |
| No need for Auth.js complexity when only one provider | |

**Decision rationale:** Single-provider auth is the simplest path for v1. The `@react-oauth/google` SDK avoids the complexity of Auth.js while providing a clean flow. Adding providers later would motivate adopting Auth.js.

#### PWA: Serwist (@serwist/next)

| Pros | Cons |
|---|---|
| Most actively maintained Next.js PWA library | Newer library, smaller community than legacy next-pwa |
| First-class App Router support | Serwist-specific API to learn (though it wraps Workbox) |
| Clean API built on Workbox | |
| Maintained by the same author as @ducanh2912/next-pwa | |

**Decision rationale:** Serwist is the recommended successor to next-pwa. It is actively maintained and supports the latest Next.js features.

### Appendix B: Research Findings Summary

#### PWA Research

- **Serwist (@serwist/next)** is the recommended library for Next.js PWA support. Basic setup takes 1-2 hours.
- **Camera access** works on all modern platforms using `<input type="file" accept="image/*" capture="environment">`. This is simpler and more reliable than `getUserMedia` for single-photo capture. No permissions prompt required.
- **IndexedDB** (via the `idb` library) provides offline storage for pending receipts. Store the photo blob and metadata; sync when connectivity returns.
- **Background Sync** is supported on Android Chrome but not on iOS Safari. On iOS, sync on app focus (`visibilitychange` event) as a fallback.
- **Caching strategy:** Precache the app shell, use stale-while-revalidate for pages, network-first for API calls, cache-first for static assets and uploaded images.
- **iOS install friction:** No `beforeinstallprompt` on iOS. Users must manually use Share > "Add to Home Screen." Mitigate with an in-app instructional banner.

#### OCR Research

- **Azure Document Intelligence** (prebuilt receipt model) is the best option for SmartSplit. It returns structured JSON with merchant, date, line items (name, quantity, price), subtotal, tax, tip, and total. 500 free receipts/month on the perpetual F0 tier; $0.01/receipt on the paid S0 tier.
- **Mindee** is the best fallback: 250 free receipts/month, excellent developer experience, purpose-built receipt extraction.
- **AWS Textract AnalyzeExpense** is feature-equivalent but its free tier expires after 3 months.
- **Google Cloud Vision** and **OCR.space** provide raw OCR only (no structured receipt parsing), requiring custom post-processing.
- **Tesseract** is free and unlimited but has significantly lower accuracy on receipts. Viable as an emergency fallback if paired with an LLM for structuring.

#### Auth Research

- **Pattern A (Frontend-Driven OAuth)** is the standard for SPA + separate API architectures. The Google Sign-In SDK (`@react-oauth/google`) returns an ID token to the browser. The frontend sends it to FastAPI, which verifies using the `google-auth` library and issues its own JWT pair.
- **JWT pair:** Short-lived access token (30 minutes) + long-lived refresh token (30 days). Refresh token stored in httpOnly secure cookie. Access token in httpOnly cookie (simplest for SSR compatibility) or in memory (more secure against CSRF but lost on page refresh).
- **Security:** CORS restricted to the Next.js domain. CSRF protection for state-mutating requests. Refresh token rotation (issue new refresh token on each refresh). Rate limiting on auth endpoints.
- **Auth.js (NextAuth v5)** was considered but adds unnecessary complexity when only Google is supported. Worth adopting if/when multiple providers are added.

### Appendix C: Alternative Approaches Considered

#### Auth: Auth.js (NextAuth v5) instead of @react-oauth/google

Auth.js is the standard for Next.js authentication and provides a unified interface for multiple OAuth providers, built-in session management, and CSRF protection. It was not chosen for v1 because SmartSplit only supports Google, and Auth.js introduces a second session layer (Auth.js session + FastAPI JWT) that adds complexity without benefit for a single provider. If multi-provider support is added in the future, migrating to Auth.js is the recommended path.

#### Auth: Backend-Driven OAuth (Pattern B)

In this pattern, FastAPI handles the entire OAuth flow (redirect to Google, receive callback, exchange code). This avoids any frontend auth logic but creates awkward cross-origin redirects between the Next.js frontend and FastAPI backend. Pattern A (frontend-driven) is cleaner for an SPA architecture.

#### OCR: Google Cloud Vision + LLM post-processing

Google Cloud Vision offers 1,000 free OCR calls/month but returns raw text, not structured receipt data. Pairing it with an LLM (e.g., sending the OCR text to GPT/Claude to extract items) was considered. This was rejected because: (a) it adds LLM cost and latency, (b) LLM extraction is less reliable than a purpose-built receipt model, and (c) Azure provides structured extraction directly at a comparable free tier.

#### OCR: Tesseract (fully self-hosted)

Tesseract is free and has no rate limits, but its accuracy on thermal/faded receipts is poor, and it produces raw text requiring a full parsing pipeline. The engineering effort to build a reliable receipt parser on top of Tesseract exceeds the value for v1. It remains a viable emergency fallback.

#### Database: Supabase (PostgreSQL + Auth + Storage)

Supabase was considered as an all-in-one backend (database, auth, file storage, real-time). It would simplify infrastructure but introduce tight coupling to a specific platform and reduce control over the auth flow (which is already designed around FastAPI). Since the team prefers FastAPI as the backend, Supabase was not chosen.

#### Groups: Persistent reusable groups (like Splitwise)

Persistent groups (e.g., "Roommates," "Trip to Japan") were considered but deferred. v1 uses ad-hoc groups created per expense. This simplifies the data model and UI. Persistent groups can be layered on later by adding a `groups` table and letting expenses reference a group.

#### Tax/Tip: Proportional split based on item subtotals

Proportional tax/tip splitting (each person's tax/tip share is proportional to their item subtotal) is mathematically fairer but adds UI complexity -- users need to understand why their tax share differs. Equal split was chosen for v1 simplicity. Proportional splitting can be added as a user-selectable option later.

#### Settlement: Payment integration (Venmo, PayPal)

Direct payment integration was considered out of scope for v1. It adds regulatory complexity (payment processing), third-party API dependencies, and significant engineering effort. Manual "mark as paid" is sufficient for the MVP.

---

*End of document.*
