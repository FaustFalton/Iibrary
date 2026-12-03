# 📚 Library Management

A small library management system built with **object-oriented JavaScript** — no frameworks, no build step.

**▶ Live demo:** [your-app.vercel.app](https://your-app.vercel.app) <!-- replace after deploying -->

![Screenshot](docs/screenshot.png)

## Features

- **Catalog** of books, magazines and DVDs, with search and filter by type
- **Members**: students (3 items, 50% off late fees) and staff (5 items)
- **Loans**: borrow and return items; due dates depend on the item type
- **Late fees** calculated automatically from the item's daily rate and the member's discount
- **Business rules**: no double borrowing, borrow limits, members with overdue items are blocked
- **Simulated "today" date** to demo due dates and late fees
- Data saved in the browser with `localStorage`

## OOP design

```
LibraryItem (abstract)          Member (abstract)
├── Book      14 days · 5,000₫  ├── StudentMember  limit 3 · 50% fee discount
├── Magazine   7 days · 3,000₫  └── StaffMember    limit 5
└── DVD        3 days · 10,000₫

Loan  ── has a LibraryItem + a Member (composition)
Library  ── service class: holds items, members, loans and all business rules
Storage  ── saves / loads JSON in localStorage
```

| Principle | Where it is used |
|---|---|
| **Abstraction** | `LibraryItem` and `Member` cannot be created directly; subclasses must implement `getLoanDays()`, `getLateFeePerDay()`, `getBorrowLimit()` |
| **Encapsulation** | Item availability is a private field (`#available`) that only changes through `markBorrowed()` / `markReturned()`; `Library` keeps its collections in private `#items`, `#members`, `#loans` |
| **Inheritance** | `Book`, `Magazine`, `DVD` extend `LibraryItem`; `StudentMember`, `StaffMember` extend `Member` |
| **Polymorphism** | `Loan.calculateLateFee()` calls `item.getLateFeePerDay()` and `member.getFeeDiscount()` without knowing the concrete classes |
| **Factory pattern** | `createItem()` / `createMember()` rebuild the right subclass from saved JSON |
| **Separation of concerns** | Business logic (`Library`) has no DOM code, so it is unit-tested in Node |

## Project structure

```
├── index.html
├── styles.css
├── js/
│   ├── app.js               # UI: rendering and event handling
│   ├── seed.js              # demo data
│   ├── models/
│   │   ├── LibraryItem.js   # abstract base class
│   │   ├── items.js         # Book, Magazine, DVD + factory
│   │   ├── members.js       # Member, StudentMember, StaffMember + factory
│   │   └── Loan.js          # due date and late fee logic
│   └── services/
│       ├── Library.js       # business rules
│       └── Storage.js       # localStorage wrapper
└── tests/library.test.mjs   # unit tests (Node built-in test runner)
```

## Run locally

ES modules need a local server (opening the file directly will not work):

```bash
npx serve .          # or: python -m http.server
```

Run the tests (Node 18+):

```bash
npm test
```

## Deploy

Deployed on **Vercel** as a static site — no build command needed.

## Tech

HTML · CSS · JavaScript (ES2022 classes, private fields, modules) · Node test runner
