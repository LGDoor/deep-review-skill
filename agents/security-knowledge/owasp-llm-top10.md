# OWASP Top 10 for LLM Applications (2025)

AI/LLM-specific security checks. Apply when changes touch agent reasoning loops, tool definitions, prompt construction, hooks, or LLM integration code.

Source: [OWASP Top 10 for LLM Applications 2025](https://genai.owasp.org/llm-top-10/)

## Threat Checklist

| ID | Risk | What to Check |
|----|------|---------------|
| **LLM01** | **Prompt Injection** | User/external content concatenated into prompts without sanitization or structural separation. Indirect injection via tool outputs, skill files, or retrieved documents influencing agent actions. System prompt boundaries that can be overridden by user messages. |
| **LLM02** | **Sensitive Information Disclosure** | System prompts, internal tool names, API keys, or infrastructure details leakable via crafted prompts. LLM responses echoing PII, credentials, or internal state from context. Tool descriptions exposing managed identity client IDs or internal endpoints. |
| **LLM05** | **Improper Output Handling** | LLM output passed directly to shell commands, file paths, SQL, or HTML without validation. Agent-generated code executed without sandboxing. Tool parameters constructed from LLM output without sanitization. |
| **LLM06** | **Excessive Agency** | Tools with write/execute capabilities available without user confirmation or approval hooks. Missing least-privilege constraints on tool access (e.g., all tools enabled when only read tools needed). Agent able to chain tools to escalate beyond intended scope. |
| **LLM07** | **System Prompt Leakage** | System prompts stored in client-accessible locations, logged, or returned in error messages. Prompt content discoverable via adversarial questioning. |
| **LLM08** | **Vector & Embedding Weaknesses** | RAG/knowledge retrieval pipelines that could serve poisoned or attacker-controlled content to the agent. Embedding stores without access control or input validation. |

## Key Patterns to Search For

- String concatenation/interpolation building prompts from user input without delimiters
- LLM output used in `Process.Start`, `Path.Combine`, SQL queries, or `eval()` without validation
- Tool registrations without corresponding approval hooks or feature-flag gates
- System prompt content in client-bundled files, API responses, or log output
- RAG/retrieval results injected into prompts without provenance checking
