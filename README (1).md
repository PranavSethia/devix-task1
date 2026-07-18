# 🏦 Lotus Bank Management System

A complete **console-based Bank Management System** built in core Java, simulating real-world
retail banking operations with full file-based persistence, layered architecture, and robust
exception handling throughout.

No external database or third-party libraries are required — just a JDK. Every account,
transaction, and admin credential is safely persisted to disk using Java serialization, so your
data survives program restarts.

---

## ✨ Features

| Area | Capability |
|---|---|
| **Account Management** | Open Savings or Current accounts with a unique, auto-generated Account ID (`LTB0000001`, ...) |
| **Transactions** | Deposit, Withdraw, and Fund Transfer between any two accounts |
| **Enquiry** | Instant balance enquiry |
| **Statements** | Mini statement (last 5 transactions) and full transaction history, with export to a `.txt` file |
| **Account Maintenance** | Update phone/email/address, change PIN, close account (with balance settlement) |
| **Admin Console** | Separate authenticated admin panel: view/search all accounts, assisted account opening, force-close accounts, system-wide ledger, bank-wide summary reports, change admin password |
| **Security** | PINs and the admin password are never stored in plain text — everything is SHA-256 hashed |
| **Persistence** | 100% File I/O based (Java object serialization) — no database server needed |
| **Validation & Errors** | Custom checked exceptions and input validators guard every operation; the app never crashes on bad input |
| **Two account products** | **Savings** (₹1,000 minimum balance, 4% p.a. illustrative interest) and **Current** (₹5,000 overdraft limit, no interest) — implemented via OOP inheritance/polymorphism |

---

## 🏗️ Architecture

The project follows a clean, layered design so it's easy to read, extend, or port to a real
database later:

```
com.lotus.bank
├── Main.java                 Application entry point — wires everything together
├── model/                    Plain data classes (Serializable)
│   ├── Account.java           abstract base (holder info, balance, status, PIN hash)
│   ├── SavingsAccount.java     extends Account — min-balance rule + interest
│   ├── CurrentAccount.java     extends Account — overdraft rule
│   ├── AccountType.java / AccountStatus.java / TransactionType.java   (enums)
│   ├── Transaction.java       immutable ledger entry
│   └── Admin.java             admin credentials
├── exception/                 Custom checked exceptions
│   ├── AccountNotFoundException.java
│   ├── InsufficientBalanceException.java
│   ├── InvalidInputException.java
│   ├── AccountClosedException.java
│   └── AuthenticationException.java
├── service/                   Business logic layer
│   ├── BankService.java       account lifecycle, deposit/withdraw/transfer, statements
│   └── AuthService.java       admin login + account PIN verification
├── util/                      Cross-cutting helpers
│   ├── FileManager.java       all File I/O / serialization persistence
│   ├── IdGenerator.java       unique Account ID / Transaction ID generation
│   ├── HashUtil.java          SHA-256 one-way hashing for PINs & passwords
│   ├── Validator.java         centralized input validation rules
│   └── InputHelper.java       safe, retry-until-valid console input reading
└── ui/
    └── ConsoleApp.java        all console menus (main / customer / admin flows)
```

**Design principles applied:**
- **OOP** — `Account` is abstract; `SavingsAccount`/`CurrentAccount` override
  `availableForWithdrawal()` polymorphically, so withdrawal/transfer logic in `BankService`
  doesn't need `if/else` branching on account type.
- **Separation of concerns** — UI never touches files directly; persistence never touches
  console I/O; business rules live only in the service layer.
- **Defensive programming** — every public service method validates its inputs and throws a
  specific checked exception on failure; the UI layer catches these and prints a friendly
  message instead of letting the program crash.
- **Data hiding** — the `Account` PIN hash and `Admin` password hash are private and only
  ever compared, never printed or logged.

---

## 💾 Persistence: File I/O (with a note on swapping in JDBC/MySQL)

The system fulfills the "File I/O or JDBC (MySQL)" requirement using **File I/O** via Java
serialization, chosen so the project runs anywhere with zero setup (no MySQL server, driver,
schema, or connection string required):

```
data/
├── accounts.dat        Map<AccountId, Account>   — serialized
├── transactions.dat    List<Transaction>         — serialized
├── admin.dat           Admin credentials         — serialized
├── counter.dat         next Account ID sequence  — plain text
└── statements/         exported .txt statements
```

All reads/writes go through the single `FileManager` class. Because persistence is isolated
behind this one class, migrating to JDBC/MySQL later only requires rewriting `FileManager`'s
method bodies (`loadAccounts`, `saveAccounts`, `loadTransactions`, `saveTransactions`, ...) to
run SQL against a `accounts` / `transactions` / `admin` schema instead of reading/writing
`.dat` files — **no other class needs to change**, since `BankService` and `ConsoleApp` only
depend on `FileManager`'s public method signatures, not its implementation.

