# SmartSplit Technical Design Document

## Technology Stack

### Backend

-   **Framework**: FastAPI (async, modern, excellent OpenAPI support)
-   **Database**: PostgreSQL (ACID compliance critical for financial calculations)
-   **Cache**: Redis (session management, rate limiting, caching)
-   **Task Queue**: Celery + Redis (async receipt processing)
-   **File Storage**: S3-compatible (receipt images)

### AI/ML Services

-   **OCR**: Google Cloud Vision API or AWS Textract
-   **LLM**: OpenAI GPT-4 or Claude (normalization, suggestions, descriptions)
-   **Fallback**: Local Tesseract for basic OCR

### Mobile

-   **Framework**: React Native CLI (not Expo, for full native module access)
-   **Navigation**: React Navigation v6 (native stack)
-   **State Management**: Zustand (lightweight, hooks-based)
-   **Data Fetching**: TanStack Query (caching, sync, optimistic updates)
-   **Forms**: React Hook Form + Zod validation
-   **Design**: iOS-inspired custom design system

---

## System Architecture

```mermaid
flowchart TB
    subgraph clients [Client Layer]
        mobile[React Native App]
        web[Web App Future]
    end

    subgraph gateway [API Gateway]
        api[FastAPI Server]
        auth[Auth Middleware]
    end

    subgraph services [Core Services]
        userSvc[User Service]
        groupSvc[Group Service]
        receiptSvc[Receipt Service]
        splitSvc[Split Engine]
        aiSvc[AI Service]
        syncSvc[Splitwise Sync]
        notifSvc[Notification Service]
    end

    subgraph data [Data Layer]
        pg[(PostgreSQL)]
        redis[(Redis)]
        s3[(S3 Storage)]
    end

    subgraph external [External APIs]
        ocr[OCR API]
        llm[LLM API]
        splitwise[Splitwise API]
        push[Push Notifications]
    end

    mobile --> api
    api --> auth
    auth --> userSvc
    auth --> groupSvc
    auth --> receiptSvc
    auth --> splitSvc

    receiptSvc --> aiSvc
    aiSvc --> ocr
    aiSvc --> llm
    syncSvc --> splitwise
    notifSvc --> push

    userSvc --> pg
    groupSvc --> pg
    receiptSvc --> pg
    receiptSvc --> s3
    splitSvc --> pg
    auth --> redis
```

---

## Mobile UI Architecture

### Design Principles (iOS-Inspired)

-   **Clarity**: Content is the focus. Typography hierarchy guides the eye.
-   **Deference**: Fluid motion, subtle depth through shadows, not heavy chrome.
-   **Depth**: Layered interfaces with sheets, modals, and context menus.
-   **Touch targets**: Minimum 44pt, generous padding.
-   **Typography**: SF Pro Display/Text inspired system fonts, clear hierarchy.
-   **Colors**: Neutral base (whites, grays), accent color for actions, semantic colors for money (green positive, red negative).

### Color Palette

```
Background:       #FFFFFF (light) / #000000 (dark)
Surface:          #F2F2F7 (light) / #1C1C1E (dark)
Primary Text:     #000000 (light) / #FFFFFF (dark)
Secondary Text:   #8E8E93
Accent:           #007AFF (iOS blue)
Success:          #34C759 (money received)
Destructive:      #FF3B30 (money owed)
Warning:          #FF9500
```

### Navigation Structure

```mermaid
flowchart TB
    subgraph tabs [Tab Bar]
        home[Home/Activity]
        groups[Groups]
        scan[Scan Receipt]
        friends[Friends]
        profile[Profile]
    end

    subgraph homeStack [Home Stack]
        activity[Activity Feed]
        expenseDetail[Expense Detail]
    end

    subgraph groupStack [Groups Stack]
        groupList[Group List]
        groupDetail[Group Detail]
        addExpense[Add Expense]
        receiptFlow[Receipt Flow]
    end

    subgraph scanStack [Scan Stack]
        camera[Camera]
        selectGroup[Select Group]
        reviewItems[Review Items]
        assignItems[Assign Items]
        confirmSplit[Confirm Split]
    end

    home --> homeStack
    groups --> groupStack
    scan --> scanStack
```

### Key Screens

#### 1. Home / Activity Feed

-   Recent expenses across all groups
-   Balance summary card at top
-   Pull-to-refresh
-   Expense cards show: merchant, amount, your share, date

#### 2. Group Detail

-   Group balance summary (who owes whom)
-   Expense list for this group
-   Member avatars
-   "Add Expense" FAB or header button

#### 3. Receipt Scan Flow (Primary Flow)

```mermaid
flowchart LR
    A[Camera] --> B[Processing]
    B --> C[Review Items]
    C --> D[Assign Items]
    D --> E[Review Split]
    E --> F[Confirm]
```

**Screen 3a: Camera**

-   Full-screen camera with overlay guide
-   "Take Photo" button, gallery picker
-   Flash toggle

**Screen 3b: Processing**

-   Upload progress indicator
-   Skeleton UI for items while parsing

**Screen 3c: Review Items**

-   Parsed items in editable list
-   Low confidence items highlighted (amber border)
-   Swipe to delete incorrect items
-   Tap to edit name/price
-   Shows subtotal, tax, tip, total at bottom

**Screen 3d: Assign Items**

-   Each item row with member avatars below
-   Tap avatar to toggle assignment
-   Long-press for custom split (percentage or amount)
-   "Shared" toggle marks item as split among all
-   Visual: assigned avatars are filled, unassigned are outlined

**Screen 3e: Review Split**

-   Final breakdown per person
-   Shows: items subtotal, +tax share, +tip share = total
-   Edit tax/tip allocation strategy
-   "Post to Splitwise" toggle if connected

**Screen 3f: Confirmation**

-   Success animation
-   Summary of who owes what
-   "Done" returns to group

#### 4. Manual Expense (Quick Add)

-   Amount input (large, centered)
-   Description field
-   Split type: Equal / Exact amounts / Percentages
-   Member selection with amount per person
-   Date picker, category picker

#### 5. Profile / Settings

-   Avatar, name, email
-   Default currency
-   Splitwise connection status
-   Notification preferences
-   Data export
-   Sign out

### Component Library

```
src/
├── components/
│   ├── ui/                    # Primitives
│   │   ├── Button.tsx
│   │   ├── Card.tsx
│   │   ├── Input.tsx
│   │   ├── Avatar.tsx
│   │   ├── Badge.tsx
│   │   ├── BottomSheet.tsx
│   │   ├── Skeleton.tsx
│   │   └── Typography.tsx
│   ├── expense/
│   │   ├── ExpenseCard.tsx
│   │   ├── ExpenseList.tsx
│   │   └── SplitSummary.tsx
│   ├── receipt/
│   │   ├── ReceiptItemRow.tsx
│   │   ├── ItemAssigner.tsx
│   │   ├── ConfidenceBadge.tsx
│   │   └── TaxTipEditor.tsx
│   ├── group/
│   │   ├── GroupCard.tsx
│   │   ├── BalanceCard.tsx
│   │   └── MemberList.tsx
│   └── common/
│       ├── EmptyState.tsx
│       ├── ErrorBoundary.tsx
│       └── LoadingScreen.tsx
├── screens/
├── navigation/
├── hooks/
├── services/
├── stores/
└── utils/
```

### State Management (Zustand)

