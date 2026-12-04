---
title: LLM Gateway
date: 2026-12-04 00:00:00-05:30
description: # Add post description (optional)
img: ./llm-gateway.png # Add image post (optional)
fig-caption: # Add figcaption (optional)
tags: [tech] # add tag
---

I started building a few applications that use LLMs. Each application had its own model configuration, provider credentials, and logic for handling failures.

I was experimenting with NVIDIA's hosted models and local models through Ollama. The hosted models were convenient to use, but rate limits and availability could interrupt requests. Local models provided an alternative, but inference on my machine was considerably slower.

I wanted a common layer that could handle model selection, retries and fallback without every application having to implement this logic.

That became **[LLM Gateway](https://github.com/joshi-aparna/model-gateway)**.

## What does the gateway do?

The gateway is a reusable Python library that sits between an application and its LLM providers.

Instead of integrating directly with individual providers, applications make requests through the gateway.

The gateway is responsible for:

- Selecting a model based on the configured routing strategy.
- Retrying requests with alternative models when a provider fails.
- Falling back to a local Ollama model when configured cloud models are unavailable.
- Logging which provider and model handled each request.
- Integrating with LangChain agents through middleware.

The idea is to keep provider-specific concerns out of application code.

## 1. Model routing and retries

My initial implementation uses round-robin selection across configured cloud models.

When a request comes in:

1. The router selects a starting model.
2. It attempts the request using that model.
3. If the provider returns a retryable failure, it tries another configured model.
4. If all configured cloud models fail, it falls back to Ollama.
5. If no provider succeeds, the error is propagated to the application.

This gives applications some resilience without requiring them to know how individual providers behave.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/5c0c9cc4-bfe7-4c7b-af39-96ac18c0489e" />

## 2. Keeping provider configuration outside applications

I wanted consuming applications to have minimal knowledge of the underlying providers.

Each application maintains its own YAML configuration containing the available models, provider settings and routing strategy.

For example:

```yaml
nvidia:
  base_url: https://integrate.api.nvidia.com/v1
  api_key_env: NVIDIA_API_KEY
  models:
    - id: MODEL_ID_1
    - id: MODEL_ID_2

ollama:
  model: qwen3:30b
  enabled: true

routing:
  strategy: round_robin
  fallback_enabled: true
```

The application initializes the gateway using this configuration.

Adding or changing a model doesn't require changing the application's integration code.

## 3. The fallback model problem

One interesting problem I ran into was assuming that a fallback model could simply replace the primary model.

That isn't necessarily true.

For example, an application might use an LLM for simple text generation in one operation and structured extraction into a Pydantic model in another.

A model that handles simple text generation successfully might not reliably produce the required structured output.

I encountered this while experimenting with different models for structured extraction.

This made me rethink model selection. Routing based only on provider availability wasn't enough. The application also needed a way to communicate what kind of model it required.

## 4. Introducing model capabilities

I introduced model aliases and capability groups in the gateway configuration, such as `fast` and `structure`.

Instead of hardcoding provider-specific model names in consuming applications, an application can express its requirements through these aliases.

The gateway resolves those requirements against the configured models and routes the request accordingly.

This gives me two useful separations:

- The application describes what it needs from a model.
- The gateway decides which configured model can satisfy that requirement.

It also makes experimenting with different models easier without changing the consuming application.

## 5. Integrating with LangChain

I also wanted the gateway to work with LangChain agents, not just direct chat completion requests.

I implemented LangChain middleware so that model selection and fallback happen during agent execution.

An application can create an agent as usual:

```python
agent = create_agent(
    model=model,
    tools=tools,
    system_prompt=SYSTEM_PROMPT,
    middleware=[
        gateway.get_middleware()
    ],
)
```

The gateway middleware intercepts model execution and handles routing.

This means the application doesn't need to recreate its agent every time it wants to use a different provider or model.

I also added support for structured-output requests through the gateway's model interface.

One important detail is that structured-output reliability still depends on the selected model and its support for the requested output method.

## 6. Observability matters

As routing became more complex, I realized that hiding provider differences shouldn't mean hiding which model actually handled a request.

A request might be handled by the first selected model, retried against another model, or sent to the local fallback.

Without logging this information, debugging becomes difficult.

The gateway records information such as:

- Actual provider and model.
- Request latency.
- Token usage, when available.
- Attempt number and status.
- Invocation correlation ID.

This makes it easier to understand what happened to a request without adding provider-specific logging to every application.

## What's next?

The gateway is still evolving.

I'm experimenting with additional providers and routing strategies, and looking at how to make model selection more capability-driven.

One thing I've learned from building this is that model routing is not just about finding another available endpoint.

Different models have different capabilities, performance characteristics and reliability. A useful gateway needs to account for those differences rather than treating every model as interchangeable.

**How should an application communicate its requirements to an LLM gateway? Is capability-based routing enough, or should the gateway also consider the task and expected output?**

---

**Project:** [LLM Gateway on GitHub](https://github.com/joshi-aparna/model-gateway)
