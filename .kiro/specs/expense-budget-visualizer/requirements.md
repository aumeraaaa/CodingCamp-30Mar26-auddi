# Requirements Document

## Introduction

The Expense & Budget Visualizer is a single-file web application (HTML/CSS/JS) that allows users to track personal income and expenses, view a running total balance, manage a transaction list, and visualize spending by category using a pie chart. All data persists across page refreshes via localStorage. The app is responsive and works on both desktop and mobile browsers.

## Glossary

- **App**: The Expense & Budget Visualizer single-file web application
- **Transaction**: A single financial entry with a name, amount, category, and sign (positive = income, negative = expense)
- **Balance**: The computed sum of all transaction amounts (positive = net income, negative = net expense)
- **Category**: One of three predefined spending labels: Food, Transport, or Fun
- **Chart**: The Chart.js pie chart displaying total spending per category
- **Transaction_List**: The rendered list of all saved transactions shown in the UI
- **Form**: The Add Transaction input form containing name, amount, category, and submit button
- **LocalStorage**: The browser's Web Storage API used to persist transaction data

## Requirements

### Requirement 1: Display Total Balance

**User Story:** As a user, I want to see my current total balance prominently, so that I can quickly understand my financial position.

#### Acceptance Criteria

1. THE App SHALL display a "TOTAL BALANCE" card at the top of the page showing the computed Balance value.
2. WHEN the Balance is zero or positive, THE App SHALL render the balance amount in blue.
3. WHEN the Balance is negative, THE App SHALL render the balance amount in red.
4. WHEN any Transaction is added or deleted, THE App SHALL recalculate and re-render the Balance immediately.

---

### Requirement 2: Add Transaction

**User Story:** As a user, I want to add a new transaction with a name, amount, and category, so that I can record my income and expenses.

#### Acceptance Criteria

1. THE Form SHALL contain a text input for item name, a number input for amount, a category dropdown with options Food, Transport, and Fun, and an "Add Transaction" submit button.
2. WHEN the user submits the Form with all fields populated, THE App SHALL append the new Transaction to the Transaction_List.
3. WHEN the user submits the Form with all fields populated, THE App SHALL update the Balance and Chart.
4. WHEN the user submits the Form with all fields populated, THE App SHALL clear all Form fields after submission.
5. IF the user submits the Form with the item name field empty, THEN THE App SHALL prevent submission and display a validation message.
6. IF the user submits the Form with the amount field empty or zero, THEN THE App SHALL prevent submission and display a validation message.
7. WHEN a positive amount is entered, THE App SHALL treat the Transaction as income and add the amount to the Balance.
8. WHEN a negative amount is entered, THE App SHALL treat the Transaction as an expense and subtract the absolute amount from the Balance.

---

### Requirement 3: Display Transaction List

**User Story:** As a user, I want to see all my transactions in a list, so that I can review my financial history.

#### Acceptance Criteria

1. THE Transaction_List SHALL display each Transaction as a row containing the item name, category label, amount (in blue), and a delete button.
2. THE Transaction_List SHALL render transactions in the order they were added.
3. WHEN no transactions exist, THE Transaction_List SHALL display an empty state message indicating no transactions are recorded.

---

### Requirement 4: Delete Transaction

**User Story:** As a user, I want to delete a transaction, so that I can correct mistakes or remove outdated entries.

#### Acceptance Criteria

1. WHEN the user clicks the delete button on a Transaction row, THE App SHALL remove that Transaction from the Transaction_List.
2. WHEN a Transaction is deleted, THE App SHALL recalculate and update the Balance.
3. WHEN a Transaction is deleted, THE App SHALL recalculate and update the Chart.

---

### Requirement 5: Visualize Spending by Category

**User Story:** As a user, I want to see a pie chart of my spending by category, so that I can understand where my money is going.

#### Acceptance Criteria

1. THE Chart SHALL display a pie chart using Chart.js loaded via CDN, showing the total absolute amount spent per Category.
2. THE Chart SHALL use green for Food, blue for Transport, and orange for Fun.
3. WHEN a Transaction is added or deleted, THE App SHALL recalculate category totals and update the Chart in real time.
4. WHEN a Category has no transactions, THE Chart SHALL exclude that Category's segment from the pie chart.

---

### Requirement 6: Persist Data with LocalStorage

**User Story:** As a user, I want my transactions to be saved between sessions, so that I don't lose my data on page refresh.

#### Acceptance Criteria

1. WHEN a Transaction is added, THE App SHALL serialize and save the full Transaction_List to LocalStorage.
2. WHEN a Transaction is deleted, THE App SHALL serialize and save the updated Transaction_List to LocalStorage.
3. WHEN the App loads, THE App SHALL read the Transaction_List from LocalStorage and restore all previously saved transactions.
4. WHEN the App loads and LocalStorage contains no data, THE App SHALL initialize with an empty Transaction_List.

---

### Requirement 7: Responsive Layout

**User Story:** As a user, I want the app to work on both desktop and mobile screens, so that I can use it on any device.

#### Acceptance Criteria

1. WHILE the viewport width is 768px or greater, THE App SHALL display the Transaction_List and Chart in a two-column side-by-side layout.
2. WHILE the viewport width is less than 768px, THE App SHALL stack the Transaction_List and Chart vertically in a single-column layout.
3. THE App SHALL constrain the main content to a maximum width and center it horizontally on the page.

---

### Requirement 8: Visual Design and Styling

**User Story:** As a user, I want a clean, modern dashboard appearance, so that the app is pleasant and easy to use.

#### Acceptance Criteria

1. THE App SHALL use a soft gray page background (#f4f6f8) and white card backgrounds with border-radius of 10px and a subtle box shadow.
2. THE App SHALL use Arial or a sans-serif fallback as the primary font throughout.
3. THE App SHALL style the "Add Transaction" button in blue and each delete button in red.
4. WHEN the user hovers over the "Add Transaction" button or a delete button, THE App SHALL apply a visible hover effect (e.g., darkened background).
5. THE App SHALL apply consistent spacing (padding and margin) between all sections and cards.
