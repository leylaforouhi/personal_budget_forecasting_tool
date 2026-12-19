.
import json
from pathlib import Path
from datetime import datetime

DATA_FILE = Path("budget_data.json")


def load_data():
    if not DATA_FILE.exists():
        return {"transactions": []}

    try:
        data = json.loads(DATA_FILE.read_text(encoding="utf-8"))
        if isinstance(data, dict) and isinstance(data.get("transactions"), list):
            return {
                "transactions": [
                    item for item in data["transactions"]
                    if isinstance(item, dict)
                    and isinstance(item.get("amount"), (int, float))
                    and item["amount"] > 0
                    and item.get("type") in ("income", "expense")
                ]
            }
    except (json.JSONDecodeError, OSError):
        print("Warning: Could not load saved data.")

    return {"transactions": []}


def save_data(data):
    DATA_FILE.write_text(
        json.dumps(data, indent=4),
        encoding="utf-8"
    )


def next_id(transactions):
    return max(
        (
            item.get("id", 0)
            for item in transactions
            if isinstance(item.get("id"), int)
        ),
        default=0
    ) + 1


def add_transaction(data):
    transaction_type = input("Type (income/expense): ").strip().lower()

    if transaction_type not in ("income", "expense"):
        print("Invalid transaction type.")
        return

    category = input("Category: ").strip()
    description = input("Description: ").strip()

    if not category:
        print("Category cannot be empty.")
        return

    try:
        amount = float(input("Amount: "))
        if amount <= 0:
            print("Amount must be greater than zero.")
            return
    except ValueError:
        print("Please enter a valid amount.")
        return

    transaction = {
        "id": next_id(data["transactions"]),
        "date": datetime.now().strftime("%Y-%m-%d"),
        "type": transaction_type,
        "category": category,
        "description": description,
        "amount": amount
    }

    data["transactions"].append(transaction)
    save_data(data)
    print("Transaction saved successfully.")


def calculate_totals(transactions):
    income = sum(
        item["amount"] for item in transactions
        if item.get("type") == "income"
    )

    expenses = sum(
        item["amount"] for item in transactions
        if item.get("type") == "expense"
    )

    return income, expenses


def show_summary(data):
    income, expenses = calculate_totals(data["transactions"])
    balance = income - expenses

    print("\nBUDGET SUMMARY")
    print(f"Total income: ${income:.2f}")
    print(f"Total expenses: ${expenses:.2f}")
    print(f"Current balance: ${balance:.2f}")

    if income > 0:
        savings_rate = (balance / income) * 100
        print(f"Savings rate: {savings_rate:.1f}%")

    if balance < 0:
        print("Warning: Expenses exceed income.")


def category_analysis(data):
    totals = {}

    for item in data["transactions"]:
        if item.get("type") == "expense":
            category = item.get("category", "Uncategorized")
            totals[category] = totals.get(category, 0) + item["amount"]

    if not totals:
        print("No expense records available.")
        return

    print("\nEXPENSES BY CATEGORY")
    for category, amount in sorted(
        totals.items(),
        key=lambda entry: entry[1],
        reverse=True
    ):
        print(f"{category}: ${amount:.2f}")


def forecast(data):
    transactions = data["transactions"]
    income, expenses = calculate_totals(transactions)

    if not transactions:
        print("Add transactions before creating a forecast.")
        return

    net = income - expenses
    monthly_change = net

    try:
        months = int(input("Number of months to forecast: "))
        if months < 1 or months > 120:
            print("Enter a number between 1 and 120.")
            return
    except ValueError:
        print("Please enter a valid whole number.")
        return

    print("\nBALANCE FORECAST")
    for month in range(1, months + 1):
        projected = net * month
        print(f"Month {month}: ${projected:.2f}")

    print(
        "Note: This simple estimate assumes future monthly income "
        "and expenses remain similar to the recorded totals."
    )


def show_transactions(data):
    if not data["transactions"]:
        print("No transactions recorded.")
        return

    print("\nTRANSACTION HISTORY")
    for item in sorted(
        data["transactions"],
        key=lambda entry: entry.get("date", ""),
        reverse=True
    ):
        print(
            f"ID: {item.get('id')} | "
            f"{item.get('date')} | "
            f"{item.get('type')} | "
            f"{item.get('category')} | "
            f"${item.get('amount', 0):.2f}"
        )


def main():
    data = load_data()

    while True:
        print("\nPERSONAL BUDGET FORECASTING TOOL")
        print("1. Add transaction")
        print("2. View budget summary")
        print("3. Analyze expense categories")
        print("4. Forecast future balance")
        print("5. View transaction history")
        print("6. Exit")

        choice = input("Choose an option: ").strip()

        if choice == "1":
            add_transaction(data)
        elif choice == "2":
            show_summary(data)
        elif choice == "3":
            category_analysis(data)
        elif choice == "4":
            forecast(data)
        elif choice == "5":
            show_transactions(data)
        elif choice == "6":
            print("Goodbye!")
            break
        else:
            print("Invalid option. Please try again.")


if __name__ == "__main__":
    main()
