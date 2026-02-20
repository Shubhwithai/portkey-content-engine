# Google Gemini 3.1 Pro Preview - Tweet Thread

## Thread

**Tweet 1 (Hook):**
Google's Gemini 3.1 Pro Preview just dropped — and the reasoning tokens feature is a game-changer for debugging AI agents.

See exactly how the model thinks, step by step.

Here's how to use it in 5 minutes 🧵

**Tweet 2:**
The problem: Most LLMs are black boxes.

When your AI agent makes a weird decision, you have no idea why.

Gemini 3.1 Pro fixes this with reasoning tokens — it shows its work.

**Tweet 3:**
Step 1: Install and setup OpenRouter

[screenshot: code-snippet-1]

One line to initialize. OpenAI-compatible API.

**Tweet 4:**
Step 2: Enable reasoning tokens

[screenshot: code-snippet-2]

Now you can see the model's thinking process before the final answer.

**Tweet 5:**
This is HUGE for:

→ Debugging agent decisions
→ Educational AI tools
→ Complex problem solving
→ Building trust through transparency

**Tweet 6:**
Bonus: It excels at software engineering tasks.

Code generation, debugging, multi-file understanding — this is where it shines.

**Tweet 7:**
Full notebook with code + production fallback setup:

[GitHub link]

⭐ Star for more AI engineering content

Follow @PortkeyAI for production AI tips

---

## Code Snippets for Screenshots

### code-snippet-1
```python
from openai import OpenAI
import os

client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=os.environ["OPENROUTER_API_KEY"]
)

# Gemini 3.1 Pro via OpenRouter
response = client.chat.completions.create(
    model="google/gemini-3.1-pro-preview",
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### code-snippet-2
```python
# Enable reasoning tokens
response = client.chat.completions.create(
    model="google/gemini-3.1-pro-preview",
    messages=[{
        "role": "user",
        "content": "Solve step by step: 15 * 24"
    }],
    extra_body={
        "reasoning": {"enabled": True}
    }
)

# Access reasoning details
if hasattr(response.choices[0].message, 'reasoning_details'):
    for step in response.choices[0].message.reasoning_details:
        print(f"🧠 {step}")
```

---

## Hashtags

#Gemini #GoogleAI #LLM #AIEngineering #OpenRouter #ReasoningTokens #MachineLearning #GenAI

---

## Posting Notes

- **Best times**: 10 AM IST / 10 PM EST
- **Reply to first tweet with**: GitHub notebook link
- **Engage**: Reply to all comments within first 30 minutes
- **Visual**: Create code snippet images for tweets 3-4
