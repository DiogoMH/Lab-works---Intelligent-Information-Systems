# Notebooks (Labs 1.5 and 1.6)

Two Google Colab notebooks that run the same agent, **TicketTriage** (Gemini, one system prompt, four stages), on support tickets. The agent reads a ticket **X** and returns a category **y**: `Billing`, `Technical issue`, `Account management` or `Feature request`.

| | Lab 1.5 | Lab 1.6 |
|---|---|---|
| File | `end_to_end_ticket_triage.ipynb` | `rag_ticket_triage.ipynb` |
| Question | Can one agent classify a ticket end to end with prompt engineering? | Does retrieving similar tickets from a vector database help? |
| Examples in the prompt | none (zero-shot) or 8 fixed ones (few-shot) | none, the same 8 fixed ones, or the 3 most similar from ChromaDB (RAG) |
| Data | 10 seed examples (`data/examples.csv`) | 1,200 examples (`data/examples_1200.csv`) |
| Test set | 6 new tickets (4 clear, 2 borderline) | 30 new tickets (16 clear, 14 borderline) (`data/test_tickets.csv`) |
| Gemini calls in a full run | about 14 | about 90 |
| Extra libraries | `google-genai`, `pandas`, `matplotlib` | the same, plus `chromadb`, `scikit-learn` |

## What both notebooks share

- **Setup:** the Gemini key is read from Colab Secrets (`userdata.get('GEMINI_KEY')`) and is never written in the notebook. Model: `gemini-3.5-flash-lite`, temperature 0.
- **The agent:** one system prompt (same text as `prompts/agent_system_prompt.md`) that defines the four stages (data understanding, reasoning, inference, output generation), the four categories, the rules and the output format.
- **Output contract:** three lines, `UNDERSTANDING:`, `REASONING:` and `CATEGORY:`. The label after `CATEGORY:` is y.
- **`parse_output`:** splits the answer into the three parts and checks that y is one of the four valid labels.
- **Fallback:** if the answer is not a valid label, the pipeline returns `NEEDS HUMAN TRIAGE` instead of guessing.

## Lab 1.5: `end_to_end_ticket_triage.ipynb`

| Section | Content |
|---|---|
| 0 | Setup and a check that the model is available for your key |
| 1-2 | The 10 (X, y) examples and the system prompt |
| 3-4 | The zero-shot and few-shot prompts; `ask_gemini` and `parse_output` |
| 5-6 | One ticket ("The mobile app freezes on the loading screen after the latest update...") with each prompt |
| 7 | `run_pipeline`: the whole system in one function, with a log of every stage |
| 8 | Test on 6 new tickets, each classified with both prompts |
| 9-10 | Charts and the written reflection |

Results (run in Colab):

| Test | Zero-shot | Few-shot |
|---|---|---|
| The demo ticket (reference `Technical issue`) | correct | correct |
| 6 new tickets | 5 / 6 (0.83) | 6 / 6 (1.00) |

The only difference is ticket T6, a borderline case ("Payment keeps failing at checkout with error 402 and the page..."): zero-shot got it wrong, few-shot labeled it `Technical issue`. This is **one ticket out of six**, so it suggests that examples can help on borderline cases but does not prove it.

## Lab 1.6: `rag_ticket_triage.ipynb`

| Section | Content |
|---|---|
| 0 | Setup; `RPM_LIMIT = 15` is the rate limit of the model |
| 1 | Generates the 1,200 examples (fixed seed, same as `data/examples_1200.csv`) |
| 2 | The 30 test tickets (none of them is in the database) |
| 3 | Stores the 1,200 examples in ChromaDB (about 3 minutes the first time) and plots them in 2D with PCA |
| 4 | `retrieve(x, k=3)`: the 3 most similar stored tickets, by cosine similarity |
| 5-6 | Three prompt builders (zero-shot, few-shot, RAG) and `classify(ticket, mode)` |
| Demo | Every stage on one borderline ticket ("I paid for the yearly plan but now I cannot log in...") |
| 7 | Evaluation on the 30 tickets with four methods, charts, reflection |

Results (run in Colab, 30 tickets):

| Method | Correct | Clear (16) | Borderline (14) |
|---|---|---|---|
| Zero-shot | 30 / 30 | 1.00 | 1.00 |
| Few-shot (8 fixed examples) | 30 / 30 | 1.00 | 1.00 |
| RAG (3 retrieved) | 30 / 30 | 1.00 | 1.00 |
| kNN vote (no LLM) | 29 / 30 | 1.00 | 0.93 |

Retrieval quality: on average 97% of the retrieved tickets had the reference label, and the closest retrieved ticket had an average similarity of 0.75.

How to read this:
- **All three LLM methods got every ticket right, so RAG did not improve accuracy on this test.** There was no room to improve.
- **Retrieval alone is already very good:** the kNN vote, which uses no LLM, got 29 / 30. The synthetic database is close to the test tickets, so the neighbours almost always have the right label.
- **The one case where they differ is T30** ("Please add a way to see why a payment failed instead of a generic error"). The kNN vote chose `Technical issue` because most neighbours had that label, while the LLM correctly answered `Feature request`. Here the LLM used the category definitions instead of copying the neighbours, which is what the last sentence of the RAG prompt asks for.
- The Lab 1.5 result (zero-shot 5 / 6) and the Lab 1.6 result (zero-shot 30 / 30, including the similar ticket T18, error 402) are different tests and are not in contradiction: each is one run at temperature 0 on a small, hand-written set.

## How to run

1. Open the notebook in Google Colab (**File → Upload notebook**).
2. **Tools → Secrets**: add `GEMINI_KEY` with your Gemini API key and turn on **Notebook access**.
3. **Runtime → Run all**.

Notes:
- If `gemini-3.5-flash-lite` is not available for your key, change `MODEL` in the setup cell (the Lab 1.5 notebook lists the available Flash models).
- Lab 1.6 waits between calls to stay below `RPM_LIMIT`; the evaluation takes about 7 minutes. If you get 429 errors, lower `RPM_LIMIT` and run the evaluation cell again: finished calls are kept and failed ones are marked `API ERROR` instead of being counted as wrong answers.
- The first ChromaDB call downloads a small embedding model (`all-MiniLM-L6-v2`, about 80 MB).
- The notebooks in this repository are saved without outputs. Run them once and save a copy to keep the outputs.

## Limitations

- The 1,200 examples are synthetic and templated; the 30 test tickets were written by the same author. This favors retrieval and makes the test easy.
- Small tests (6 and 30 tickets), one run each, temperature 0. The results are a demonstration, not a statistical comparison.
- Text only: voice and screenshot tickets would be converted to text first (see `PROJECT.md`), which is not implemented here.
