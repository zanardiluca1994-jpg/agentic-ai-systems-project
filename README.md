# Workplace Safety Review Agent

This project is a small AI agent that reviews workplace safety situations in a leather goods factory. The user describes a situation, and the agent asks for missing information, prepares a checklist or stops. The answers are based on the Italian workplace safety law, Legislative Decree 81/2008.

The topic comes from an earlier personal project, a chatbot about the same law. The agent, its workflow and its tools are new.

## Files

| File | Content |
|---|---|
| `agentic_system.ipynb` | Agent, tools, tests and summary |
| `module_summary.pdf` | Design report |
| `architecture_diagram.png` | Diagram of the system |
| `data/tu_81_08_2026_07.pdf` | Text of the law |
| `evidence/` | Saved answers of the first three runs |
| `requirements.txt` | Python packages |

## How the agent works

- **Model:** Claude Haiku 5.5 through the Anthropic API
- **Memory:** messages and articles of the current case only
- **Tools:** law search, risk calculation and citation check
- **Safeguards:** step limit, answer checks in the code and a fixed answer when the agent cannot finish

The instructions of the agent and the descriptions of the tools are in section 5 of the notebook.

## Setup

The project was developed with Python 3.15 on Windows.

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

Create a file named `.env` in the main folder and add your Anthropic API key:

```text
ANTHROPIC_API_KEY=your-key
```

The `.env` file is excluded from the repository. API calls have a small cost.

Open `agentic_system.ipynb`, select the `.venv` kernel and run all cells. The search results are always the same, but the answers of the model can change. The comments in the notebook describe the saved answers.

## Data source

The text of the law is published by BibLus (ACCA software), edition of 28 July 2026. The publisher allows reproduction if the source is cited. The annexes and any changes made after July 2026 are not included in the search.

## Limits

The agent does not decide whether a situation is legally compliant. Its search can miss important rules, so a safety professional must check every answer.