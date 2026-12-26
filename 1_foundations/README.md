# Running Lab 1 with Ollama and OpenRouter

This setup runs `1_lab1.ipynb` without OpenAI credits. It fixes this error:

```
RateLimitError: Error code: 429 - You have no credits remaining
```

## How it works

Ollama runs models on your own computer. OpenRouter runs models in the cloud. The lab uses both:

| Step in the lab | Runs on | Model |
|---|---|---|
| Fun fact | Ollama | `gemma4:e2b` |
| Write a hard question | Ollama | `qwen3.5:4b` |
| Answer the question | Ollama | `qwen3.5:4b` |
| Judge the answer | OpenRouter | `openrouter/free` |

If you have no OpenRouter key, the last step uses `gemma4:e2b` on Ollama instead, so the whole lab still runs.

## Step 1: Check Ollama

Open the Ollama app, then run this in a terminal:

```
ollama list
```

You should see `qwen3.5:4b` and `gemma4:e2b`. If one is missing, download it:

```
ollama pull qwen3.5:4b
ollama pull gemma4:e2b
```

## Step 2: Get an OpenRouter key

1. Sign up at https://openrouter.ai
2. Create a key at https://openrouter.ai/keys
3. Copy the key. It starts with `sk-or-`.

You only need to add credits if you want to use paid models.

## Step 3: Save the key

Open the `.env` file in the `agents` folder, one level above this one. Add this line with your own key, then save the file:

```
OPENROUTER_API_KEY=sk-or-your-key-here
```

Never share this key or commit it to Git. The `.env` file is already ignored by Git in this project.

## Step 4: Run the notebook

1. Open `1_foundations/1_lab1.ipynb`. If it was already open, close it without saving and open it again.
2. Select the `.venv` Python kernel at the top right.
3. Click **Restart**, then run the cells from top to bottom.
4. Stop before the last code cell. It is an unfinished exercise for you to complete.

The first call to each model is slower because the model has to load. The last step prints `Judged by:` and the name of the model that was used.

## The code

Both services work with the `openai` Python library. Only the address and key change:

```python
import os
from dotenv import load_dotenv
from openai import OpenAI

load_dotenv(override=True)

ollama = OpenAI(base_url="http://localhost:11434/v1", api_key="ollama")
openrouter = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=os.getenv("OPENROUTER_API_KEY"),
)

messages = [{"role": "user", "content": "Tell me a fun fact"}]

# On your computer
response = ollama.chat.completions.create(
    model="gemma4:e2b", messages=messages, reasoning_effort="none"
)
print(response.choices[0].message.content)

# In the cloud
response = openrouter.chat.completions.create(
    model="openrouter/free", messages=messages
)
print(response.choices[0].message.content)
```

`reasoning_effort="none"` turns off the model's thinking step, which is very slow without a graphics card.

## Changing models

In the notebook cell that creates the clients, edit `FAST_MODEL`, `MAIN_MODEL` or `JUDGE_MODEL`.

`openrouter/free` picks an available free model for you, so the model can differ between runs. To always use the same one, choose a name from https://openrouter.ai/models. Names ending in `:free` cost nothing.

Prompts sent to OpenRouter leave your computer, and some free providers may keep them. Use Ollama for anything private.

## Fixing problems

| Problem | Fix |
|---|---|
| `APIConnectionError` | Ollama is not running. Open the app and try again. |
| `model not found` | Run `ollama list` and copy the name exactly. |
| `401` from OpenRouter | The key is wrong. Check `.env`, then restart the kernel and run from the top. |
| `402` from OpenRouter | That model needs credits. Use `openrouter/free`. |
| `429` from OpenRouter | You reached the free limit. Wait and try again. |
| `OPENROUTER_API_KEY not set` | Save `.env`, then restart the kernel and run from the top. |
| `NameError` | An earlier cell was skipped. Run the cells from the top. |
| Answer is cut off | Raise `max_tokens` in that cell. |
| Very slow | Close other apps, or set `MAIN_MODEL = "gemma4:e2b"`. |

Other notebooks in the course still call OpenAI. They need the same kind of change. See `guides/09_ai_apis_and_ollama.ipynb`.
