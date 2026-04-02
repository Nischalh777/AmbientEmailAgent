# ☕ Ambient Email Agent (LangGraph + Gemini)

An autonomous email assistant that triages incoming messages, generates professional drafts, and improves over time using persistent memory and Human-in-the-Loop (HITL) workflows.

---

## ✨ Features

* **Autonomous Triage**
  Classifies emails into `ignore`, `notify_human`, or `respond/act` using Gemini 2.0 Flash.

* **Persistent Memory**
  Stores user preferences and past edits in a SQLite database on Google Drive.

* **Human-in-the-Loop (HITL)**
  Interactive dashboard to approve, deny, or edit generated responses.

* **Evaluation Framework**
  Built-in testing suite to measure triage accuracy using a golden dataset.

* **Modern UI**
  Custom-styled IPyWidgets dashboard for real-time monitoring.

---

## 📁 Project Structure

```
Drive/MyDrive/AmbientEmailAgent/
│── data/                  # Processed Enron email samples
│── memory/                # agent_memory.db (SQLite)
│── evals/                 # Triage accuracy reports
│── Ambient_Email_Agent.ipynb  # Main notebook
```

---

## ⚙️ Setup

### 1. API Keys

Set the following in Colab Secrets:

* `GEMINI_API_KEY`
* `LANGSMITH_API_KEY`

---

### 2. Dataset

Place the dataset at:

```
/MyDrive/datasets/emails.csv/emails.csv
```

---

### 3. Run the Notebook

* Open `Ambient_Email_Agent.ipynb`
* Run all cells sequentially
* Launch the dashboard

---

## 🛠️ Tech Stack

* **Orchestration:** LangGraph
* **LLM:** Google Gemini 1.5 / 2.0
* **Storage:** SQLite + Google Drive
* **Frontend:** IPyWidgets + HTML/CSS

---

## 📊 Future Improvements

* Gmail/Outlook integration
* Real-time email streaming
* Fine-tuned personalization models
* Deployment as a web app

---

## 🤝 Contributing

Pull requests are welcome! Feel free to fork and improve the system.

---

## 📜 License

MIT License
