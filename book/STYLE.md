# Writing style for E-commerce from Scratch

This file is for anyone who writes or edits a chapter. Readers never see it.

## Who we write for
- Developers who know basic Python (variables, functions, lists, dicts, loops).
- No accounting, retail or e-commerce background.
- Many readers speak English as a second language.
- Every chapter will later become a YouTube episode, so each chapter tells one clear story.
- Readers may or may not have read book 1 (General Ledger from Scratch) or book 2 (Procure to Pay
  from Scratch). Explain GL ideas again briefly (one or two sentences) when you need them, and point
  to book 1 for the full story. Point to book 2 when stock arrives from suppliers.

## Language
- Short sentences. One idea per sentence. Aim for 15 words or fewer.
- Common words. "use" not "utilize", "start" not "commence", "show" not "demonstrate".
- Explain every accounting, retail or technical word the first time it appears, in plain words,
  and put the word in **bold** once.
- No idioms or slang. No sarcasm.
- Use "we" for things we build together and "you" for the reader's actions.
- Active voice. No em-dashes (use a full stop or a comma).
- Prefer a small table or a list to a long paragraph when comparing things.

## Voice
- Write like a practitioner who knows large ERP systems (Oracle, PeopleSoft, SAP) and e-commerce
  platforms (Shopify, Magento, Salesforce Commerce). Share real-world notes in neutral words
  ("Many online stores...", "In a large ERP...").
- NEVER invent personal stories or first-person experience claims ("In my experience", "I once...").
  Stories about Pinecrest Outfitters are fine because the company is clearly sample data.
- Keep the first edition's ideas (eCommerce.ai, Julia, 2022, a Retail 4.0 hackathon project):
  follow the data through the business process; outside data such as weather, holidays and local
  events changes what people buy; sales by region, period, item and category; revenue forecasting
  with SARIMA; items bought together; guided buying (recommendations by weather, event and promotion);
  anomaly detection; real-time numbers.

## The sample company
- All examples use **Pinecrest Outfitters**, a made-up online outdoor gear store. It is NOT a real
  company. Business unit PCO01, currency USD. Head office in Denver.
- Locations: HQ head office (Denver, CO), DEN Denver Fulfillment Center (Commerce City, CO),
  RNO Reno Fulfillment Center (Sparks, NV). Orders to western states (CA, OR, WA, NV, AZ, ID, AK)
  ship from RNO; all others from DEN.
- Departments: D100 Online Store, D200 Wholesale, D300 Fulfillment, D400 Customer Service,
  D500 Marketing, D900 Administration.
- Channels: "web" (shoppers pay by card at checkout) and "wholesale" (six shops, net 30 or net 45,
  no sales tax because they resell, 55% of list price).
- Chart of accounts, catalog (42 SKUs in 30 styles), wholesale customers, promo codes and sample
  data come from `erp_o2c.sample_data`. Use them; do not invent a different chart, product or
  customer list.
- Every time a chapter generates or loads sample data, include this callout (adapt the details):

  ::: {.callout-note title="This is sample data"}
  Pinecrest Outfitters and its customers are not real. We generate these numbers with Python so
  they look like the sales data of a real online store: ... Real ERP data has the same shape, so
  everything you learn here works on real data too.
  :::

  Say *how* it mimics the real world.
- GTINs use the 02 internal-use prefix, so they never match a real product. Sales tax rates are
  simplified statewide base rates with no local taxes (say so when tax appears).
- Customer data is personal data. Never show real-looking emails or phone numbers of real people;
  use ids, or clearly fake names and `example.com` emails.

## Code
- Two packages: `erp_gl` (the general ledger from book 1, unchanged) and `erp_o2c` (this book).
  Every money step posts a journal entry into an `erp_gl.Ledger`.
- Code should look like it was written for a real business problem. Use real ERP names:
  `order_id`, `invoice_id`, `customer_id`, `ship_date`, numbers like `SO-24000123`, `INV-510001`.
- Keep each code cell short (under ~25 lines). Explain it before or after in plain words.
- Every cell must run top to bottom with `quarto render`. Use fixed random seeds.
- pandas for tables, matplotlib for charts. Label axes, add a title, money with thousands separators.
- Chart colours: `from erp_o2c.charts import use_book_style, CORAL, PLUM, SAGE, GOLD, SKY, ROSE, GREY, money_axis`
  and call `use_book_style()` once at the top of the chapter.
- Every figure gets `#| label: fig-...` and `#| fig-cap:`.
- Do not print huge tables. Use `.head()` or pick rows.

## Math
- LaTeX for every formula: inline `$...$`, display `$$ ... $$`.
- After every formula, explain each symbol in a short list, then show the same formula in Python.
- Write dollar amounts in prose as "$189" only outside math; inside text that also has LaTeX, escape
  a literal dollar sign as `\$` so Quarto does not read it as math.

## Diagrams
- Mermaid (```{mermaid}) for flows, entity diagrams, sequences and state diagrams.
- Start every flowchart with `%%{init: {"flowchart": {"htmlLabels": false}}}%%` on its own first line.
- No HTML tags (<b>, <br>) inside Mermaid labels.

## Chapter shape
1. Title (`# Title {#sec-chNN}`), then a short "In this chapter" list of 3-5 things the reader will learn.
2. A real-world story or problem to start (what happens at an online store).
3. The concept in plain words, with a diagram.
4. Math (if any) with LaTeX.
5. Code with sample data, charts.
6. A "Common mistakes" or "In the real world" callout where useful.
7. "Summary" (bullets) and "Try it yourself" (2-4 small exercises).
8. Optional "Words to remember" table (word | meaning).

Length: about 2,000 to 3,500 words of prose per chapter, plus code.
Cross references: `@sec-chNN` for chapters of this book, "book 1, chapter N" for the general ledger
book, "book 2" for procure to pay.