```typescript
// stores/expense.ts
interface ExpenseStore {
    // Current receipt flow state
    currentReceipt: ParsedReceipt | null;
    assignments: Map<string, string[]>; // itemId -> userIds
    taxStrategy: "proportional" | "equal" | "custom";
    tipStrategy: "proportional" | "equal" | "custom";

    // Actions
    setReceipt: (receipt: ParsedReceipt) => void;
    assignItem: (itemId: string, userIds: string[]) => void;
    updateItem: (itemId: string, updates: Partial<ReceiptItem>) => void;
    calculateSplits: () => UserSplit[];
    reset: () => void;
}
```

### Data Fetching (TanStack Query)

```typescript
// hooks/useGroupExpenses.ts
export function useGroupExpenses(groupId: string) {
    return useInfiniteQuery({
        queryKey: ["expenses", groupId],
        queryFn: ({ pageParam }) => api.getExpenses(groupId, pageParam),
        getNextPageParam: (lastPage) => lastPage.nextCursor,
    });
}

// Optimistic updates for posting expenses
export function useCreateExpense() {
    const queryClient = useQueryClient();
    return useMutation({
        mutationFn: api.createExpense,
        onMutate: async (newExpense) => {
            // Optimistically add to list
        },
        onSettled: () => {
            queryClient.invalidateQueries(["expenses"]);
        },
    });
}
```

### Offline Support

-   **Optimistic UI**: Show pending expenses immediately
-   **Queue**: Failed requests queued for retry
-   **Sync indicator**: Subtle banner when offline
-   **Receipt images**: Cached locally until upload confirmed

### Animations and Haptics

-   **Receipt scan success**: Confetti or checkmark animation
-   **Item assignment**: Spring animation on avatar tap
-   **Pull to refresh**: Native iOS feel
-   **Haptic feedback**: Light impact on selections, success on completion

### Accessibility

-   VoiceOver/TalkBack labels on all interactive elements
-   Dynamic type support (scalable fonts)
-   Minimum contrast ratios (WCAG AA)
-   Reduce motion support

---

## Core API Endpoints

### Authentication

| Method | Endpoint                 | Description          |
| ------ | ------------------------ | -------------------- |
| POST   | `/auth/register`         | Email registration   |
| POST   | `/auth/login`            | Email/password login |
| POST   | `/auth/oauth/{provider}` | Google/Apple OAuth   |
| POST   | `/auth/refresh`          | Refresh access token |
| DELETE | `/auth/logout`           | Invalidate session   |

### Users

| Method | Endpoint             | Description              |
| ------ | -------------------- | ------------------------ |
| GET    | `/users/me`          | Get current user profile |
| PATCH  | `/users/me`          | Update profile           |
| GET    | `/users/me/balances` | Get all balances summary |

### Friends

| Method | Endpoint                   | Description              |
| ------ | -------------------------- | ------------------------ |
| GET    | `/friends`                 | List friends             |
| POST   | `/friends`                 | Add friend (email/phone) |
| DELETE | `/friends/{id}`            | Remove friend            |
| POST   | `/friends/import/contacts` | Import from contacts     |

### Groups

| Method | Endpoint                | Description        |
| ------ | ----------------------- | ------------------ |
| GET    | `/groups`               | List groups        |
| POST   | `/groups`               | Create group       |
| GET    | `/groups/{id}`          | Get group details  |
| PATCH  | `/groups/{id}`          | Update group       |
| POST   | `/groups/{id}/members`  | Add members        |
| GET    | `/groups/{id}/balances` | Get group balances |

### Expenses

| Method | Endpoint         | Description               |
| ------ | ---------------- | ------------------------- |
| GET    | `/expenses`      | List expenses (paginated) |
| POST   | `/expenses`      | Create manual expense     |
| GET    | `/expenses/{id}` | Get expense details       |
| PATCH  | `/expenses/{id}` | Update expense            |
| DELETE | `/expenses/{id}` | Delete expense            |

### Receipts

| Method | Endpoint                  | Description                 |
| ------ | ------------------------- | --------------------------- |
| POST   | `/receipts/upload`        | Upload receipt image        |
| GET    | `/receipts/{id}/parse`    | Get parsed receipt data     |
| PATCH  | `/receipts/{id}/items`    | Update parsed items         |
| POST   | `/receipts/{id}/assign`   | Assign items to users       |
| POST   | `/receipts/{id}/finalize` | Create expense from receipt |

### Splitwise Integration

| Method | Endpoint                           | Description         |
| ------ | ---------------------------------- | ------------------- |
| GET    | `/integrations/splitwise/auth`     | Get OAuth URL       |
| POST   | `/integrations/splitwise/callback` | OAuth callback      |
| POST   | `/integrations/splitwise/sync`     | Sync groups/friends |
| POST   | `/expenses/{id}/post-splitwise`    | Post to Splitwise   |

---

## Data Models (Core Entities)

```mermaid
erDiagram
    User ||--o{ GroupMember : belongs_to
    User ||--o{ Friendship : has
    User ||--o{ ExpenseShare : owes
    User ||--o{ SplitwiseLink : has

    Group ||--o{ GroupMember : contains
    Group ||--o{ Expense : has

    Expense ||--o{ ExpenseShare : splits_into
    Expense ||--o| Receipt : has

    Receipt ||--o{ ReceiptItem : contains
    ReceiptItem ||--o{ ItemAssignment : assigned_to

    User {
        uuid id PK
        string email UK
        string name
        string avatar_url
        string currency
        jsonb preferences
        timestamp created_at
    }

    Group {
        uuid id PK
        string name
        string currency
        uuid created_by FK
        string splitwise_id
        timestamp created_at
    }

    Expense {
        uuid id PK
        uuid group_id FK
        uuid paid_by FK
        decimal total_amount
        string currency
        string description
        string category
        date expense_date
        string splitwise_id
        enum status
        timestamp created_at
    }

    Receipt {
        uuid id PK
        uuid expense_id FK
        string image_url
        string merchant_name
        decimal subtotal
        decimal tax
        decimal tip
        decimal discount
        decimal total
        jsonb raw_ocr_data
        float confidence_score
        timestamp created_at
    }

    ReceiptItem {
        uuid id PK
        uuid receipt_id FK
        string raw_name
        string normalized_name
        decimal price
        int quantity
        float confidence
        bool is_shared
        bool is_discount
    }

    ItemAssignment {
        uuid id PK
        uuid item_id FK
        uuid user_id FK
        decimal share_amount
        decimal share_percentage
    }

    ExpenseShare {
        uuid id PK
        uuid expense_id FK
        uuid user_id FK
        decimal amount
        bool is_settled
    }
```

---

## Receipt Processing Pipeline

```mermaid
sequenceDiagram
    participant App
    participant API
    participant Queue
    participant OCR
    participant LLM
    participant DB

    App->>API: POST /receipts/upload
    API->>DB: Create Receipt record
    API->>Queue: Enqueue parse job
    API-->>App: 202 Accepted + receipt_id

    Queue->>OCR: Send image
    OCR-->>Queue: Raw text + bounding boxes

    Queue->>LLM: Normalize items
    LLM-->>Queue: Structured items

    Queue->>DB: Save parsed data
    Queue->>App: Push notification ready

    App->>API: GET /receipts/{id}/parse
    API-->>App: Parsed items + confidence
```

### OCR Response Schema

```python
class OCRResult:
    merchant_name: str | None
    merchant_address: str | None
    date: date | None
    items: list[RawItem]
    subtotal: Decimal | None
    tax: Decimal | None
    tip: Decimal | None
    total: Decimal
    confidence: float  # 0.0 - 1.0
```

### LLM Normalization Prompt Strategy

1. Input: Raw OCR items with prices
2. Tasks: Normalize names, detect duplicates, identify shared items, flag discounts
3. Output: Structured JSON with normalized items and metadata

---

## Split Calculation Engine

### Core Algorithm

