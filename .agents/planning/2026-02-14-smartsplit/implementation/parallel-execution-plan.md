# SmartSplit Parallel Execution Plan

## Overview

This document identifies which steps from the main implementation plan can be parallelized and provides work stream organization for teams with multiple developers.

## Team Organization

**Recommended team structure for maximum parallelization:**

- **Backend Developer(s)** - Focus on API, services, database
- **Frontend Developer(s)** - Focus on UI, components, user flows
- **Full-Stack Developer** - Can float between streams or handle integration points

## Parallelization Strategy

### Key Principles

1. **Backend-Frontend Split**: Many steps have independent backend and frontend work that can be done simultaneously
2. **Feature Independence**: Some features can be built in parallel after core foundation is ready
3. **Contract-First**: Agree on API contracts (request/response schemas) upfront so backend and frontend can work independently
4. **Mock Data**: Frontend uses MSW to mock API responses while backend is being built
5. **Integration Points**: Plan specific sync points where streams come together for integration testing

## Critical Path

**These steps MUST be done sequentially (cannot be parallelized):**

```
Step 1 (Foundation)
  ↓
Step 2 (Database Schema)
  ↓
[Parallel work begins]
  ↓
Integration & Testing
```

Steps 1 and 2 are prerequisites for all other work. Once complete, significant parallelization is possible.

## Work Stream Breakdown

### Phase 1: Foundation (Weeks 1-2)

**Sequential - Full team collaboration**

| Step | Description | Owner | Duration |
|------|-------------|-------|----------|
| 1 | Project Foundation | Full Stack | 2-3 days |
| 2 | Database Schema & Migrations | Backend | 2-3 days |

**Deliverable**: Development environment ready, database schema deployed

---

### Phase 2: Core Auth & Infrastructure (Weeks 2-3)

**Parallelizable after Step 2**

#### Work Stream A: Backend Auth
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 3 | Backend Auth Service - Google OAuth | 2-3 days | Step 2 |
| 5 | User Service & Profile Management | 1-2 days | Step 3 |

**Owner**: Backend Developer

#### Work Stream B: Frontend Auth & Dashboard
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 4 | Frontend Auth Flow - Login & Session | 2-3 days | Step 3 (API contract) |
| 6 | Frontend Dashboard Shell & Navigation | 1-2 days | Step 4 |

**Owner**: Frontend Developer

**API Contract Required**: Agree on auth endpoints (`/auth/google`, `/auth/refresh`, `/auth/me`) request/response format before starting.

**Integration Point**: End of Week 3 - Full auth flow E2E test

---

### Phase 3: Manual Expense Flow (Weeks 3-4)

**Highly parallelizable**

#### Work Stream A: Backend Expense API
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 7 | Manual Expense Creation - Backend API | 2-3 days | Step 5 |
| 9 | Expense Participants & Simple Equal Split | 1-2 days | Step 7 |

**Owner**: Backend Developer

#### Work Stream B: Frontend Expense Forms
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 8 | Manual Expense Creation - Frontend Form | 2-3 days | Step 7 (API contract) |
| 10 | Display Expenses on Dashboard | 1-2 days | Step 9 (API contract) |

**Owner**: Frontend Developer

**API Contract Required**:
- `POST /expenses` (create expense)
- `GET /expenses` (list expenses)
- `GET /expenses/{id}` (expense details)

**Integration Point**: End of Week 4 - Complete manual expense flow E2E test

---

### Phase 4: Receipt Scanning (Weeks 5-7)

**Partially parallelizable**

#### Work Stream A: Backend OCR & Items
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 11 | OCR Service - Azure Receipt Scanning | 3-4 days | Step 2 |
| 13 | Expense Items & Line Item Storage | 2 days | Step 11 |

**Owner**: Backend Developer

#### Work Stream B: Frontend Receipt Upload & UI
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 12 | Receipt Upload & OCR Integration - Frontend | 2-3 days | Step 11 (API contract) |
| 14 | Item Assignment UI - Tap-to-Assign | 3-4 days | Step 13 (API contract) |

**Owner**: Frontend Developer

#### Sequential (Both streams required)
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 15 | Tax & Tip Equal Split Calculation | 1-2 days | Steps 13, 14 |
| 16 | Confirmation Screen - Read-Only Review | 2-3 days | Step 15 |
| 17 | Complete Receipt-to-Expense Flow Integration | 2-3 days | Step 16 |

**Owner**: Full Stack or pair programming

