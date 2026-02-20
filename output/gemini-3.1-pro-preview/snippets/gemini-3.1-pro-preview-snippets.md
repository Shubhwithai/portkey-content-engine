# Google Gemini 3.1 Pro Preview — Code Snippets

## Overview

Production-ready code snippets for integrating Google Gemini 3.1 Pro Preview via OpenRouter. Includes basic setup, reasoning tokens, streaming, and multi-provider fallback configuration.

---

## Python

### Installation

```bash
pip install openai
```

### Basic Setup

```python
import os
from openai import OpenAI

# Initialize OpenRouter client
client = OpenAI(
    base_url="https://openrouter.ai/api/v1",
    api_key=os.environ["OPENROUTER_API_KEY"],
)

# Basic chat completion
response = client.chat.completions.create(
    model="google/gemini-3.1-pro-preview",
    messages=[
        {"role": "system", "content": "You are a helpful AI assistant."},
        {"role": "user", "content": "What is the capital of France?"}
    ]
)

print(response.choices[0].message.content)
```

### Enable Reasoning Tokens

```python
# Request with reasoning enabled
reasoning_response = client.chat.completions.create(
    model="google/gemini-3.1-pro-preview",
    messages=[
        {"role": "user", "content": "Solve this step by step: 15 * 24 + 10"}
    ],
    extra_body={
        "reasoning": {
            "enabled": True
        }
    }
)

# Access reasoning details
message = reasoning_response.choices[0].message
if hasattr(message, 'reasoning_details') and message.reasoning_details:
    print("🧠 Reasoning Process:")
    for detail in message.reasoning_details:
        print(f"  - {detail}")

print(f"\n📤 Final Answer: {message.content}")
```

### Software Engineering Task

```python
coding_prompt = """Write a Python function that implements a LRU (Least Recently Used) cache with:
1. O(1) get and put operations
2. Thread-safe implementation
3. Type hints and docstrings
4. Usage example"""

response = client.chat.completions.create(
    model="google/gemini-3.1-pro-preview",
    messages=[
        {"role": "system", "content": "You are an expert Python developer."},
        {"role": "user", "content": coding_prompt}
    ],
    temperature=0.2
)

print(response.choices[0].message.content)
```

### Streaming Response

```python
stream = client.chat.completions.create(
    model="google/gemini-3.1-pro-preview",
    messages=[{"role": "user", "content": "Tell me a story about AI"}],
    stream=True
)

for chunk in stream:
    if chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

---

## JavaScript / TypeScript

### Installation

```bash
npm install openai
```

### Basic Setup

```javascript
import OpenAI from "openai";

const client = new OpenAI({
  baseURL: "https://openrouter.ai/api/v1",
  apiKey: process.env.OPENROUTER_API_KEY,
});

// Basic chat completion
const response = await client.chat.completions.create({
  model: "google/gemini-3.1-pro-preview",
  messages: [
    { role: "system", content: "You are a helpful AI assistant." },
    { role: "user", content: "What is the capital of France?" }
  ]
});

console.log(response.choices[0].message.content);
```

### Enable Reasoning Tokens

```javascript
const reasoningResponse = await client.chat.completions.create({
  model: "google/gemini-3.1-pro-preview",
  messages: [
    { role: "user", content: "Solve step by step: 15 * 24" }
  ],
  extra_body: {
    reasoning: {
      enabled: true
    }
  }
});

const message = reasoningResponse.choices[0].message;

if (message.reasoning_details) {
  console.log("🧠 Reasoning Process:");
  message.reasoning_details.forEach(detail => {
    console.log(`  - ${detail}`);
  });
}

console.log(`\n📤 Final Answer: ${message.content}`);
```

---

## cURL (REST API)

### Basic Request

```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "HTTP-Referer: https://your-site.com" \
  -H "X-Title: Your App Name" \
  -d '{
    "model": "google/gemini-3.1-pro-preview",
    "messages": [
      {"role": "system", "content": "You are a helpful AI assistant."},
      {"role": "user", "content": "What is the capital of France?"}
    ]
  }'
```

### With Reasoning Tokens

```bash
curl https://openrouter.ai/api/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $OPENROUTER_API_KEY" \
  -H "HTTP-Referer: https://your-site.com" \
  -d '{
    "model": "google/gemini-3.1-pro-preview",
    "messages": [
      {"role": "user", "content": "Solve step by step: 15 * 24"}
    ],
    "reasoning": {
      "enabled": true
    }
  }'
```

---

## Python with Portkey (Production Setup)

### Installation

```bash
pip install portkey-ai openai
```

### Basic Portkey + OpenRouter

```python
import os
from portkey_ai import Portkey

# Initialize Portkey with OpenRouter
client = Portkey(
    api_key=os.environ["PORTKEY_API_KEY"],
    provider="openrouter",
    Authorization=os.environ["OPENROUTER_API_KEY"]
)

# Make request through Portkey
response = client.chat.completions.create(
    model="google/gemini-3.1-pro-preview",
    messages=[{"role": "user", "content": "Hello!"}]
)

print(response.choices[0].message.content)
```

### With Automatic Fallbacks

```python
fallback_config = {
    "strategy": {"mode": "fallback"},
    "targets": [
        {
            "provider": "openrouter",
            "override_params": {
                "model": "google/gemini-3.1-pro-preview"
            }
        },
        {
            "provider": "openrouter",
            "override_params": {
                "model": "anthropic/claude-sonnet-4-20250514"
            }
        }
    ]
}

# Apply fallback config
client = client.with_options(config=fallback_config)

# Request auto-fallsback if Gemini fails
response = client.chat.completions.create(
    messages=[{"role": "user", "content": "Hello!"}]
)
```

### With Caching

```python
cache_config = {
    "cache": {
        "mode": "semantic"
    }
}

client = client.with_options(config=cache_config)

# Identical requests are cached automatically
response1 = client.chat.completions.create(
    messages=[{"role": "user", "content": "What is 2+2?"}]
)

response2 = client.chat.completions.create(
    messages=[{"role": "user", "content": "What is 2+2?"}]
)
# Second request served from cache (faster, cheaper)
```

---

## Notes

### Key Configuration Details

- **Model ID**: `google/gemini-3.1-pro-preview`
- **Provider**: Google via OpenRouter
- **API Base URL**: `https://openrouter.ai/api/v1`
- **Reasoning Support**: Yes, via `reasoning.enabled: true`
- **Streaming**: Supported
- **Context Window**: Large (check OpenRouter docs for current limit)

### Environment Variables

```bash
export OPENROUTER_API_KEY="your-openrouter-api-key"
export PORTKEY_API_KEY="your-portkey-api-key"  # Optional, for production
```

### Important Considerations

1. **Reasoning tokens** may increase response time slightly but provide valuable debugging information
2. **Temperature**: Use 0.1-0.3 for coding tasks requiring precision
3. **Fallback configuration**: Essential for production reliability
4. **Rate limits**: Check OpenRouter documentation for current limits

### Links

- [OpenRouter Gemini 3.1 Pro Preview](https://openrouter.ai/google/gemini-3.1-pro-preview)
- [OpenRouter Docs](https://openrouter.ai/docs)
- [Portkey Docs](https://portkey.ai/docs)
- [Portkey GitHub](https://github.com/Portkey-AI/gateway)