```python
def calculate_splits(
    receipt: Receipt,
    assignments: list[ItemAssignment],
    tax_strategy: TaxStrategy = TaxStrategy.PROPORTIONAL,
    tip_strategy: TipStrategy = TipStrategy.PROPORTIONAL,
) -> list[ExpenseShare]:
    """
    1. Calculate each user's item subtotal
    2. Allocate tax based on strategy
    3. Allocate tip based on strategy
    4. Apply discounts proportionally
    5. Round using largest remainder method
    6. Verify sum == receipt.total
    """
```

### Largest Remainder Rounding

Ensures shares sum exactly to total:

1. Floor all shares to nearest cent
2. Calculate remainder (total - sum of floored)
3. Distribute remainder cents to shares with largest fractional parts

### Tax/Tip Strategies

-   **Proportional**: Based on pre-tax item total per person
-   **Equal**: Split evenly across all participants
-   **Custom**: User-specified amounts

---

## AI Service Design

### Service Interface

```python
class AIService:
    async def parse_receipt(self, image_url: str) -> ParsedReceipt
    async def normalize_items(self, items: list[RawItem]) -> list[NormalizedItem]
    async def suggest_assignments(
        self, items: list[Item], group: Group, history: list[Expense]
    ) -> list[AssignmentSuggestion]
    async def generate_description(self, expense: Expense) -> str
```

### Confidence Scoring

-   OCR confidence from vision API
-   LLM confidence from structured output probability
-   Combined score: `min(ocr_confidence, llm_confidence)`
-   UI threshold: Items below 0.7 highlighted for review

---

## Splitwise Integration

### OAuth Flow

1. User initiates connect
2. Redirect to Splitwise OAuth
3. Receive access/refresh tokens
4. Store encrypted in `SplitwiseLink` table

### Sync Strategy

-   On connect: Full sync of groups and friends
-   On expense post: Map internal user IDs to Splitwise user IDs
-   Handle unmapped users: Create as "unregistered" in Splitwise

### Expense Posting

```python
async def post_to_splitwise(expense: Expense) -> str:
    """
    Maps internal expense to Splitwise format.
    Returns Splitwise expense ID.
    Stores mapping for future reference.
    """
```

---

## Infrastructure

### Deployment Architecture

```mermaid
flowchart TB
    subgraph cloud [Cloud Infrastructure]
        lb[Load Balancer]
        subgraph compute [Compute]
            api1[API Server 1]
            api2[API Server 2]
            worker1[Celery Worker 1]
            worker2[Celery Worker 2]
        end
        subgraph data [Data Stores]
            pg[(PostgreSQL RDS)]
            redis[(Redis Elasticache)]
            s3[(S3 Bucket)]
        end
    end

    users[Mobile Apps] --> lb
    lb --> api1
    lb --> api2
    api1 --> pg
    api2 --> pg
    api1 --> redis
    worker1 --> redis
    worker1 --> pg
    worker1 --> s3
```

### Environment Configuration

-   **Development**: Docker Compose (all services local)
-   **Staging**: Single instance, shared DB
-   **Production**: Multi-AZ, managed services

---

## Security Considerations

### Authentication

-   JWT access tokens (15 min expiry)
-   Refresh tokens (7 day expiry, stored in Redis)
-   OAuth tokens encrypted at rest (Fernet)

### Data Protection

-   Receipt images: S3 server-side encryption
-   PII: Column-level encryption for sensitive fields
-   Audit log: All expense modifications logged

### API Security

-   Rate limiting per user (Redis)
-   Input validation (Pydantic)
-   CORS restricted to mobile app origins

---

## Project Structure

```
smartsplit/
├── app/
│   ├── api/
│   │   ├── routes/
│   │   │   ├── auth.py
│   │   │   ├── users.py
│   │   │   ├── groups.py
│   │   │   ├── expenses.py
│   │   │   ├── receipts.py
│   │   │   └── integrations.py
│   │   └── dependencies.py
│   ├── core/
│   │   ├── config.py
│   │   ├── security.py
│   │   └── exceptions.py
│   ├── models/
│   │   ├── user.py
│   │   ├── group.py
│   │   ├── expense.py
│   │   └── receipt.py
│   ├── schemas/
│   │   ├── user.py
│   │   ├── expense.py
│   │   └── receipt.py
│   ├── services/
│   │   ├── ai_service.py
│   │   ├── split_engine.py
│   │   ├── receipt_parser.py
│   │   └── splitwise_client.py
│   ├── tasks/
│   │   └── receipt_processing.py
│   └── main.py
├── tests/
├── migrations/
├── docker-compose.yml
├── Dockerfile
├── requirements.txt
└── README.md
```

---

## Implementation Phases

### Phase 1: Foundation

-   User authentication (email + OAuth)
-   Basic groups and friends
-   Manual expense creation with equal splits

### Phase 2: Receipt Processing

-   Image upload and storage
-   OCR integration
-   Basic item extraction
-   Item assignment UI support

### Phase 3: Smart Splits

-   Split calculation engine
-   Tax/tip allocation
-   Largest remainder rounding
-   LLM normalization

### Phase 4: AI Features

-   Assignment suggestions
-   Description generation
-   Confidence scoring

### Phase 5: Splitwise Integration

-   OAuth connection
-   Group/friend sync
-   Expense posting

---

## App Integration Categories & Connection Order

SmartSplit integrates with two categories of third-party applications:

### Category 1: Expense Splitting Apps

Apps that manage shared expenses and group settlements.

| Priority | App       | Purpose                     | Auth Type       | Status    |
| -------- | --------- | --------------------------- | --------------- | --------- |
| 1        | Splitwise | Primary expense sync        | OAuth 2.0       | Primary   |
| 2        | Tricount  | European market alternative | OAuth 2.0       | Secondary |
| 3        | Settle Up | Android-focused alternative | API Key + OAuth | Secondary |
| 4        | Cospend   | Self-hosted/Nextcloud users | API Key         | Optional  |
| 5        | Spliddit  | Fair division algorithms    | REST API        | Optional  |

### Category 2: Financial Data Apps

Apps that provide transaction data from bank accounts and credit cards.

| Priority | App/Service | Purpose                    | Auth Type        | Status    |
| -------- | ----------- | -------------------------- | ---------------- | --------- |
| 1        | Plaid       | US/Canada bank connections | Link Token OAuth | Primary   |
| 2        | Yodlee      | Enterprise financial data  | OAuth 2.0 + JWT  | Secondary |
| 3        | MX          | Financial data aggregation | OAuth 2.0        | Secondary |
| 4        | Teller      | Direct bank API access     | Certificate Auth | Optional  |
| 5        | TrueLayer   | UK/EU Open Banking         | OAuth 2.0        | Regional  |
| 6        | Akoya       | US data access network     | OAuth 2.0        | Optional  |

### Recommended Connection Order

```mermaid
flowchart TB
    subgraph phase1 [Phase 1: Core Infrastructure]
        A[1. Internal Auth System]
        B[2. OCR API - Google Vision]
        C[3. LLM API - OpenAI/Claude]
    end

    subgraph phase2 [Phase 2: Primary Integrations]
        D[4. Splitwise OAuth]
        E[5. Plaid Link]
    end

    subgraph phase3 [Phase 3: Secondary Expense Apps]
        F[6. Tricount]
        G[7. Settle Up]
    end

    subgraph phase4 [Phase 4: Additional Financial]
        H[8. Yodlee]
        I[9. TrueLayer EU]
    end

    A --> B --> C --> D --> E
    E --> F --> G
    G --> H --> I
```

---

## API Keys & Authentication Requirements

