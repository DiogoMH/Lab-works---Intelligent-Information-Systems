# Prompt 1 - Zero-shot

One new observation X and no examples. The agent must find the output y from the instructions alone.

## Prompt

```text
[SYSTEM]
<contents of agent_system_prompt.md>

[USER]
Ticket (input type: text):
"The mobile app freezes on the loading screen after the latest update, and I have already reinstalled it twice."

Classify this ticket.
```

## Input X

> The mobile app freezes on the loading screen after the latest update, and I have already reinstalled it twice.

## Expected answer (reference)

```text
UNDERSTANDING: The customer's mobile app freezes on the loading screen after an update, even after reinstalling.
REASONING: The product is not working as it should, which matches the definition of a technical issue; there is no question about payment, account or a new feature.
CATEGORY: Technical issue
```

- **y (correct label):** `Technical issue`

## Actual run (zero-shot)

Run in Google Colab (Lab 1.5) with the Gemini API, model `gemini-3.5-flash-lite`, temperature 0.

```text
UNDERSTANDING: The customer's mobile app freezes on the loading screen following the latest update, despite reinstalling it.
REASONING: Since the app is freezing and unavailable to use due to a functional defect after an update, this is classified as a technical issue.
CATEGORY: Technical issue
```

Parsed by the notebook:

| Stage | Result |
|---|---|
| 1. Data understanding | The customer's mobile app freezes on the loading screen following the latest update, despite reinstalling it. |
| 2. Reasoning | Since the app is freezing and unavailable to use due to a functional defect after an update, this is classified as a technical issue. |
| 3. Inference (y) | `Technical issue` |
| Reference label | `Technical issue` |
| Match | YES |

## Notes

- **Format:** the answer followed the exact three-line format, with no text outside it.
- **Valid label:** the value after `CATEGORY:` is one of the four valid labels, so the validator accepts it.
- **Correct:** it matches the reference label.
- **Reasoning:** the model understood the problem correctly (a malfunction after an update) and used the "broken or unavailable" part of the category definition. It did not need any examples.
- **Limit of this test:** the ticket is a clear case, so a correct zero-shot answer is expected. It shows that the instructions alone are enough here, not how the agent behaves on borderline tickets.
