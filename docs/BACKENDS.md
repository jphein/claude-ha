# claude-ha — outside backends

Tiered backlog of every outside source or service this project talks to (rule: every project with outside sources keeps this file).
Status: live · planned · idea. Account/plan: what it needs. Caveats: rights/terms. Token: the credential the call needs (name the vault item or the kind, never a value). Token-less by: a route that needs no credential, or "unclear".

| tier | backend | what for | account / plan | caveats | status | Token | Token-less by |
|---|---|---|---|---|---|---|---|
| vendor | AWS Bedrock (Claude Opus 4.7, `us.anthropic.` model ID) | conversation model for the Home Assistant voice assistant | AWS account (unclear) | prompt caching is per region and per account (`docs/performance.md:76`) | live | unclear (AWS credentials are held by the LiteLLM config; no name in repo) | no |
| real API | LiteLLM gateway (OpenAI-compatible; routes to Bedrock) | single endpoint the HA integration calls | own host | unclear | live | unclear | unclear |
| real API | Home Assistant REST API (own homelab HA) | provisioning and checks | own host | own homelab service | live | vault item `ha-llat` (`README.md:54`) | no |

## Where this came from

- Bedrock: `README.md:3`, `README.md:92`, `docs/performance.md:24-26`, `docs/performance.md:76`
- LiteLLM: `README.md:29`, `README.md:46`, `docs/performance.md:24`
- Home Assistant: `README.md:54`

Skeleton written 2026-12-10 from the repo's own files only; unclear cells are for the owner.
