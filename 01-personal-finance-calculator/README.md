# Personal Finance Calculator

A small console program that calculates monthly expenses, remaining money, and a simple saving status.

## How it works

The program asks for five values:

1. Monthly income
2. Rent
3. Food
4. Transportation
5. Other expenses

It then calculates:

```text
total expenses = rent + food + transportation + other expenses
remaining money = monthly income - total expenses
```

The final message depends on the remaining amount:

- Greater than zero: `You are saving`
- Exactly zero: `You are Balanced`
- Less than zero: `You are Overspending`

## Build and run

From the repository root:

```bash
g++ -std=c++17 "01-personal-finance-calculator/Personal Finance Mini Calculator.cpp" -o finance
./finance
```

On Windows:

```powershell
g++ -std=c++17 "01-personal-finance-calculator/Personal Finance Mini Calculator.cpp" -o finance.exe
.\finance.exe
```

## Sample session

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

## Limitations

- All values are read as `double`; non-numeric input is not handled.
- Expenses are treated as positive values. The program does not reject negative input.
- The output uses the default floating-point formatting.
- There is no persistence between runs.

## Possible improvements

- Validate that each input is numeric and non-negative.
- Format currency values with fixed decimal places.
- Store monthly records in a file.
- Add a small summary table for each expense category.

## Back to the collection

[Return to the C++ Mini Projects README](../README.md)
