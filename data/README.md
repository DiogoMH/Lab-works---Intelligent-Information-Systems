

# Data: Support-Ticket Classification (X, y) Examples

This directory holds the (X, y) examples for the project **"Prompt, Retrieve, Reason - a multimodal AI agent for support-ticket classification"**. See the root `PROJECT.md` for the full end-to-end description.

## 1. Task

| | |
|---|---|
| **Problem type** | Single-label text classification |
| **X (input)** | The message a customer sends to a support team |
| **y (output)** | One label: the ticket `category` |
| **Goal** | Route each ticket to the right team without reading it manually |

## 2. Directory structure

```
data/
├── README.md               <- this file
├── examples.csv            <- 10 hand-written seed (X, y) pairs (Lab 1.2, used in Labs 1.4 and 1.5)
├── examples_1200.csv       <- 1,200 synthetic (X, y) pairs, 300 per category (Lab 1.6, stored in ChromaDB)
├── generate_examples.py    <- script that creates examples_1200.csv (fixed seed, reproducible)
└── test_tickets.csv        <- 30 hand-written test tickets, not in the database (Lab 1.6 evaluation)
```

## 3. File format

All CSV files are UTF-8, comma-separated, with one header row and one example per row. Text fields are wrapped in double quotes.

**`examples.csv` and `examples_1200.csv`**

| Column | Type | Description |
|---|---|---|
| `id` | integer | Unique row number, starting at 1 |
| `X_ticket_text` | string | Input X: the customer message in English |
| `y_category` | string | Target y: one of the four labels below |

The first 10 rows of `examples_1200.csv` are the 10 seed examples of `examples.csv`, with the same ids.

**`test_tickets.csv`**

| Column | Type | Description |
|---|---|---|
| `id` | string | `T01` to `T30` |
| `X_ticket_text` | string | Input X |
| `y_category` | string | Reference label, chosen with the labeling rules below |
| `kind` | string | `clear`, or `borderline: <why>` |

## 4. Labels

| Label | Use it when the customer... | Typical keywords |
|---|---|---|
| `Billing` | asks about payments, invoices, refunds, prices or discounts | charged, refund, invoice, plan, discount |
| `Technical issue` | reports something that is broken, crashing, slow or unavailable | crashes, error, blank, down, not working |
| `Account management` | needs help with their profile, login, password or account settings | log in, password, email address, account |
| `Feature request` | suggests something new or an improvement to the product | would be great, add, it would be useful |

**Labeling rules**
1. Each ticket gets exactly one label.
2. If a ticket mixes topics, choose the label of the main problem the customer wants solved.
3. A login or password problem is `Account management`, even though the customer cannot use the product.
4. A payment that fails because of a bug is `Billing` if the customer's request is about money (for example a refund), and `Technical issue` if it is about the product misbehaving (for example a page that never finishes loading).
5. A message that is worded like a wish but describes something broken (for example "it would be great if the app did not crash") is `Technical issue`.

## 5. Current content

| File | Rows | Billing | Technical issue | Account management | Feature request |
|---|---|---|---|---|---|
| `examples.csv` | 10 | 3 | 3 | 2 | 2 |
| `examples_1200.csv` | 1,200 | 300 | 300 | 300 | 300 |
| `test_tickets.csv` | 30 | 8 | 8 | 8 | 6 |

`test_tickets.csv` has 16 clear tickets (T01-T16) and 14 borderline tickets (T17-T30), for example "cannot log in after paying" or "an invoice PDF that is blank".

Sample rows from `examples.csv`:

| id | X_ticket_text | y_category |
|---|---|---|
| 1 | I was charged twice for my subscription this month, please refund one payment. | Billing |
| 2 | The app crashes every time I open the settings page on Android 14. | Technical issue |
| 3 | How can I change the email address linked to my account? | Account management |
| 4 | Could you add a dark mode to the dashboard? It would be great for night use. | Feature request |

## 6. How `examples_1200.csv` was generated

`generate_examples.py` builds the file in four steps:
1. Start with the 10 seed examples.
2. For each category, pick one of about 20 message templates (for example "I was charged {amount} euros twice for my {plan} in {month}...") and fill the slots with random values (platforms, amounts, months, tools, error codes, names).
3. Add variation: a greeting (35% of tickets), extra context (15%), a closing phrase (30%), an informal version without the final period (10%), and a typo (6%).
4. Keep only texts that are new, until each category has 300 examples, then shuffle everything except the seeds.

The random seed is fixed (42), so running the script always gives the same file:

```bash
cd data
python generate_examples.py      # writes examples_1200.csv
```

The templates for borderline cases follow the labeling rules above, so the database contains the labeling conventions as well as the easy cases. The same generator code is included in the Lab 1.6 notebook.

## 7. Loading the data

```python
import pandas as pd

df = pd.read_csv("data/examples_1200.csv")
print(df.shape)                       # (1200, 3)
print(df["y_category"].value_counts())

test = pd.read_csv("data/test_tickets.csv")
print(test["kind"].str.startswith("borderline").sum(), "borderline tickets")
```

## 8. Multimodal tickets

Customers may also send a voice message or a screenshot. These are converted to text before classification (speech-to-text with Whisper, image-to-text with Gemini/Gemma), so every ticket ends up in the same (X, y) format. All files here contain text tickets only; the converted text of an audio or image ticket would be stored in `X_ticket_text` like any other.

## 9. How the data is used in the labs

| Lab | Use |
|---|---|
| 1.2 | `examples.csv`: seed examples that define the task |
| 1.4 | Source of the known (X, y) pairs for the few-shot prompt |
| 1.5 | The seed pairs as fixed few-shot examples (the notebook has its own copy of the 10 seeds and defines 6 extra test tickets) |
| 1.6 | `examples_1200.csv` is embedded and stored in ChromaDB, and the 3 most similar tickets are retrieved for each new input. `test_tickets.csv` is used to compare zero-shot, fixed few-shot and RAG |

## 10. Provenance and limitations

- **Synthetic data:** all examples were written by hand (seeds, test tickets) or generated from hand-written templates (`examples_1200.csv`). They contain no real customer data and no personal information.
- **Templated language:** the 1,190 generated tickets come from about 80 templates, so many of them are close paraphrases of each other. Real tickets are more varied, longer and messier, and they often contain several issues.
- **Retrieval is easier than in real life:** because the test tickets and the templates were written by the same author, the retrieved examples are likely to be more relevant than they would be for real customer messages.
- **Small test set:** 30 tickets is enough for a demonstration but not for reliable accuracy figures. Some borderline reference labels are debatable.
- **Single language:** English only.
