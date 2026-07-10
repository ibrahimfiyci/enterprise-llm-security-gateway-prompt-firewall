# Enterprise LLM Security Gateway & Prompt Firewall Proxy

Defensive study project for an inline LLM security gateway, prompt firewall, and data-loss prevention layer.

## Purpose

This project studies how an application can route LLM traffic through a security gateway before prompts reach a model and before generated responses reach users or downstream tools.

## What It Covers

- Prompt-injection risk checks
- Semantic similarity matching against known attack patterns
- Data-loss prevention for sensitive output
- PII and secret redaction
- Request and response validation
- Containerized deployment pattern
- Centralized policy enforcement for AI application traffic

## Planned Structure

```text
.
├── app/
│   ├── api/
│   ├── firewall/
│   ├── redaction/
│   └── schemas/
├── docker/
├── examples/
└── tests/
```

## Technologies

- Python
- FastAPI
- Microsoft Presidio
- FAISS
- Docker
- Pydantic

## Security Topics

- OWASP LLM01 Prompt Injection
- OWASP LLM06 Sensitive Information Disclosure
- Prompt firewall design
- AI traffic inspection
- Secure AI application architecture

## Study Notes

The project is meant for defensive architecture practice. Public examples should use synthetic data only.
