# Implementation Plan: Expense & Budget Visualizer

## Overview

Build the complete app as a single `index.html` file using vanilla HTML/CSS/JS, Chart.js via CDN, and localStorage for persistence. Tasks follow the state → render cycle defined in the design.

## Tasks

- [x] 1. Create index.html with base structure and CSS
  - Create `index.html` with `<!DOCTYPE html>`, `<head>` (charset, viewport, title), and `<body>`
  - Add `<script src="https://cdn.jsdelivr.net/npm/chart.js">` in `<head>`
  - Add `<style>` block with: soft gray page background (`#f4f6f8`), white card backgrounds with `border-radius: 10px` and `box-shadow`, Arial/sans-serif font, consistent padding/margin between sections
  - Implement the full HTML structure: `#app`, `#balance-card`, `#form-card` with `#transaction-form`, `#main-grid` containing `#list-card` and `#chart-card`
  - Style the submit button blue and delete buttons red with hover effects (darkened background)
  - Implement `#main-grid` responsive layout: `grid-template-columns: 1fr 1fr` at ≥768px, single column below 768px via `@media` query
  - Constrain `#app` to a max-width and center it horizontally
  - _Requirements: 1.1, 2.1, 3.1, 7.1, 7.2, 7.3, 8.1, 8.2, 8.3, 8.4, 8.5_

- [x] 2. Implement state, localStorage, and data layer
  - [x] 2.1 Add in-memory state and localStorage functions
    - Declare `let transactions = []` and `let chartInstance = null` at the top of the `<script>` block
    - Implement `loadFromLocalStorage()`: reads key `"expense-budget-transactions"`, parses JSON, falls back to `[]`
    - Implement `saveToLocalStorage()`: serialises `transactions` array and writes to the same key
    - Define `CATEGORY_COLORS` constant: `{ Food: "#4caf50", Transport: "#2196f3", Fun: "#ff9800" }`
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

  - [ ]* 2.2 Write property test for localStorage round-trip
    - **Property 1: Round-trip consistency** — any `transactions` array serialised by `saveToLocalStorage` and then read back by `loadFromLocalStorage` must equal the original array (deep equality)
    - **Validates: Requirements 6.1, 6.2, 6.3**

- [x] 3. Implement core render functions
  - [x] 3.1 Implement `renderBalance()`
    - Compute sum of all `transaction.amount` values
    - Update `#balance-amount` text to formatted currency (e.g. `$0.00`)
    - Apply blue colour class when balance ≥ 0, red colour class when balance < 0
    - _Requirements: 1.1, 1.2, 1.3_

  - [ ]* 3.2 Write property test for renderBalance colour logic
    - **Property 2: Balance colour invariant** — for any set of transactions, if the computed sum is negative the balance element has the red class; if ≥ 0 it has the blue class (never both, never neither)
    - **Validates: Requirements 1.2, 1.3**

  - [x] 3.3 Implement `renderTransactionList()`
    - Clear and rebuild `<ul id="transaction-list">` from the `transactions` array in insertion order
    - Each `<li>` shows: item name, category label, amount in blue, and a `.delete-btn` button in red
    - When `transactions` is empty, render an empty-state message inside the list
    - _Requirements: 3.1, 3.2, 3.3_

  - [x] 3.4 Implement `getCategoryTotals()` and `renderChart()`
    - `getCategoryTotals()` returns `{ Food, Transport, Fun }` with summed absolute amounts per category
    - `renderChart()` destroys existing `chartInstance` (if any), filters out categories with zero total, creates a new Chart.js pie chart on `#spending-chart` using `CATEGORY_COLORS`
    - _Requirements: 5.1, 5.2, 5.4_

  - [ ]* 3.5 Write property test for getCategoryTotals
    - **Property 3: Category totals use absolute amounts** — for any transaction with a negative amount, its absolute value must be reflected in the category total (negative amounts must not reduce the total)
    - **Property 4: Zero-total categories excluded** — categories with no transactions must not appear in the chart dataset
    - **Validates: Requirements 5.1, 5.4**

  - [x] 3.6 Implement top-level `render()`
    - Call `renderBalance()`, `renderTransactionList()`, and `renderChart()` in sequence
    - _Requirements: 1.4, 4.2, 4.3, 5.3_

- [x] 4. Checkpoint — wire up initial load
  - Add `DOMContentLoaded` listener: call `loadFromLocalStorage()` then `render()`
  - Verify the page loads without errors and shows the empty state correctly
  - Ensure all tests pass, ask the user if questions arise.
  - _Requirements: 6.3, 6.4, 3.3_

- [x] 5. Implement form validation and transaction mutations
  - [x] 5.1 Implement `validateForm()`
    - Return `false` and set `#validation-msg` text if item name is empty/whitespace
    - Return `false` and set `#validation-msg` text if amount is empty or zero
    - Return `true` and clear `#validation-msg` when both fields are valid
    - _Requirements: 2.5, 2.6_

  - [ ]* 5.2 Write property test for validateForm
    - **Property 5: Validation rejects empty/whitespace names** — any name string that is empty or contains only whitespace must cause `validateForm` to return `false`
    - **Property 6: Validation rejects zero/empty amounts** — amount values of `0`, `""`, or `null` must cause `validateForm` to return `false`
    - **Validates: Requirements 2.5, 2.6**

  - [x] 5.3 Implement `addTransaction(name, amount, category)`
    - Generate a unique `id` using `crypto.randomUUID()` (fallback: `Date.now().toString()`)
    - Push new transaction object onto `transactions`, call `saveToLocalStorage()`, call `render()`
    - _Requirements: 2.2, 2.3, 2.7, 2.8, 6.1_

  - [x] 5.4 Implement `deleteTransaction(id)`
    - Filter `transactions` by id, call `saveToLocalStorage()`, call `render()`
    - _Requirements: 4.1, 4.2, 4.3, 6.2_

  - [x] 5.5 Wire up form submit event listener
    - Attach `submit` listener to `#transaction-form`
    - Call `validateForm()`; if valid, call `addTransaction()` with form values and reset all form fields
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 2.6_

  - [x] 5.6 Wire up delegated delete click listener on `#transaction-list`
    - Attach `click` listener to `#transaction-list`; call `deleteTransaction(id)` when `event.target` matches `.delete-btn`
    - _Requirements: 4.1_

- [x] 6. Final checkpoint — Ensure all tests pass
  - Verify add transaction updates balance, list, and chart in real time
  - Verify delete transaction updates balance, list, and chart in real time
  - Verify data persists after page reload
  - Ensure all tests pass, ask the user if questions arise.
  - _Requirements: 1.4, 2.3, 4.2, 4.3, 5.3, 6.1, 6.2, 6.3_

## Notes

- Tasks marked with `*` are optional and can be skipped for a faster MVP
- Each task references specific requirements for traceability
- Checkpoints ensure incremental validation
- Property tests validate universal correctness properties
- The entire app lives in a single `index.html` — no build step required
