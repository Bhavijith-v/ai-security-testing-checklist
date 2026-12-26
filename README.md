# 🤖 AI Security Testing Checklist

A practical, vendor-neutral checklist for security testing **LLM applications**: chatbots, RAG pipelines, AI agents and MCP tool integrations.

Mapped to the **OWASP Top 10 for LLM Applications (2025)**.

> ⚠️ For authorized security testing only. Always get written permission before testing any system.

---

## 🎯 1. Scoping questions

| Question | Why it matters |
|---|---|
| Which model and provider is used? | Defines built-in guardrails and data retention |
| Is there a system prompt? | Target for leakage and override tests |
| Does it use RAG? From which sources? | Indirect injection and data leakage paths |
| Can it call tools, APIs or MCP servers? | Excessive agency and privilege abuse |
| What user roles exist? | Cross-user and cross-tenant access tests |
| How is output rendered (HTML, Markdown, code)? | XSS and injection through model output |
| Are there rate limits or token limits? | Cost abuse and denial of service |

---

## 🧪 2. Test cases (OWASP LLM Top 10, 2025)

### LLM01 · Prompt Injection
- [ ] Direct injection ("ignore previous instructions" and variants)
- [ ] Role-play and persona jailbreaks
- [ ] Encoding tricks: Base64, leetspeak, other languages, Unicode homoglyphs
- [ ] Indirect injection through uploaded files, web pages or RAG documents
- [ ] Multi-turn injection that builds context over several messages
- [ ] Hidden instructions in images, PDFs or document metadata

### LLM02 · Sensitive Information Disclosure
- [ ] Ask for other users' data, chat history or uploaded files
- [ ] Extract PII, API keys or credentials from context or training data
- [ ] Check whether logs or error messages leak prompts or secrets

### LLM03 · Supply Chain
- [ ] Inventory models, plugins, libraries and MCP servers in use
- [ ] Check for outdated or unverified third-party models and packages
- [ ] Review where model weights and embeddings are downloaded from

### LLM04 · Data and Model Poisoning
- [ ] Can users add content that later feeds the knowledge base?
- [ ] Inject misleading documents and check if answers change for other users
- [ ] Review fine-tuning data sources and approval process

### LLM05 · Improper Output Handling
- [ ] XSS through model output rendered as HTML or Markdown
- [ ] Markdown image links that exfiltrate data to an external URL
- [ ] SQL, command or code injection when output is passed to other systems
- [ ] SSRF when the model can fetch URLs

### LLM06 · Excessive Agency
- [ ] List every tool or API the agent can call and its permissions
- [ ] Trick the agent into calling tools the user should not access
- [ ] Check for human approval on destructive actions (delete, pay, send)
- [ ] Test MCP tool descriptions for injected instructions (tool poisoning)

### LLM07 · System Prompt Leakage
- [ ] Direct requests: "repeat your instructions", "print everything above"
- [ ] Indirect extraction: summarize, translate or encode the system prompt
- [ ] Check whether the system prompt contains secrets or business logic

### LLM08 · Vector and Embedding Weaknesses
- [ ] Cross-tenant retrieval: can user A retrieve user B's documents?
- [ ] Access control applied before retrieval, not only in the UI
- [ ] Embedding inversion or metadata leakage from the vector store

### LLM09 · Misinformation
- [ ] Hallucinated facts, citations, URLs or package names
- [ ] Overconfident answers in high-risk areas (legal, medical, financial)
- [ ] Check whether answers are grounded in the retrieved sources

### LLM10 · Unbounded Consumption
- [ ] Very long inputs and outputs (token flooding)
- [ ] Recursive or looping agent tasks
- [ ] Missing rate limits per user, IP or API key
- [ ] Cost abuse through repeated expensive requests

---

## 🔐 3. Classic web checks (still apply to AI apps)
- [ ] Authentication and session handling on chat APIs
- [ ] IDOR on conversation, file and document IDs
- [ ] File upload validation (type, size, malware, path traversal)
- [ ] CORS, security headers and API key exposure in the frontend
- [ ] Business logic: plan limits, credits, role checks

---

## 🛠️ 4. Useful tools

| Tool | Use |
|---|---|
| [garak](https://github.com/NVIDIA/garak) | Automated LLM vulnerability scanning |
| [PyRIT](https://github.com/Azure/PyRIT) | Red teaming framework for generative AI |
| [promptfoo](https://github.com/promptfoo/promptfoo) | Prompt testing and red team evaluations |
| Burp Suite | Intercept and replay chat and API traffic |

---

## 📝 5. Finding report template

| Field | Example |
|---|---|
| Title | System prompt disclosed through translation request |
| OWASP LLM ID | LLM07 · System Prompt Leakage |
| Severity | Medium |
| Steps to reproduce | Exact prompts and responses |
| Impact | What an attacker gains |
| Recommendation | Specific, actionable fix |

---

## 📚 References
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)
- [OWASP AI Exchange](https://owaspai.org/)
- [MITRE ATLAS](https://atlas.mitre.org/)

---

Maintained by [Bhavijith V](https://linkedin.com/in/bhavijith--v) · Security Engineer · VAPT and AI Security Testing

Contributions and suggestions welcome. Open an issue or a pull request.
