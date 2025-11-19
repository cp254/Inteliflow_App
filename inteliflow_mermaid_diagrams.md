
# Inteliflow App Mermaid Diagrams

## Flowchart Diagram

```mermaid
flowchart TD
    A[App Launch] --> B[Splash Screen]
    B --> C{First Launch?}
    C -->|Yes| D[Show Welcome Screens]
    C -->|No| E{Token Valid?}
    E -->|Yes| F[Open My Meters]
    E -->|No| G[Login Page]
    D --> G
    G --> H[Enter Email/Phone]
    H --> I{Customer Found at POS?}
    I -->|Yes| J[Send OTP]
    J --> K{OTP Valid?}
    K -->|Yes| L[Check KYC]
    L -->|No| M[KYC Form]
    M --> N[Create PIN]
    N --> F
    L -->|Yes| N
    I -->|No| O[Error: Not Found]
    O --> P[Alternative Login: Serial + IMEI]
    P --> Q{Match?}
    Q -->|Yes| M
    Q -->|No| O
```

## Sequence Diagram

```mermaid
sequenceDiagram
    actor U as User
    participant App as Inteliflow App
    participant Auth as Auth Service
    participant Cust as Customer Service
    participant Meter as Meter Service
    participant Sub as Subscription Service

    U->>App: Launch app
    App->>U: Show Splash Screen
    App->>App: Check if first launch
    App->>U: Show Welcome Screens

    U->>App: Enter Email/Phone
    App->>Auth: Lookup customer
    Auth-->>App: Customer Found

    App->>Auth: Send OTP
    Auth-->>U: OTP Sent
    U->>App: Enter OTP
    App->>Auth: Validate OTP
    Auth-->>App: OTP Valid

    App->>Cust: Check KYC
    Cust-->>App: No KYC

    App->>U: Show KYC Form
    U->>App: Submit KYC
    App->>Cust: Save KYC

    App->>U: Create PIN
    U->>App: Submit PIN
    App->>Auth: Create Credentials

    U->>App: Login with PIN
    App->>Auth: Authenticate
    Auth-->>App: Token OK

    App->>Meter: Fetch Meters
    Meter-->>App: Meter List

    App->>Sub: Fetch Subscriptions
    Sub-->>App: Subscription Status

    App->>U: Show My Meters + Popup
```

