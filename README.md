<div align="center">
  <img src="assets/header.svg" alt="C++ Mini Projects — two console applications built while learning the fundamentals" width="100%" />
</div>

![CI](https://github.com/david-tarek/cpp-mini-projects/actions/workflows/ci.yml/badge.svg)

Two small console applications built while learning C++ fundamentals. Both are intentionally simple, compile with C++17, and run from the terminal.

## Projects

| # | Project | What it does | Concepts |
| --- | --- | --- | --- |
| 01 | [Personal Finance Calculator](./01-personal-finance-calculator/) | Computes total expenses, remaining money, and whether the month is saving, balanced, or overspending | Input, arithmetic, conditionals |
| 02 | [Simple Store Management System](./02-Simple%20Store%20Management%20System/) | Menu-driven inventory: display, search, most expensive product, inventory value, update quantity or price, and available products | Structs, fixed arrays, loops, switch |

## Build and run

Each project is a single source file. Compile from the repository root:

```bash
g++ -std=c++17 "01-personal-finance-calculator/Personal Finance Mini Calculator.cpp" -o finance
./finance
```

```bash
g++ -std=c++17 "02-Simple Store Management System/Simple Store Management System.cpp" -o store
./store
```

On Windows, use `.exe` output names:

```powershell
g++ -std=c++17 "01-personal-finance-calculator/Personal Finance Mini Calculator.cpp" -o finance.exe
.\finance.exe
```

## Sample sessions

### Personal Finance Calculator

```text
Enter the Monthly Income: 5000
Enter the expenses of the Rent: 1500
Enter the expenses of the Food: 800
Enter the expenses of the Transportation: 400
Enter the expenses of the Other Expenses: 300
The Total Expenses: 3000
The Remaining Money: 2000
You are saving
```

If the remaining money is exactly zero, the program prints `You are Balanced`. If it is negative, it prints `You are Overspending`.

### Simple Store Management System

The program reads the number of products first, then one record per product (`ID`, name, price, quantity). After that it displays the menu and processes choices until option 8 is selected.

```text
Input
2
101 Pen 1.5 10
102 Notebook 3 5
1
4
8
```

The menu is reprinted before each choice. The relevant output for the input above is:

```text
ID: 101
Name: Pen
Price: 1.5
Quantity: 10
------------------
ID: 102
Name: Notebook
Price: 3
Quantity: 5
------------------
Total Inventory Value: 30
Goodbye!
```

The menu options are:

| Option | Action |
| ---: | --- |
| 1 | Display all products |
| 2 | Search for a product by ID |
| 3 | Show the most expensive product |
| 4 | Calculate total inventory value |
| 5 | Update a product quantity |
| 6 | Update a product price |
| 7 | Display products with quantity greater than zero |
| 8 | Exit |

## Repository layout

```text
cpp-mini-projects/
├── 01-personal-finance-calculator/
│   ├── README.md
│   └── Personal Finance Mini Calculator.cpp
├── 02-Simple Store Management System/
│   ├── README.md
│   └── Simple Store Management System.cpp
├── assets/header.svg
└── README.md
```

## Current limitations

- Input validation is minimal. Both programs assume numeric input, and the store assumes a valid product count and valid menu choices.
- The store uses a fixed `Product arr[100]` array, so it supports at most 100 products.
- Product names are read with `cin >> name`, so a name cannot contain spaces.
- Neither program saves data between runs.
- The store prints the full menu before every choice, which makes long sessions verbose.

These are learning projects, not production inventory or finance systems.

## Roadmap

- Add input validation and clearer error messages.
- Replace the fixed array with `std::vector`.
- Split the store code into functions or a small class.
- Add file persistence for products and monthly expenses.
- Add focused tests for calculations and menu paths.

## License

Original code in this repository is released under the [MIT License](./LICENSE).

Copyright (c) 2026 David Tarek.

## Related work

- [C++ Problem Solving](https://github.com/david-tarek/cpp-problem-solving) — standalone fundamentals and Codeforces practice.
- [College Programming Sheets](https://github.com/david-tarek/college-programming-sheets) — COMP 205 OOP solutions and study notes.
