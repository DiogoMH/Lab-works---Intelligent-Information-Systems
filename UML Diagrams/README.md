# /uml/ - UML diagrams: how GAI is integrated into the product (Lab 1.3)
 
This folder contains the UML diagrams for the project **"Prompt, Retrieve, Reason - a multimodal AI agent for support-ticket classification"**. They show how generative AI (GAI) is integrated into a real product: a customer-support platform. See the root `PROJECT.md` for the end-to-end description, `/data/` for the (X, y) examples and `/prompts/` for the agent prompts.
 
## 1. Target company and product
 
**Company: Zendesk** (customer-support software).
 
**Why it fits:** the project classifies incoming support tickets into one of four categories (Billing, Technical issue, Account management, Feature request) so they can be routed to the right team. Zendesk is a ticketing platform where tickets already arrive by email, web form and voice, so the classifier fits as an add-on service.
 
**Integration idea:**
1. A customer submits a ticket in Zendesk.
2. Zendesk sends a "ticket created" webhook to our AI Ticket Classifier Service.
3. The service converts the ticket to text, finds similar past tickets, asks Gemini to classify it, and validates the answer.
4. The service writes the category back to the ticket through the Zendesk Ticket API.
5. A support agent can correct the category, and the correction is stored as a new example.

## 2. Where GAI is used
 
| GAI component | Role in the product | Stage |
|---|---|---|
| Whisper | Speech-to-text for voice-message tickets | Conversion to text |
| Gemma / Gemini (vision) | Text description of screenshot tickets | Conversion to text |
| Embedding model + ChromaDB | Find the 3 most similar labeled tickets | Retrieval (Lab 1.6) |
| Gemini API | Classify the ticket with a zero-shot or few-shot prompt | Reasoning and inference |
 
Only the classification step produces the final label y. The other components prepare the input X and the context.
 
## 3. Diagrams
 
| # | File | UML type | Question it answers |
|---|---|---|---|
| 1 | `01_use_case.puml` / `.png` | Use case | Who uses the system, and what can they do? |
| 2 | `02_component.puml` / `.png` | Component | Which parts exist, and where does GAI plug into Zendesk? |
| 3 | `03_sequence.puml` / `.png` | Sequence | In what order do the parts talk to each other for one ticket? |
| 4 | `04_activity.puml` / `.png` | Activity | What is the step-by-step flow from X to y? |
| 5 | `05_class.puml` / `.png` | Class | What are the main classes and how are they related? |
 
### 3.1 Use case diagram
 
![Use case diagram](01_use_case.png)
 
- **Actors:** Customer, Support Agent, Support Manager, and two external systems (Gemini API, Whisper).
- **Main flow:** Submit ticket, then Convert voice/image to text, Retrieve 3 similar past tickets, Classify ticket category and Route ticket to team. Each step is an `<<include>>` of the previous one.
- **Feedback:** "Review / correct category" extends the classification, because a corrected label feeds the example database.
- **Manager:** monitors accuracy and feedback.
### 3.2 Component diagram
 
![Component diagram](02_component.png)
 
This is the main integration diagram. It has three groups:
- **Zendesk (host product):** Ticket Intake, Ticket API, Triggers/Webhooks and Agent Workspace.
- **AI Ticket Classifier Service (our solution):** Orchestrator Agent (ReAct-style), Modality Converter, Prompt Builder, Retriever, Result Validator and the ChromaDB database.
- **External GAI services:** Whisper, Gemma/Gemini for images, the Gemini API for classification, and the embedding model.
The Orchestrator Agent is the single agent from Lab 1.4. It receives the webhook, calls the other components, and writes the result back to the Ticket API. Corrected labels from the Agent Workspace return to the Orchestrator and are stored in ChromaDB.
 
### 3.3 Sequence diagram
 
![Sequence diagram](03_sequence.png)
 
One ticket from start to finish in 22 numbered steps. It shows three decision blocks:
- **alt (voice/screenshot vs text):** non-text tickets go through the converter first, text passes through.
- **alt (valid vs invalid label):** a valid label updates the ticket and routes it, an invalid or low-confidence one marks the ticket "needs human triage".
- **opt (agent correction):** if the support agent corrects the label, Zendesk notifies the service and the corrected (X, y) pair is added to ChromaDB.
### 3.4 Activity diagram
 
![Activity diagram](04_activity.png)
 
The end-to-end pipeline as a flow: receive ticket, switch on input type (voice, screenshot, text), clean and extract key facts, embed, retrieve 3 similar tickets, build the few-shot prompt, call Gemini, receive the label, validate it, write it to Zendesk or flag for a human, then optionally store a correction. It matches the stages in `PROJECT.md`.
 
### 3.5 Class diagram
 
![Class diagram](05_class.png)
 
- **Data classes:** `Ticket`, `LabeledExample` and the enums `Category` and `InputType`.
- **Converters:** the interface `Converter` with three implementations: `WhisperConverter`, `ImageDescriber` and `PassThroughConverter`.
- **Pipeline classes:** `Retriever`, `VectorStore`, `PromptBuilder`, `LLMClient` and `Validator`.
- **Integration class:** `ZendeskClient`, which updates tickets and flags them for human triage.
- **Coordinator:** `OrchestratorAgent` uses all of the above to classify a ticket and handle feedback.
## 4. How the diagrams were made
 
- **Tool:** [PlantUML](https://plantuml.com/). Each `.puml` file is the diagram source, and each `.png` is the rendered image.
- **LLM:** the PlantUML sources were generated with an LLM (Claude) from the project description, then reviewed and corrected. The prompt asked for five diagram types showing how GAI is integrated into the product.
- **Check:** all five files were rendered with PlantUML and Graphviz without syntax errors.
## 5. How to view or edit the diagrams
 
**Online:** open a `.puml` file, copy its text and paste it into the PlantUML online editor, for example https://www.plantuml.com/plantuml/uml/.
 
**Locally** (needs Java and Graphviz):
 
```bash
java -jar plantuml.jar -tpng -charset UTF-8 *.puml
```
 
## 6. Limitations
 
- The diagrams describe the planned design. The retrieval step with ChromaDB is implemented in Lab 1.6, and the multimodal conversion follows the two reference Colab notebooks.
- Zendesk-specific details (webhook payloads, Ticket API fields) are simplified.
- Error handling is shown only for an invalid or low-confidence label. Timeouts and API failures are not modeled.
