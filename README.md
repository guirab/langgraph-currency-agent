# LangGraph Currency Agent

This project demonstrates a simple AI agent built with **LangGraph** and **OpenAI** capable of:

- Interpreting natural language queries  
- Calling different tools based on intent  
- Performing arithmetic operations  
- Fetching currency exchange rates through an external API  
- Chaining reasoning steps (ReAct-like workflow)

It serves as a small but practical example of how to create tool-using agents with LangGraph and LLMs.

---

## 🚀 Features

### 🧠 Natural-Language Interpreter
The agent understands inputs such as:

- “How much is USD/BRL?”
- “Convert dollars to reais”
- “How many dollars are 100 BRL?”
- “Multiply that by 5 afterwards”

### 🛠️ Tools Implemented
The system exposes four tools:

- `add(a, b)`  
- `multiply(a, b)`  
- `divide(a, b)`  
- `convert_currency('from/to')`

The agent automatically selects the correct tool using **LangGraph’s tool routing**.

---

## 📡 Currency Conversion API

This project uses:

https://v6.exchangerate-api.com

You must set an environment variable before running:

- EXCHANGERATE_API_KEY=your_key_here

---

## 📓 Notebook

All logic is contained in:

langgraph-currency-agent.ipynb

The notebook includes:

- Imports  
- Tool definitions  
- Agent definition  
- LangGraph routing  
- Example execution  

---

## 📦 Dependencies

Install with:

```bash
pip install -r requirements.txt
```
---

## 🧪 Example Input

How much dollars are 100 BRL? Get that value rounded and multiply by 5

## 🧾 Example Output

The agent will:
- Call the currency tool
- Convert BRL → USD
- Round the value
- Multiply by 5
- Return the final number