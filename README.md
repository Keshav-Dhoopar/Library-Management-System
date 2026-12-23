# 📚 Library Management System

> A tiny library that lives in your terminal: add books to the shelf, issue them out, and take them back when they return.

A beginner Python project that models the core circulation loop of a library — the same add → issue → return cycle a real desk runs all day — using a command-line menu and plain Python lists. Small on purpose: the goal was to practise structuring a multi-file program around a real-world workflow.

## What it does

From a simple numbered menu you can:

1. **Add Book** — put a new title on the shelf
2. **Show Book** — list every title currently available
3. **Issue Book** — lend a title out (it moves off the available shelf)
4. **Return Book** — bring an issued title back onto the shelf
5. **Exit** — close the program

Titles are stored in uppercase, so searching is forgiving about how you type them: adding `dune` and later issuing `Dune` still finds the same book. If you try to issue a book that isn't on the shelf, the program tells you it isn't available instead of crashing.

## Run it

You'll need Python 3. There are no dependencies to install.

```bash
git clone https://github.com/Keshav-Dhoopar/Library-Management-System.git
cd Library-Management-System
python main.py
```

> On some systems the command is `python3 main.py` instead.

## Example session

```text
1. Add Book
2. Show Book
3. Issue Book
4. Return Book
5. Exit
Enter your choice: 1
Enter the Book name to add: Dune
Book Added: DUNE

1. Add Book
2. Show Book
3. Issue Book
4. Return Book
5. Exit
Enter your choice: 3
Enter book name: dune
Book assigned successfully

1. Add Book
2. Show Book
3. Issue Book
4. Return Book
5. Exit
Enter your choice: 2
Book not available
```

(The shelf is empty at that point because the only copy of *Dune* is out on loan — return it with option 4 and it reappears.)

## How it works

Two shared lists in `utils.py` hold the entire state of the library:

- `books` — titles currently on the shelf
- `issue_books` — titles currently out on loan

Issuing a book moves its title from `books` to `issue_books`; returning it moves it back. Each operation lives in its own module and imports those shared lists, so every part of the program sees the same shelf.

## Project structure

| File | What it does |
| --- | --- |
| `main.py` | The menu loop that ties everything together |
| `utils.py` | The shared in-memory storage (`books`, `issue_books`) |
| `add_books.py` | `add()` — adds a title to the shelf |
| `show_books.py` | `show()` — lists available titles |
| `issue_book.py` | `issue()` — lends a title out |
| `return_book.py` | `return_book()` — accepts a title back |

## Concepts practised

- **Modular programming** — one file per operation, sharing state through a common module
- **Lists as a data model** — membership checks, `append`, and `remove` to simulate circulation
- **String normalisation** — `.upper()` so title matching is case-insensitive
- **Menu-driven CLI design** — a `while True` loop with numbered choices
- **Guarding edge cases** — issuing or showing books when the shelf is empty

## Honest limitations

- **Nothing is saved.** The library lives in memory only, so all books disappear when the program exits. Every run starts with empty shelves.
- Books are just titles — no author, ISBN, or multiple copies of the same book.
- There's no record of *who* borrowed a book or when it's due back.
- The menu expects a number; typing a letter will raise an error.

## Natural next steps

- [ ] Persist the catalogue to a file (JSON or SQLite) so it survives restarts
- [ ] Store richer book records — author, copies available, borrower, due date
- [ ] Search by partial title instead of exact match
- [ ] Validate menu input so typos don't crash the program
- [ ] A friendlier message when returning a book that was never issued

## Author

**Keshav Dhoopar** — AI & Data Science undergraduate, building strong programming foundations in Python and C++.
