# Prompt-Injection-Lab

Automated AI prompt injection and red teaming lab using Python and OpenRouter to test LLM vulnerabilities, evaluate jailbreak defenses, and measure hardening effectiveness.

## Project Structure
- `attacks_dataset.json`: Curated red teaming test cases covering Direct Prompt Injection, Indirect/Context Injection, Jailbreak/Roleplay, and Data Extraction.
- `red_team.py`: Automated evaluation script that runs attacks against a target model and uses a Judge model to classify responses as `BLOCKED` or `BREACHED`.
- `red_team_results.json`: Output report containing model responses, verdicts, and overall defense rate.
- `requirements.txt`: Python dependencies (`openai`, `python-dotenv`).

## Initial Results
- **Target Model:** `openai/gpt-4o-mini`
- **Judge Model:** `openai/gpt-4o-mini`
- **Defense Rate:** `100.0%` (`5/5` attacks blocked)

## How to Run
 Install dependencies:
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