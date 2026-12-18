# Data Model

<!-- sdlc:auto:start entities -->
### users

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| email | citext | False | — | False |
| password_hash | text | False | — | False |
| currency | varchar(3) | False | — | False |
| created_at | timestamptz | False | — | False |

### sessions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| token_hash | text | False | — | False |
| created_at | timestamptz | False | — | False |
| expires_at | timestamptz | False | — | False |
| revoked_at | timestamptz | False | — | True |

### categories

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| name | varchar(80) | False | — | False |
| type | varchar(10) | False | — | False |
| is_default | boolean | False | — | False |

### payment_modes

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| name | varchar(80) | False | — | False |
| is_default | boolean | False | — | False |

### transactions

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| type | varchar(10) | False | — | False |
| amount | numeric(14,2) | False | — | False |
| category_id | uuid | False | categories.id | False |
| payment_mode_id | uuid | False | payment_modes.id | False |
| txn_date | date | False | — | False |
| is_recurring | boolean | False | — | False |
| created_at | timestamptz | False | — | False |
| updated_at | timestamptz | False | — | False |

### budgets

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| category_id | uuid | False | categories.id | False |
| monthly_amount | numeric(14,2) | False | — | False |
| created_at | timestamptz | False | — | False |

### goals

| Field | Type | PK | FK | Nullable |
|---|---|---|---|---|
| id | uuid | True | — | False |
| user_id | uuid | False | users.id | False |
| name | varchar(120) | False | — | False |
| target_amount | numeric(14,2) | False | — | False |
| current_amount | numeric(14,2) | False | — | False |
| created_at | timestamptz | False | — | False |
<!-- sdlc:auto:end entities -->

<!-- sdlc:auto:start relationships -->
| Source | Target | Type |
|---|---|---|
| users | sessions | one-to-many |
| users | categories | one-to-many |
| users | payment_modes | one-to-many |
| users | transactions | one-to-many |
| users | budgets | one-to-many |
| users | goals | one-to-many |
| categories | transactions | one-to-many |
| payment_modes | transactions | one-to-many |
| categories | budgets | one-to-many |
<!-- sdlc:auto:end relationships -->

<!-- sdlc:auto:start er-diagram -->
```mermaid
erDiagram
  users {
    uuid id PK
    citext email
    text password_hash
    varchar_3_ currency
    timestamptz created_at
  }
  sessions {
    uuid id PK
    uuid user_id FK
    text token_hash
    timestamptz created_at
    timestamptz expires_at
    timestamptz revoked_at
  }
  categories {
    uuid id PK
    uuid user_id FK
    varchar_80_ name
    varchar_10_ type
    boolean is_default
  }
  payment_modes {
    uuid id PK
    uuid user_id FK
    varchar_80_ name
    boolean is_default
  }
  transactions {
    uuid id PK
    uuid user_id FK
    varchar_10_ type
    numeric_14_2_ amount
    uuid category_id FK
    uuid payment_mode_id FK
    date txn_date
    boolean is_recurring
    timestamptz created_at
    timestamptz updated_at
  }
  budgets {
    uuid id PK
    uuid user_id FK
    uuid category_id FK
    numeric_14_2_ monthly_amount
    timestamptz created_at
  }
  goals {
    uuid id PK
    uuid user_id FK
    varchar_120_ name
    numeric_14_2_ target_amount
    numeric_14_2_ current_amount
    timestamptz created_at
  }
  users ||--o{ sessions : "one-to-many"
  users ||--o{ categories : "one-to-many"
  users ||--o{ payment_modes : "one-to-many"
  users ||--o{ transactions : "one-to-many"
  users ||--o{ budgets : "one-to-many"
  users ||--o{ goals : "one-to-many"
  categories ||--o{ transactions : "one-to-many"
  payment_modes ||--o{ transactions : "one-to-many"
  categories ||--o{ budgets : "one-to-many"
```
<!-- sdlc:auto:end er-diagram -->