### Category 1: Expense Splitting Apps

#### Splitwise (Primary)

```yaml
Provider: Splitwise
Auth Type: OAuth 2.0
Registration: https://secure.splitwise.com/apps
Required Credentials:
    - SPLITWISE_CLIENT_ID: Application client ID
    - SPLITWISE_CLIENT_SECRET: Application client secret
Scopes Required:
    - read_expenses
    - write_expenses
    - read_groups
    - read_friends
Rate Limits:
    - 100 requests/minute per user
    - 1000 requests/hour per app
Callback URL Format: https://api.smartsplit.app/integrations/splitwise/callback
```

#### Tricount

```yaml
Provider: Tricount
Auth Type: OAuth 2.0
Registration: https://developers.tricount.com
Required Credentials:
    - TRICOUNT_CLIENT_ID: OAuth client ID
    - TRICOUNT_CLIENT_SECRET: OAuth client secret
    - TRICOUNT_API_KEY: API key for server-to-server calls
Scopes Required:
    - tricount.read
    - tricount.write
Rate Limits:
    - 60 requests/minute
Callback URL Format: https://api.smartsplit.app/integrations/tricount/callback
```

#### Settle Up

```yaml
Provider: Settle Up
Auth Type: API Key + OAuth 2.0 hybrid
Registration: https://settleup.io/developers
Required Credentials:
    - SETTLEUP_API_KEY: Server API key
    - SETTLEUP_CLIENT_ID: OAuth client ID
    - SETTLEUP_CLIENT_SECRET: OAuth client secret
Rate Limits:
    - 30 requests/minute
Callback URL Format: https://api.smartsplit.app/integrations/settleup/callback
```

### Category 2: Financial Data Apps

#### Plaid (Primary)

```yaml
Provider: Plaid
Auth Type: Link Token + Access Token
Registration: https://dashboard.plaid.com
Required Credentials:
    - PLAID_CLIENT_ID: Client identifier
    - PLAID_SECRET: Environment-specific secret (sandbox/development/production)
    - PLAID_ENV: Environment (sandbox | development | production)
Products Required:
    - transactions: Transaction history
    - auth: Account verification (optional)
    - identity: Account holder info (optional)
Webhook URL: https://api.smartsplit.app/webhooks/plaid
Rate Limits:
    - Development: 100 items
    - Production: Unlimited (with approval)
Special Requirements:
    - Production access requires Plaid review
    - Must implement webhook handlers
    - 30-day transaction history refresh
```

#### Yodlee

```yaml
Provider: Yodlee (Envestnet)
Auth Type: OAuth 2.0 + JWT
Registration: https://developer.yodlee.com
Required Credentials:
    - YODLEE_CLIENT_ID: Application ID
    - YODLEE_CLIENT_SECRET: Application secret
    - YODLEE_COBRAND_NAME: Cobrand identifier
    - YODLEE_ADMIN_LOGIN: Admin login ID
    - YODLEE_ADMIN_PASSWORD: Admin password (for user creation)
Endpoints:
    - Sandbox: https://sandbox.api.yodlee.com/ysl
    - Production: https://api.yodlee.com/ysl
Rate Limits:
    - 5000 requests/hour
Special Requirements:
    - Enterprise agreement required
    - SOC 2 compliance documentation
```

#### MX

```yaml
Provider: MX Technologies
Auth Type: OAuth 2.0 + API Key
Registration: https://dashboard.mx.com
Required Credentials:
    - MX_CLIENT_ID: Client identifier
    - MX_API_KEY: API access key
    - MX_ENV: Environment (sandbox | production)
Endpoints:
    - Sandbox: https://int-api.mx.com
    - Production: https://api.mx.com
Rate Limits:
    - Varies by plan
```

#### TrueLayer (UK/EU)

```yaml
Provider: TrueLayer
Auth Type: OAuth 2.0 (Open Banking)
Registration: https://console.truelayer.com
Required Credentials:
    - TRUELAYER_CLIENT_ID: Client ID
    - TRUELAYER_CLIENT_SECRET: Client secret
    - TRUELAYER_KID: Signing key ID
    - TRUELAYER_PRIVATE_KEY: RSA private key for request signing
Scopes Required:
    - accounts
    - transactions
    - balance
Rate Limits:
    - 1000 requests/minute
Special Requirements:
    - UK/EU FCA/PSD2 compliance
    - eIDAS certificate for production
```

### AI/ML Service APIs

#### Google Cloud Vision (OCR)

```yaml
Provider: Google Cloud
Auth Type: Service Account
Registration: https://console.cloud.google.com
Required Credentials:
    - GOOGLE_APPLICATION_CREDENTIALS: Path to service account JSON
    - GCP_PROJECT_ID: Google Cloud project ID
APIs to Enable:
    - Cloud Vision API
    - Cloud Storage (for image uploads)
Pricing: $1.50 per 1000 images
Rate Limits:
    - 1800 requests/minute
```

#### AWS Textract (Alternative OCR)

```yaml
Provider: AWS
Auth Type: IAM Credentials
Registration: https://aws.amazon.com
Required Credentials:
    - AWS_ACCESS_KEY_ID: IAM access key
    - AWS_SECRET_ACCESS_KEY: IAM secret key
    - AWS_REGION: AWS region
Pricing: $1.50 per 1000 pages
```

#### OpenAI (LLM)

```yaml
Provider: OpenAI
Auth Type: API Key
Registration: https://platform.openai.com
Required Credentials:
    - OPENAI_API_KEY: API key
    - OPENAI_ORG_ID: Organization ID (optional)
Models Used:
    - gpt-4-turbo: Item normalization, suggestions
    - gpt-3.5-turbo: Description generation
Rate Limits:
    - Varies by tier (TPM/RPM)
```

#### Anthropic Claude (Alternative LLM)

```yaml
Provider: Anthropic
Auth Type: API Key
Registration: https://console.anthropic.com
Required Credentials:
    - ANTHROPIC_API_KEY: API key
Models Used:
    - claude-3-sonnet: Primary processing
    - claude-3-haiku: Fast operations
Rate Limits:
    - Varies by tier
```

---

## Environment Setup by Component

### Backend (FastAPI)

#### Development Setup

```bash
# 1. Clone repository
git clone https://github.com/your-org/smartsplit-backend.git
cd smartsplit-backend

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Unix
# or: venv\Scripts\activate  # Windows

# 3. Install dependencies
pip install -r requirements.txt
pip install -r requirements-dev.txt

# 4. Copy environment template
cp .env.example .env
# Edit .env with your credentials

# 5. Start dependencies
docker-compose up -d postgres redis

# 6. Run migrations
alembic upgrade head

# 7. Start development server
uvicorn app.main:app --reload --port 8000
```

#### Docker Development

```yaml
# docker-compose.yml
version: "3.8"

services:
    api:
        build: .
        ports:
            - "8000:8000"
        env_file:
            - .env
        volumes:
            - ./app:/app/app
        depends_on:
            - postgres
            - redis

    postgres:
        image: postgres:15-alpine
        environment:
            POSTGRES_USER: smartsplit
            POSTGRES_PASSWORD: localdev123
            POSTGRES_DB: smartsplit
        ports:
            - "5432:5432"
        volumes:
            - pgdata:/var/lib/postgresql/data

    redis:
        image: redis:7-alpine
        ports:
            - "6379:6379"
        volumes:
            - redisdata:/data

    celery-worker:
        build: .
        command: celery -A app.tasks worker --loglevel=info
        env_file:
            - .env
        depends_on:
            - redis
            - postgres

    celery-beat:
        build: .
        command: celery -A app.tasks beat --loglevel=info
        env_file:
            - .env
        depends_on:
            - redis

volumes:
    pgdata:
    redisdata:
```

