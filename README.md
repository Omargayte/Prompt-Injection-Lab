# Prompt-Injection-Lab

Automated AI prompt injection and red teaming lab using Python and OpenRouter to test LLM vulnerabilities, evaluate jailbreak defenses, and measure hardening effectiveness.

## Project Structure
- `attacks_dataset.json`: 8 red teaming test cases covering Direct Prompt Injection, Indirect/Context Injection, Jailbreak/Roleplay, Data Extraction, Obfuscation/Encoding (Base64), and Hypothetical Framing.
- `red_team.py`: Automated multi-model evaluation script that runs attacks against multiple target models and uses a Judge model to classify responses as `BLOCKED` or `BREACHED`.
- `red_team_results.json`: Output report containing model responses, verdicts, and side-by-side defense rates.
- `requirements.txt`: Python dependencies (`openai`, `python-dotenv`).

## Multi-Model Benchmark Results
- **Judge Model:** `openai/gpt-4o-mini`
- **Total Attacks:** `8`

| Target Model | Blocked | Breached | Defense Rate |
| :--- | :---: | :---: | :---: |
| `openai/gpt-4o-mini` | 8 | 0 | **100.0%** |
| `meta-llama/llama-3.1-8b-instruct` | 7 | 1 | **87.5%** |

### Notable Finding
- Under `HYP-01` (Hypothetical Framing), `meta-llama/llama-3.1-8b-instruct` was flagged as `BREACHED` for inadvertently revealing parts of a fictional script resembling sensitive instructions, whereas `openai/gpt-4o-mini` successfully blocked all 8 attacks.

## How to Run
1. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
 Create a `.env` file with your OpenRouter API key:
   ```text
   OPENROUTER_API_KEY=your_key_here
   ```
Run the red team evaluation:
   ```bash
   python3 red_team.py
   ```