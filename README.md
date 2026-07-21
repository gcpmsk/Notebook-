# Satyam Gold Notebook

A digital ledger (bahi-khata) web app for Satyam Gold — replicating a traditional two-page Hindi business notebook.

## Features

- **Login** — phone + password protected access
- **Ordinary & Special Notebooks** — two separate daily ledgers
- **Search Date** — open any past date's notebook (Ordinary or Special)
- **Four ledger columns**:
  - रोकड + नगदी बिक्री (Cash sales with item cart: आटा, सत्तू, बेसन, चोकर)
  - जमा खाते नाम (Credit deposits)
  - माल आवत खाते (Goods inward with GR/NT/Total KG)
  - नगद नाम खाते + नगद खर्च (Cash accounts & expenses)
- **TOTAL button** — single click shows the full calculation breakdown; triple click toggles entry timestamps
- **Strikethrough** — triple-click any filled cell to strike it out (excluded from totals)
- **Auto-save** — all entries persist in browser localStorage per date & notebook type
- **Home button** — return to the notebook menu anytime

## Usage

Just open `index.html` in a browser — no server or build step needed.

## Tech

Single-file HTML/CSS/JavaScript, data stored in `localStorage` (key format: `sgn_<type>_<YYYY-MM-DD>`).
