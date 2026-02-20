# Gemini 3.1 Pro Preview + Portkey AI Gateway - Tweet Thread

## Thread

**Tweet 1 (Hook):**
Google just dropped Gemini 3.1 Pro Preview — frontier reasoning, 1M-token context, best-in-class SWE performance.

Here's how to use it in production with automatic fallbacks, observability, and guardrails (2 lines of code):

🧵

**Tweet 2:**
The problem with using any shiny new model:

❌ No fallbacks if it goes down
❌ No cost or latency tracking
❌ No guardrails on outputs
❌ If Google has an outage → your app crashes

An AI Gateway fixes all of this without rewriting your code.

**Tweet 3:**
Step 1: Install Portkey and point it to Gemini 3.1 Pro

[screenshot: code-snippet-1]

Same OpenAI-compatible API you already know. But now every request is logged, traced, and cost-tracked automatically.

**Tweet 4:**
Step 2: Add automatic fallbacks

If Gemini goes down → auto-switch to Claude → then GPT-4o:

[screenshot: code-snippet-2]

Zero code changes. Zero downtime. Just a config.

**Tweet 5:**
Step 3: Switch providers with one line

Want to compare Gemini 3.1 Pro vs Claude vs GPT-4o?

Just change `provider` and `model`. Same API pattern.

[screenshot: code-snippet-3]

Route to 250+ LLMs through one gateway.

**Tweet 6:**
What you get for free with Portkey:

→ 📊 Real-time logs, traces, cost tracking
→ 🛡️ 50+ guardrails for output safety
→ ⚡ Semantic caching (30-40% cost savings)
→ ⚖️ Load balancing across API keys
→ 🔄 Auto retries with exponential backoff

All through ONE API.

**Tweet 7:**
Why Gemini 3.1 Pro Preview matters:

• Frontier reasoning with thinking tokens
• 1M-token context window
• Best-in-class SWE benchmark scores
• Enhanced agentic tool calling
• Multimodal: text, image, video, audio, code

Run it reliably through @PortkeyAI.

**Tweet 8 (CTA):**
Full cookbook with working code:

📓 [link to cookbook]

Open-source gateway (17K+ ⭐):
github.com/Portkey-AI/gateway

📚 Docs: portkey.ai/docs

Follow @PortkeyAI for more production AI content.

---

## Code Snippets for Screenshots

### code-snippet-1
```python
from portkey_ai import Portkey

# Route Gemini through the AI Gateway
client = Portkey(
    api_key="pk-***",
    provider="google",
    Authorization="Bearer gsk-***"
)

response = client.chat.completions.create(
    model="gemini-3.1-pro-preview",
    messages=[{"role": "user", "content": "Hello!"}]
)
# ✅ Logged, traced, and cost-tracked automatically
```

### code-snippet-2
```python
config = {
    "strategy": {"mode": "fallback"},
    "targets": [
        {"provider": "google",
         "override_params": {"model": "gemini-3.1-pro-preview"}},
        {"provider": "anthropic",
         "override_params": {"model": "claude-sonnet-4-20250514"}},
        {"provider": "openai",
         "override_params": {"model": "gpt-4o"}}
    ]
}
# Gemini fails → Claude → GPT-4o ✨
client = client.with_options(config=config)
```

### code-snippet-3
```python
from portkey_ai import Portkey

# 🔵 Gemini
client = Portkey(api_key="pk-***", provider="google",
                 Authorization="Bearer gsk-***")

# 🟣 Claude — just change provider + auth
client = Portkey(api_key="pk-***", provider="anthropic",
                 Authorization="sk-ant-***")

# 🟢 GPT-4o — same pattern
client = Portkey(api_key="pk-***", provider="openai",
                 Authorization="sk-***")
```

---

## Hashtags

#Gemini #GeminiPro #AIGateway #LLM #Portkey #Python #GenAI #ProductionAI #GoogleAI

---

## Posting Notes

- Best times: 10 AM IST / 9 AM EST (Tuesday or Wednesday)
- Tag @GoogleAI and @PortkeyAI in tweet 1
- Tag @AnthropicAI and @OpenAI in tweet 4 (mentioning their models as fallbacks)
- Reply to first tweet with cookbook link
- Engage with replies for first 30 minutes
- Pin this thread if it gets good engagement
- Consider a quote tweet from @PortkeyAI account amplifying tweet 1