**API Contract Required**:
- `POST /receipts/scan` (OCR)
- `POST /expenses` with items array
- Item assignment data structure

**Integration Point**: End of Week 7 - Complete receipt-to-expense flow E2E test

---

### Phase 5: Balance Tracking (Week 8)

**Partially parallelizable**

#### Work Stream A: Backend Balance Logic
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 18 | Balance Calculation - Debt Tracking | 2 days | Step 9 |
| 19 | Debt Simplification Algorithm | 2-3 days | Step 18 |

**Owner**: Backend Developer (algorithm-heavy, good for pair programming)

#### Work Stream B: Frontend Balances Display
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 20 | Balances Display on Dashboard | 2 days | Step 19 (API contract) |

**Owner**: Frontend Developer

**API Contract Required**: `GET /balances`

**Integration Point**: End of Week 8 - Balances display with real data

---

### Phase 6: Features & Polish (Weeks 9-10)

**Highly parallelizable**

#### Work Stream A: Backend Features
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 23 (backend) | Expense Edit & Deletion API | 2 days | Step 7 |

**Owner**: Backend Developer

#### Work Stream B: Frontend Features
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 21 | Expense Detail View - Read-Only | 2 days | Step 10 |
| 22 | User Search & Adding Participants | 2 days | Step 5 |
| 23 (frontend) | Expense Edit & Deletion UI | 2 days | Step 23 backend |

**Owner**: Frontend Developer

#### Full Team
| Step | Description | Duration | Depends On |
|------|-------------|----------|------------|
| 24 | Error Handling & Validation Polish | 3-4 days | All features complete |
| 25 | End-to-End Testing & Polish | 3-5 days | Step 24 |

**Owner**: Full team

**Integration Point**: End of Week 10 - Feature-complete MVP

---

## Gantt Chart View

```
Week 1-2:  [Step 1: Foundation]
           [Step 2: DB Schema]

Week 2-3:  [Step 3: Backend Auth --------]
           [Step 4: Frontend Auth --------]
           [Step 5: User Service --]
           [Step 6: Dashboard -----]

Week 3-4:  [Step 7: Expense API --------]
           [Step 8: Expense Form -------]
           [Step 9: Participants --]
           [Step 10: Display Expenses --]

Week 5-6:  [Step 11: OCR Service --------]
           [Step 12: Receipt Upload ------]
           [Step 13: Items Storage --]
           [Step 14: Assignment UI ------]

Week 6-7:  [Step 15: Tax/Tip Calc ---]
           [Step 16: Confirmation -----]
           [Step 17: Flow Integration --]

Week 8:    [Step 18: Balance Calc ---]
           [Step 19: Debt Simplify ----]
           [Step 20: Balances Display --]

Week 9-10: [Step 21: Detail View --]
           [Step 22: User Search --]
           [Step 23: Edit/Delete -----]
           [Step 24: Error Handling -----]
           [Step 25: E2E Testing --------]
```

## 2-Developer Team Workload Distribution

### Developer A (Backend Focus)
- Steps: 2, 3, 5, 7, 9, 11, 13, 18, 19, 23 (backend)
- Total: ~20-25 days of work
- Can assist with: 15, 17, 24, 25

### Developer B (Frontend Focus)
- Steps: 4, 6, 8, 10, 12, 14, 20, 21, 22, 23 (frontend)
- Total: ~20-25 days of work
- Can assist with: 16, 17, 24, 25

### Shared/Integration Steps
- Steps: 1, 15, 16, 17, 24, 25
- Pair programming recommended

**Estimated timeline with 2 developers**: 8-10 weeks (vs 16-20 weeks solo)

## 3+ Developer Team Organization

### Option A: Backend/Frontend Split with Specialist

**Team:**
- 1 Backend Developer
- 1 Frontend Developer
- 1 Full-Stack/QA Developer

**Work Distribution:**
- Backend Dev: All backend steps (2, 3, 5, 7, 9, 11, 13, 18, 19, 23 backend)
- Frontend Dev: All frontend steps (4, 6, 8, 10, 12, 14, 20, 21, 22, 23 frontend)
- Full-Stack: Foundation (1), Integration steps (15, 16, 17), Testing (24, 25), helps unblock others

**Estimated timeline**: 6-8 weeks

### Option B: Feature-Based Teams

**Team:**
- Team A (2 devs): Auth + Manual Expense Flow (Steps 3-10)
- Team B (2 devs): Receipt Scanning + Items (Steps 11-17)
- Integration Lead: Balances + Polish (Steps 18-25)

