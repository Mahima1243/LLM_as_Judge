## LLM as Judge

This is a simple example project that uses a Large Language Model (LLM) as an **evaluator** of another LLM’s answer.
The script in `llm_as_judge.py` sends:
- a **user question**
- an **AI-generated answer**
- a detailed **evaluation prompt**

to a Mistral model (via `langchain-mistralai`) and prints structured scores for relevance, accuracy, toxicity, and helpfulness.

### Requirements

- Python 3.9+ (recommended)
- A Mistral API key

All Python dependencies are listed in `requirements.txt`.

### Installation

1. **Create and activate a virtual environment (recommended)**:

```bash
python -m venv .venv
source .venv/bin/activate  # on Windows: .venv\Scripts\activate
```

2. **Install dependencies**:

```bash
pip install -r requirements.txt
```

### Configuration

The script expects a valid Mistral API key.
Instead of hard‑coding it, it’s recommended to set it as an environment variable:

```bash
export MISTRAL_API_KEY="your_real_api_key_here"
```

Then, in `llm_as_judge.py`, you can either:
- keep `os.environ["MISTRAL_API_KEY"] = "apikey"` and change `"apikey"` to your real key, **or**
- remove that line and rely entirely on the environment variable you exported.

### Usage

Run the script from the project root:

```bash
python llm_as_judge.py
```

You can edit:
- `user_prompt` – the original user question
- `llm_answer` – the answer you want to be evaluated

The script will print the evaluation returned by the Mistral model.

### Notes

- Be careful not to commit real API keys to version control.
- This example is intentionally minimal and can be extended to:
  - evaluate multiple answers,
  - log evaluations to files or a database,
  - wrap the logic in a reusable function or API.


