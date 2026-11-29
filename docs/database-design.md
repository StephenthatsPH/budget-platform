# Budget Platform — Database Design

## 1. Overview

The Budget Platform is a personal finance application designed to help
individuals track spending, manage monthly budgets, categorize transactions,
and synchronize financial accounts through Plaid.

The application uses PostgreSQL as its relational database and Prisma
as its Object-Relational Mapping (ORM) tool.

**Status:** Preliminary architecture approved. Implementation pending.

## 2. Design Objectives

- Maintain accurate financial calculations.
- Prevent duplicate transaction imports.
- Preserve historical financial records.
- Enforce user ownership and data isolation.
- Minimize unnecessary data duplication.
- Support automatic bank synchronization.
- Maintain referential integrity.
- Support future application expansion.

## 3. Entity Relationship Diagram

```mermaid
erDiagram
    User ||--o{ BankConnection : owns
    User ||--o{ Category : creates
    User ||--o{ Budget : establishes
    User ||--o{ Tag : creates
    BankConnection ||--o{ Account : contains
    Account ||--o{ Transaction : contains
    Category ||--o{ Transaction : categorizes
    Category o|--o{ Budget : applies_to
    Transaction ||--o{ TransactionTag : has
    Tag ||--o{ TransactionTag : assigned_through
```

## 4. Entity Definitions

### User

Represents a registered application user.

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| username | String | Unique username |
| email | String | Unique email address |
| passwordHash | String | Hashed password |
| createdAt | DateTime | Record creation timestamp |
| updatedAt | DateTime | Last modification timestamp |

### BankConnection

Represents an authorized connection to a financial institution through Plaid.

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| userId | Integer | Foreign key to User |
| institutionName | String | Financial institution name |
| institutionId | String | External institution identifier |
| plaidItemId | String | Plaid Item identifier |
| encryptedAccessToken | Nullable String | Encrypted Plaid access token |
| connectionStatus | Enum | Current connection status |
| syncCursor | Nullable String | Transaction synchronization cursor |
| lastSyncedAt | Nullable DateTime | Last successful synchronization |
| disconnectedAt | Nullable DateTime | Disconnection timestamp |

Proposed connection statuses:

- ACTIVE
- REAUTH_REQUIRED
- ERROR
- DISCONNECTED

### Account

Represents an individual financial account associated with a bank connection.

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| bankConnectionId | Integer | Foreign key to BankConnection |
| plaidAccountId | String | External account identifier |
| accountName | String | Account display name |
| accountType | Enum | Financial account type |
| balance | Nullable Decimal | Most recently available account balance |
| currency | String | Currency code |
| balanceUpdatedAt | Nullable DateTime | Last balance update |
| isActive | Boolean | Account activity status |

Supported account types:

- CHECKING
- SAVINGS
- CREDIT

Account ownership is determined through its BankConnection relationship.
A separate userId is unnecessary under the current MVP design.

### Transaction

Represents an individual financial transaction.

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| accountId | Integer | Foreign key to Account |
| categoryId | Integer | Foreign key to Category |
| plaidTransactionId | String | External transaction identifier |
| amount | Decimal | Transaction amount |
| date | Date | Transaction date |
| type | Enum | Transaction classification |
| description | String | Transaction description |

Transaction types:

- EXPENSE
- INCOME
- TRANSFER
- REFUND

Each transaction belongs to exactly one category and may have multiple tags.

### Category

Represents a user-defined transaction classification.

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| userId | Integer | Foreign key to User |
| categoryName | String | Category name |
| isProtected | Boolean | Prevents deletion or archival |
| isArchived | Boolean | Indicates an archived category |

Composite unique constraint:

    [userId, categoryName]

Each user will have a protected Uncategorized category.

### Budget

Represents an overall or category-specific monthly spending limit.

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| userId | Integer | Foreign key to User |
| categoryId | Nullable Integer | Optional foreign key to Category |
| setBudget | Decimal | Base monthly spending limit |
| budgetDate | Date | First day of the budget month |
| rollover | Boolean | Enables unused budget rollover |

Logical composite uniqueness requirement:

    [userId, categoryId, budgetDate]

A null categoryId represents an overall monthly budget.

Additional database enforcement is required to prevent duplicate
overall budgets because ordinary PostgreSQL unique constraints
treat null values as distinct.

### Tag

Represents a reusable, user-defined transaction label.

| Field | Data Type | Description |
|---|---|---|
| id | Integer | Primary key |
| userId | Integer | Foreign key to User |
| tagName | String | Tag descriptor |

Composite unique constraint:

    [userId, tagName]

### TransactionTag

Junction table implementing the many-to-many relationship
between Transaction and Tag.

| Field | Data Type | Description |
|---|---|---|
| transactionId | Integer | Foreign key to Transaction |
| tagId | Integer | Foreign key to Tag |

Composite primary key:

    [transactionId, tagId]

