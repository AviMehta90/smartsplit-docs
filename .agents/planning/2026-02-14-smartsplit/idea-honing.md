# Idea Honing — SmartSplit

Requirements clarification through iterative Q&A.

---

## Q1: What platforms are you targeting for the initial release?

The PRD mentions a mobile-first experience (receipt scanning, taps), but doesn't specify platforms. Are you building:

- **Mobile app** (iOS, Android, or both)?
- **Web app** (responsive/PWA)?
- **Cross-platform** (React Native, Flutter)?
- **Some combination** (e.g., mobile-first with a web companion)?

This will significantly shape the tech stack, architecture, and implementation plan.

**Answer:** Web app with PWA support. Research needed on PWA setup complexity, especially for camera access (receipt scanning) and offline capabilities.

---

## Q2: What's your preferred tech stack?

Since you're going with a web app + PWA, do you have preferences for:

- **Frontend framework** (React, Vue, Svelte, Angular, etc.)?
- **Backend** (Node/Express, Python/FastAPI, Go, etc.)?
- **Database** (PostgreSQL, MongoDB, Supabase, Firebase, etc.)?
- **Hosting** (Vercel, AWS, Railway, self-hosted, etc.)?

Or would you like me to recommend a stack based on SmartSplit's requirements?

**Answer:** React with Next.js (frontend), FastAPI with Poetry for dependency management (backend), PostgreSQL (database). Hosting TBD.

---

## Q3: How should receipt scanning work technically?

The PRD describes AI-powered receipt understanding. What's your preference for the OCR/extraction layer?

- **Third-party OCR API** (Google Cloud Vision, AWS Textract, Azure Document Intelligence)?
- **AI/LLM-based extraction** (send receipt image to an LLM like Claude/GPT to extract structured data)?
- **Open-source OCR** (Tesseract, PaddleOCR) + custom parsing?
- **No preference** — want a recommendation?

**Answer:** Third-party OCR API, preferring free or low-cost options. Research needed to compare pricing/free tiers of available services.

---

## Q4: How should authentication work?

For user accounts, login, and identity — what's your preference?

- **Email/password** with self-managed auth (JWT, sessions)?
- **OAuth/social login** (Google, Apple, GitHub)?
- **Auth-as-a-service** (Auth0, Clerk, Supabase Auth, Firebase Auth)?
- **Some combination**?

**Answer:** OAuth social login with Google.

---

## Q5: How do users add friends and form groups?

The PRD mentions friends and groups as core features. How should users find and connect with each other?

- **Invite by email/link** (share a link, recipient joins the group)?
- **Search by username** (users pick a unique handle)?
- **Phone contacts** (import contacts to find existing users)?
- **QR code / short code** (scan or enter a code to connect)?

And for groups — should they be persistent (like a "Roommates" group that's reused) or ad-hoc (created per expense)?

**Answer:** Invite by email/link. Groups are ad-hoc (created per expense) for now.

---

## Q6: How should tax and tip be split?

The PRD highlights fair tax/tip allocation. What's your preferred approach?

- **Proportional** — tax and tip distributed proportionally based on each person's item subtotal
- **Equal** — tax and tip split evenly among all participants
- **User chooses** — let the payer pick the method per expense
- **Custom tip per person** — each person can set their own tip amount

Also, should the app handle different tax rates (e.g., alcohol taxed differently than food)?

**Answer:** Equal split for tax and tip among all participants. No need for different tax rate handling initially.

---

## Q7: How should balances and settlements work?

The PRD mentions internal balances. When expenses are logged:

- **Running balance** — track who owes whom across multiple expenses (like Splitwise's balance model)?
- **Per-expense only** — each expense is standalone, no cumulative balance tracking?
- **Simplified debts** — automatically minimize the number of payments needed across a group?

And how do users "settle up"? Just mark as paid manually, or any payment integration?

**Answer:** Simplified debts — minimize the number of payments needed across a group. Settlement is manual (mark as paid), no payment integration initially.

---

## Q8: What's the scope for the Splitwise integration in v1?

The PRD positions Splitwise as optional Phase 4. For the initial build, should we:

- **Skip Splitwise entirely** — focus on standalone SmartSplit first?
- **Read-only sync** — import friends/groups from Splitwise but don't push expenses back?
- **Full two-way sync** — push SmartSplit expenses to Splitwise?

**Answer:** Skip Splitwise entirely for v1. Focus on standalone SmartSplit.

---

## Q9: What AI features are in scope for v1?

The PRD lists several AI-assisted features across phases. For the initial release, which do you want to include?

- **Receipt OCR + item extraction** (Phase 2 — the core scanning feature)
- **Item normalization and grouping** (Phase 3 — "Coke" vs "Coca-Cola")
- **Behavioral suggestions** (Phase 3 — auto-assign items based on past behavior)
- **Description generation** (Phase 3 — auto-generate expense summaries)

Or should v1 just focus on receipt extraction and save the smart features for later?

**Answer:** Receipt OCR + item extraction only for v1. Normalization, behavioral suggestions, and description generation deferred to later versions.

---

## Q10: How should item assignment work in the UI?

After receipt items are extracted, users need to assign items to people. What feels right?

- **Drag and drop** — drag items onto people's avatars/names
- **Tap to assign** — tap an item, then tap the person(s) who had it
- **Checkbox grid** — matrix of items vs people, check who had what
- **No preference** — want a recommendation?

Also, should users be able to mark an item as "shared by everyone" with one action?

**Answer:** Tap to assign — tap an item, then tap the person(s) who had it. Yes, include a "shared by everyone" option for quick assignment.

---

## Q11: Should non-registered users be able to participate in expenses?

When someone creates an expense and invites people via email/link, what happens if the invited person doesn't have a SmartSplit account?

- **Guest participation** — they can view the split and see what they owe without signing up
- **Must sign up** — they need to create an account to see/participate
- **Placeholder** — the payer can add them by name, they claim it later when they sign up

**Answer:** Not in scope for v1. All participants must have SmartSplit accounts.

---

## Q12: What does the main dashboard/home screen look like?

After logging in, what should the user see?

- **Recent expenses** — a feed of recent group expenses they're part of
- **Balances overview** — who they owe / who owes them
- **Quick actions** — prominent "Scan Receipt" or "New Expense" button
- **All of the above**?

What's the priority for the landing experience?

**Answer:** All of the above — recent expenses feed, balances overview, and quick action buttons (Scan Receipt / New Expense).

---

## Q13: What UI styling approach do you prefer?

For the frontend look and feel:

- **Component library** (Material UI, Ant Design, Chakra UI)?
- **Utility-first CSS** (Tailwind CSS)?
- **CSS-in-JS** (styled-components, Emotion)?
- **Shadcn/ui + Tailwind** (headless components with Tailwind styling)?
- **No preference**?

**Answer:** Shadcn/ui + Tailwind CSS.

---

## Q14: How should the expense review/confirmation screen work?

Before an expense is posted, the PRD emphasizes user review. What level of detail should the confirmation screen show?

- **Summary only** — total per person, one-tap confirm
- **Full breakdown** — itemized view showing each person's items, their subtotal, tax/tip share, and final amount
- **Editable breakdown** — full breakdown where users can still reassign items, adjust amounts, or override splits before confirming

**Answer:** Editable breakdown — full itemized view with ability to reassign items, adjust amounts, and override splits before confirming.
