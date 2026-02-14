# SmartSplit Implementation Plan

## Implementation Checklist

- [ ] Step 1: Project Foundation & Development Environment
- [ ] Step 2: Database Schema & Migrations
- [ ] Step 3: Backend Auth Service - Google OAuth Integration
- [ ] Step 4: Frontend Auth Flow - Login & Session Management
- [ ] Step 5: User Service & Profile Management
- [ ] Step 6: Frontend Dashboard Shell & Navigation
- [ ] Step 7: Manual Expense Creation - Backend API
- [ ] Step 8: Manual Expense Creation - Frontend Form
- [ ] Step 9: Expense Participants & Simple Equal Split
- [ ] Step 10: Display Expenses on Dashboard
- [ ] Step 11: OCR Service - Azure Receipt Scanning
- [ ] Step 12: Receipt Upload & OCR Integration - Frontend
- [ ] Step 13: Expense Items & Line Item Storage
- [ ] Step 14: Item Assignment UI - Tap-to-Assign Interface
- [ ] Step 15: Tax & Tip Equal Split Calculation
- [ ] Step 16: Confirmation Screen - Read-Only Review
- [ ] Step 17: Complete Receipt-to-Expense Flow Integration
- [ ] Step 18: Balance Calculation - Debt Tracking
- [ ] Step 19: Debt Simplification Algorithm
- [ ] Step 20: Balances Display on Dashboard
- [ ] Step 21: Expense Detail View - Read-Only
- [ ] Step 22: User Search & Adding Participants
- [ ] Step 23: Expense Edit & Deletion
- [ ] Step 24: Error Handling & Validation Polish
- [ ] Step 25: End-to-End Testing & Polish

---

## Implementation Steps

### Step 1: Project Foundation & Development Environment

**Objective:**
Set up the foundational project structure for both backend (FastAPI + Poetry) and frontend (Next.js) with development tooling and environment configuration.

**Implementation Guidance:**
- Initialize FastAPI project with Poetry for dependency management
- Initialize Next.js 14+ project with App Router
- Configure linting (ruff/black for Python, ESLint/Prettier for TypeScript)
- Set up `.env.example` templates for both projects
- Create Docker Compose file for PostgreSQL and Redis local development
- Configure basic project structure (routers, services, repositories for backend; app directory structure for frontend)
- Set up `.gitignore` files appropriately

**Test Requirements:**
- Verify backend starts successfully: `uvicorn app.main:app --reload` runs without errors
- Verify frontend starts successfully: `npm run dev` runs without errors
- Verify PostgreSQL and Redis containers start via Docker Compose
- Basic health check endpoint (`GET /health`) returns 200 OK

**Integration:**
This is the foundation - no previous work to integrate with.

**Demo:**
Start Docker Compose, run backend and frontend dev servers, access `http://localhost:3000` (Next.js) and `http://localhost:8000/docs` (FastAPI Swagger UI). Verify all services are running and accessible.

---

### Step 2: Database Schema & Migrations

**Objective:**
Define the complete database schema for SmartSplit (users, expenses, expense_participants, expense_items, item_assignments, debts, ocr_results, settlements, invitations) and set up Alembic migrations.

**Implementation Guidance:**
- Install and configure Alembic for database migrations
- Create SQLAlchemy models for all tables (reference Section 5.1 ER Diagram in design doc)
- Create initial Alembic migration with all P0 tables: users, expenses, expense_participants, expense_items, item_assignments, debts, ocr_results
- Add P1 tables (settlements, invitations) in the same migration but documented as P1
- Add all indexes from Section 5.3 Indexing Strategy
- Create database connection utility and session management

**Test Requirements:**
- Unit test: Verify all SQLAlchemy models can be instantiated and have correct relationships
- Integration test: Run `alembic upgrade head` successfully on a test database
- Integration test: Verify all indexes are created correctly (query `pg_indexes`)
- Integration test: Create a sample user, expense, and item - verify foreign key relationships work

**Integration:**
Uses Docker Compose PostgreSQL from Step 1.

**Demo:**
Run migrations (`alembic upgrade head`), connect to PostgreSQL with `psql` or pgAdmin, show all tables created with correct columns and indexes. Manually insert a test user and expense, verify constraints work.

---

### Step 3: Backend Auth Service - Google OAuth Integration

**Objective:**
Implement Google OAuth verification and JWT token issuance in the backend auth service.

**Implementation Guidance:**
- Install `google-auth` library for Google ID token verification
- Install `python-jose` for JWT creation and verification
- Create `AuthService` with methods:
  - `verify_google_token(id_token: str) -> dict` - verifies Google ID token and returns user info
  - `create_access_token(user_id: UUID) -> str` - creates a short-lived JWT (30 min)
  - `create_refresh_token(user_id: UUID) -> str` - creates a long-lived JWT (30 days)
  - `verify_token(token: str) -> dict` - verifies and decodes JWT
  - `refresh_access_token(refresh_token: str) -> str` - issues new access token
