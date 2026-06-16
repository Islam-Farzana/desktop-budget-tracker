# desktop-budget-tracker

Making money is hard, managing money is even harder. The Budget Tracker Application is a cutting-edge personal finance management utility built using Python, designed to help users precisely track their daily expenses, income, and savings. 

Created as a lightweight, stand-alone application, it requires no complex software installations or reliance on cloud services. By integrating libraries such as Tkinter, Pandas, and Matplotlib, it achieves a perfect balance between functionality and user-friendliness for both beginners and experienced users.

## 🚀 Key Features

* **User-Friendly Interface:** Employs a scrollable and responsive GUI with an intuitive layout featuring overview, transaction addition, transaction history, and detailed view sections.
* **Comprehensive Financial Tracking:** Add transactions categorized as Income, Expense, or Savings, specifying details like category, amount, and date. The system dynamically calculates total balance, monthly income, monthly expenses, and total savings.
* **Trend Visualizations:** Visualize financial trends for income, expenses, or savings on a daily, monthly, or yearly basis using interactive line graphs.
* **Category Breakdown:** Display category breakdowns for expenses and income sources using dynamic pie charts.
* **Savings Management:** Savings are tracked separately and do not inflate the total balance calculation. Securely transfer money from savings back to your primary balance with built-in validations.
* **Data Persistence & Privacy:** All transactions are automatically stored locally in a CSV file (`budget_data.csv`), ensuring data privacy and long-term continuity without relying on external databases.

## 🛠️ Application Architecture & Technology Stack

The application uses a Class-Based Design and is encapsulated within the `BudgetTrackerApp` class. 

* **Language:** Python
* **GUI Framework:** Tkinter
* **Data Storage & Handling:** CSV and Pandas
* **Data Visualization:** Matplotlib

## ⚙️ Setup and Installation

1. Ensure you have Python installed on your machine.
2. Clone this repository to your local machine.
3. Install the required dependencies by running the following command in your terminal:
   `pip install pandas matplotlib`
4. Run the application:
   `python main.py`
   *(Note: If your main executable file has a different name, replace `main.py` accordingly).*

## 📖 User Guide

### 1. Adding a Transaction
Navigate to the **Add Transaction** section. Select a transaction type (Income, Expense, or Savings), enter the category, amount, and date, then click "Add Transaction" to save the entry.

### 2. Viewing Transactions
Access the **Transaction List** section to view all recorded entries. They are easily distinguishable via color-coding (Green for Income, Red for Expense, Blue for Savings).

### 3. Detailed Financial Insights
In the **Detailed View** section, you can explore earnings details, expense details, and savings details to generate charts or execute savings transfers.

## 🔮 Future Enhancements

* **Advanced Analytics:** Incorporating machine learning algorithms to predict financial trends or provide tailored budgeting recommendations.
* **Database & Cloud Integration:** Moving beyond CSV files to support multi-user functionality and automated cross-device data syncing.
* **Gamification & Notifications:** Alerting users about approaching spending limits and rewarding them for meeting savings goals.