**Estimated timeline**: 7-9 weeks

## API Contracts for Parallel Development

### Critical Contracts (Define Before Parallelization)

#### Auth Endpoints
```typescript
POST /api/v1/auth/google
  Request: { id_token: string }
  Response: { access_token: string, refresh_token: string, user: User }

GET /api/v1/auth/me
  Response: { id: UUID, email: string, display_name: string, avatar_url: string }
```

#### Expense Endpoints
```typescript
POST /api/v1/expenses
  Request: {
    title: string,
    total_amount: number,
    expense_date: string,
    participant_ids: UUID[],
    items?: ExpenseItem[],
    tax_amount?: number,
    tip_amount?: number
  }
  Response: { expense: Expense, participants: ExpenseParticipant[] }

GET /api/v1/expenses
  Response: { expenses: Expense[], total: number }

GET /api/v1/expenses/{id}
  Response: { expense: Expense, items: ExpenseItem[], participants: ExpenseParticipant[] }
```

#### OCR Endpoints
```typescript
POST /api/v1/receipts/scan
  Request: multipart/form-data (image file)
  Response: {
    ocr_result_id: UUID,
    merchant_name?: string,
    date?: string,
    items: OCRItem[],
    tax?: number,
    tip?: number,
    total?: number,
    confidence: number
  }
```

#### Balance Endpoints
```typescript
GET /api/v1/balances
  Response: {
    balances: Array<{
      debtor: User,
      creditor: User,
      amount: number
    }>
  }
```

## Communication & Sync Points

### Daily Standups (15 min)
- What did I complete yesterday?
- What am I working on today?
- Any blockers or dependencies?

### Weekly Integration Sessions (2-3 hours)
- Merge work from parallel streams
- Run integration tests
- Resolve conflicts
- Plan next week's work

### Critical Sync Points

1. **End of Week 2**: Database schema finalized, API contracts agreed
2. **End of Week 3**: Auth flow working E2E
3. **End of Week 4**: Manual expense creation working E2E
4. **End of Week 7**: Receipt scanning flow working E2E
5. **End of Week 8**: Balances working E2E
6. **End of Week 10**: MVP feature-complete

## Tips for Successful Parallelization

### 1. Contract-First Development
- Define API contracts in OpenAPI/Swagger format before starting
- Both teams review and approve contracts
- Backend generates contracts via FastAPI automatic docs
- Frontend uses contracts to create TypeScript types

### 2. Mock-Driven Frontend Development
- Use MSW (Mock Service Worker) to mock all API endpoints
- Frontend can develop and test completely independently
- Switch to real API only during integration points

### 3. Shared Type Definitions
- Use a shared types package or file
- Backend defines Pydantic models
- Frontend generates TypeScript types from OpenAPI spec (using openapi-typescript)
- Ensures type safety across the stack

### 4. Feature Flags
- Use feature flags for incomplete features
- Deploy backend and frontend independently
- Enable features only when both sides are ready

### 5. Incremental Integration
- Don't wait until the end to integrate
- Integrate each feature as soon as both sides are ready
- Run E2E tests continuously

### 6. Database Migrations Coordination
- Backend developer owns all migrations
- Migrations reviewed by full team before running
- Never break backwards compatibility during active development

## Risk Mitigation

### Risk: API Contract Changes Mid-Development
**Mitigation**:
- Version API endpoints (`/api/v1`, `/api/v2`)
- Use feature flags to support old and new contracts temporarily
- Schedule contract change reviews in standups

### Risk: Integration Failures
**Mitigation**:
- Weekly integration sessions
- Automated integration tests in CI
- Clear ownership of integration debugging

### Risk: Uneven Workload Distribution
**Mitigation**:
- Track actual time spent on each step
- Adjust future estimates based on reality
- Developers help each other when one stream is blocked

### Risk: Database Schema Changes Break Work
**Mitigation**:
- Database schema changes require team approval
- Run migrations in development environment first
- Use Alembic rollback if needed

## Summary

With proper parallelization, the **16-20 week solo timeline** can be reduced to:
- **2 developers**: 8-10 weeks (~50% time savings)
- **3 developers**: 6-8 weeks (~60% time savings)
- **4+ developers**: 6-7 weeks (diminishing returns due to coordination overhead)

The key to successful parallelization is:
1. ✅ Clear API contracts defined upfront
2. ✅ Independent work streams (backend/frontend)
3. ✅ Regular integration and communication
4. ✅ Mock-driven development
5. ✅ Incremental integration, not big-bang