---

## 🚀 Getting Started

### Prerequisites
- JDK 17 or later (tested on JDK 21)

### Run it

**Linux / macOS**
```bash
./run.sh
```

**Windows**
```bat
run.bat
```

### Or manually
```bash
find src -name "*.java" > sources.txt
javac -d out @sources.txt
java -cp out com.lotus.bank.Main
```

The `data/` folder is created automatically next to wherever you run the app from — delete it
any time to reset the bank to a blank slate.

---

## 🔑 Default Admin Login

| Username | Password |
|---|---|
| `admin` | `admin@123` |

You'll be reminded on startup to change this from **Admin Menu → Change Admin Password**.

---

## 📋 Menu Map

```
MAIN MENU
 1. Open a New Account          (Savings or Current, self-service)
 2. Customer Login               → Account ID + PIN
 3. Admin Login                  → Username + Password
 4. Exit

CUSTOMER MENU (after login)
 1. Deposit
 2. Withdraw                     (PIN re-confirmed)
 3. Transfer Funds               (PIN re-confirmed)
 4. Balance Enquiry
 5. Mini Statement (last 5)
 6. Full Transaction History     (optional export to .txt)
 7. Update Contact Details
 8. Change PIN
 9. Close My Account
10. Logout

ADMIN MENU (after login)
 1. View All Accounts
 2. View Account Details
 3. Search Accounts by Name
 4. Open a New Account (assisted)
 5. Deposit to an Account
 6. Force-Close an Account (with payout)
 7. View Full Statement for an Account
 8. View System-Wide Transaction Ledger
 9. Bank Summary / Reports
10. Change Admin Password
11. Logout
```

---

## 🛡️ Exception Handling

Every operation that can fail throws a specific, checked exception rather than a generic
`Exception`, so the calling code (and you, if you extend it) always knows exactly what went
wrong:

| Exception | Thrown when |
|---|---|
| `InvalidInputException` | Name/phone/email/PIN/amount fails validation rules |
| `AccountNotFoundException` | The supplied Account ID doesn't exist |
| `AccountClosedException` | Operation attempted on a closed account |
| `InsufficientBalanceException` | Withdrawal/transfer exceeds available limit (balance − min-balance for Savings, balance + overdraft for Current), or closure is attempted with a non-zero balance and no payout confirmation |
| `AuthenticationException` | Wrong PIN or wrong admin credentials |

The console layer wraps every menu action in `try/catch`, prints a clear, non-technical error
message, and safely returns to the menu — the application never terminates unexpectedly on bad
input (invalid numbers, wrong PINs, non-existent accounts, etc. have all been tested).

---

## 🧪 Business Rules Implemented

- **Savings Account**: minimum opening balance ₹1,000; minimum running balance ₹1,000
  (withdrawals/transfers that would breach this are declined).
- **Current Account**: minimum opening balance ₹2,000; ₹5,000 overdraft limit (balance is
  allowed to go negative down to −₹5,000).
- **Unique Account IDs**: format `LTB0000001`, sequential and persisted so IDs never collide,
  even across restarts.
- **PIN security**: 4-digit PIN, SHA-256 hashed, required to withdraw, transfer, change PIN,
  or close an account. Deposits and balance enquiry don't require the PIN (as at a real
  deposit counter), but logging in as a customer always does.
- **Account closure**: if the balance isn't zero, the system asks for explicit confirmation
  before paying it out and closing the account — no silent data loss.
- **Every transaction is logged immutably** (account opening, deposits, withdrawals, transfer
  legs on both accounts, and closure) with a timestamp and running balance, forming a full
  audit trail viewable per-account or bank-wide (admin).

---

## 📦 What's in this ZIP

```
bank-management-system/
├── README.md
├── run.sh / run.bat
├── .gitignore
└── src/main/java/com/lotus/bank/   (all source files described above)
```

No compiled `.class` files or sample `data/` are included — the app builds and creates its own
fresh data store on first run.

---

## 🔮 Possible Extensions

- Swap `FileManager` for a JDBC/MySQL implementation (schema noted above).
- Add interest calculation/crediting as a scheduled job for Savings accounts.
- Add a Swing/JavaFX GUI on top of the existing `BankService`/`AuthService` layer — the UI
  layer is fully decoupled from business logic, so this needs no service-layer changes.
- Multi-currency support, joint accounts, cheque-book/passbook simulation.

---

Built as a demonstration of layered OOP design, exception handling, and file-based persistence
in core Java — no frameworks required.
