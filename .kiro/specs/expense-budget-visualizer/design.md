# Design Document: Expense & Budget Visualizer

## Overview

The Expense & Budget Visualizer is a self-contained, single-file web application (`index.html`) that lets users record income and expense transactions, view a running balance, browse a transaction history list, and see a pie chart of spending by category. All state is persisted in `localStorage` so data survives page refreshes.

**Technology choices:**
- Vanilla HTML/CSS/JS — no build step, no framework, no bundler
- Chart.js loaded via CDN for the pie chart
- `localStorage` for client-side persistence
- CSS Flexbox/Grid for responsive layout

The entire application ships as a single `.html` file. All CSS lives in a `<style>` block and all JavaScript lives in a `<script>` block at the bottom of `<body>`.

---

## Architecture

The app follows a simple **state → render** cycle:

```
User Action
    │
    ▼
Mutate State (transactions[])
    │
    ├──► saveToLocalStorage()
    │
    └──► render()
              ├── renderBalance()
              ├── renderTransactionList()
              └── renderChart()
```

There is no virtual DOM or reactive framework. Every mutation calls a single `render()` function that re-draws all three UI regions from the current in-memory `transactions` array. Chart.js instance is destroyed and recreated on each render to avoid stale data.

```mermaid
flowchart TD
    A[Page Load] --> B[loadFromLocalStorage]
    B --> C[transactions array]
    C --> D[render]
    D --> E[renderBalance]
    D --> F[renderTransactionList]
    D --> G[renderChart]

    H[Add Form Submit] --> I[validateForm]
    I -->|valid| J[pushTransaction]
    I -->|invalid| K[showValidationError]
    J --> C

    L[Delete Button Click] --> M[removeTransaction]
    M --> C
```

---

## Components and Interfaces

### HTML Structure

```
<body>
  <div id="app">
    <h1>Expense & Budget Visualizer</h1>

    <!-- Balance Card -->
    <div id="balance-card">
      <p>TOTAL BALANCE</p>
      <h2 id="balance-amount">$0.00</h2>
    </div>

    <!-- Add Transaction Form -->
    <div id="form-card">
      <form id="transaction-form">
        <input type="text"   id="item-name"   placeholder="Item name" required />
        <input type="number" id="item-amount" placeholder="Amount (negative = expense)" required />
        <select id="item-category">
          <option value="Food">Food</option>
          <option value="Transport">Transport</option>
          <option value="Fun">Fun</option>
        </select>
        <button type="submit">Add Transaction</button>
        <p id="validation-msg" aria-live="polite"></p>
      </form>
    </div>

    <!-- Two-column section -->
    <div id="main-grid">
      <!-- Transaction List -->
      <div id="list-card">
        <h3>Transactions</h3>
        <ul id="transaction-list"></ul>
      </div>

      <!-- Pie Chart -->
      <div id="chart-card">
        <h3>Spending by Category</h3>
        <canvas id="spending-chart"></canvas>
      </div>
    </div>
  </div>
</body>
```

### JavaScript Functions

| Function | Signature | Responsibility |
|---|---|---|
| `loadFromLocalStorage` | `() → void` | Reads `transactions` from `localStorage`; initialises to `[]` if absent |
| `saveToLocalStorage` | `() → void` | Serialises `transactions` array to `localStorage` |
| `addTransaction` | `(name, amount, category) → void` | Creates a transaction object, pushes to array, saves, renders |
| `deleteTransaction` | `(id) → void` | Filters transaction by id, saves, renders |
| `validateForm` | `() → boolean` | Returns `true` if name is non-empty (non-whitespace) and amount is non-zero; sets validation message otherwise |
| `render` | `() → void` | Orchestrates all three render sub-functions |
| `renderBalance` | `() → void` | Computes sum, updates `#balance-amount` text and colour class |
| `renderTransactionList` | `() → void` | Clears and rebuilds `<ul>` from `transactions` array; shows empty-state message when array is empty |
| `renderChart` | `() → void` | Destroys existing Chart.js instance (if any), computes per-category totals, creates new pie chart |
| `getCategoryTotals` | `() → {Food: number, Transport: number, Fun: number}` | Aggregates absolute amounts per category from `transactions` |

