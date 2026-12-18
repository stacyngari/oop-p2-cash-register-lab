
# Cash Register - OOP Part 2

## Description

This project is a simple cash register application built using Python and Object-Oriented Programming.

The CashRegister class allows users to add items, calculate totals, apply discounts and cancel the most recent transaction.

## Features

- Initialize a cash register with an optional discount.
- Add items with their prices and quantities.
- Automatically calculate the total price.
- Apply percentage discounts.
- Keep a record of previous transactions.
- Void the most recent transaction.
- Validate discounts between 0 and 100.

## Technologies Used

- Python
- Pytest
- Git and GitHub

## Project Structure

```text
oop-p2-cash-register-lab/
├── lib/
│   ├── cash_register.py
│   └── testing/
│       └── cash_register_test.py
└── README.md
```

## How to Run

Clone the repository:

```bash
git clone https://github.com/stacyngari/oop-p2-cash-register-lab.git
```

Move into the project directory:

```bash
cd oop-p2-cash-register-lab
```

Install the project dependencies using Pipenv:

```bash
pipenv install
```

## Running Tests

Run the tests using:

```bash
pipenv run pytest -v
```

All 14 tests passed successfully.

## Screenshot

The screenshot below shows the completed project tests.

![Cash Register Tests Passed](screenshots/tests-passed.png)

## Author

Stacy
