<div align="center">

<img src="assets/banner.svg" alt="CrewAI Agents Playground" width="100%"/>

**Three hands-on projects where AI agents plan, write, support and reach out, passing work along like a relay race.**

![Python](https://img.shields.io/badge/Python-3.10--3.12-3776AB?logo=python&logoColor=white)
![CrewAI](https://img.shields.io/badge/CrewAI-multi--agent-6366f1)
![Groq](https://img.shields.io/badge/LLM-Groq-f55036)
![Streamlit](https://img.shields.io/badge/UI-Streamlit-FF4B4B?logo=streamlit&logoColor=white)
![Colab](https://img.shields.io/badge/Notebooks-Google%20Colab-F9AB00?logo=googlecolab&logoColor=white)

[Quick start](#-quick-start) · [Projects](#-the-three-quests) · [Web UI](#-web-ui-the-quest-map) · [Deploy](#-deploy) · [Safety](#-safety-notes)

</div>

---

## 🌊 The big picture

Every project follows the same flow: you give the crew a goal, agents take turns, and each one builds on what the one before it produced.

<img src="assets/pipeline.svg" alt="Animated agent pipeline" width="100%"/>

```mermaid
flowchart LR
    U([🧑 You]) -->|topic or question| C{{🧠 Crew}}
    C --> A1[🤖 Agent 1]
    A1 -->|context| A2[🤖 Agent 2]
    A2 -->|context| A3[🤖 Agent 3]
    A3 --> G{🛡️ Guardrail}
    G -- pass --> R([✅ Result])
    G -- fail, retry --> A2
    T[(🔧 Tools)] -.-> A1
    T -.-> A2
    classDef good fill:#22c55e,color:#fff,stroke:none
    classDef agent fill:#6366f1,color:#fff,stroke:none
    class R good
    class A1,A2,A3 agent
```

---

## 🧭 The three quests

| # | Notebook | What it builds | You will learn |
|---|----------|----------------|----------------|
| 1 | `1_research_write_article.ipynb` | Planner → Writer → Editor produce an article | Agents, tasks, sequential process, context passing, guardrails |
| 2 | `2_customer_support.ipynb` | Support agent + QA reviewer answer from a local FAQ | Custom tools, guardrails with retries, memory |
| 3 | `3_tools_customer_outreach.ipynb` | Researcher + writer draft a personalized email | Web search, Pydantic tools, human approval gate |

### 📝 Quest 1: Research and write an article

```mermaid
flowchart LR
    T([Topic]) --> P[📝 Content Planner]
    P -->|outline| W[✍️ Content Writer]
    W -->|draft| E[🔍 Editorial Reviewer]
    E --> F([📄 Final article])
    FC[🕵️ Fact Checker<br/>optional] -.-> E
```

- Guardrail checks minimum length and Markdown headings.
- Good to know: the length instruction was not followed closely (about 1,582 words came back for an ~800-word request). With no search tool, any references are unverified, so treat output as a draft.

### 🎧 Quest 2: Multi-agent customer support

```mermaid
flowchart TD
    Q([❓ Customer question]) --> S[🎧 Support agent]
    S -->|looks up| FAQ[(📚 FAQ tool)]
    FAQ --> S
    S -->|draft answer| QA[🧐 QA reviewer]
    QA --> GR{🛡️ support_answer_guardrail}
    GR -- valid --> OK([✅ Answer sent])
    GR -- invalid --> RT[🔁 Retry, up to 2 times]
    RT --> S
```

- If the FAQ has no answer (for example refund policy), the agent says so instead of guessing.
- Memory needs an explicitly configured embedder, because Groq has no embedding model.

### 💌 Quest 3: Custom tools for customer outreach

```mermaid
flowchart TD
    L([🏢 Lead brief]) --> R[🔎 Researcher]
    R -.->|optional| SE[(🌐 Serper search)]
    R --> W[✉️ Outreach writer]
    W --> ST[(😊 Sentiment tool)]
    W --> EC[(🧾 Email structure checker)]
    W --> D[📨 Draft email]
    D --> H{🙋 Human types APPROVE?}
    H -- yes --> S[[📤 Stub send, logs only]]
    H -- no --> X([🛑 Not sent])
```

- Emails are **drafts only**. The send function is a stub that never sends anything.
- The sentiment tool is a teaching toy: it got 2 of 5 test sentences right and fails on mixed sentiment, sarcasm and negation.

---

## 🚀 Quick start

### Option A: Notebooks (Google Colab)

1. Open a notebook in [Google Colab](https://colab.research.google.com).
2. Add **Secrets** (key icon): `GROQ_API_KEY` (required) and `SERPER_API_KEY` (optional).
3. Install and run top to bottom:
   ```python
   %pip -q install -U "crewai[litellm]" crewai-tools groq
   ```

Get a free Groq key at [console.groq.com/keys](https://console.groq.com/keys).

### Option B: Web UI on your computer

```powershell
cd crew_ui
python -m venv venv
venv\Scripts\activate
python -m pip install -r requirements.txt
copy .env.example .env      # add your GROQ_API_KEY inside
python -m streamlit run app.py
```

macOS or Linux: activate with `source venv/bin/activate`. If `pip.exe` or `streamlit.exe` is blocked, always call them through `python -m`.

```mermaid
flowchart LR
    A[1. Create venv] --> B[2. pip install] --> C[3. Add .env key] --> D[4. streamlit run] --> E([🌐 localhost:8501])
```

> **Seeing `No module named 'crewai'`?** You installed into a different Python than the one running Streamlit. Activate the venv first, then run `python -m pip install -r requirements.txt` again.

---

## 🗺️ Web UI: the quest map

`crew_ui/` runs the same three crews in a browser as a game-style map.

- 🟣 Each agent is a node that **pulses** while working and turns **green with a ✓** when done.
- ✨ Data packets travel along the edges as work is handed over.
- 💭 A live feed streams agent starts, model replies, tool calls and results from CrewAI's event bus.
- 🏆 XP bar, levels and achievement badges update as the crew runs.
- 📥 Expand every agent's output, then download the final result as Markdown.
- 🎛️ Options: Fact Checker (quest 1), QA reviewer (quest 2), Serper search (quest 3), Deep planning mode.

```mermaid
sequenceDiagram
    participant You
    participant UI as Streamlit UI
    participant Crew as CrewAI crew
    participant LLM as Groq LLM
    You->>UI: Launch quest
    UI->>Crew: kickoff()
    loop each agent
        Crew->>LLM: prompt + context
        LLM-->>Crew: reply or tool call
        Crew-->>UI: event (thinking, tool use)
        UI-->>You: node pulses, feed updates
    end
    Crew-->>UI: final result
    UI-->>You: ✅ result + download
```

| File | Purpose |
|------|---------|
| `crew_ui/app.py` | Streamlit interface, run loop, result display |
| `crew_ui/crews.py` | Builds the three crews (agents, tasks, tools, guardrail) |
| `crew_ui/events.py` | Forwards CrewAI events to the UI |
| `crew_ui/ui_graph.py` | Renders the animated quest map (HTML/SVG) |
| `crew_ui/requirements.txt` | Dependencies |
| `crew_ui/.env.example` | Key template (copy to `.env`, never commit `.env`) |

---

## ☁️ Deploy

```mermaid
flowchart LR
    G[📤 Push to GitHub] --> S[🔑 share.streamlit.io]
    S --> M[📄 Main file: crew_ui/app.py]
    M --> P[🐍 Python 3.12 + Secrets]
    P --> D([🚀 Deploy])
    D -. git push .-> D
```

1. Push the repo to GitHub and sign in at [share.streamlit.io](https://share.streamlit.io).
2. **Create app**, pick the repo and branch `main`, set **Main file path** to `crew_ui/app.py`.
3. In **Advanced settings** choose **Python 3.12** and add secrets:
   ```toml
   GROQ_API_KEY = "your_groq_key"
   # SERPER_API_KEY = "optional"
   ```
4. Click **Deploy**. Later pushes redeploy automatically.

**Heads up**
- A key in Secrets is shared by all visitors and uses your Groq quota. For public apps, let visitors paste their own key, or restrict viewers by email.
- Live events use one global queue, so two simultaneous runs will mix activity. Fine for a demo.
- CrewAI is heavy. If the free tier runs out of memory, try Hugging Face Spaces (Docker) or Render.

---

## 🤖 Models

Called through LiteLLM via Groq:

| Model | Used for |
|-------|----------|
| `groq/openai/gpt-oss-120b` | Main agents (notebooks 1 and 2, default in 3) |
| `groq/openai/gpt-oss-20b` | Researcher in notebook 3 |
| `groq/qwen/qwen3.8-27b` | Fallback once the daily quota is used up |

Model availability on Groq changes. If an ID fails, list current models with the `/openai/v1/models` call in Notebook 3 and update the `LLM(model=...)` lines.

---

## 🛡️ Safety notes

- Outreach emails are **drafts only**. Nothing is sent automatically.
- Never store passwords, API keys, payment details or sensitive personal data in agent memory.
- Example companies and people (CampusHelp, Northstar Learning, Aarav Mehta) are fictional.
- Outputs from agents without search tools are unverified. Check facts before using them.

## ⚠️ Known limitations

- Notebooks use `google.colab.userdata`; to run locally, replace it with `os.environ["GROQ_API_KEY"]`.
- Notebooks use top-level `await` (`kickoff_async`), which works in Jupyter or Colab but not plain scripts.
- Groq free-tier rate limits apply (Notebook 1 uses a 60 s cooldown between runs).
- Web UI: only one crew run at a time per server; project 1 shows fewer thinking steps because `gpt-oss` hidden reasoning is not exposed.

## 📁 Repository structure

```
crew_ai_agents_projects/
├── assets/
│   ├── banner.svg
│   └── pipeline.svg
├── 1_research_write_article.ipynb
├── 2_customer_support.ipynb
├── 3_tools_customer_outreach.ipynb
├── readme.md
└── crew_ui/
    ├── app.py  crews.py  events.py  ui_graph.py
    ├── requirements.txt
    ├── .env.example
    └── .gitignore
```

<div align="center">

**Tech stack:** Python · CrewAI · crewai-tools · LiteLLM · Groq · Pydantic · pandas · Streamlit · Google Colab

*Built to learn how agents think, hand off work and stay accountable.* ✨

</div>
