# Nextbit

**European AI inference for open-weight LLMs.** Your AI on open models. Made in Europe.

Nextbit (NEXTBIT 256, S.L.) runs open-weight models on our own infrastructure. The API is compatible with OpenAI and Anthropic: change the base URL and the API key. 12 models, 8 of them on the EU-only endpoint. We process trillions of tokens. Top 5 in daily volume in the EU.

- **Serverless inference:** billed per token, no minimums
- **Dedicated endpoints:** fixed monthly fee
- **AI Cloud:** GPUs and VMs on our own infrastructure in Spain
- **EU-only endpoint** (`https://eu.api.nextbit256.com/v1`): inference runs only on servers in the EU; request content is processed in memory and not stored
- GDPR data processing agreement and EU AI Act model documentation

## Quickstart

```python
from openai import OpenAI
client = OpenAI(base_url="https://eu.api.nextbit256.com/v1", api_key="YOUR_API_KEY")
print(client.chat.completions.create(model="qwen3:14b", messages=[{"role": "user", "content": "Hello!"}]).choices[0].message.content)
```

The same call works on the global endpoint with `base_url="https://api.nextbit256.com/v1"`. Use a model ID from the catalogue.

## Links

- Website: https://www.nextbit256.com
- Models and pricing: https://www.nextbit256.com/en/models
- Documentation: https://www.nextbit256.com/en/docs/quickstart
- Terms of service: https://www.nextbit256.com/en/docs/terms-of-service
- X: https://x.com/Nextbit256
- LinkedIn: https://www.linkedin.com/company/nextbit256
