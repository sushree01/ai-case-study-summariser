# AI-Assisted Case Study Summariser

An AI-powered tool that reads a business case study PDF and generates a structured, professor-quality summary — 
built as part of **Week 1 of Ed Donner's Agentic AI course on Udemy**.

---

## 🎯 What It Does

Students often struggle with lengthy, complex business case studies. This tool uses **OpenAI's GPT-4.1-mini** to instantly 
analyze a case study PDF and produce a well-structured academic summary — saving time and helping students understand the 
key elements faster.

---

## 📤 Input & Output

- **Input** — Any business case study in `.pdf` format
- **Output** — A structured markdown summary covering:
  - Executive Summary
  - Problem Statement
  - Situation Analysis
  - Alternatives & Evaluation
  - Recommendation
  - Implementation Plan
  - Risk & Contingency
  - Conclusion

---

## 🧠 How AI Is Used

The tool sends the extracted PDF text to OpenAI's chat completion API with a carefully crafted system prompt that 
instructs the model to act as an experienced professor and case study expert. The AI then generates a structured, 
student-friendly summary in markdown format — mimicking how a professor would break down a case study for a class.

---

## 🗂️ Project Structure

```
ai-assisted-case-study-summariser/
│
├── pdf_extractor.py        # Extracts text from PDF using PyPDF2
├── pdf_summariser.ipynb    # Core logic — calls OpenAI and displays summary
├── .env                    # Your OpenAI API key (not shared)
├── requirements.txt        # Required libraries
└── README.md
```

---

## ⚙️ Setup & Installation

**1. Clone the repository**
```bash
git clone https://github.com/sushree01/ai-assisted-case-study-summariser.git
cd ai-assisted-case-study-summariser
```

**2. Create and activate a virtual environment**
```bash
python -m venv .venv
.venv\Scripts\activate      # Windows
source .venv/bin/activate   # Mac/Linux
```

**3. Install dependencies**
```bash
pip install -r requirements.txt
```

**4. Set up your API key**

Create a `.env` file in the root folder:
```
OPENAI_API_KEY=sk-proj-xxxxxxxxxxxxxxxx
```

**5. Run the notebook or script**

Update the file path in `pdf_summariser.ipynb` to point to your PDF, then run it.

---

## 📦 Requirements

```
python-dotenv
ipython
openai
PyPDF2
```

---

## 💡 Use Cases

- MBA students analyzing business case studies
- Educators preparing quick case summaries
- Professionals reviewing lengthy business reports

---

## 🙏 Acknowledgements

Built as part of **Ed Donner's Agentic AI course** on Udemy — Week 1 project.
