# MoneyTransferApp

A C# WPF + SQLite money transfer platform built for UK and international transfers.

## Features
- Multi-currency accounts (GBP, USD, EUR, JPY, INR, CAD, AUD, CHF)
- Send money between currency accounts with live exchange rate conversion
- Bank of England daily exchange rates
- Anti-Money Laundering (AML) detection and account suspension
- Admin panel for managing users, flags, and documents
- Source of funds document upload and verification

## Tech Stack
- **Frontend:** C# WPF
- **Backend:** C# .NET
- **Database:** SQLite

## Default Admin Login
- Email: `admin@app.com`
- Password: `admin123`

## Entity Relationship Diagram (ERD)
`AML` in the diagram stands for **Anti-Money Laundering**.

```mermaid
erDiagram
    Users {
        INTEGER Id PK
        TEXT FullName
        TEXT Email
        TEXT Password
        INTEGER IsAdmin
        INTEGER IsSuspended
        TEXT CreatedAt
    }

    Accounts {
        INTEGER Id PK
        INTEGER UserId FK
        TEXT Currency
        REAL Balance
        TEXT BankName
        TEXT AccountNumber
    }

    Transactions {
        INTEGER Id PK
        INTEGER FromAccountId FK
        INTEGER ToAccountId FK
        REAL Amount
        REAL ConvertedAmount
        TEXT FromCurrency
        TEXT ToCurrency
        REAL ExchangeRate
        TEXT Status
        TEXT CreatedAt
    }

    ExchangeRates {
        INTEGER Id PK
        TEXT FromCurrency
        TEXT ToCurrency
        REAL Rate
        TEXT Date
    }

    AmlFlags {
        INTEGER Id PK
        INTEGER UserId FK
        INTEGER TransactionId FK
        TEXT Reason
        INTEGER IsResolved
        TEXT CreatedAt
    }

    Documents {
        INTEGER Id PK
        INTEGER UserId FK
        TEXT FilePath
        TEXT Status
        TEXT UploadedAt
    }

    Users ||--o{ Accounts : owns
    Users ||--o{ Documents : uploads
    Users ||--o{ AmlFlags : receives
    Accounts ||--o{ Transactions : sends_from
    Accounts ||--o{ Transactions : receives_to
    Transactions ||--o{ AmlFlags : may_trigger
```