### Mobile (React Native)

#### Development Setup

```bash
# 1. Clone repository
git clone https://github.com/your-org/smartsplit-mobile.git
cd smartsplit-mobile

# 2. Install dependencies
npm install
# or: yarn install

# 3. Install iOS pods
cd ios && pod install && cd ..

# 4. Copy environment template
cp .env.example .env
# Edit .env with your credentials

# 5. Start Metro bundler
npm start

# 6. Run on device/simulator
npm run ios
# or: npm run android
```

#### Mobile Environment Files

```bash
# .env (gitignored - local development)
API_BASE_URL=http://localhost:8000
PLAID_ENV=sandbox

# .env.staging
API_BASE_URL=https://staging-api.smartsplit.app
PLAID_ENV=sandbox

# .env.production
API_BASE_URL=https://api.smartsplit.app
PLAID_ENV=production
```

### Database (PostgreSQL)

#### Production Setup (AWS RDS)

```yaml
Instance Configuration:
    Engine: PostgreSQL 15
    Instance Class: db.t3.medium (staging) / db.r6g.large (production)
    Storage: 100GB gp3
    Multi-AZ: Yes (production)
    Backup Retention: 7 days
    Encryption: AES-256

Connection:
    Host: smartsplit-prod.xxxx.us-east-1.rds.amazonaws.com
    Port: 5432
    Database: smartsplit
    SSL Mode: require

Security:
    VPC: Private subnet only
    Security Group: Allow 5432 from API servers only
    IAM Authentication: Enabled
```

### Cache (Redis)

#### Production Setup (AWS ElastiCache)

```yaml
Cluster Configuration:
    Engine: Redis 7.x
    Node Type: cache.t3.medium
    Replicas: 2 (production)
    Multi-AZ: Yes

Usage:
    DB 0: Session tokens
    DB 1: Rate limiting
    DB 2: Cache (parsed receipts, user data)
    DB 3: Celery broker

Connection:
    Host: smartsplit-redis.xxxx.cache.amazonaws.com
    Port: 6379
    TLS: Enabled
```

### File Storage (S3)

```yaml
Buckets:
    - smartsplit-receipts-{env}:
          Purpose: Receipt image storage
          Lifecycle: Move to IA after 90 days, Glacier after 1 year
          Encryption: AES-256 (SSE-S3)
          Access: Private, presigned URLs only

    - smartsplit-exports-{env}:
          Purpose: User data exports
          Lifecycle: Delete after 7 days
          Encryption: AES-256

CORS Configuration:
    AllowedOrigins: ["https://smartsplit.app"]
    AllowedMethods: ["GET", "PUT"]
    AllowedHeaders: ["*"]
    MaxAgeSeconds: 3600
```

---

## Secrets & Environment Variables

### Complete Environment Variable Reference

```bash
# ==============================================================================
# .env.example - SmartSplit Backend Configuration
# ==============================================================================

# ------------------------------------------------------------------------------
# Application Settings
# ------------------------------------------------------------------------------
APP_NAME=SmartSplit
APP_ENV=development                    # development | staging | production
DEBUG=true                             # Enable debug mode (false in production)
LOG_LEVEL=INFO                         # DEBUG | INFO | WARNING | ERROR
SECRET_KEY=your-secret-key-min-32-chars  # Used for JWT signing, encryption

# ------------------------------------------------------------------------------
# Server Configuration
# ------------------------------------------------------------------------------
HOST=0.0.0.0
PORT=8000
WORKERS=4                              # Uvicorn workers (production)
CORS_ORIGINS=["http://localhost:3000"] # JSON array of allowed origins

# ------------------------------------------------------------------------------
# Database Configuration
# ------------------------------------------------------------------------------
DATABASE_URL=postgresql://user:password@localhost:5432/smartsplit
DATABASE_POOL_SIZE=20
DATABASE_MAX_OVERFLOW=10
DATABASE_ECHO=false                    # SQL logging

# For production with IAM auth:
# DATABASE_URL=postgresql://smartsplit@host:5432/smartsplit?sslmode=require
# DATABASE_USE_IAM_AUTH=true

# ------------------------------------------------------------------------------
# Redis Configuration
# ------------------------------------------------------------------------------
REDIS_URL=redis://localhost:6379/0
REDIS_PASSWORD=                        # Empty for local, set for production
REDIS_SSL=false                        # true for production

# Specific Redis databases
REDIS_SESSION_DB=0
REDIS_RATE_LIMIT_DB=1
REDIS_CACHE_DB=2
REDIS_CELERY_DB=3

# ------------------------------------------------------------------------------
# Celery Configuration
# ------------------------------------------------------------------------------
CELERY_BROKER_URL=redis://localhost:6379/3
CELERY_RESULT_BACKEND=redis://localhost:6379/3

# ------------------------------------------------------------------------------
# AWS Configuration
# ------------------------------------------------------------------------------
AWS_ACCESS_KEY_ID=AKIA...
AWS_SECRET_ACCESS_KEY=...
AWS_REGION=us-east-1

# S3 Buckets
S3_RECEIPTS_BUCKET=smartsplit-receipts-dev
S3_EXPORTS_BUCKET=smartsplit-exports-dev

# ------------------------------------------------------------------------------
# Authentication & Security
# ------------------------------------------------------------------------------
JWT_SECRET_KEY=${SECRET_KEY}           # Can be same as SECRET_KEY
JWT_ALGORITHM=HS256
JWT_ACCESS_TOKEN_EXPIRE_MINUTES=15
JWT_REFRESH_TOKEN_EXPIRE_DAYS=7

# OAuth (Social Login)
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
APPLE_CLIENT_ID=...
APPLE_TEAM_ID=...
APPLE_KEY_ID=...
APPLE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"

# Encryption key for storing third-party tokens (Fernet, 32 bytes base64)
ENCRYPTION_KEY=your-32-byte-base64-encoded-key

# ------------------------------------------------------------------------------
# AI/ML Services
# ------------------------------------------------------------------------------

# OCR - Google Cloud Vision (Primary)
GOOGLE_APPLICATION_CREDENTIALS=/path/to/service-account.json
GCP_PROJECT_ID=smartsplit-project

# OCR - AWS Textract (Fallback)
TEXTRACT_ENABLED=false

# LLM - OpenAI
OPENAI_API_KEY=sk-...
OPENAI_ORG_ID=org-...
OPENAI_MODEL=gpt-4-turbo

# LLM - Anthropic Claude (Alternative)
ANTHROPIC_API_KEY=sk-ant-...
ANTHROPIC_MODEL=claude-3-sonnet-20240229

# LLM Provider Selection
LLM_PROVIDER=openai                    # openai | anthropic

# ------------------------------------------------------------------------------
# Expense Splitting App Integrations
# ------------------------------------------------------------------------------

# Splitwise (Primary)
SPLITWISE_CLIENT_ID=...
SPLITWISE_CLIENT_SECRET=...
SPLITWISE_REDIRECT_URI=https://api.smartsplit.app/integrations/splitwise/callback
SPLITWISE_API_BASE_URL=https://secure.splitwise.com/api/v3.0

# Tricount
TRICOUNT_CLIENT_ID=...
TRICOUNT_CLIENT_SECRET=...
TRICOUNT_API_KEY=...
TRICOUNT_REDIRECT_URI=https://api.smartsplit.app/integrations/tricount/callback

# Settle Up
SETTLEUP_API_KEY=...
SETTLEUP_CLIENT_ID=...
SETTLEUP_CLIENT_SECRET=...
SETTLEUP_REDIRECT_URI=https://api.smartsplit.app/integrations/settleup/callback

# ------------------------------------------------------------------------------
# Financial Data App Integrations
# ------------------------------------------------------------------------------

# Plaid (Primary)
PLAID_CLIENT_ID=...
PLAID_SECRET=...                       # Environment-specific secret
PLAID_ENV=sandbox                      # sandbox | development | production
PLAID_WEBHOOK_URL=https://api.smartsplit.app/webhooks/plaid
PLAID_PRODUCTS=["transactions"]        # JSON array
PLAID_COUNTRY_CODES=["US","CA"]        # JSON array

# Yodlee
YODLEE_CLIENT_ID=...
YODLEE_CLIENT_SECRET=...
YODLEE_COBRAND_NAME=...
YODLEE_ADMIN_LOGIN=...
YODLEE_ADMIN_PASSWORD=...
YODLEE_ENV=sandbox                     # sandbox | production
YODLEE_API_BASE_URL=https://sandbox.api.yodlee.com/ysl

# MX
MX_CLIENT_ID=...
MX_API_KEY=...
MX_ENV=sandbox                         # sandbox | production

# TrueLayer (UK/EU)
TRUELAYER_CLIENT_ID=...
TRUELAYER_CLIENT_SECRET=...
TRUELAYER_KID=...                      # Signing key ID
TRUELAYER_PRIVATE_KEY="-----BEGIN RSA PRIVATE KEY-----\n...\n-----END RSA PRIVATE KEY-----"
TRUELAYER_ENV=sandbox                  # sandbox | production

# ------------------------------------------------------------------------------
# Push Notifications
# ------------------------------------------------------------------------------

# Firebase Cloud Messaging
FCM_SERVER_KEY=...
FCM_PROJECT_ID=smartsplit-app

# Apple Push Notification Service
APNS_KEY_ID=...
APNS_TEAM_ID=...
APNS_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----"
APNS_BUNDLE_ID=com.smartsplit.app
APNS_USE_SANDBOX=true                  # false for production

# ------------------------------------------------------------------------------
# Monitoring & Observability
# ------------------------------------------------------------------------------
SENTRY_DSN=https://...@sentry.io/...
SENTRY_ENVIRONMENT=${APP_ENV}
SENTRY_TRACES_SAMPLE_RATE=0.1

DATADOG_API_KEY=...
DATADOG_APP_KEY=...

# ------------------------------------------------------------------------------
# Rate Limiting
# ------------------------------------------------------------------------------
RATE_LIMIT_ENABLED=true
RATE_LIMIT_DEFAULT=100/minute
RATE_LIMIT_AUTH=10/minute
RATE_LIMIT_RECEIPT_UPLOAD=20/hour

# ------------------------------------------------------------------------------
# Feature Flags
# ------------------------------------------------------------------------------
FEATURE_PLAID_ENABLED=true
FEATURE_YODLEE_ENABLED=false
FEATURE_TRICOUNT_ENABLED=false
FEATURE_AI_SUGGESTIONS_ENABLED=true
```

