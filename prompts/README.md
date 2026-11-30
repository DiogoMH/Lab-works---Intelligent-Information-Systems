# /prompts/ - AI agent prompts (Labs 1.4-1.6)

This folder contains the prompt engineering for the project **"Prompt, Retrieve, Reason - a multimodal AI agent for support-ticket classification"**. See the root `PROJECT.md` for the full end-to-end description and `/data/` for the (X, y) examples.

## 1. The system as a single AI agent

One agent, called **TicketTriage**, performs the whole pipeline.

| | |
|---|---|
| **Input X** | One customer ticket as text. A voice message arrives as its Whisper transcript and a screenshot as a Gemma/Gemini description, so the agent always receives text. |
| **Agent** | A single LLM (Gemini) guided by one system prompt that defines its stages |
| **Output y** | One category: `Billing`, `Technical issue`, `Account management` or `Feature request` |

### Stages inside the agent

```
X (ticket text)
   |
   v
1. Data understanding  - what is the customer's main problem?
   |
   v
2. Reasoning           - which category definition fits best?
   |
   v
3. Inference           - choose exactly one category
   |
   v
4. Output generation   - three-line answer, label on the last line
   |
   v
y (category)
```

In the full system, the conversion of voice and image to text (designed, see `PROJECT.md`) and the retrieval of similar tickets (Lab 1.6, see `prompt_3_rag.md`) happen before the agent. They are not part of Prompts 1 and 2.

## 2. Files

| File | Content |
|---|---|
| `agent_system_prompt.md` | The shared system prompt that defines the agent, its stages, the categories and the output format |
| `prompt_1_zero_shot.md` | Prompt 1: one new ticket, no examples |
| `prompt_2_few_shot.md` | Prompt 2: the same ticket plus 8 known (X, y) pairs from `data/examples.csv` |
| `prompt_3_rag.md` | Prompt 3 (Lab 1.6): the same agent, with the 3 most similar tickets retrieved from ChromaDB instead of fixed examples |

Prompt files 1 and 2 have the same sections: the prompt, the input X, the expected answer (reference), the actual run (real Gemini output) and notes. `prompt_2_few_shot.md` also has a zero-shot vs few-shot comparison table, a conclusion and an extra pipeline example.

## 3. Output contract

Every answer has exactly three lines:

```text
UNDERSTANDING: <one sentence>
REASONING: <one or two sentences>
CATEGORY: <Billing | Technical issue | Account management | Feature request>
```

To store or evaluate the prediction, take the text after `CATEGORY:` as y. The first two lines show the intermediate steps and are only kept for inspection and for the Lab 1.5 demonstration.

## 4. How the two prompts differ

| | Prompt 1 (zero-shot) | Prompt 2 (few-shot) |
|---|---|---|
| System prompt | same | same |
| Known (X, y) pairs | none | 8, two per category |
| New ticket X | same | same |
| Relies on | category definitions and rules | definitions, rules and imitation of examples |

## 5. Design choices

- **One agent, one prompt:** all stages live in a single system prompt, as the lab requires, instead of separate model calls.
- **Closed label set:** the prompt lists the four valid labels and forbids anything else, so the output can be validated automatically (the validator in the UML diagrams).
- **Explicit tie-break rules:** "main problem wins" and "login problems are Account management" match the labeling rules in `data/README.md`.
- **Same X in both prompts:** keeps the comparison fair.

## 6. Status and next steps

- **Lab 1.5 (done):** both prompts were run through the Gemini API in Google Colab (model `gemini-3.5-flash-lite`, temperature 0). The real outputs are in the "Actual run" section of each prompt file, and the comparison table and conclusion are in `prompt_2_few_shot.md`. The reference answers are the correct labels written by hand.
- **Result:** on the test ticket both prompts returned the correct label, `Technical issue`, in the exact three-line format. The ticket is a clear case, so this comparison does not show whether the examples help. The notebook's six-ticket test (with two borderline tickets) is meant for that.
- **Lab 1.6 (done):** the fixed examples were replaced by the 3 most similar tickets retrieved from ChromaDB (`prompt_3_rag.md`, `notebooks/rag_ticket_triage.ipynb`). On 30 new test tickets, zero-shot, fixed few-shot and RAG all got 30/30 in the run reported in the notebook, so the test could not show an improvement from RAG.
