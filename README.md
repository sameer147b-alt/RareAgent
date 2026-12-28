# 🧬 RareAgent: Autonomous Swarm for Orphan Drug Repurposing

## Abstract
**RareAgent** is an advanced, multi-agent AI system designed to tackle one of the most challenging problems in modern medicine: orphan diseases. By leveraging an autonomous reasoning "swarm," RareAgent dynamically evaluates existing, FDA-approved drugs to identify novel, viable repurposing candidates for rare genetic disorders. 

Through its architecture of antagonistic generative agents (Proponent vs. Skeptic) followed by rule-based database checks (Validator), RareAgent proposes drug repurposing hypotheses and discards those whose drug or target it cannot find in public databases.

This is a student project. The output is a list of ideas to investigate, not evidence that a drug works. It has not been peer reviewed or tested experimentally, and it must not be used for medical decisions.

## 🚀 Key Features
- **Multi-Agent Debate Framework**: A generative `Proponent` proposes drug candidates, while an adversarial `Skeptic` aggressively critiques their clinical safety and efficacy.
- **Deterministic Validation Loop**: A rule-based `Validator` agent (no LLM) checks each hypothesis against public databases: the drug must be found in PubChem, the target gene must have a reviewed human entry in UniProt, and the disease name must appear in that entry's disease annotation.
- **Self-Correcting "Taboo List" Memory**: The swarm learns from its mistakes, dynamically ingesting rejection reasons and employing an "Exclusion Memory" to never repeat invalid guesses, forcing the deep exploration of novel biological pathways.
- **Interactive Visualizations**: Each candidate is plotted on a Plotly radar chart for side-by-side comparison. The scores are illustrative: "Pathway Overlap" and "Novelty" are randomly generated, and the other three are fixed values read off the Validator status and the Skeptic verdict.
- **High-Speed Inference**: Powered by the Groq LPU engine, enabling the rapid, iterative reasoning cycles critical for multi-agent swarm intelligence.

## 🏗️ Architecture & Tech Stack
- **Orchestration**: [LangGraph](https://python.langchain.com/docs/langgraph/) (Stateful Multi-Agent Graph)
- **Agent Framework**: [DSPy](https://dspy-docs.vercel.app/) (Declarative Self-Improving Language Models)
- **LLM Engine**: Groq (Llama 3.3 70B Versatile)
- **Biological Data Sources**: UniProt REST API, PubChem REST API
- **User Interface**: [Streamlit](https://streamlit.io/) with customized Plotly integrations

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

## 🔬 Swarm Workflow
1. **Explorer Node**: Receives the target orphan disease and queries biological databases to construct a randomized, prioritized list of associated genetic targets.
2. **Proponent Node**: Generates a drug repurposing hypothesis by linking an existing drug to an identified genetic target mechanism.
3. **Skeptic Node**: Critiques the clinical safety and plausibility of the proposed drug.
4. **Validator Node**: Performs deterministic verification, checking that the drug exists in PubChem and that the target gene is a reviewed human protein in UniProt whose entry mentions the disease. It does not check that the drug binds the target, and it does not check that the drug is approved.
5. **Orchestrator Node**: Routes the graph. If a hypothesis is rejected, the failure reason is injected directly back into the Proponent's prompt to enforce immediate self-correction. Validated hypotheses are outputted to the user.
