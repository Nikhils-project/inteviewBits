# 🏧 ATM Machine - Low Level Design (LLD)

> An implementation of an ATM Machine demonstrating the use of multiple object-oriented design patterns including **State**, **Factory**, **Chain of Responsibility**, and **Singleton**.

---

# 📖 Table of Contents

- Overview
- Requirements
- Design Patterns Used
- Class Structure
- State Flow
- Transaction Flow
- Cash Dispensing Flow
- Responsibilities
- Execution Flow
- Time Complexity
- Interview Questions
- Key Takeaways

---

# Overview

The ATM machine allows a user to

- Insert Card
- Verify PIN
- Check Balance
- Withdraw Money

The implementation is modular and extensible, making it easy to add new transaction types in the future.

---

# Requirements

## Functional Requirements

- Insert Card
- PIN Verification
- Balance Inquiry
- Cash Withdrawal

## Non-Functional Requirements

- Extensible Design
- Maintainable Code
- Loose Coupling
- High Cohesion

---

# Design Patterns Used

| Pattern | Purpose |
|----------|----------|
| State Pattern | Controls ATM behavior based on current state |
| Factory Pattern | Creates transaction objects |
| Chain of Responsibility | Dispenses cash denomination-wise |
| Singleton Pattern | Provides one Banking Controller |

---

# High Level Architecture

```text
                 User
                   │
                   ▼
             ATM Machine
                   │
        ┌──────────┼──────────┐
        ▼          ▼          ▼
      State   CashController  TransactionFactory
                   │
                   ▼
          Withdraw Service
                   │
                   ▼
        Chain Of Responsibility
```

---

# State Pattern

The ATM changes its behavior depending upon its current state.

```text
IdleState
    │
insertCard()
    ▼
HasCardState
    │
verifyPin()
    ▼
UserVerifiedState
```

## IdleState

Responsibilities

- Wait for card
- Accept card
- Move to HasCardState

---

## HasCardState

Responsibilities

- Verify PIN
- Communicate with BankingController

If PIN is correct

```text
HasCardState
      │
verifyPin()
      ▼
UserVerifiedState
```

Otherwise

```text
HasCardState
      │
Invalid PIN
      ▼
IdleState
```

---

## UserVerifiedState

Responsibilities

- Show available transactions
- Execute selected transaction
- Return to IdleState after completion

---

# Factory Pattern

The ATM does not directly create transaction objects.

Instead,

```text
TransactionFactory
       │
       ├────────► WithdrawMoneyService
       │
       └────────► CheckBalanceService
```

Example

```java
Transaction transaction =
    transactionFactory.getTransaction(type);
```

Advantages

- Loose coupling
- Easy to add new transaction types
- Follows Open/Closed Principle

---

# Chain of Responsibility Pattern

Used for dispensing cash.

```text
2000 Notes
      │
      ▼
500 Notes
      │
      ▼
100 Notes
```

Each handler

- Dispenses maximum possible notes
- Forwards remaining amount to next handler

---

## Example

Withdrawal Amount

```
5100
```

### Step 1

```
2000 × 2 = 4000

Remaining = 1100
```

↓

### Step 2

```
500 × 2 = 1000

Remaining = 100
```

↓

### Step 3

```
100 × 1 = 100

Remaining = 0
```

Cash Dispensed Successfully.

---

# Class Structure

```text
ATMMachine
│
├── State
│     ├── IdleState
│     ├── HasCardState
│     └── UserVerifiedState
│
├── TransactionFactory
│
├── CashController
│
└── BankingController (Singleton)
```

---

# Important Classes

## User

Stores

- User Id
- Name
- Card

---

## Card

Stores

- Card Number
- CVV
- PIN

---

## ATMMachine

Maintains

- Current State
- Current User
- Cash Controller
- Transaction Factory

---

## BankingController

Responsibilities

- Verify PIN
- Check Balance
- Debit Amount

Singleton ensures only one banking service exists.

---

## CashController

Maintains

```
2000 -> count

500 -> count

100 -> count
```

Operations

- Add Cash
- Remove Cash
- Get Available Notes

---

# Transaction Flow

```text
User

↓

Insert Card

↓

Verify PIN

↓

Select Transaction

↓

TransactionFactory

↓

Transaction Object

↓

Execute Transaction

↓

Return Card
```

---

# Withdrawal Flow

```text
WithdrawMoneyService

↓

CashController

↓

2000 Handler

↓

500 Handler

↓

100 Handler

↓

Cash Dispensed
```

---

# Complete Execution Flow

```text
Application Starts

↓

ATM Created

↓

Cash Loaded

↓

User Inserts Card

↓

IdleState

↓

HasCardState

↓

Verify PIN

↓

UserVerifiedState

↓

Choose Transaction

↓

TransactionFactory

↓

WithdrawMoneyService

↓

Chain Of Responsibility

↓

Cash Dispensed

↓

ATM Back To IdleState
```

---

# Time Complexity

| Operation | Complexity |
|------------|------------|
| PIN Verification | O(1) |
| Check Balance | O(1) |
| Withdraw | O(Number of Denominations) |

Since denominations are fixed,

```
Time Complexity = O(1)
```

---

# SOLID Principles Followed

✅ Single Responsibility Principle

- Every class has one responsibility.

---

✅ Open Closed Principle

- New transaction types can be added without modifying existing code.

---

✅ Dependency Inversion

- ATM depends on abstractions (Transaction, State).

---

# Possible Improvements

- Deposit Money
- Mini Statement
- Fast Cash
- Card Blocking
- Multiple Banks
- Receipt Printing
- Cash Deposit Machine
- Admin Panel
- Multiple Currency Support

---

# Frequently Asked Interview Questions

### Why State Pattern?

To avoid multiple if-else conditions depending on ATM state.

---

### Why Factory Pattern?

To create transaction objects without exposing implementation details.

---

### Why Chain of Responsibility?

Each denomination independently processes part of the withdrawal request.

---

### Why Singleton?

There should be only one Banking Controller shared by all ATM machines.

---

### Why not create transaction objects directly?

Factory makes the design scalable and follows the Open/Closed Principle.

---

# Key Takeaways

✅ State Pattern controls ATM workflow.

✅ Factory Pattern creates transaction objects.

✅ Chain of Responsibility dispenses cash denomination-wise.

✅ Singleton provides centralized banking service.

✅ Modular and extensible design.

---

# Revision Summary

```
User
 │
 ▼
ATM
 │
 ├── State Pattern
 │      │
 │      ├── Idle
 │      ├── HasCard
 │      └── Verified
 │
 ├── Factory Pattern
 │      │
 │      ├── Withdraw
 │      └── Check Balance
 │
 └── Cash Controller
        │
        ▼
 Chain Of Responsibility
        │
        ├── ₹2000
        ├── ₹500
        └── ₹100
```

---

## Design Patterns Used

- ✅ State Pattern
- ✅ Factory Pattern
- ✅ Chain of Responsibility
- ✅ Singleton Pattern
