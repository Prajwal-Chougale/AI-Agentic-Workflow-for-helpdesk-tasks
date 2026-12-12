# ALIA – Agentic Employee Helpdesk (Microsoft Copilot Studio)

![Platform](https://img.shields.io/badge/Platform-Microsoft%20Copilot%20Studio-6B46C1)
![Flows](https://img.shields.io/badge/Agent%20Flows-Power%20Automate-0066FF)
![Channel](https://img.shields.io/badge/Channel-Microsoft%20Teams-4C51BF)
![Pattern](https://img.shields.io/badge/Pattern-Human--in--the--loop-2F855A)
![Status](https://img.shields.io/badge/Status-Published%20%26%20Tested-success)

**ALIA** is an AI helpdesk agent for employees, built with **Microsoft Copilot Studio agent flows**.
An employee asks a question. ALIA looks for the answer in company knowledge (the employee handbook and holiday calendar) and replies in **Microsoft Teams**.
If ALIA can't find an answer, or the employee isn't happy with it, ALIA **sends the question to the right person in HR, Finance, Sales or another team**.
That person's answer goes back to the employee in Teams. ALIA also collects **event feedback** and passes it to HR.

> **Note:** This is a **portfolio/showcase repository**. ALIA was built and runs in a corporate Microsoft 365 tenant, so the solution package can't be exported or shared.
> This repo describes the design, architecture and test results using screenshots. Personal data, company names and environment IDs are redacted.

---

## Table of Contents
- [Key Features](#key-features)
- [Architecture](#architecture)
- [How It Works](#how-it-works)
- [Workflow 1 – Knowledge Answer + Satisfaction Check](#workflow-1--knowledge-answer--satisfaction-check)
- [Workflow 2 – Department Routing to a Human Expert](#workflow-2--department-routing-to-a-human-expert)
- [Workflow 3 – Feedback Collection](#workflow-3--feedback-collection)
- [Test Questions](#test-questions)
- [Tech Stack](#tech-stack)
- [Repository Structure](#repository-structure)
- [How to Rebuild ALIA](#how-to-rebuild-alia)
- [Key Learnings](#key-learnings)
- [Future Improvements](#future-improvements)
- [Author](#author)

---

## Key Features
| Feature | Description |
|---|---|
| **Answers from company knowledge** | Agent 1 searches company documents (handbook, holiday calendar) before doing anything else. |
| **AI intent classification** | An AI **Classify** step sorts each request into *Answer found*, *No answer*, *Feedback* or *Other*. |
| **Answers with sources** | Agent 2 formats the answer with its source, category / owning team, and a summary for the reviewer. |
| **Satisfaction check** | The employee gets a Teams card asking *"Are you satisfied?"* (Yes / No). |
| **Routing to the right department** | An AI **Decision** step picks the owning team: **HR**, **Finance**, **Sales** or **Others**. |
| **Human-in-the-loop** | The responsible person gets a *Request information* card in Teams and answers the question there. |
| **Feedback collection** | Employees submit feedback on a meeting or event, and HR receives it in Teams. |
| **Delivered in Teams** | Every answer and notification arrives as a Microsoft Teams chat message. |

---

## Architecture

![ALIA Architecture](docs/architecture.png)

<details>
<summary><b>Mermaid version (rendered by GitHub)</b></summary>

```mermaid
flowchart LR
    U([Employee<br/>'How can I help you?']) --> P[Compose question<br/>+ Initialize variable]
    P --> A1[Agent 1<br/>Main AI agent]
    KB[(Knowledge<br/>Employee handbook<br/>Holiday calendar)] <--> A1
    A1 --> C{Classify - AI}

    %% Workflow 1
    C -- Answer found --> A2[Agent 2<br/>Format answer + sources]
    A2 --> T1[Post answer to Teams]
    T1 --> H1[/Human review:<br/>Are you satisfied? Yes/No/]
    H1 --> IF{Satisfied?}
    IF -- Yes --> E([End])
    IF -- No --> D

    %% Workflow 2
    C -- No answer / Other --> D{Decision - AI<br/>Which department?}
    D --> HR[/HR expert/]
    D --> FIN[/Finance expert/]
    D --> SAL[/Sales expert/]
    D --> OTH[/Others expert/]
    HR & FIN & SAL & OTH --> T2[Post expert answer to Teams]
    T2 --> E

    %% Workflow 3
    C -- Feedback --> F[/Taking input:<br/>Event + feedback/]
    F --> T3[Post feedback to HR in Teams]
    T3 --> E
```
</details>

### Components
| Step in the flow | Type | Purpose |
|---|---|---|
| Manual trigger – *"How can I help you"* | Trigger | Takes the employee's question as input. |
| Ques (Compose) / Variable | Data operation | Stores the question and sets up the flow variables. |
| **Agent 1** | AI agent | Main agent. Searches the knowledge sources for an answer. |
| **Classify** | AI | Sorts the result: *Got answer*, *Not got*, *Feedback*, *Other*. |
| **Agent 2** | AI agent | Formats the answer (answer, source, category, summary for the reviewer). |
| Post message in a chat or channel | Teams connector | Sends the answer to the employee. |
| Human review | Human-in-the-loop (Request information) | Asks *"Are you satisfied?"* with Yes / No options. |
| If / Filter | Condition | Ends the flow on **Yes**. Escalates to a person on **No**. |
| **Decision** | AI | Sends the question to HR, Finance, Sales or Others. |
| HR / Finance / Sales / Others human review | Human-in-the-loop | The responsible person answers the question in Teams. |
| Post message … (2) | Teams connector | Sends the expert's answer to the employee. |
| Taking input | Human-in-the-loop | Feedback form with *Meeting/Event name* and *Feedback/suggestion* fields. |
| Post message … (3) | Teams connector | Sends the feedback to HR. |

Full flow canvas in Copilot Studio:

![ALIA agent flow canvas](screenshots/00-overview/02-agent-flow-canvas.png)

---

## How It Works
1. The employee starts ALIA and types a question in the **"How can I help you"** prompt.

   ![Trigger input](screenshots/00-overview/01-trigger-input.png)
2. **Agent 1** searches the company knowledge sources.
3. **Classify** chooses one of three paths:
   - **Answer found** → [Workflow 1](#workflow-1--knowledge-answer--satisfaction-check)
   - **No answer / Other** → [Workflow 2](#workflow-2--department-routing-to-a-human-expert)
   - **Feedback** → [Workflow 3](#workflow-3--feedback-collection)

---

## Workflow 1 – Knowledge Answer + Satisfaction Check
**Scenario:** *"What are the public holidays for the Indian region in December?"*

ALIA finds the answer in the knowledge sources and sends it to the employee in Teams. It then asks whether the employee is satisfied. In this test the employee chose **No**, so ALIA asked the **Decision** step which department owns the question and sent it to the designated person.

**Flow run (annotated):**
![Workflow 1 run](screenshots/workflow-1-knowledge-answer-escalation/01-flow-run-annotated.png)

**AI answer with sources + satisfaction check in Teams:**
![AI answer and satisfaction check](screenshots/workflow-1-knowledge-answer-escalation/02-ai-answer-and-satisfaction-check.png)

**Designated person gets a card to answer the question:**
![Designated person answers](screenshots/workflow-1-knowledge-answer-escalation/03-designated-person-answers.png)

**Another detailed AI answer (Compassionate Leave policy) with source, category and a summary for the reviewer:**
![Detailed AI answer](screenshots/workflow-1-knowledge-answer-escalation/04-example-detailed-ai-answer.png)

---

## Workflow 2 – Department Routing to a Human Expert
**Scenario:** *"Will Compassionate Leave lapse or be carried forward?"*

In this run Agent 1 couldn't find a confident answer, so **Classify** sent the question straight to the **Decision** step. The Decision step chose the owning department and sent a *Request information* card to the designated person. That person's answer was posted back to the employee.

**Flow run (annotated):**
![Workflow 2 run](screenshots/workflow-2-department-routing/01-flow-run-annotated.png)

**Designated person receives the question:**
![Designated person request](screenshots/workflow-2-department-routing/02-designated-person-request.png)

**The employee receives the answer in Teams:**
![Final answer](screenshots/workflow-2-department-routing/03-final-answer-to-user.png)

**Another example – "What is the % of PF contribution from my salary?":**
![PF answer](screenshots/workflow-2-department-routing/04-example-answer-pf-question.png)

---

## Workflow 3 – Feedback Collection
**Scenario:** *"I want to give feedback on the Town Hall meeting."*

**Classify** recognises that the employee wants to give feedback. ALIA sends a feedback form (Meeting/Event name and Feedback/suggestion), and the submitted feedback is posted to the HR contact in Teams.

**Flow run (annotated):**
![Workflow 3 run](screenshots/workflow-3-feedback-collection/01-flow-run-annotated.png)

**Feedback form sent to the employee:**
![Feedback form](screenshots/workflow-3-feedback-collection/02-feedback-form-to-user.png)

**HR receives the feedback:**
![HR receives feedback](screenshots/workflow-3-feedback-collection/03-hr-receives-feedback.png)

---

## Test Questions
ALIA was tested with **12 real-world employee questions** covering HR policy, payroll, projects, sales, events and feedback.
See [`test-cases/test-questions.md`](test-cases/test-questions.md) for the full list. The original workbook is [`test-cases/List_of_questions_tested_on_ALIA.xlsx`](test-cases/List_of_questions_tested_on_ALIA.xlsx).

All test runs in Copilot Studio **Activity** finished with status **Succeeded**.

---

## Tech Stack
- **Microsoft Copilot Studio** – agent flows, AI agents, Classify and Decision steps
- **Generative AI** – answers grounded in knowledge sources
- **Human-in-the-loop** – *Request information* actions
- **Microsoft Teams connector** – posts messages and adaptive cards
- **Knowledge sources** – employee handbook (PDF), holiday calendar (Excel)

---

## Repository Structure
```
ALIA-Agentic-Workflow/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── architecture.png          # Architecture diagram
│   ├── architecture.mmd          # Mermaid source of the diagram
│   ├── PUBLISHING_GUIDE.md       # How this repo was published to GitHub
│   └── GITHUB_PROFILE_TEXT.md    # Repo description, topics, LinkedIn post
├── screenshots/
│   ├── 00-overview/
│   ├── workflow-1-knowledge-answer-escalation/
│   ├── workflow-2-department-routing/
│   └── workflow-3-feedback-collection/
└── test-cases/
    ├── test-questions.md
    └── List_of_questions_tested_on_ALIA.xlsx
```

---

## How to Rebuild ALIA
You can rebuild ALIA in your own Copilot Studio environment:
1. In **Copilot Studio**, create a new **Agent flow** with a manual trigger and a text input called *"How can I help you"*.
2. Add a **Compose** step for the question and an **Initialize variable** step.
3. Add an **Agent** step (Agent 1) and connect your knowledge sources, such as the employee handbook and holiday calendar.
4. Add a **Classify** step with these categories: *Got answer*, *Not got*, *Feedback*, *Other*.
5. **Got answer** branch: add Agent 2 (format the answer) → **Post message in a chat or channel** (Teams) → **Request information** (Yes/No satisfaction) → **Condition**.
6. **Not got** branch and **No** from the condition: add a **Decision** step (HR / Finance / Sales / Others) → a **Request information** step for each department's contact → **Post message** to the employee.
7. **Feedback** branch: add **Request information** (event + feedback) → **Post message** to HR.
8. **Publish** the flow, then test it from **Activity**.

---

## Key Learnings
- Using AI **Classify / Decision** steps keeps routing logic simple instead of building nested conditions.
- **Human-in-the-loop** means the employee always gets an answer, even when the AI doesn't know it.
- Asking the employee whether they're satisfied lets them tell ALIA when an AI answer isn't good enough.
- Including sources and a summary for the reviewer in each AI answer makes answers easier to trust and audit.

## Future Improvements
- [ ] Publish ALIA as a Teams / Microsoft 365 Copilot agent so it's started by chat instead of a manual trigger
- [ ] Store designated contacts per department in environment variables or a SharePoint list
- [ ] Log questions, answers and satisfaction results to a SharePoint list or Dataverse table for analytics
- [ ] Remove internal citation tags (e.g. `[doc:...]`) from AI answers before posting to Teams
- [ ] Add a timeout or reminder when the designated person doesn't respond

---

## Author
**Prajwal Annasab Chougale**
LinkedIn: [your-linkedin-url] · GitHub: [@your-username]

## License
This project is licensed under the [MIT License](LICENSE). Screenshots are for demonstration only.