### Event Listeners

- `DOMContentLoaded` → `loadFromLocalStorage()` then `render()`
- `#transaction-form` `submit` → `validateForm()` then `addTransaction()`
- `#transaction-list` `click` (delegated) → `deleteTransaction(id)` when target matches `.delete-btn`

---

## Data Models

### Transaction Object

```js
{
  id:       string,   // crypto.randomUUID() or Date.now().toString()
  name:     string,   // item name, non-empty
  amount:   number,   // positive = income, negative = expense
  category: "Food" | "Transport" | "Fun"
}
```

### In-Memory State

```js
let transactions = [];          // Transaction[]
let chartInstance = null;       // Chart.js instance | null
```

### LocalStorage Schema

Key: `"expense-budget-transactions"`  
Value: JSON-serialised `Transaction[]`

```js
// Write
localStorage.setItem("expense-budget-transactions", JSON.stringify(transactions));

// Read
const raw = localStorage.getItem("expense-budget-transactions");
transactions = raw ? JSON.parse(raw) : [];
```

### Category Colour Map

```js
const CATEGORY_COLORS = {
  Food:      "#b2b7e6ff",  // green
  Transport: "#cf8ebfff",  // blue
  Fun:       "#79c0e0ff",  // orange
};
```

### CSS Breakpoint

| Viewport | Layout |
|---|---|
| ≥ 768 px | `#main-grid` uses `display: grid; grid-template-columns: 1fr 1fr` |
| < 768 px | `#main-grid` uses `grid-template-columns: 1fr` (single column) |

---


## Correctness Properties

*A property is a characteristic or behavior that should hold true across all valid executions of a system — essentially, a formal statement about what the system should do. Properties serve as the bridge between human-readable specifications and machine-verifiable correctness guarantees.*

### Property 1: Balance colour reflects sign

*For any* array of transactions, after rendering, the balance element should have the blue colour class applied when the sum is ≥ 0, and the red colour class applied when the sum is < 0.

**Validates: Requirements 1.2, 1.3**

---

### Property 2: Balance always equals sum of transactions

*For any* array of transactions (after any sequence of additions or deletions), the value displayed in `#balance-amount` should equal the arithmetic sum of all transaction amounts.

**Validates: Requirements 1.4, 2.3, 2.7, 2.8, 4.2**

---

### Property 3: Adding a valid transaction appends it to the list

*For any* valid transaction (non-empty name, non-zero amount, valid category), after calling `addTransaction`, the transaction should appear in the `transactions` array and be rendered in the transaction list.

**Validates: Requirements 2.2**

---

### Property 4: Form fields are cleared after valid submission

*For any* valid form submission, after the transaction is added, all form input fields (`#item-name`, `#item-amount`) should be empty strings.

**Validates: Requirements 2.4**

---

### Property 5: Whitespace-only names are rejected

*For any* string composed entirely of whitespace characters (spaces, tabs, newlines), submitting the form with that name should be rejected: the `transactions` array should be unchanged and a validation message should be non-empty.

**Validates: Requirements 2.5**

---

### Property 6: Zero amount is rejected

*For any* form submission where the amount field is 0, the submission should be rejected: the `transactions` array should be unchanged and a validation message should be non-empty.

**Validates: Requirements 2.6**

---

### Property 7: Transaction row contains required fields

*For any* transaction in the list, its rendered HTML row should contain the item name, the category label, the amount value, and a delete button element.

**Validates: Requirements 3.1**

---

### Property 8: Transactions render in insertion order

*For any* sequence of transactions added, the order of rendered rows in `#transaction-list` should match the order in which transactions were added to the array.

**Validates: Requirements 3.2**

---

### Property 9: Add then delete returns to original list

*For any* initial transaction array and any new valid transaction, adding that transaction and then deleting it (by its id) should produce a transaction array equal to the original.

**Validates: Requirements 4.1**

---

### Property 10: Category totals equal sum of absolute amounts

