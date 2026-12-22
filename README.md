# E-commerce from Scratch

By Amit Shukla

> **About this edition (version 2.0)**
>
> This book is a revised edition of my earlier e-commerce project, eCommerce.ai, which was written in Julia in 2022 for a Retail 4.0 hackathon. The original book and code are at https://github.com/AmitXShukla/ecommerce/tree/v1-julia.
>
> Version 2.0 is rewritten in Python and posts every sale into the general ledger from book 1. It keeps the first edition's ideas, such as weather and events data, sales by region and item, revenue forecasting, items bought together and guided buying, and adds the full order to cash process: checkout, shipping, invoices, card payments, returns and collections.

Part of the **ERP from Scratch** series ([General ledger](https://amitxshukla.github.io/GeneralLedger/), [Procure to pay](https://amitxshukla.github.io/P2P/), [E-commerce](https://amitxshukla.github.io/ecommerce/), [AI agents](https://amitxshukla.github.io/erpagents/)): build a working order to cash module in Python for an online store,
post every sale into the general ledger from book 1, then use the data to understand customers,
forecast sales with weather and holidays, recommend products and spot fraud. It starts from one
question: how does an online store end up selling, on its biggest day of the year, stock it does not have?

The book is written in simple English for developers who know basic Python
and have no accounting or e-commerce background. Every chapter is also a YouTube episode.

## What is in this repository

| Folder / file | What it holds |
|---------------|---------------|
| `book/` | The chapters, as Quarto files (`.qmd`): text, math, diagrams and Python code |
| `book/_quarto.yml` | Book settings: title, chapter list, website theme |
| `book/custom.scss` | The website theme: white pages with coral and deep plum accents |
| `book/STYLE.md` | Writing style guide for the chapters |
| `src/erp_gl/` | The general ledger from book 1 (General Ledger from Scratch), copied here unchanged |
| `src/erp_o2c/` | The order to cash module we build in this book (catalog and prices, customers, sales orders, stock reservation, shipments, invoices, sales tax, card payments and payouts, receivables, statements, and sample data) |
| `tests/` | Automatic checks for both packages (run with `pytest`) |
| `pyproject.toml` | Package name and dependencies |
| `requirements.txt` | Tools for running the chapters (Jupyter, pytest) |
| `.github/workflows/publish-book.yml` | Builds the book website and publishes it to the `gh-pages` branch |

All company data in the book (Pinecrest Outfitters, its customers and its wholesale shops) is
sample data, generated with Python. It is not a real company. GTIN barcode numbers use the
internal-use 02 prefix, and sales tax rates are simplified statewide base rates for learning only.

## Run it on your computer

You need Python 3.10 or newer and [Quarto](https://quarto.org/docs/get-started/) 1.6 or newer.

```bash
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -e .
pip install -r requirements.txt

pytest -q                          # check the packages
quarto preview book                # open the book in your browser, live reload
quarto render book --to html       # or build the website into book/_book/
```

## Publish the website with GitHub Pages

The workflow in `.github/workflows/publish-book.yml` runs on every push to
`main`. It installs the packages, runs the tests, starts a Postgres server for the
database chapters, renders the book and pushes the website to the `gh-pages` branch.

One-time setup in the GitHub repository:

1. **Settings > Actions > General > Workflow permissions**: choose
   "Read and write permissions" and save.
2. Push to `main` (or run the workflow by hand from the **Actions** tab).
   The first run creates the `gh-pages` branch.
3. **Settings > Pages > Build and deployment**: Source "Deploy from a branch",
   branch `gh-pages`, folder `/ (root)`. Save.

The site then appears at https://amitxshukla.github.io/ecommerce/.

## Contents

**Part 1: The story and the process**

1. The day the shop sold what it did not have
2. A first look at sales data
3. What is order to cash
4. Setting up Python and the two packages
5. The order to cash data model
6. The product catalog and prices

**Part 2: Selling and collecting**

7. Customers and accounts
8. The shopping cart and checkout
9. Sales orders and stock reservation
10. Pick, pack and ship
11. Invoices and revenue recognition
12. Card payments, payouts and fees
13. Returns, refunds and credit memos
14. Credit, terms and collections
15. Receivables aging, sales tax and statements

**Part 3: Demand and stock**

16. Weather, holidays and events
17. Inventory for online selling
18. Sample data: three years of online selling

**Part 4: Analytics**

19. Postgres and sales questions
20. Customers: cohorts, RFM and lifetime value
21. The checkout funnel and abandoned carts
22. Promotions and pricing
23. Sales dashboards and live numbers

**Part 5: ML for e-commerce**

24. Forecasting revenue with weather and events
25. Items bought together
26. Guided buying: product recommendations
27. Who will buy again
28. Spotting fraud orders
29. Late payments and the cash forecast
30. A REST API for the online store

**Appendix:** the same module in Julia
