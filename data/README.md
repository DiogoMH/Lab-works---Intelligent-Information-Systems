# Data: Support-Ticket Classification (X, y) Examples
 
This directory holds the (X, y) examples for the project **"Prompt, Retrieve, Reason – a multimodal AI agent for support-ticket classification"**. See the root `PROJECT.md` for the full end-to-end description.
 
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
├── README.md        <- this file
└── examples.csv     <- 10 seed (X, y) pairs
```
 
## 3. File format: `examples.csv`
 
UTF-8, comma-separated, one header row, one example per row. Text fields containing commas are wrapped in double quotes.
 
| Column | Type | Description |
|---|---|---|
| `id` | integer | Unique row number, starting at 1 |
| `X_ticket_text` | string | Input X: the customer message in English |
| `y_category` | string | Target y: one of the four labels below |
 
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
4. A payment that fails because of a bug is `Billing` if the customer's request is about money, and `Technical issue` if it is about the product misbehaving.