*For any* array of transactions, `getCategoryTotals()` should return an object where each category's value equals the sum of the absolute amounts of all transactions in that category.

**Validates: Requirements 5.1, 5.3**

---

### Property 11: Zero-total categories are excluded from chart data

*For any* transaction array where one or more categories have no transactions, the chart dataset labels and data arrays should not include those categories.

**Validates: Requirements 5.4**

---

### Property 12: LocalStorage round-trip

*For any* array of transactions, serialising it to localStorage and then deserialising it (via `loadFromLocalStorage`) should produce an array deeply equal to the original.

**Validates: Requirements 6.1, 6.2, 6.3**

---

## Error Handling

| Scenario | Handling |
|---|---|
| Empty item name | `validateForm` returns `false`; sets `#validation-msg` text; form not submitted |
| Whitespace-only item name | Same as empty — `.trim()` check before validation |
| Zero amount | `validateForm` returns `false`; sets `#validation-msg` text |
| Non-numeric amount | HTML `type="number"` prevents non-numeric input; `parseFloat` returns `NaN`, treated as invalid |
| `localStorage` parse error | `try/catch` around `JSON.parse`; falls back to `[]` on failure |
| `localStorage` quota exceeded | `try/catch` around `setItem`; logs warning to console; in-memory state remains valid |
| Chart.js CDN unavailable | `renderChart` checks `typeof Chart !== 'undefined'`; hides chart card and shows fallback text if unavailable |
| `crypto.randomUUID` unavailable | Falls back to `Date.now().toString() + Math.random()` for id generation |

---

## Testing Strategy

### Dual Testing Approach

Both unit tests and property-based tests are required. They are complementary:

- **Unit tests** cover specific examples, edge cases, and integration points
- **Property tests** verify universal correctness across randomly generated inputs

### Unit Tests (specific examples and edge cases)

- Verify the DOM contains all required form elements (Req 2.1)
- Verify the balance card element is present (Req 1.1)
- Verify empty-state message appears when `transactions = []` (Req 3.3)
- Verify `localStorage` initialises to `[]` when no key exists (Req 6.4)
- Verify category colour map contains correct hex values for Food, Transport, Fun (Req 5.2)
- Verify `getCategoryTotals` returns `{}` for an empty transaction array

### Property-Based Tests

**Library**: [fast-check](https://github.com/dubzzz/fast-check) (JavaScript, no build step required — can be loaded via CDN in a test HTML file, or used with Node + a test runner)

**Minimum iterations per property**: 100

Each property test must include a comment tag in the format:
`// Feature: expense-budget-visualizer, Property N: <property_text>`

| Property | Test description |
|---|---|
| P1 | Generate random transaction arrays; assert colour class matches sign of sum |
| P2 | Generate random transaction arrays; assert displayed balance equals computed sum |
| P3 | Generate valid (name, amount, category) triples; assert transaction appears in array after add |
| P4 | Generate valid form inputs; assert all input values are `""` after submission |
| P5 | Generate whitespace-only strings; assert array length unchanged and validation message non-empty |
| P6 | Submit with amount=0; assert array length unchanged and validation message non-empty |
| P7 | Generate random transactions; assert each rendered row contains name, category, amount, delete button |
| P8 | Generate random transaction sequences; assert rendered order matches insertion order |
| P9 | Generate initial array + new transaction; add then delete; assert array equals original |
| P10 | Generate random transaction arrays; assert `getCategoryTotals` output matches manual sum per category |
| P11 | Generate transaction arrays missing at least one category; assert that category absent from chart labels |
| P12 | Generate random transaction arrays; serialise to localStorage; deserialise; assert deep equality |

### Testing Notes

- `renderChart` and DOM-dependent functions should be tested in a browser-like environment (jsdom or a real browser test runner such as Playwright)
- Pure logic functions (`getCategoryTotals`, `validateForm`, balance computation) can be extracted and tested in Node.js without a DOM
- Property tests for UI state (P1, P4, P7, P8) require jsdom or a headless browser
- Property tests for pure logic (P2, P5, P6, P9, P10, P11, P12) can run in Node.js