A separate integer primary key is unnecessary because the combination
of both foreign keys uniquely identifies the relationship.

## 5. Relationships

| Parent | Related Entity | Relationship |
|---|---|---|
| User | BankConnection | One-to-many |
| User | Category | One-to-many |
| User | Budget | One-to-many |
| User | Tag | One-to-many |
| BankConnection | Account | One-to-many |
| Account | Transaction | One-to-many |
| Category | Transaction | One-to-many |
| Category | Budget | Optional one-to-many |
| Transaction | Tag | Many-to-many |

The TransactionTag junction table implements the many-to-many relationship.

## 6. Database Constraints

- Every entity must have a primary key.
- Foreign keys must reference valid records.
- Usernames and email addresses must be unique.
- Category names must be unique per user.
- Tag names must be unique per user.
- A transaction cannot have the same tag assigned twice.
- Duplicate imported transactions must be prevented.
- Only one overall budget may exist per user per month.
- Only one category-specific budget may exist per user,
  category, and month.
- Budget dates must represent the first day of a month.
- Base budget limits cannot be negative.
- Cross-user relationships must be prevented.
- Protected categories cannot be deleted or archived.

Some requirements will require application-level validation
in addition to database constraints.

## 7. Business Rules

### Transaction Categorization

- Every transaction belongs to exactly one category.
- Transactions may have multiple optional tags.
- Uncategorized is a protected default category.
- Removing a category moves its transactions to Uncategorized.
- Categories with historical budgets are archived to preserve
  their associated budget records.
- Deleting a tag removes its associations without deleting transactions.

### Budget Management

- Users may establish overall and category-specific monthly budgets.
- Overspending is permitted, but users receive warnings.
- Spending totals and remaining balances are calculated from
  transaction records rather than stored as redundant values.
- Users may enable or disable monthly budget rollover.
- Only unused funds carry forward.
- Overspending does not carry forward.
- Internal transfers are excluded from spending calculations.
- Refunds reduce spending in the month they are received.

### Budget Calculations

    Effective Limit = Base Budget + Incoming Rollover

    Remaining Budget = Effective Limit - Net Spending

    Rollover Amount = max(0, Remaining Budget)
                      when rollover is enabled

    Next Month Effective Limit = Next Month Base Budget
                                 + Rollover Amount

Net spending accounts for expenses and refunds while excluding
income and internal transfers.

### Bank Disconnection

- Stop synchronization when a bank is disconnected.
- Revoke access through the financial data provider.
- Remove stored access credentials after successful revocation.
- Preserve previously imported accounts and transactions.
- Maintain historical financial reporting.

## 8. Data Security

- Passwords must be securely hashed.
- Plaid access tokens must be encrypted at rest.
- API credentials must never be committed to version control.
- Sensitive configuration must use environment variables
  or an appropriate secret management system.
- Access tokens must never be exposed to the frontend.
- Financial data must only be accessible to its authorized owner.
- Backend requests must validate authentication and authorization.
- Sensitive financial information must not be exposed in logs.

## 9. Synchronization Strategy

The application will initially use simulated financial data before
integrating Plaid Sandbox.

Proposed synchronization workflow:

1. Establish an authorized bank connection.
2. Securely store the connection credentials.
3. Retrieve associated financial accounts.
4. Retrieve initial transaction data.
5. Validate and persist imported records.
6. Save the synchronization cursor after successful processing.
7. Retrieve added, modified, and removed transactions during
   subsequent synchronizations.
8. Update the cursor and synchronization timestamp.
9. Handle connection errors and reauthentication requirements.

Synchronization must be designed to prevent duplicate imports
and support safe retries.

## 10. Outstanding Implementation Decisions

The following details will be finalized during implementation:

- Monetary precision and decimal scale.
- Transaction amount sign conventions.
- External identifier uniqueness and scope.
- Database-level ownership enforcement.
- Pending and posted transaction reconciliation.
- Historical category spending after recategorization.
- Budget rollover across missing months and historical edits.
- Currency validation and supported currencies.
- Access token encryption and key management.
- Synchronization error handling and retry behavior.
- Database indexes and query optimization.
- Exact foreign key referential actions.
- Account and user data deletion policies.
- Plaid API integration and production access requirements.

## 11. Testing Strategy

Automated tests will verify:

- User ownership and authorization.
- Database uniqueness constraints.
- Transaction categorization.
- Tag assignment and deletion.
- Duplicate transaction prevention.
- Monthly budget calculations.
- Budget rollover behavior.
- Overspending warnings.
- Transfer exclusion.
- Refund calculations.
- Bank disconnection and historical data preservation.
- Synchronization retries and error handling.

## 12. Future Enhancements

Potential post-MVP features include:

- Savings goals.
- Recurring expense detection.
- Advanced financial analytics.
- Manually managed accounts.
- Multi-currency budgeting.
- Shared household budgets.
- Financial forecasting.
- AI-powered spending insights.
