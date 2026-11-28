# Prompt 2 - Few-shot

The same task as Prompt 1, with 8 known (X, y) pairs from Lab 1.2 (`data/examples.csv`, ids 1, 3, 4, 7, 5, 6, 9, 10) placed before the new observation. There are two examples per category, mixed in order so the same label does not repeat in a row.

## Prompt

```text
[SYSTEM]
<contents of agent_system_prompt.md>

[USER]
Here are tickets that were already classified correctly:

Ticket: "I was charged twice for my subscription this month, please refund one payment."
Category: Billing

Ticket: "How can I change the email address linked to my account?"
Category: Account management

Ticket: "Could you add a dark mode to the dashboard? It would be great for night use."
Category: Feature request

Ticket: "Export to PDF produces a blank file when the report has more than 50 rows."
Category: Technical issue

Ticket: "I can't log in. The password reset email never arrives."
Category: Account management

Ticket: "My invoice shows the wrong company name, can you issue a corrected one?"
Category: Billing

Ticket: "Everything is down for our whole team since 9 AM, we cannot work at all."
Category: Technical issue

Ticket: "It would be useful to filter tickets by date range in the reports view."
Category: Feature request

Now classify the following new ticket. Follow the same logic as the examples, but answer in the three-line output format defined in your instructions.

Ticket (input type: text):
"The mobile app freezes on the loading screen after the latest update, and I have already reinstalled it twice."
```

## Input X (same as Prompt 1)

> The mobile app freezes on the loading screen after the latest update, and I have already reinstalled it twice.

## Expected answer (reference)

```text
UNDERSTANDING: The customer's mobile app freezes on the loading screen after an update, even after reinstalling.
REASONING: Like the examples where a feature crashes or the service is unavailable, this is a malfunction of the product, not a question about payment, account settings or a new feature.
CATEGORY: Technical issue
```

- **y (correct label):** `Technical issue`

## Actual run (few-shot)

Run in Google Colab (Lab 1.5) with the Gemini API, model `gemini-3.5-flash-lite`, temperature 0.

```text
UNDERSTANDING: The user's mobile app freezes on the loading screen following the latest update, despite reinstalling it multiple times.
REASONING: The problem describes an application that is broken and unusable due to freezing, which falls under the definition of a technical issue rather than billing, account management, or a feature request.
CATEGORY: Technical issue
```

Parsed by the notebook:

| Stage | Result |
|---|---|
| 1. Data understanding | The user's mobile app freezes on the loading screen following the latest update, despite reinstalling it multiple times. |
| 2. Reasoning | The problem describes an application that is broken and unusable due to freezing, which falls under the definition of a technical issue rather than billing, account management, or a feature request. |
| 3. Inference (y) | `Technical issue` |
| Reference label | `Technical issue` |
| Match | YES |

## Zero-shot vs few-shot (same X, real results)

| Aspect | Prompt 1 (zero-shot) | Prompt 2 (few-shot) |
|---|---|---|
| Examples given | None | 8 (2 per category) |
| Predicted category | Technical issue | Technical issue |
| Matches reference (`Technical issue`)? | Yes | Yes |
| Followed the three-line format? | Yes | Yes |
| Valid label? | Yes | Yes |
| UNDERSTANDING | Same meaning; "despite reinstalling it" | Same meaning; "despite reinstalling it multiple times" |
| REASONING | One sentence (24 words): the app is "unavailable ... due to a functional defect" | One sentence (31 words): the app is "broken and unusable", and it names the three categories it was rejected from |
| Valid output | Yes | Yes |

## Conclusion

With the same input X, both prompts gave the correct label, `Technical issue`, and both followed the three-line output format exactly. The examples did not change the label, which is expected for a clear ticket that matches the definition of a technical issue. The only visible difference is in the REASONING line: the few-shot answer is a little longer and explicitly rules out Billing, Account management and Feature request, while the zero-shot answer only justifies the chosen category. This difference is small, and at temperature 0 it could also be ordinary wording variation, so it is not evidence that the examples improved the reasoning.

Because this ticket is not borderline, this one comparison cannot show whether few-shot prompting helps. A larger or harder test set is needed to measure that, such as the six-ticket test in the notebook (which includes two borderline tickets) and the 1,000-example set of Lab 1.6.

## Extra observation: end-to-end pipeline demo

In the notebook, `run_pipeline` (few-shot mode) classified a second ticket that was not part of Prompts 1 and 2:

- **X:** "Please add a way to export my invoices as a CSV file."
- **Stage 1:** The customer is requesting a new functionality to export invoices in CSV format.
- **Stage 2:** The user is suggesting an improvement or new capability for the product rather than reporting a bug or managing their account/billing.
- **y:** `Feature request`

The ticket contains a Billing keyword ("invoices"), but the model classified it by the main request (a new capability), which follows the "main problem wins" rule in the system prompt. This is a single run, so it shows the pipeline working end to end and is not a measured result.
