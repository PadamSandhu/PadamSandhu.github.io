# Why OAuth Breaks for AI Agents (And What Replaces It)

Canonical HTML: https://padamjitsandhu.com/videos/oauth-ai-agents/
YouTube: https://youtu.be/zaPccVZzvqM
Duration: 4:09
Author: Padamjit (Padam) Sandhu
Primary reference: Bootcamp: Consent screens for AI agents (https://medium.com/design-bootcamp/consent-screens-for-ai-agents-4adcd1363948)

Padamjit (Padam) Sandhu describes some problems with using conventional OAuth Bearer Tokens with autonomous agents, one form of Indirect Prompt Injection, and the use of task-specific Mandates instead of general-purpose keys.

Conventional OAuth relies on the user clicking 'Allow' at an appropriate prompt. So if an agent acts on behalf of the user to make, perhaps, tens or hundreds of calls to other services, it will typically be granted quite broad scope, and may receive long-lived Refresh Tokens. This talk, aimed at back-end developers and others with an interest in security and FinTech, covers Indirect Prompt Injection; the inadequacy of 'click to approve' dialogs; checking Mandates at an API Gateway; distinguishing between the identities of the user and their agent; and revoking Mandates. It builds on material in a recent blog post on Consent screens for payment agents acting autonomously, and on work in OpenID Foundation and Kantara. The opinions expressed are Padamjit's, and not those of his employer, PayPal.

## Chapters
- 0:00 The master keycard problem
- 0:25 Why OAuth bearer tokens fail for autonomous AI agents
- 0:58 Broad scopes and long-lived refresh tokens
- 1:25 The confused deputy problem in agent context windows
- 1:49 Why confirmation pop-ups fail after a few minutes
- 2:07 Task-scoped mandates enforced at the API gateway
- 2:35 Separating user identity from cryptographic agent identity
- 2:58 Instant revocation and when standard OAuth is still enough
- 3:28 Three changes before giving an agent write access
- 3:45 Designing locks that never trust a broad key