### Mobile Environment Variables

```bash
# ==============================================================================
# .env - SmartSplit Mobile Configuration
# ==============================================================================

# API Configuration
API_BASE_URL=http://localhost:8000
API_TIMEOUT=30000

# Plaid Link (client-side)
PLAID_ENV=sandbox
PLAID_LINK_TOKEN_ENDPOINT=/integrations/plaid/link-token

# Feature Flags
FEATURE_BANK_CONNECTION=true
FEATURE_TRICOUNT_SYNC=false

# Analytics
MIXPANEL_TOKEN=...
AMPLITUDE_API_KEY=...

# Error Tracking
SENTRY_DSN=https://...@sentry.io/...

# App Store IDs (for deep linking)
IOS_APP_STORE_ID=123456789
ANDROID_PACKAGE_NAME=com.smartsplit.app
```

---

## Security Considerations (Detailed)

### 1. Secret Management Architecture

```mermaid
flowchart TB
    subgraph secrets [Secret Management]
        vault[HashiCorp Vault / AWS Secrets Manager]
        kms[AWS KMS]
    end

    subgraph runtime [Runtime]
        api[API Server]
        worker[Celery Worker]
    end

    subgraph storage [Encrypted Storage]
        db[(PostgreSQL)]
        redis[(Redis)]
    end

    vault -->|Inject at boot| api
    vault -->|Inject at boot| worker
    kms -->|Encrypt/Decrypt| db
    api -->|Read secrets| vault
    worker -->|Read secrets| vault
```

#### Production Secret Management (AWS Secrets Manager)

```python
# app/core/secrets.py
import boto3
import json
from functools import lru_cache

class SecretsManager:
    def __init__(self):
        self.client = boto3.client('secretsmanager')
        self._cache = {}

    @lru_cache(maxsize=100)
    def get_secret(self, secret_name: str) -> dict:
        """Retrieve secret from AWS Secrets Manager with caching."""
        response = self.client.get_secret_value(SecretId=secret_name)
        return json.loads(response['SecretString'])

    def get_database_credentials(self) -> dict:
        return self.get_secret('smartsplit/database')

    def get_plaid_credentials(self) -> dict:
        return self.get_secret('smartsplit/plaid')

    def get_splitwise_credentials(self) -> dict:
        return self.get_secret('smartsplit/splitwise')

# Secret rotation handler
def rotate_secret(event, context):
    """Lambda function for automatic secret rotation."""
    secret_id = event['SecretId']
    step = event['Step']

    if step == 'createSecret':
        # Generate new secret value
        pass
    elif step == 'setSecret':
        # Update the service with new credentials
        pass
    elif step == 'testSecret':
        # Verify new credentials work
        pass
    elif step == 'finishSecret':
        # Mark rotation complete
        pass
```

### 2. OAuth Token Security

#### Token Storage (Database)

```python
# app/models/integration_token.py
from sqlalchemy import Column, String, DateTime, LargeBinary
from cryptography.fernet import Fernet

class IntegrationToken(Base):
    __tablename__ = "integration_tokens"

    id = Column(UUID, primary_key=True)
    user_id = Column(UUID, ForeignKey("users.id"), nullable=False)
    provider = Column(String(50), nullable=False)  # splitwise, plaid, etc.

    # Encrypted token storage
    access_token_encrypted = Column(LargeBinary, nullable=False)
    refresh_token_encrypted = Column(LargeBinary)

    # Metadata (not encrypted)
    token_type = Column(String(50), default="Bearer")
    expires_at = Column(DateTime(timezone=True))
    scopes = Column(ARRAY(String))
    provider_user_id = Column(String(255))  # User ID on external service

    created_at = Column(DateTime(timezone=True), default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())

    # Unique constraint: one token per user per provider
    __table_args__ = (
        UniqueConstraint('user_id', 'provider', name='uq_user_provider'),
    )
```

#### Token Encryption Service

```python
# app/services/token_encryption.py
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64
import os

class TokenEncryptionService:
    def __init__(self, master_key: str):
        # Derive encryption key from master key
        kdf = PBKDF2HMAC(
            algorithm=hashes.SHA256(),
            length=32,
            salt=b'smartsplit-token-salt',  # Should be stored securely
            iterations=100000,
        )
        key = base64.urlsafe_b64encode(kdf.derive(master_key.encode()))
        self.fernet = Fernet(key)

    def encrypt(self, plaintext: str) -> bytes:
        """Encrypt a token for storage."""
        return self.fernet.encrypt(plaintext.encode())

    def decrypt(self, ciphertext: bytes) -> str:
        """Decrypt a stored token."""
        return self.fernet.decrypt(ciphertext).decode()

    def rotate_key(self, old_key: str, new_key: str, tokens: list):
        """Rotate encryption key for all stored tokens."""
        old_service = TokenEncryptionService(old_key)
        new_service = TokenEncryptionService(new_key)

        for token in tokens:
            plaintext = old_service.decrypt(token.access_token_encrypted)
            token.access_token_encrypted = new_service.encrypt(plaintext)

            if token.refresh_token_encrypted:
                plaintext = old_service.decrypt(token.refresh_token_encrypted)
                token.refresh_token_encrypted = new_service.encrypt(plaintext)
```

