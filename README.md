

## Q&A System (LLM Project)

This project is an **end-to-end Question & Answer system** built using **Google PaLM LLM and LangChain** for an e-learning platform.

The system helps students quickly get answers to their queries without waiting for human support.

---

## 🚀 Project Overview

* Codebasics provides **data-related courses and bootcamps**
* Many students ask questions via **Discord or email**
* This system automates responses using an **LLM-based chatbot**
* Provides a **Streamlit web interface** where users can:

  * Ask questions
  * Get instant answers

---

## 🔥 Key Features

* Uses a **real FAQ dataset (CSV file)** from the company
* Reduces workload of human support staff
* Provides **instant responses to students**
* Simple and interactive **web UI using Streamlit**
* Stores knowledge using **vector database (FAISS)**

---

## 🧠 Technologies Used

* **LangChain** → Connects LLM with data
* **Google PaLM API** → Generates answers
* **HuggingFace Instructor Embeddings** → Converts text into vectors
* **FAISS** → Stores and retrieves embeddings efficiently
* **Streamlit** → Builds user interface

---

## ⚙️ How It Works (Step-by-Step)

1. Load FAQ data from CSV
2. Convert text into embeddings
3. Store embeddings in FAISS vector database
4. User asks a question
5. System finds similar questions from database
6. LLM generates a relevant answer

---

## 🛠️ Setup Instructions

1. Clone repository:

```bash
git clone https://github.com/codebasics/langchain.git
cd 3_project_codebasics_q_and_a
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Add API key in `.env` file:

```bash
GOOGLE_API_KEY="your_api_key_here"
```

4. Run application:

```bash
streamlit run main.py
```

---

## 💡 Sample Questions

* Do you provide internships or EMI options?
* Do you have a JavaScript course?
* Should I learn Power BI or Tableau?
* Can I use Power BI on Mac?
* How to enable Power Pivot?

---

## 📁 Project Structure

* `main.py` → Streamlit app
* `langchain_helper.py` → LLM & LangChain logic
* `requirements.txt` → Dependencies
* `.env` → API key

---

## 🎯 Final Outcome

* Automated student support system
* Faster response time
* Reduced manual workload
* Scalable solution for e-learning platforms



