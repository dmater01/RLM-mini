To implement a **proof-of-concept (POC)** for a **Recursive Language Model (RLM)** as described in the paper "Recursive Language Models" (arXiv 2512.24601), use existing open-source implementations released by the authors and community. RLMs allow LLMs to handle extremely long contexts by offloading the input as a string variable in a Python REPL environment, where the model writes code to inspect, manipulate, and recursively query sub-instances of itself (or a cheaper model).

### Recommended Starting Point: Author's Minimal Implementation
The paper's lead author (Alex Zhang) provides a super-simple, "gist-like" POC designed specifically for hacking and experimentation:

- **Repository**: https://github.com/alexzhang13/rlm-minimal
- **Why it's ideal for a POC**:
  - Minimal code (easy to understand and modify).
  - Supports OpenAI models (e.g., GPT-4o or equivalents).
  - Implements core RLM loop: REPL with context as a variable, code execution via `exec`, and recursive sub-calls (initially depth=1).
  - Includes a hello-world example (needle-in-a-haystack on ~1M lines).

**Quick Setup and Run**:
1. Clone the repo:
   ```
   git clone https://github.com/alexzhang13/rlm-minimal.git
   cd rlm-minimal
   ```

2. Install dependencies (mainly OpenAI client):
   ```
   pip install openai
   ```

3. Set your OpenAI API key:
   ```
   export OPENAI_API_KEY="sk-..."
   ```

4. Run the example (in `main.py` or similar):
   - It generates a long "haystack" with a hidden needle (e.g., a magic number).
   - Calls `rlm.completion(prompt, context)` → which replaces standard LLM calls.
   - The model uses code like slicing, regex, or recursive `llm_query` to find the needle.

To enable deeper recursion: Replace the `Sub_RLM` class with `RLM_REPL` (as noted in the README).

### Alternative POC Implementations
If the minimal one doesn't fit, try these community versions (all inspired by the paper):

| Repository | Key Features | Best For | Link |
|------------|--------------|----------|------|
| alexzhang13/rlm | Official full library, supports multiple sandboxes (Modal, etc.), local models via vLLM, cost tracking | Production-like, extensible | https://github.com/alexzhang13/rlm |
| ysz/recursive-llm | LiteLLM backend (any provider), configurable depth/iterations, tests | Quick with non-OpenAI models | https://github.com/ysz/recursive-llm |
| fullstackwebdev/rlm_repl | POC focused on local/open models (e.g., Ollama, llama.cpp), auto model detection | Local/offline experimentation | https://github.com/fullstackwebdev/rlm_repl |

Example usage from ysz/recursive-llm (very straightforward):
```python
from rlm import RLM

rlm = RLM(
    model="gpt-4o",              # Root model (stronger)
    recursive_model="gpt-4o-mini" # Cheaper for sub-calls
)

result = rlm.completion(
    query="Summarize the key points",
    context=very_long_text_string  # Can be millions of tokens
)
print(result)
```

### Core Concepts to Verify in Your POC
- **Context offloading** — The full input is a Python variable (e.g., `context`) in the REPL, not in the prompt.
- **Model interaction** — The LLM outputs code blocks (e.g., ```python:disable-run
- **Recursion** — Code can call a function like `llm_query(sub_prompt)` or `recursive_llm(sub_context, sub_query)`.
- **Final answer** — Model outputs `FINAL(answer)` or references a variable.
- **Test task** — Start with Needle-in-a-Haystack: Hide a fact in a huge repetitive text and query for it.

These repos let you get a working RLM POC running in minutes. Start with the minimal one, then scale to the full library if needed. If you hit issues (e.g., with specific models), the code is simple enough to tweak directly.
```