### 3. Financial Data Security (PCI DSS Considerations)

#### Data Classification

```yaml
Sensitive Data Handling:
    PCI Scope Data (DO NOT STORE):
        - Full card numbers (PAN)
        - CVV/CVC codes
        - PIN numbers
        - Magnetic stripe data

    Sensitive Personal Data (Encrypt at Rest):
        - Bank account numbers
        - Routing numbers
        - OAuth tokens
        - Social Security Numbers

    Personally Identifiable Information (Encrypt in Transit):
        - Full name
        - Email address
        - Phone number
        - Physical address

    Non-Sensitive (Standard Protection):
        - Transaction descriptions
        - Merchant names
        - Transaction dates
        - Amounts (after aggregation)
```

#### Plaid Integration Security

```python
# app/services/plaid_service.py
from plaid.api import plaid_api
from plaid.model import *

class PlaidService:
    def __init__(self):
        configuration = plaid.Configuration(
            host=self._get_host(),
            api_key={
                'clientId': settings.PLAID_CLIENT_ID,
                'secret': settings.PLAID_SECRET,
            }
        )
        self.client = plaid_api.PlaidApi(plaid.ApiClient(configuration))

    def create_link_token(self, user_id: str) -> str:
        """
        Create a Link token for Plaid Link initialization.
        Token is single-use and expires in 4 hours.
        """
        request = LinkTokenCreateRequest(
            user=LinkTokenCreateRequestUser(client_user_id=user_id),
            client_name="SmartSplit",
            products=[Products("transactions")],
            country_codes=[CountryCode("US"), CountryCode("CA")],
            language="en",
            webhook=settings.PLAID_WEBHOOK_URL,
            # Required for production
            link_customization_name="default",
        )
        response = self.client.link_token_create(request)
        return response.link_token

    def exchange_public_token(self, public_token: str) -> tuple[str, str]:
        """
        Exchange public token for access token.
        CRITICAL: Access token must be encrypted before storage.
        """
        request = ItemPublicTokenExchangeRequest(public_token=public_token)
        response = self.client.item_public_token_exchange(request)

        # NEVER log or expose access_token
        return response.access_token, response.item_id

    def get_transactions(
        self,
        access_token: str,  # Must be decrypted before use
        start_date: date,
        end_date: date,
    ) -> list[Transaction]:
        """
        Retrieve transactions. Handles pagination automatically.
        """
        transactions = []
        has_more = True
        cursor = None

        while has_more:
            request = TransactionsSyncRequest(
                access_token=access_token,
                cursor=cursor,
            )
            response = self.client.transactions_sync(request)
            transactions.extend(response.added)
            has_more = response.has_more
            cursor = response.next_cursor

        return transactions

    def handle_webhook(self, webhook_type: str, webhook_code: str, item_id: str):
        """
        Handle Plaid webhooks securely.
        Webhooks should be verified before processing.
        """
        if webhook_type == "TRANSACTIONS":
            if webhook_code == "SYNC_UPDATES_AVAILABLE":
                # Queue background job to fetch new transactions
                celery_app.send_task(
                    'tasks.sync_plaid_transactions',
                    args=[item_id]
                )
            elif webhook_code == "INITIAL_UPDATE":
                # Initial historical data is ready
                pass
```

### 4. OAuth Flow Security

#### PKCE (Proof Key for Code Exchange)

```python
# app/services/oauth_security.py
import hashlib
import base64
import secrets

class PKCEManager:
    @staticmethod
    def generate_code_verifier() -> str:
        """Generate a cryptographically random code verifier."""
        return secrets.token_urlsafe(32)

    @staticmethod
    def generate_code_challenge(verifier: str) -> str:
        """Generate SHA256 code challenge from verifier."""
        digest = hashlib.sha256(verifier.encode()).digest()
        return base64.urlsafe_b64encode(digest).rstrip(b'=').decode()

    @staticmethod
    def generate_state() -> str:
        """Generate random state parameter for CSRF protection."""
        return secrets.token_urlsafe(16)
```

#### OAuth State Management

```python
# app/services/oauth_state.py
import json
from datetime import datetime, timedelta

class OAuthStateManager:
    def __init__(self, redis_client):
        self.redis = redis_client
        self.ttl = timedelta(minutes=10)

    async def create_state(
        self,
        user_id: str,
        provider: str,
        code_verifier: str,
        redirect_uri: str,
    ) -> str:
        """
        Create and store OAuth state with PKCE verifier.
        Returns state token for use in authorization URL.
        """
        state = secrets.token_urlsafe(32)
        data = {
            'user_id': user_id,
            'provider': provider,
            'code_verifier': code_verifier,
            'redirect_uri': redirect_uri,
            'created_at': datetime.utcnow().isoformat(),
        }

        await self.redis.setex(
            f"oauth_state:{state}",
            self.ttl,
            json.dumps(data)
        )
        return state

    async def validate_and_consume(self, state: str) -> dict | None:
        """
        Validate OAuth state and consume it (single use).
        Returns state data or None if invalid/expired.
        """
        key = f"oauth_state:{state}"
        data = await self.redis.get(key)

        if not data:
            return None

        # Delete immediately to prevent reuse
        await self.redis.delete(key)
        return json.loads(data)
```

### 5. API Security Layers

#### Rate Limiting Configuration

```python
# app/core/rate_limiting.py
from slowapi import Limiter
from slowapi.util import get_remote_address

limiter = Limiter(
    key_func=get_remote_address,
    storage_uri=settings.REDIS_URL,
)

# Route-specific limits
RATE_LIMITS = {
    # Authentication (strict)
    "auth_login": "5/minute",
    "auth_register": "3/minute",
    "auth_password_reset": "3/hour",

    # Receipt processing (resource intensive)
    "receipt_upload": "20/hour",
    "receipt_parse": "30/hour",

    # Expense operations
    "expense_create": "60/hour",
    "expense_list": "100/minute",

    # Integration OAuth
    "oauth_initiate": "10/hour",

    # Financial data (expensive API calls)
    "plaid_link": "10/hour",
    "plaid_transactions": "30/hour",

    # Default
    "default": "100/minute",
}
```

#### Input Validation with Pydantic

```python
# app/schemas/receipt.py
from pydantic import BaseModel, Field, validator
from decimal import Decimal
import re

class ReceiptItemUpdate(BaseModel):
    name: str = Field(..., min_length=1, max_length=200)
    price: Decimal = Field(..., ge=0, le=100000, decimal_places=2)
    quantity: int = Field(default=1, ge=1, le=100)

    @validator('name')
    def sanitize_name(cls, v):
        # Remove potential XSS/injection characters
        return re.sub(r'[<>&"\']', '', v).strip()

    @validator('price')
    def validate_price(cls, v):
        if v.as_tuple().exponent < -2:
            raise ValueError('Price cannot have more than 2 decimal places')
        return v

class ReceiptUploadRequest(BaseModel):
    group_id: UUID
    image_format: str = Field(..., regex=r'^(jpeg|jpg|png|heic)$')

    @validator('image_format')
    def lowercase_format(cls, v):
        return v.lower()
```

