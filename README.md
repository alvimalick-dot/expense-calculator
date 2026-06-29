# 💰 Dark Mode Expense Tracker

A sleek, minimalistic, and responsive single-page web application designed to help users track their income, expenses, and overall balance in real-time. Built entirely using pure HTML, inline CSS, and vanilla JavaScript.

---

## ✨ Features

* **Real-Time Financial Dashboard:** Instant updates to your Total Balance, Total Income, and Total Expenses as transactions are modified.
* **Persistent Storage:** Uses the browser's `localStorage` to save transaction records so your data remains intact even after refreshing the page.
* **Dynamic History Feed:** Tracks and displays your recent transactions with color-coded side borders (Green for Income, Pink/Red for Expenses) for rapid visual tracking.
* **Transaction Management:** Quickly add new logs with a custom dropdown type selector, or delete individual entries from the history log with a single click.
* **Modern Dark Theme UI:** Styled with a premium dark color palette (#0f0e17 background with vibrant accent colors) for a smooth aesthetic.

---

## 🛠️ Tech Stack

* **Structure:** HTML5
* **Styling:** Inline CSS (using modern Flexbox layout architecture)
* **Logic:** Vanilla JavaScript (ES6+)
* **Data Storage:** Web Storage API (`localStorage`)

---

## 🚀 Getting Started

Since this is a self-contained frontend application, no installations or local build processes are required.

### Prerequisites
Any modern web browser (e.g., Google Chrome, Mozilla Firefox, Microsoft Edge, Safari).

### Running the Project Locally
1. **Clone or Download:** Copy the code or clone this repository to your computer.
2. **Create the file:** Save the code into a file named `index.html`.
3. **Launch:** Double-click the `index.html` file to open it directly in your web browser.

---

## 📖 How It Works

### Code Structure
* **State Management:** The global array `historyData` holds the list of transactions. It auto-initializes by checking if an existing `trackerHistory` key exists in `localStorage`.
* **Dynamic UI Rendering:** The `renderUI()` function acts as the single source of truth. Whenever a transaction is added or deleted, it re-calculates the net balance and dynamically injects updated components directly into the DOM.
* **Array Capping:** To maintain a clean UI layout, the transaction stack keeps track of the most recent entries chronologically.

---

## 📝 License

This project is open source and available under the [MIT License](LICENSE).