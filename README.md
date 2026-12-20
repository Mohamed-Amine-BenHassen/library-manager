# Library Manager

A command-line library system in **Java 17** with an **SQLite** database, using plain JDBC and no framework.
It keeps track of books, members and loans, and it checks the borrowing rules before it writes anything to the database.

I built it to practise JDBC, SQL and a clean layered architecture. It is the base for a planned Spring Boot REST API version (see [Roadmap](#roadmap)).

## Features

- Add and list **books** and **members**, or look either up by ID
- **Borrow** a book. The service checks that:
  - the book exists
  - the member exists
  - the book isn't already on loan
- **Return** a book. This closes the open loan and marks the book as available again
- **Loan period of 14 days.** The due date is set automatically when a book is borrowed
- **Active loans** shown with book titles and member names instead of raw IDs, through a `JOIN` across three tables

## Tech Stack

| | |
|---|---|
| Language | Java 17 |
| Build | Maven |
| Database | SQLite through [`sqlite-jdbc`](https://github.com/xerial/sqlite-jdbc) |
| Data access | Plain JDBC (`PreparedStatement`, try-with-resources) |

## Architecture

```
src/main/java/com/library/
├── Main.java              CLI menu and user input
├── db/
│   └── DatabaseManager    connection and table creation
├── model/
│   ├── Book
│   ├── Member
│   └── Loan
├── repository/            all SQL lives here, one class per table
│   ├── BookRepository
│   ├── MemberRepository
│   └── LoanRepository
└── service/
    └── LibraryService     borrowing and return rules
```

```mermaid
flowchart LR
    Main["Main (CLI)"] --> Service[LibraryService]
    Main --> Repos[Repositories]
    Service --> Repos
    Repos --> DB[(SQLite)]
```

Each layer has one job. The menu only reads input and prints results, the service holds the business rules, and the repositories are the only code that writes SQL.
Because of this split, the planned REST API can reuse the service and repository layers and only needs a new front layer.

## Database Schema

```mermaid
erDiagram
    BOOKS ||--o{ LOANS : "is borrowed in"
    MEMBERS ||--o{ LOANS : "borrows"
    BOOKS {
        int id PK
        text title
        text author
        int year
        int available
    }
    MEMBERS {
        int id PK
        text name
        text email UK
    }
    LOANS {
        int id PK
        int book_id FK
        int member_id FK
        text borrowed_on
        text due_date
        text returned_on
    }
```

A loan with `returned_on = NULL` is still active. The tables are created on the first run if they don't exist yet.

## Getting Started

**Requirements:** JDK 17 or newer, and Maven.

```bash
git clone https://github.com/Mohamed-Amine-BenHassen/library-manager.git
cd library-manager
mvn compile exec:java -Dexec.mainClass=com.library.Main
```

You can also open the project in IntelliJ IDEA and run `Main`.
On the first run the program creates `library.db` in the working directory. That file is git-ignored.

When it starts, the program shows this menu:

```
Library Management System
1. Add Book
2. List All Books
3. Borrow Book
4. Return Book
5. List All Members
6. Add Member
7. get Book by ID
8. get Member by ID
9. List Active Loans
0. Exit
```

## Design Decisions

- **`PreparedStatement` for every query that takes user input.** Input is bound as parameters and never joined into the SQL string, which prevents SQL injection.
- **try-with-resources** for every connection and statement, so database resources are always closed.
- **Business rules in the service layer.** `LibraryService` checks a borrow request before any repository writes, so the repositories stay simple data access.
- **Dates stored as ISO-8601 text** (`2026-12-20`). This is SQLite's recommended format, and it sorts and compares correctly as text.

## Known Limitations

This is a learning project. These are the gaps I know about:

- Typing a letter at a number prompt crashes the program with an `InputMismatchException`
- Borrowing a book writes to the `loans` and `books` tables in two separate steps, not one transaction
- There are no automated tests yet

## Roadmap

- [ ] Validate input so a wrong entry can't crash the menu
- [ ] Search books by title or author
- [ ] Show overdue loans
- [ ] Unit tests with JUnit 5
- [ ] **Spring Boot REST API** with a simple web frontend, deployed online