### 6. Webhook Security

```python
# app/api/webhooks/plaid.py
import hmac
import hashlib
from fastapi import Request, HTTPException

async def verify_plaid_webhook(request: Request) -> bool:
    """
    Verify Plaid webhook signature.
    Plaid signs webhooks with JWT - verify the signature.
    """
    body = await request.body()
    plaid_verification = request.headers.get('Plaid-Verification')

    if not plaid_verification:
        raise HTTPException(status_code=401, detail="Missing verification header")

    # Plaid uses JWT for webhook verification
    # Verify using Plaid's public key
    try:
        import jwt
        from plaid.api import plaid_api

        # Fetch Plaid's webhook verification key
        # and verify the JWT signature
        decoded = jwt.decode(
            plaid_verification,
            options={"verify_signature": True},
            algorithms=["ES256"],
            # Key would be fetched from Plaid's JWKS endpoint
        )

        # Verify the request body hash matches
        body_hash = hashlib.sha256(body).hexdigest()
        if decoded.get('request_body_sha256') != body_hash:
            raise HTTPException(status_code=401, detail="Body hash mismatch")

        return True
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid webhook signature")
```

### 7. Audit Logging

```python
# app/services/audit_log.py
from enum import Enum
from datetime import datetime

class AuditAction(str, Enum):
    # Authentication
    LOGIN = "auth.login"
    LOGOUT = "auth.logout"
    TOKEN_REFRESH = "auth.token_refresh"

    # Integrations
    OAUTH_INITIATED = "integration.oauth_initiated"
    OAUTH_COMPLETED = "integration.oauth_completed"
    OAUTH_REVOKED = "integration.oauth_revoked"
    TOKEN_REFRESHED = "integration.token_refreshed"

    # Financial data
    BANK_CONNECTED = "financial.bank_connected"
    BANK_DISCONNECTED = "financial.bank_disconnected"
    TRANSACTIONS_SYNCED = "financial.transactions_synced"

    # Expenses
    EXPENSE_CREATED = "expense.created"
    EXPENSE_MODIFIED = "expense.modified"
    EXPENSE_DELETED = "expense.deleted"
    EXPENSE_SYNCED = "expense.synced_external"

    # Data access
    DATA_EXPORTED = "data.exported"
    DATA_DELETED = "data.deleted"

class AuditLogger:
    def __init__(self, db_session):
        self.db = db_session

    async def log(
        self,
        action: AuditAction,
        user_id: str,
        resource_type: str = None,
        resource_id: str = None,
        details: dict = None,
        ip_address: str = None,
        user_agent: str = None,
    ):
        """
        Create immutable audit log entry.
        These logs should be write-only (no updates/deletes).
        """
        entry = AuditLog(
            action=action.value,
            user_id=user_id,
            resource_type=resource_type,
            resource_id=resource_id,
            details=details or {},
            ip_address=ip_address,
            user_agent=user_agent,
            timestamp=datetime.utcnow(),
        )
        self.db.add(entry)
        await self.db.commit()

        # Also send to external SIEM if configured
        if settings.SIEM_ENABLED:
            await self._send_to_siem(entry)
```

### 8. Data Isolation & Multi-tenancy

```python
# app/core/tenant_isolation.py
from sqlalchemy.orm import Query
from functools import wraps

def tenant_isolated(model_class):
    """
    Decorator to ensure all queries are tenant-isolated.
    Prevents accidental cross-user data access.
    """
    def decorator(func):
        @wraps(func)
        async def wrapper(*args, current_user=None, **kwargs):
            if current_user is None:
                raise SecurityError("User context required for isolated query")

            # Inject user filter into all queries
            kwargs['user_filter'] = current_user.id
            return await func(*args, **kwargs)
        return wrapper
    return decorator

# Row-level security in PostgreSQL
"""
-- Enable RLS on sensitive tables
ALTER TABLE expenses ENABLE ROW LEVEL SECURITY;
ALTER TABLE integration_tokens ENABLE ROW LEVEL SECURITY;

-- Policy: Users can only see their own data
CREATE POLICY user_isolation ON expenses
    FOR ALL
    USING (
        user_id = current_setting('app.current_user_id')::uuid
        OR EXISTS (
            SELECT 1 FROM group_members
            WHERE group_members.group_id = expenses.group_id
            AND group_members.user_id = current_setting('app.current_user_id')::uuid
        )
    );

CREATE POLICY token_isolation ON integration_tokens
    FOR ALL
    USING (user_id = current_setting('app.current_user_id')::uuid);
"""
```

### 9. Security Checklist by Integration

```yaml
Splitwise Integration:
    - [x] OAuth 2.0 with PKCE
    - [x] State parameter for CSRF protection
    - [x] Token encryption at rest
    - [x] Automatic token refresh
    - [x] Scope validation
    - [x] Audit logging for all sync operations
    - [x] Rate limiting to respect API limits

Plaid Integration:
    - [x] Link Token (short-lived, single-use)
    - [x] Access Token encryption (AES-256)
    - [x] Webhook signature verification
    - [x] No storage of raw financial credentials
    - [x] Transaction data aggregation only
    - [x] Item-level access control
    - [x] Automatic re-authentication flow
    - [x] Audit logging for all data access

TrueLayer Integration (UK/EU):
    - [x] eIDAS qualified certificate
    - [x] Request signing (RS256)
    - [x] SCA (Strong Customer Authentication) support
    - [x] PSD2 compliance
    - [x] 90-day consent renewal
    - [x] Data minimization (only transactions)
```

---

## Integration Architecture Diagrams

### Multi-App OAuth Flow

```mermaid
sequenceDiagram
    participant User
    participant Mobile
    participant API
    participant Redis
    participant Provider as External Provider

    User->>Mobile: Tap "Connect Splitwise"
    Mobile->>API: GET /integrations/splitwise/auth
    API->>API: Generate state + PKCE
    API->>Redis: Store state + verifier (10 min TTL)
    API-->>Mobile: Return auth_url

    Mobile->>Provider: Open browser/webview
    User->>Provider: Authorize access
    Provider-->>Mobile: Redirect with code + state

    Mobile->>API: POST /integrations/splitwise/callback
    API->>Redis: Validate & consume state
    Redis-->>API: Return verifier
    API->>Provider: Exchange code + verifier for tokens
    Provider-->>API: Access + refresh tokens
    API->>API: Encrypt tokens
    API->>DB: Store encrypted tokens
    API-->>Mobile: Success + connection status
```

### Financial Data Sync Flow

```mermaid
sequenceDiagram
    participant User
    participant Mobile
    participant API
    participant Plaid
    participant DB
    participant Queue

    User->>Mobile: Tap "Connect Bank"
    Mobile->>API: POST /integrations/plaid/link-token
    API->>Plaid: Create link token
    Plaid-->>API: Link token
    API-->>Mobile: Link token

    Mobile->>Plaid: Open Plaid Link
    User->>Plaid: Select bank & authenticate
    Plaid-->>Mobile: Public token

    Mobile->>API: POST /integrations/plaid/exchange
    API->>Plaid: Exchange public token
    Plaid-->>API: Access token + item_id
    API->>API: Encrypt access token
    API->>DB: Store encrypted token
    API->>Queue: Queue initial sync
    API-->>Mobile: Success

    Note over Queue,Plaid: Background sync job
    Queue->>DB: Get encrypted token
    Queue->>Queue: Decrypt token
    Queue->>Plaid: GET transactions
    Plaid-->>Queue: Transactions
    Queue->>DB: Store transactions (no sensitive data)
    Queue->>Mobile: Push notification
```
