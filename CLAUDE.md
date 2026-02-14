# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Repository Is

This is a **documentation and planning repository** for SmartSplit — there is no application source code here. It contains product requirements, technical design documents, and planning notes that define the SmartSplit product before implementation begins.

## Key Documents

- `docs.md` — Product Requirements Document (PRD): problem statement, product vision, user personas, core capabilities, product phases, and positioning
- `techdocs.md` — Technical Design Document: full technology stack, system architecture, API endpoints, data models, receipt processing pipeline, split calculation engine, security design, infrastructure, and environment configuration
- `.agents/planning/` — Planning artifacts from ideation sessions

## Product Overview

SmartSplit is a receipt-first expense-sharing app that uses AI (OCR + LLM) to extract line items from receipts and assign them to group members for accurate, unequal splits. It works standalone and optionally syncs to Splitwise. Core principle: AI assists but the user always confirms — no expense is posted automatically.

## Planned Technology Stack

- **Backend**: FastAPI + PostgreSQL + Redis + Celery (async receipt processing) + S3
- **Mobile**: React Native CLI (not Expo) + Zustand + TanStack Query + React Hook Form + Zod
- **AI/ML**: Google Cloud Vision / AWS Textract (OCR) + OpenAI / Claude (LLM normalization and suggestions)
- **Integrations**: Splitwise (primary), Plaid (financial data), Tricount, Settle Up, TrueLayer (EU)

## Architecture Highlights

- Services are organized as: User, Group, Receipt, Split Engine, AI, Splitwise Sync, Notification
- Receipt processing is async: upload → Celery queue → OCR → LLM normalization → stored result → push notification
- Split calculation uses **largest remainder rounding** to ensure shares sum exactly to receipt total
- Tax/tip allocation supports three strategies: proportional, equal, custom
- OAuth tokens for integrations are encrypted at rest with Fernet (PBKDF2-derived keys)
- PostgreSQL row-level security for tenant isolation

## Implementation Phases

1. **Foundation**: Auth, groups, friends, manual expenses with equal splits
2. **Receipt Processing**: Image upload, OCR, item extraction, assignment UI
3. **Smart Splits**: Split engine, tax/tip allocation, LLM normalization
4. **AI Features**: Assignment suggestions, description generation, confidence scoring
5. **Integrations**: Splitwise OAuth, Plaid bank connections, group/friend sync