- Create `/api/v1/auth/google` POST endpoint: accepts Google ID token, verifies it, finds or creates user, returns JWT pair
- Create `/api/v1/auth/refresh` POST endpoint: accepts refresh token, returns new access token
- Create `/api/v1/auth/logout` POST endpoint: clears refresh token cookie
- Create `/api/v1/auth/me` GET endpoint: returns current user profile
- Implement JWT dependency for protected routes

**Test Requirements:**
- Unit test: Mock Google token verification, test `verify_google_token` with valid and invalid tokens
- Unit test: Test `create_access_token` and `create_refresh_token` - verify payload structure and expiration
- Unit test: Test `verify_token` with expired tokens, malformed tokens, and valid tokens
- Integration test: POST to `/auth/google` with a mock Google token, verify user is created and tokens are returned
- Integration test: POST to `/auth/refresh` with a valid refresh token, verify new access token is issued
- Integration test: Call `/auth/me` without token (expect 401), with invalid token (expect 401), with valid token (expect user data)

**Integration:**
Uses database models from Step 2 (users table).

**Demo:**
Use Swagger UI or curl to call `/auth/google` with a test Google token (or mock Google's response in development). Show that a JWT pair is returned. Decode the JWT to show the payload. Call `/auth/me` with the access token and verify user info is returned.

---

### Step 4: Frontend Auth Flow - Login & Session Management

**Objective:**
Implement Google Sign-In on the frontend using `@react-oauth/google` and session management with JWT tokens.

**Implementation Guidance:**
- Install `@react-oauth/google`
- Configure Google OAuth client ID in `.env.local`
- Create `/login` page with Google Sign-In button
- Implement `useAuth` hook for session state management (using React Context or Zustand)
- On successful Google sign-in:
  - Send ID token to backend `/auth/google`
  - Store access token (in httpOnly cookie or memory)
  - Store refresh token in httpOnly secure cookie
- Implement automatic token refresh on 401 errors
- Implement logout functionality (call `/auth/logout`, clear tokens, redirect to login)
- Create protected route wrapper that redirects unauthenticated users to `/login`
- Create `/dashboard` as the initial protected page (placeholder with "Welcome, [user]")

**Test Requirements:**
- Component test: Render `/login` page, verify Google Sign-In button is present
- Integration test (with MSW): Mock Google Sign-In SDK and backend `/auth/google` endpoint, simulate successful login, verify user is redirected to `/dashboard`
- Integration test: Mock 401 response on an API call, verify token refresh is attempted automatically
- Integration test: Logout flow - verify tokens are cleared and user is redirected to `/login`

**Integration:**
Integrates with backend auth endpoints from Step 3.

**Demo:**
Open the app, click "Sign in with Google", complete the OAuth flow (use a test Google account or mock the response), land on `/dashboard` showing "Welcome, [User Name]". Refresh the page - verify session persists. Click logout - verify redirect to `/login`.

---

### Step 5: User Service & Profile Management

**Objective:**
Implement backend user service for user search (by email) and profile updates.

**Implementation Guidance:**
- Create `UserService` with methods:
  - `search_users_by_email(email: str) -> List[User]` - searches users by email (for adding participants to expenses)
  - `get_user_by_id(user_id: UUID) -> User` - fetches user profile
  - `update_user_profile(user_id: UUID, display_name: str) -> User` - updates display name
- Create `UserRepository` for database access
- Create API endpoints:
  - `GET /api/v1/users/search?email={email}` - returns matching users
  - `GET /api/v1/users/{id}` - returns user profile
  - `PATCH /api/v1/users/me` - updates current user's display name
- Implement email search with case-insensitive partial matching

**Test Requirements:**
- Unit test: `search_users_by_email` with exact match, partial match, no match
- Unit test: `update_user_profile` with valid and invalid user IDs
- Integration test: Create multiple test users, call `/users/search?email=test`, verify correct results
- Integration test: Call `/users/me` PATCH with authenticated request, verify display name is updated
- Integration test: Call `/users/{id}` GET, verify user profile is returned

**Integration:**
Uses auth from Step 3, database models from Step 2.

**Demo:**
Use Swagger UI to search for users by email - show that multiple users are returned. Update the current user's display name via `/users/me` PATCH, then call `/auth/me` to show the updated name.

---

### Step 6: Frontend Dashboard Shell & Navigation

**Objective:**
Create the dashboard page layout with navigation, balances overview placeholder, and recent expenses feed placeholder.

**Implementation Guidance:**
- Install Shadcn/ui components: Button, Card, Avatar
- Create NavBar component (app name, user avatar, logout button)
- Create Dashboard page layout:
  - Header with "Scan Receipt" and "New Expense" buttons (disabled for now)
  - Balances overview section (placeholder: "No balances yet")
  - Recent expenses feed section (placeholder: "No expenses yet")
- Create BalanceCard component (will be populated in later steps)
- Create ExpenseCard component (will be populated in later steps)
- Set up client-side routing: `/dashboard` (default authenticated page)
- Implement responsive layout (mobile-first with Tailwind)

**Test Requirements:**
- Component test: Render NavBar, verify user avatar and logout button are present
- Component test: Render Dashboard, verify quick action buttons and placeholder sections are visible
- Snapshot test: Dashboard layout matches expected structure

**Integration:**
Uses auth state from Step 4 (current user data for NavBar avatar/name).

**Demo:**
Log in and view the dashboard. Show the NavBar with user avatar and logout button. Show the two placeholder sections (balances and recent expenses). Click logout - verify it works. Responsive layout: resize browser window to show mobile and desktop views.

---

### Step 7: Manual Expense Creation - Backend API

**Objective:**
Implement backend API for creating a simple manual expense with a total amount and participants (equal split only, no line items yet).

**Implementation Guidance:**
- Create `ExpenseService` with method:
  - `create_expense(creator_id: UUID, title: str, total: Decimal, date: date, participant_ids: List[UUID]) -> Expense`
  - Calculate equal split: `total / len(participants)`
  - Create `expense`, `expense_participants` records
  - Handle rounding: assign remainder to last participant alphabetically
- Create `ExpenseRepository` for database access
- Create API endpoint: `POST /api/v1/expenses`
  - Request body: `{title, total_amount, expense_date, participant_ids}`
  - Response: created expense with per-person shares
- Implement validation:
  - At least 2 participants required
  - Total amount > 0
  - Creator must be in participant list

**Test Requirements:**
- Unit test: `create_expense` with 2 participants, verify equal split (e.g., $10 -> $5 each)
- Unit test: `create_expense` with 3 participants and total that doesn't divide evenly (e.g., $10 -> $3.34, $3.33, $3.33), verify rounding remainder is handled
- Unit test: Validate error when < 2 participants
- Integration test: POST to `/expenses` with valid data, verify expense is created in database
- Integration test: POST with invalid data (1 participant, negative total), verify 400 error

**Integration:**
Uses auth from Step 3 (current user as creator), database models from Step 2.

**Demo:**
Use Swagger UI to create a manual expense: title "Dinner", total $100, 3 participants. Show the response with per-person shares ($33.34, $33.33, $33.33). Query the database to show `expenses` and `expense_participants` records were created.

---

### Step 8: Manual Expense Creation - Frontend Form

**Objective:**
Create the frontend manual expense creation form at `/expenses/new` with title, amount, date, and participant selection.

**Implementation Guidance:**
- Install Shadcn/ui components: Form, Input, Button, DatePicker, Combobox
- Install React Hook Form + Zod for form validation
- Create `/expenses/new` page with form:
  - Title (text input, required)
  - Total amount (number input, required, > 0)
  - Expense date (date picker, defaults to today)
  - Participants (combobox with user search by email, at least 2 required including current user)
- Implement user search via `/users/search?email={email}` API call
- Display selected participants as chips (removable)
- Submit form -> POST to `/api/v1/expenses`
- On success: redirect to expense detail view (placeholder for now - can redirect to dashboard)
- On error: display validation errors

**Test Requirements:**
- Component test: Render form, verify all fields are present
- Component test: Submit empty form, verify validation errors are shown
- Integration test (MSW): Fill form with valid data, mock `/expenses` POST, verify success redirect
- Integration test: Mock user search, type email, verify matching users are shown in dropdown
- Integration test: Select participants, verify they appear as chips, remove a chip, verify list updates

**Integration:**
Uses user search from Step 5, expense creation API from Step 7, auth from Step 4.

**Demo:**
Navigate to `/expenses/new`. Fill in title "Dinner", amount 100, date today. Search for users by typing an email - show autocomplete dropdown. Select 2 participants. Submit the form. Show success message and redirect to dashboard (or expense detail page). Verify the expense appears in the backend database.

---

### Step 9: Expense Participants & Simple Equal Split

**Objective:**
Enhance expense creation to properly handle participant shares and display per-person totals.

**Implementation Guidance:**
- Update `ExpenseService.create_expense` to populate `expense_participants` table with calculated shares:
  - `items_subtotal`: 0 for now (no items yet)
  - `tax_share`: 0 for now
  - `tip_share`: 0 for now
  - `total_share`: total_amount / num_participants (with rounding)
- Update `/api/v1/expenses` POST response to include full participant details with shares
- Create `GET /api/v1/expenses/{id}` endpoint to fetch expense details including participants and their shares

**Test Requirements:**
- Unit test: Verify `expense_participants` records are created with correct `total_share` values
- Integration test: Create expense with 3 participants and $100 total, verify shares are $33.34, $33.33, $33.33
- Integration test: GET `/expenses/{id}`, verify response includes all participants with their shares

**Integration:**
Builds on Step 7 (expense creation), uses Step 2 database models.

**Demo:**
Create an expense via the frontend form. Fetch the expense via `/expenses/{id}` API. Show the response includes all participants with their calculated shares summing exactly to the total amount.

---

### Step 10: Display Expenses on Dashboard

**Objective:**
Fetch and display recent expenses on the dashboard feed.

**Implementation Guidance:**
- Create `GET /api/v1/expenses` endpoint with pagination and filtering:
  - Returns expenses where current user is a participant
  - Ordered by `created_at DESC`
  - Pagination: limit=20, offset=0
- Update `ExpenseCard` component to display:
  - Expense title
  - Total amount
  - Date
  - Participant avatars (max 3 visible + "+N more")
  - Current user's share
- Fetch expenses on Dashboard mount using TanStack Query
- Display loading state, empty state ("No expenses yet"), and error state

**Test Requirements:**
- Integration test: Create multiple expenses, call `/expenses` as a participant, verify only expenses where user is a participant are returned
- Integration test: Verify expenses are ordered by created_at DESC
- Component test: Render `ExpenseCard` with sample data, verify all fields are displayed
- Integration test (MSW): Render Dashboard, mock `/expenses` API, verify expense cards are rendered

**Integration:**
Uses expense creation from Steps 7-9, auth from Step 4.

**Demo:**
Create 3-4 expenses with different participants. Log in as one of the participants. View the dashboard - verify only relevant expenses are shown in the feed, ordered by most recent first. Show participant avatars and user's share for each expense.

---

### Step 11: OCR Service - Azure Receipt Scanning

**Objective:**
Implement backend OCR service to scan receipt images using Azure Document Intelligence and parse structured receipt data.

**Implementation Guidance:**
- Install Azure Document Intelligence SDK: `azure-ai-formrecognizer`
- Configure Azure credentials in `.env` (AZURE_DI_ENDPOINT, AZURE_DI_KEY)
- Create `OCRService` with methods:
  - `scan_receipt(image_bytes: bytes) -> OCRResult` - sends image to Azure, parses response
  - `parse_azure_response(response) -> OCRResult` - converts Azure format to internal OCRResult schema (Section 4.4)
  - `store_ocr_result(result: OCRResult, uploaded_by: UUID) -> uuid` - saves to ocr_results table
- Create Pydantic models: `OCRItem`, `OCRResult` (Section 4.4)
- Implement error handling for Azure API failures (timeout, rate limit, invalid image)
- Create `POST /api/v1/receipts/scan` endpoint:
  - Accepts multipart/form-data image file
  - Validates file type (JPEG, PNG, HEIC) and size (< 10 MB)
  - Calls OCRService to scan receipt
  - Returns structured OCRResult

**Test Requirements:**
- Unit test: `parse_azure_response` with sample Azure response JSON, verify OCRResult is correctly populated
- Unit test: Error handling - mock Azure timeout, verify appropriate error is raised
- Integration test (with mocked Azure API): POST image to `/receipts/scan`, verify OCRResult is returned
- Integration test: POST invalid file type (PDF), verify 400 error
- Integration test: Verify ocr_result is saved to database with raw_response and normalized_result

**Integration:**
Uses database models from Step 2 (ocr_results table), auth from Step 3.

**Demo:**
Use Postman or curl to upload a sample receipt image to `/receipts/scan`. Show the JSON response with extracted merchant name, date, line items (name, quantity, price), tax, tip, and total. Query the database to show the stored `ocr_results` record.

---

### Step 12: Receipt Upload & OCR Integration - Frontend

**Objective:**
Create the receipt upload interface at `/expenses/scan` with image capture/upload and OCR result display.

**Implementation Guidance:**
- Install image compression library: `browser-image-compression`
- Create `/expenses/scan` page with:
  - `ReceiptUploader` component using `<input type="file" accept="image/*" capture="environment">`
  - Image preview after selection
  - Client-side compression (target < 2 MB)
  - Upload button triggers POST to `/receipts/scan`
- Display loading state during OCR processing (spinner + "Reading receipt...")
- On success: show extracted data (merchant, date, items, tax, tip, total) in a preview format
- On failure: show error message + option to try again or enter manually
- Add "Next" button to proceed to item assignment (placeholder for now - can redirect to manual expense flow)

**Test Requirements:**
- Component test: Render `ReceiptUploader`, verify file input is present
- Component test: Select an image file, verify preview is shown
- Integration test (MSW): Upload image, mock `/receipts/scan` success, verify extracted data is displayed
- Integration test: Mock OCR failure (503 error), verify error message and retry option are shown
- Component test: Verify image compression reduces file size to < 2 MB

**Integration:**
Uses OCR API from Step 11, auth from Step 4.

**Demo:**
Navigate to `/expenses/scan`. Take a photo or upload a receipt image. Show compression in action (log original vs compressed size). Show loading state while OCR processes. Display extracted items, tax, tip, total. Click "Next" - transition to assignment UI (placeholder redirect for now).

---

### Step 13: Expense Items & Line Item Storage

**Objective:**
Extend expense creation to support line items from OCR or manual entry.

**Implementation Guidance:**
- Update `ExpenseService.create_expense` to accept optional list of items:
  - `items: List[{name: str, quantity: float, unit_price: Decimal, total_price: Decimal}]`
  - Create `expense_items` records with `sort_order` preserved
- Create Pydantic schemas: `ExpenseItemCreate`, `ExpenseItemResponse`
- Update `POST /api/v1/expenses` to accept `items` array in request body
- Update `GET /api/v1/expenses/{id}` to include items in response
- Implement validation: sum of item `total_price` should equal expense `total_amount` (or be close for rounding tolerance)

**Test Requirements:**
- Unit test: Create expense with 3 items, verify all items are stored with correct sort_order
- Unit test: Validation - items total mismatch, verify error is raised
- Integration test: POST expense with items, GET expense, verify items are returned in correct order
- Integration test: Create expense from OCR data (items from `/receipts/scan`), verify items match OCR extraction

**Integration:**
Uses expense creation from Step 7, database models from Step 2.

**Demo:**
Create an expense via API with line items (e.g., "Burger - $12", "Fries - $5", "Drink - $3"). Fetch the expense - show items are stored and returned in order. Show validation error when items don't sum to total.

---

### Step 14: Item Assignment UI - Tap-to-Assign Interface

**Objective:**
Create the item assignment interface at `/expenses/assign` where users tap items and then tap participants to assign.

**Implementation Guidance:**
- Create `/expenses/assign` page that receives items and participants as props (from OCR scan or manual entry)
- Create `ItemRow` component: displays item name, quantity, price, assigned person chips
- Create `PersonChip` component: avatar + name, visual state (unassigned gray, assigned colored)
- Implement tap-to-assign interaction:
  1. User taps an item -> item is selected (highlighted border)
  2. User taps person chip(s) -> item is assigned to selected people
  3. Multiple people can be assigned to one item (equal split)
  4. Tapping again unassigns
- Add "Shared by everyone" button - assigns selected item equally to all participants
- Track assignment state in React state (or Zustand)
- Display real-time per-person subtotals (sum of assigned items)
- Add "Next" button to proceed to confirmation screen (placeholder for now)

**Test Requirements:**
- Component test: Render `ItemRow`, verify item details are displayed
- Component test: Tap an item, verify it becomes selected (highlighted)
- Component test: Tap a person chip while item is selected, verify assignment is created
- Component test: Tap person chip again, verify assignment is removed
- Component test: "Shared by everyone" button - verify item is assigned to all participants
- Component test: Verify per-person subtotals update correctly as assignments change
- Integration test: Complete assignment flow, verify state is correct before submitting

**Integration:**
Uses items from Step 13, participants from Steps 8-9.

**Demo:**
Navigate to `/expenses/assign` with sample items and participants. Tap "Burger" item -> tap "Alice" -> show Alice is assigned to Burger. Tap "Fries" -> tap both "Alice" and "Bob" -> show Fries is split between them. Click "Shared by everyone" with "Drink" selected -> show all participants get an equal share. Show per-person subtotals updating in real-time.

---

### Step 15: Tax & Tip Equal Split Calculation

**Objective:**
Implement tax and tip equal splitting across all participants.

**Implementation Guidance:**
- Update `ExpenseService.create_expense` to accept `tax_amount` and `tip_amount`
- Calculate per-person tax and tip shares:
  - `tax_share = tax_amount / num_participants`
  - `tip_share = tip_amount / num_participants`
  - Handle rounding: assign remainder to last participant alphabetically
- Update `expense_participants` records with `tax_share` and `tip_share`
- Update `total_share` calculation: `items_subtotal + tax_share + tip_share`
- Update API endpoints to include tax/tip in requests and responses

**Test Requirements:**
- Unit test: 3 participants, $9 tax -> verify shares are $3, $3, $3
- Unit test: 3 participants, $10 tax -> verify shares are $3.34, $3.33, $3.33 (rounding)
- Unit test: Verify `total_share` = items_subtotal + tax_share + tip_share for each participant
- Integration test: Create expense with items, tax, and tip, verify all shares are calculated correctly
- Integration test: Verify total of all participant `total_share` equals expense `total_amount`

**Integration:**
Builds on expense creation (Step 7), item assignment (Step 14).

**Demo:**
Create an expense with items totaling $90, tax $9, tip $12. Assign items to participants. Show the API response with per-person breakdown: items subtotal + tax share + tip share = total share. Verify all participant shares sum exactly to the expense total.

---

### Step 16: Confirmation Screen - Read-Only Review

**Objective:**
Create the read-only confirmation screen at `/expenses/confirm` showing itemized breakdown, tax/tip shares, and per-person totals.

**Implementation Guidance:**
- Create `/expenses/confirm` page that receives:
  - Items with assignments
  - Tax and tip amounts
  - Participant list
- Display sections:
  1. Itemized list: each item with assigned people and per-person cost
  2. Tax/tip breakdown: each person's tax share and tip share
  3. Per-person totals: items subtotal + tax + tip = total
  4. Grand total (expense total_amount)
- Add "Back" button -> returns to assignment screen with state preserved
- Add "Confirm" button -> submits expense via `POST /api/v1/expenses`
- Implement validation: verify sum of all shares = expense total (client-side check before submit)
- On success: redirect to dashboard

**Test Requirements:**
- Component test: Render confirmation screen with sample data, verify all sections are displayed
- Component test: Verify per-person totals are calculated correctly
- Component test: Click "Back", verify navigation to assignment screen (state preserved via URL params or session storage)
- Integration test (MSW): Click "Confirm", mock expense creation API, verify success redirect to dashboard
- Integration test: Mock validation failure (shares don't sum to total), verify error message is displayed

**Integration:**
Uses item assignments from Step 14, tax/tip calculation from Step 15, expense creation API from Step 13.

**Demo:**
Complete the assignment flow (assign items, set tax/tip). Navigate to confirmation screen. Show itemized breakdown with who is assigned to each item. Show tax/tip breakdown per person. Show final totals per person summing exactly to the receipt total. Click "Back" - verify state is preserved. Click "Confirm" - show expense is created and user is redirected to dashboard showing the new expense.

---

### Step 17: Complete Receipt-to-Expense Flow Integration

**Objective:**
Wire together the complete end-to-end flow from receipt scan to expense creation.

**Implementation Guidance:**
- Connect all pages: `/expenses/scan` -> `/expenses/assign` -> `/expenses/confirm` -> `/dashboard`
- Pass OCR result data through the flow (using URL params, React Context, or Zustand state management)
- Pre-populate assignment screen with OCR extracted items, tax, and tip
- Add current user + ability to add other participants (user search) before assignment
- Implement "Save Draft" functionality (optional): save partial expense and resume later
- Handle back navigation: preserve state when moving between screens

**Test Requirements:**
- E2E test (Playwright): Complete flow from scan -> assign -> confirm -> dashboard
- E2E test: Upload receipt, assign items, verify expense appears on dashboard with correct totals
- Integration test: Test state persistence across screens (back/forward navigation)
- Integration test: Add participants during assignment, verify they appear in confirmation

**Integration:**
Integrates Steps 11-16 into a seamless flow.

**Demo:**
Start from dashboard. Click "Scan Receipt". Upload a receipt image. Show OCR extraction. Click "Next" -> assignment screen with items pre-filled. Add a participant via search. Assign items to participants. Click "Next" -> confirmation screen showing full breakdown. Click "Confirm" -> redirect to dashboard showing the new expense in the feed. Verify the expense total and per-person shares are correct.

---

### Step 18: Balance Calculation - Debt Tracking

**Objective:**
Implement basic debt tracking between user pairs based on expense participants.

**Implementation Guidance:**
- Create `BalanceService` with method:
  - `calculate_debts_for_expense(expense_id: UUID)` - calculates pairwise debts for an expense
  - For each participant pair (A, B):
    - If A owes more than B in this expense, create/update debt (debtor=A, creditor=B, amount=difference)
- Create `BalanceRepository` for database access
- Update `ExpenseService.create_expense` to trigger `BalanceService.calculate_debts_for_expense` after expense is confirmed
- Create `GET /api/v1/balances` endpoint - returns simplified debts for current user (debts where user is debtor or creditor)

**Test Requirements:**
- Unit test: Expense with 2 participants (Alice pays $100, Bob's share is $40, Alice's is $60) -> verify debt (Bob owes Alice $40) is created
- Unit test: Expense with 3 participants -> verify all pairwise debts are calculated correctly
- Unit test: Multiple expenses between same users -> verify debts are accumulated (not simplified yet)
- Integration test: Create expense, verify debts are created in `debts` table
- Integration test: GET `/balances` as Alice, verify Bob's debt to Alice is returned

**Integration:**
Uses expense creation from Step 17, database models from Step 2.

**Demo:**
Create an expense where Alice pays $100, and she owes $40 while Bob owes $60. Query `/balances` as Bob - show he owes Alice $20. Query the `debts` table to show the debt record. Create another expense between Alice and Bob - show debts are tracked separately (not simplified yet).

---

### Step 19: Debt Simplification Algorithm

**Objective:**
Implement the greedy debt simplification algorithm to minimize the number of payments needed.

**Implementation Guidance:**
- Enhance `BalanceService` with method:
  - `simplify_debts(user_ids: List[UUID]) -> List[Debt]` - implements Section 5.4 algorithm:
    1. Calculate net balance for each user (total owed to them - total they owe)
    2. Separate into creditors (positive) and debtors (negative)
    3. Sort both lists descending
    4. Greedily match largest debtor with largest creditor
    5. Return simplified debt records
- Update `calculate_debts_for_expense` to trigger simplification for all users involved in the expense
- Replace individual debts with simplified debts in the `debts` table
- Handle edge cases: circular debts, zero net balance users, single debt

**Test Requirements:**
- Unit test: 3 users in circular debts (A->B $10, B->C $10, C->A $10) -> verify simplification results in zero debts
- Unit test: 4 users with complex debts -> verify simplification minimizes number of transactions
- Unit test: 2 users with single debt -> verify debt remains unchanged
- Integration test: Create multiple expenses with overlapping participants, trigger simplification, verify `debts` table contains only simplified debts
- Integration test: GET `/balances`, verify simplified debts are returned

**Integration:**
Builds on balance calculation from Step 18.

**Demo:**
Create multiple expenses between 3-4 users (e.g., Alice pays for expense 1, Bob pays for expense 2, Carol pays for expense 3). Show the complex web of debts before simplification. Trigger simplification. Show the simplified debts in the `debts` table - verify minimum number of transactions. Query `/balances` for each user - show their simplified balances.

---

### Step 20: Balances Display on Dashboard

**Objective:**
Display simplified balances on the dashboard using the BalanceCard component.

**Implementation Guidance:**
- Update Dashboard to fetch balances via `GET /api/v1/balances`
- Update `BalanceCard` component to display:
  - "You owe [User] $X.XX" (if current user is debtor)
  - "[User] owes you $X.XX" (if current user is creditor)
  - User avatar and name
  - Click -> navigate to detailed balance view (placeholder for now)
- Display empty state: "All settled up!" when no balances
- Show loading state and error state
- Use TanStack Query for data fetching

**Test Requirements:**
- Component test: Render `BalanceCard` with debt where user owes money, verify correct message
- Component test: Render `BalanceCard` with debt where user is owed money, verify correct message
- Integration test (MSW): Render Dashboard, mock `/balances` API, verify balance cards are rendered
- Integration test: Mock empty balances response, verify "All settled up!" message is shown

**Integration:**
Uses balances API from Steps 18-19, Dashboard from Step 6.

**Demo:**
Log in as Alice. Show dashboard with balances section displaying "You owe Bob $15.50" and "Carol owes you $8.00". Log in as Bob - show his balances. Create a new expense - show balances update after simplification. When all debts are settled, show "All settled up!" message.

---

### Step 21: Expense Detail View - Read-Only

**Objective:**
Create a detailed expense view at `/expenses/{id}` showing full itemized breakdown and participants.

**Implementation Guidance:**
- Create `/expenses/[id]` page (Next.js dynamic route)
- Fetch expense details via `GET /api/v1/expenses/{id}`
- Display sections:
  1. Expense header (title, date, total, creator)
  2. Participants list with avatars
  3. Itemized list (each item with assignments and per-person costs)
  4. Tax and tip breakdown per person
  5. Per-person totals (items + tax + tip)
- Make expense cards on dashboard clickable -> navigate to detail view
- Add "Back to Dashboard" button

**Test Requirements:**
- Component test: Render expense detail page with sample data, verify all sections are displayed
- Integration test (MSW): Fetch expense by ID, mock API, verify data is rendered correctly
- Integration test: Click expense card on dashboard, verify navigation to detail page
- Integration test: 404 handling - access non-existent expense ID, verify error message

**Integration:**
Uses expense API from Step 13, Dashboard from Step 10.

**Demo:**
From dashboard, click an expense card. Show the expense detail page with full itemized breakdown. Show each participant's share of items, tax, and tip. Verify totals are correct. Click "Back to Dashboard" - verify navigation works.

---

### Step 22: User Search & Adding Participants

**Objective:**
Enhance expense creation flows to include robust user search and participant selection.

**Implementation Guidance:**
- Create `ParticipantSelector` component:
  - Debounced search input that queries `/users/search?email={email}`
  - Dropdown with matching users (avatar, name, email)
  - Selected participants displayed as removable chips
  - Current user always included and non-removable
  - Minimum 2 participants required validation
- Integrate into:
  - Manual expense form (`/expenses/new`)
  - Receipt scan flow (after OCR, before assignment)
- Add loading states for search requests
- Handle no results: "No users found" message

**Test Requirements:**
- Component test: Type in search input, verify debounced API call is made
- Component test: Select user from dropdown, verify chip is added
- Component test: Remove participant chip, verify participant is removed (except current user)
- Integration test (MSW): Search for users, verify matching results are displayed
- Component test: Validation - verify error when trying to submit with < 2 participants

**Integration:**
Uses user search API from Step 5, expense forms from Steps 8 and 17.

**Demo:**
Start creating a manual expense. In the participant selector, type "alice@example.com". Show the dropdown with matching users. Select Alice - show her chip appears. Type "bob" - show Bob's results. Select Bob. Try to remove the current user - show it's not allowed. Submit with 2 participants - success. Try to submit with only current user - show validation error.

---

### Step 23: Expense Edit & Deletion

**Objective:**
Allow users to edit and delete their expenses.

**Implementation Guidance:**
- Create `PATCH /api/v1/expenses/{id}` endpoint:
  - Only expense creator can edit
  - Allow updating title, date, items, assignments, tax, tip
  - Recalculate participant shares
  - Trigger debt recalculation
- Create `DELETE /api/v1/expenses/{id}` endpoint:
  - Only expense creator can delete
  - Soft delete (set status to 'deleted') or hard delete
  - Recalculate debts for all participants after deletion
- Add "Edit" and "Delete" buttons on expense detail page (visible only to creator)
- Edit flow: reuse assignment and confirmation screens with pre-filled data
- Confirmation modal before deletion

**Test Requirements:**
- Unit test: Edit expense, verify participant shares are recalculated correctly
- Unit test: Delete expense, verify debts are recalculated
- Integration test: PATCH expense with updated items, verify changes are persisted
- Integration test: DELETE expense, verify it's removed and balances are updated
- Integration test: Non-creator tries to edit/delete, verify 403 Forbidden
- E2E test: Edit flow - click edit, modify assignment, confirm, verify changes on detail page

**Integration:**
Uses expense detail from Step 21, assignment/confirmation from Steps 14-16.

**Demo:**
View an expense as the creator. Click "Edit" - show the assignment screen pre-filled with existing data. Change an assignment. Proceed to confirmation - show updated totals. Confirm - verify expense is updated. Refresh the detail page - show changes persisted. Click "Delete" - show confirmation modal. Confirm deletion - verify expense is removed from dashboard and balances are updated.

---

### Step 24: Error Handling & Validation Polish

**Objective:**
Implement comprehensive error handling, user-facing error messages, and input validation across the entire application.

**Implementation Guidance:**
- Backend:
  - Implement global exception handler in FastAPI (Section 6.1 error format)
  - Add all error codes from Section 6.1
  - OCR failure handling (Section 6.2): retry logic, fallback to manual entry
  - Auth error handling (Section 6.3): token expiry, invalid tokens
  - Validation errors: clear messages for all validation rules (Section 6.5)
- Frontend:
  - Implement global error boundary (catch React errors)
  - Toast notifications for success/error messages (use Shadcn/ui Toast)
  - Form validation error messages (inline field errors)
  - API error handling: 401 -> auto refresh token, 403 -> show "Permission denied", 404 -> show "Not found", 500 -> show "Something went wrong"
  - Loading states for all async operations
  - Offline detection: show banner when network is unavailable

**Test Requirements:**
- Integration test: Trigger various error codes (400, 401, 403, 404, 500), verify correct error messages are displayed
- Integration test: OCR failure -> verify fallback to manual entry is offered
- Integration test: Expired access token -> verify automatic refresh is attempted
- Component test: Submit invalid form, verify all validation errors are displayed
- E2E test: Disconnect network, trigger API call, verify offline message is shown

**Integration:**
Applies to all previous steps - comprehensive error handling layer.

**Demo:**
Trigger various error scenarios: upload an invalid image (show error + retry option), submit a form with validation errors (show inline errors), make an API call with an expired token (show auto-refresh in action), disconnect network (show offline banner), trigger a 500 error (show generic error message with retry button).

---

### Step 25: End-to-End Testing & Polish

**Objective:**
Implement comprehensive end-to-end tests covering all critical user journeys and polish the UI/UX.

**Implementation Guidance:**
- Set up Playwright for E2E testing
- Create E2E test suite (Section 7.3):
  1. Sign in with Google -> land on dashboard
  2. Create manual expense -> assign -> confirm -> verify on dashboard
  3. Upload receipt -> OCR -> assign -> confirm -> verify on dashboard
  4. View expense detail -> edit -> verify changes
  5. Delete expense -> verify removed from dashboard
  6. View balances -> verify correct amounts
- UI/UX polish:
  - Accessibility audit (keyboard navigation, screen reader support, ARIA labels)
  - Mobile responsiveness testing (all pages)
  - Loading skeleton states
  - Smooth transitions and animations
  - Error state illustrations
  - Empty state illustrations
- Performance optimization:
  - Image lazy loading
  - Code splitting (dynamic imports for routes)
  - API response caching (TanStack Query)

**Test Requirements:**
- E2E test: All critical journeys (see list above) pass successfully
- Accessibility test: Run Axe or Lighthouse, achieve score > 90
- Performance test: Lighthouse performance score > 80
- Manual testing: Test on iOS Safari, Android Chrome, Desktop Chrome/Firefox

**Integration:**
Comprehensive testing of the entire application built in Steps 1-24.

**Demo:**
Run the full E2E test suite - show all tests passing. Demo the application on mobile and desktop - show responsive layouts. Navigate using only the keyboard - show all interactions are accessible. Run Lighthouse audit - show high scores for performance, accessibility, and best practices. Demo smooth transitions, loading states, and polished error/empty states.

---

## Notes

- **P1 features** (PWA, settlements, invitations, editable confirmation screen) are deliberately excluded from this implementation plan. They will be added in a separate phase after P0 (MVP) is complete and validated with users.

- **Testing approach**: Each step includes testing at the appropriate level (unit, integration, E2E). Tests are written alongside or before implementation (TDD approach) to ensure quality and catch regressions early.

- **Incremental delivery**: Each step results in working, demoable functionality. This allows for early feedback and course corrections. Steps 1-10 deliver a minimal but functional expense-sharing app. Steps 11-17 add receipt scanning. Steps 18-20 add balance tracking. Steps 21-25 add polish and completeness.

- **Dependencies**: Steps must be completed in order as each builds on previous work. However, within some steps (e.g., 7+8, 11+12), backend and frontend work can be parallelized if multiple developers are working on the project.
