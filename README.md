# SmartBank Bangladesh

A modular, object-oriented banking simulation written in **Dart** that models core retail banking operations, account hierarchies, minimum-balance withdrawal rules, interest calculation, and inter-account fund transfers.

---

## 1. Project Overview & Problem Solved

**SmartBank Bangladesh** demonstrates clean object-oriented domain modeling for banking accounts in Bangladesh (currency in **Tk / BDT**). It separates abstract account contracts, specialized account policies (Savings vs. Fixed Deposit), and bank-level registry and transfer orchestration into distinct modules rather than mixing business logic in a single procedural script.

---

## 2. Verified Features

Based strictly on the current codebase (`main.dart`, `bank/bank.dart`, `models/*.dart`):

- **Abstract Account Contract (`Account`):** Encapsulates `accountNumber`, `accountHolderName`, private `_balance`, and `interestRate`, exposing `deposit()`, `withdraw()`, `calculateInterest()`, `getBalance()`, `addInterest()`, and `getInterestRate()`.
- **Savings Account (`SavingsAccount`):**
  - Default interest rate of **5% (`0.05`)**.
  - Enforces minimum balance and positive-amount withdrawal validation (`getBalance() >= 500` and `amount <= getBalance()`).
  - Computes and credits interest directly to the account balance.
- **Fixed Deposit Account (`FixedDepositAccount`):**
  - Default interest rate of **10% (`0.10`)**.
  - Tracks `openingDate` (with optional `customOpeningDate`) and a **365-day `maturityPeriod`** (`isMatured()`).
  - Restricts withdrawals unless the account has reached maturity and satisfies balance checks.
- **Bank Registry & Transfers (`Bank`):**
  - `openAccount(Account)` registers accounts in memory.
  - `findAccount(String)` retrieves accounts by account number.
  - `transfer(fromAccountNumber, toAccountNumber, amount)` validates both accounts and enforces a **500 Tk remaining minimum balance** on the sender before transferring funds.
  - `showAllBalances()` prints formatted balances across registered accounts.

---

## 3. Technology Stack

| Component | Technology |
| :--- | :--- |
| **Language** | Dart (CLI / Console) |
| **Paradigm** | Object-Oriented Programming (Abstraction, Inheritance, Encapsulation, Polymorphism) |

---

## 4. Architecture & Directory Structure

```text
SmartBank_Bangladesh/
├── main.dart                          # Entry point demonstrating account creation & balance display
├── bank/
│   └── bank.dart                      # Bank registry, account lookup, and transfer orchestration
├── models/
│   ├── account.dart                   # Abstract Account base class & shared balance operations
│   ├── savings_account.dart           # SavingsAccount (5% rate, 500 Tk minimum balance guard)
│   └── fixed_deposit_account.dart     # FixedDepositAccount (10% rate, 365-day maturity check)
├── TXT.txt                            # Auxiliary workspace notes
└── README.md
```

---

## 5. Prerequisites & Installation

- **Dart SDK** (`3.x` recommended): [dart.dev/get-dart](https://dart.dev/get-dart)

```bash
git clone https://github.com/SheikhMahin/SmartBank_Bangladesh.git
cd SmartBank_Bangladesh
```

---

## 6. Configuration & Environment Setup

No `.env` file, API keys, or external database configuration is required. All account state is stored in memory during execution.

---

## 7. Running the Project

```bash
dart run main.dart
```

---

## 8. Visual Previews

CLI output only — no graphical UI or screenshots are included in this repository.

---

## 9. Roadmap / Planned Enhancements

*The items below are potential future extensions and are **not** currently implemented in the codebase:*

- Add interactive CLI menu prompts (`dart:io`) for user-driven deposits, withdrawals, and transfers.
- Add `pubspec.yaml` and unit tests (`package:test`) covering maturity edge cases and minimum-balance transfers.
- Add JSON/file-based transaction ledger persistence and remove stray `TXT.txt` / add a Dart `.gitignore`.

---

## 10. License

No license file is currently included in this repository. Contact the repository owner before commercial reuse.
