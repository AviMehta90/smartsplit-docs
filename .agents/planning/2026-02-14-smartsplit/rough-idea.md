# Problem Statement

Splitting group expenses becomes painful the moment costs are unequal. Real-world receipts include multiple items, shared dishes, tax, tips, discounts, and partial participation, yet most expense-splitting tools force users to manually calculate and enter these details. This friction causes delays, mistakes, and often results in expenses never being logged at all.

Existing solutions focus on *recording totals*, not *understanding receipts*. Users want to think in terms of "who ordered what," not percentages and math. They also want flexibility. Some friends use Splitwise, others do not. Some expenses have receipts, others do not. Today's tools force users to adapt to the software instead of the software adapting to real behavior.

The problem is not splitting money.
The problem is translating messy, real-world spending into accurate, fair, and fast group settlements with minimal effort and maximum trust.

---

# Product Requirements Document (PRD)

## Product Name

SmartSplit

## Product Vision

SmartSplit is a smart expense-sharing app that turns real-world receipts and payments into accurate group splits in seconds. It works as a standalone expense tracker and seamlessly integrates with Splitwise for users who already rely on it.

The product prioritizes speed, correctness, and user control while using AI to remove manual work, not decision-making authority.

---

## Goals and Success Criteria

### Primary Goals

* Allow users to log complex, itemized group expenses in under 30 seconds.
* Eliminate manual calculations for unequal splits.
* Ensure financial accuracy. Totals must always match receipts exactly.

### Secondary Goals

* Reduce the number of taps required over time using behavioral learning.
* Support mixed groups where some users have Splitwise and others do not.
* Build trust by making all calculations transparent and editable.

### Success Metrics

* Time from receipt upload to expense confirmation.
* Percentage of expenses created with receipt scanning.
* Average number of manual corrections per receipt.
* Expense completion rate within one hour of payment.
* Repeat usage across multiple group expenses.

---

## Target Users

* People who frequently pay for group meals, trips, or shared activities.
* Users frustrated with manual Splitwise entry for itemized receipts.
* Groups where expenses are rarely split evenly.
* Users who value correctness and transparency over automation.

---

## Core Product Capabilities

### 1. Standalone Expense Sharing

SmartSplit functions as a complete expense-sharing platform on its own.

* Users can create accounts, add friends, and form groups.
* Expenses can be tracked, split, and settled internally.
* No external integrations are required to use the core product.

### 2. Seamless Splitwise Integration

For users who already use Splitwise:

* One-click connection to import friends and groups.
* Expenses created in SmartSplit can be pushed to Splitwise.
* SmartSplit acts as a smarter input layer, not a replacement requirement.

Splitwise is optional. SmartSplit never depends on it.

---

## Expense Creation Modes

### Receipt-Based (Primary Experience)

* Users upload or scan a receipt.
* The app extracts line items, totals, tax, and tip.
* Items are assigned to people instead of manually splitting totals.
* Shared items are split automatically.
* Tax and tip are allocated fairly.
* Users review and confirm before posting.

This is the flagship experience.

### Manual Entry (Fallback and Compatibility)

* Users can create expenses without receipts.
* Supports equal splits and custom amounts.
* Behaves similarly to traditional expense-splitting apps.

---

## AI-Assisted Features (User-in-Control)

AI is used to reduce effort, not to remove authority.

### Receipt Understanding

* Extracts line items from messy receipts.
* Assigns a confidence score to each extracted item.
* Highlights uncertain items for quick review.

### Normalization and Grouping

* Standardizes item names. Example: Coke vs Coca-Cola.
* Groups duplicate items automatically.
* Detects discounts and shared dishes.

### Behavioral Suggestions

* Suggests item assignments based on past behavior.
* Learns preferences per group and per user.
* Suggestions are never final. The user always confirms.

### Description Generation

* Automatically generates clear expense descriptions.
* Summarizes how the split was calculated in plain language.

---

## User Control and Trust Model

SmartSplit follows a strict locus-of-control principle:

* AI suggestions are visible and editable.
* No expense is posted automatically.
* All calculations are transparent.
* Users can override any decision at any time.

Accuracy and explainability are prioritized over automation.

---

## Notifications and Reminders

* Optional reminders when a transaction looks like a group expense.
* Notifications prompt action but do not force flows.
* Designed to prevent forgotten expenses, not interrupt users.

---

## Out of Scope (Initial Versions)

* Processing payments or charging users.
* Acting as a bank or wallet.
* Automatic settlement between users.
* Full personal budgeting or analytics tools.

---

## Product Phases (High-Level)

### Phase 1: Core Expense Sharing

* Authentication
* Friends and groups
* Manual expenses
* Internal balances

### Phase 2: Receipt Intelligence

* Receipt scanning
* Item extraction
* Item-based splitting
* Tax and tip handling

### Phase 3: Smart Assistance

* Normalization
* Assignment suggestions
* Auto-generated descriptions

### Phase 4: Integrations

* Splitwise sync
* Financial transaction detection
* Additional regional integrations

---

## Positioning Summary

SmartSplit is not "another Splitwise clone."

It is:

* A smarter way to *create* group expenses.
* A receipt-first system designed for unequal splits.
* A standalone product that integrates where users already are.
* An AI-assisted tool that respects user intent and control.

If Splitwise is a ledger, SmartSplit is the intelligence layer that feeds it correctly.
