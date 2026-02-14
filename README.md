# ☕ OOP Coffee Machine

A Python-based console application that simulates the operations of a commercial coffee machine. This project was built to demonstrate **Object-Oriented Programming (OOP)** principles, separating concerns into distinct classes for menu management, coffee processing, and monetary transactions.

## 📂 Project Structure

The project is organized into modular classes, each handling a specific responsibility:

* **`main.py`**: The entry point of the application. It orchestrates the flow between the menu, the coffee maker, and the money machine.
* **`menu.py`**: Manages the `Menu` and `MenuItem` classes. It handles the available drink options (Espresso, Latte, Cappuccino) and their ingredients.
* **`coffee_maker.py`**: Contains the `CoffeeMaker` class. It manages resources (water, milk, coffee) and handles the actual brewing process.
* **`money_machine.py`**: Contains the `MoneyMachine` class. It handles currency processing, accepts coins, calculates change, and tracks profits.

## 🚀 Features

* **Drink Menu**: Users can choose between Espresso, Latte, and Cappuccino.
* **Resource Management**: The machine checks if enough ingredients (water, milk, coffee) are available before processing an order.
* **Coin Processing**: Accepts coins (quarters, dimes, nickels, pennies) and calculates the total value.
* **Transaction Handling**: Verifies if the payment is sufficient and provides change if necessary.
* **Maintenance Mode**: Includes hidden reporting features to check current resource levels and profit.

## 🛠️ Technologies Used

* **Language**: Python 3.14
* **Concepts**: OOP (Classes, Objects, Inheritance), Modular Programming

## 💻 Installation & Usage

1.  **Clone the repository**
    ```bash
    git clone https://github.
