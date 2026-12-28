# 🧬 RareAgent: Drug Repurposing Ideas for Rare Diseases

RareAgent is a prototype that uses language models to suggest existing drugs that might be repurposed for a rare disease. One model proposes a drug and a target gene, a second model critiques the idea, and rule-based checks then look up the drug and the gene in public databases.

The output is a list of ideas to investigate, not evidence that a drug works. This is a student project. It has not been peer reviewed, benchmarked or tested experimentally, and it must not be used for medical decisions.

## 🔬 How It Works
1. **Explorer**: Searches UniProt for reviewed human proteins whose disease annotation mentions the disease, and puts them in random order. It also collects up to 50 PubMed IDs, but the later steps do not use them yet.
2. **Proponent** (language model): Sees up to five of those proteins and proposes one existing drug, a target gene, a mechanism and a rationale.
3. **Skeptic** (language model): Critiques the idea, focusing on safety, and gives a verdict of SAFE, RISKY or REJECT.
4. **Validator** (rules only, no language model): Runs the database checks below and marks the idea APPROVED or REJECTED.
5. **Orchestrator**: Stops at an approved idea whose Skeptic verdict is not RISKY or REJECT. Otherwise it asks the Proponent to try again, and stops after five Validator rejections.

When the Validator rejects an idea, the reason goes into the Proponent's next prompt. The prompt also lists the drugs already tried and tells the model not to repeat them.

## ✅ What the Validator Checks
- The drug name is found in PubChem.
- The target gene has a reviewed human entry in UniProt.
- The disease you typed matches that UniProt entry by text: its disease notes, disease name, description or acronym, or the protein's own name.

## ⚠️ Limitations
- **Drug-target binding is not checked.** APPROVED means the three checks above passed. It does not mean the drug acts on the target or could treat the disease.
- **Approval status is not checked.** The Proponent is asked for an approved drug, but nothing confirms that it is one.
- **The language models can still be wrong.** The mechanism, rationale and safety critique are generated text and are not checked against the literature.
- **The radar chart is only a demo.** "Pathway Overlap" and "Novelty" are random numbers. The other three scores are fixed values based on the Validator status and Skeptic verdict, not measurements.
- **Disease matching is simple text matching.** A synonym can cause a valid link to be missed, and a short or missing acronym can cause a wrong match.
- **The Skeptic's verdict is read literally.** Only the exact words RISKY or REJECT block an idea, so a verdict written as a full sentence does not. Repeated RISKY or REJECT verdicts on ideas that pass the Validator do not count towards the five-rejection limit.

## 🏗️ Tech Stack
- **Workflow**: [LangGraph](https://python.langchain.com/docs/langgraph/)
- **Prompting**: [DSPy](https://dspy-docs.vercel.app/)
- **Language model**: Llama 3.3 70B Versatile, through the Groq API
- **Data sources**: UniProt, PubChem and PubMed (NCBI E-utilities) APIs
- **Interface**: [Streamlit](https://streamlit.io/) with Plotly charts

## 🛠️ Installation & Setup

### 1. Clone the Repository
```bash
git clone https://github.com/sameer147b-alt/RareAgent.git
cd RareAgent
```

### 2. Set Up the Environment
Create and activate a virtual environment:
```bash
python -m venv venv
# On Windows:
venv\Scripts\activate
# On macOS/Linux:
source venv/bin/activate
```

Install the required dependencies:
```bash
pip install -r requirements.txt
```

### 3. Configure API Keys
Create a `.env` file in the root directory and add your Groq API key:
```env
GROQ_API_KEY=gsk_your_api_key_here
```

### 4. Launch the Swarm
Run the Streamlit dashboard:
```bash
streamlit run app.py
```
*Navigate to the local URL provided in the terminal (usually http://localhost:8501) to launch the swarm interface.*
