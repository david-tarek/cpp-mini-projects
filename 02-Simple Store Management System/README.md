# Simple Store Management System

A menu-driven console program for a small inventory. It stores products in a fixed array and supports display, search, price and quantity updates, and basic inventory reports.

## Input order

The program reads input without prompts:

1. The number of products (`N`).
2. `N` product records, each in the order `ID name price quantity`.
3. Menu choices until option `8` is selected.

Product names cannot contain spaces because they are read with `cin >> name`.

## Menu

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

Inventory value is calculated as:

```text
sum of (price × quantity) for every product
```

## Build and run

From the repository root:

```bash
g++ -std=c++17 "02-Simple Store Management System/Simple Store Management System.cpp" -o store
./store
```

On Windows:

```powershell
g++ -std=c++17 "02-Simple Store Management System/Simple Store Management System.cpp" -o store.exe
.\store.exe
```

## Sample session

Input:

```text
2
101 Pen 1.5 10
102 Notebook 3 5
1
3
4
8
```

Selected output:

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
ID: 102
Name: Notebook
Price: 3
Quantity: 5
------------------
Total Inventory Value: 30
Goodbye!
```

The full menu is printed before every choice; it is omitted from the selected output above for readability.

## Limitations

- The product array is fixed at 100 entries.
- `N` is not validated. A value above 100 or below zero is not handled safely.
- Menu choices are not validated beyond the `default` case.
- Product names cannot contain spaces.
- Updating a quantity or price assumes the product ID exists; otherwise the program prints `Product Not Found`.
- Data is not saved between runs.

## Possible improvements

- Validate `N` and every menu choice.
- Replace the fixed array with `std::vector`.
- Read product names with `getline`.
- Add file persistence.
- Split the menu actions into separate functions.
- Add tests for each menu path.

## Back to the collection

[Return to the C++ Mini Projects README](../README.md)
