# ✈️ FlightAI — AI Airline Assistant

A conversational AI assistant for a fictional airline called **FlightAI**, built with OpenAI and Gradio. The assistant answers customer questions and can look up real-time ticket prices using **tool calling** (function calling).

---

## Features

- Natural language chat interface powered by `gpt-4.1-mini`
- Conversational memory — the assistant remembers the context of the full conversation
- **Tool calling** — the model can invoke a `get_ticket_price` function to look up prices for specific destinations
- Clean web UI via Gradio, running locally in the browser

---

## How it works

```
User message
     ↓
OpenAI gpt-4.1-mini
     ↓
Does the model need a tool?
  ├── NO  → returns answer directly
  └── YES → calls get_ticket_price(destination)
              → sends result back to model
              → model returns final answer
```

The assistant is constrained by a system prompt to give short, accurate, courteous answers in one sentence. If it doesn't know the answer, it says so.

---

## Tech stack

| Library | Purpose |
|--------|---------|
| `openai` | GPT model API calls and tool calling |
| `gradio` | Chat web interface |
| `python-dotenv` | Load API key from `.env` |

---

## Project structure

```
AI_airline_assistant/
├── AI_airline_assitant.ipynb # Main notebook with all the code
├── .env                      # Your OpenAI API key (not committed)
└── README.md
```

---

## Setup

**1. Clone the repo**
```bash
git clone https://github.com/marcedl/AI_airline_assistant.git
cd AI_airline_assistant
```

**2. Create and activate virtual environment with uv**
```bash
uv venv
.venv\Scripts\activate   # Windows
source .venv/bin/activate  # Mac/Linux
```

**3. Install dependencies**
```bash
uv pip install openai gradio python-dotenv
```

**4. Add your OpenAI API key**

Create a `.env` file in the root folder:
```
OPENAI_API_KEY=sk-proj-...
```

**5. Run the notebook**

Open `AI_airline_assitant.ipynb` in VS Code or Jupyter and run all cells. Gradio will launch a local URL in the output.

---

## Example conversation

> **User:** How much is a ticket to Amsterdam?
>
> **FlightAI:** The price of a return ticket to Amsterdam is $2120.

> **User:** What about Miami?
>
> **FlightAI:** The price of a return ticket to Miami is $750.

---

## Available destinations

| City | Price |
|------|-------|
| Mexico | $1,200 |
| Miami | $750 |
| Quebec | $1,350 |
| Amsterdam | $2,120 |

---

## Author

[Marcela De Leon](https://github.com/marcedl)
