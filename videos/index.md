# AI Agent Systems Engineering Videos | Padamjit (Padam) Sandhu

Canonical HTML: https://padamjitsandhu.com/videos/
YouTube Playlist: https://www.youtube.com/playlist?list=PLdy7iE8v2q8M

### Why AI Coding Agents Ignore Your Docs (And How MCP Fixes It)
- YouTube: https://youtu.be/n5twla97J48
- Watch Page: https://padamjitsandhu.com/videos/mcp-server-design-system/
- Duration: 3:48
- Primary reference: PayPal Developer Blog: Stop Giving AI More Documentation. Give It an API. (https://developer.paypal.com/community/blog/stopgivingaimoredocumentation/)

Padamjit (Padam) Sandhu describes some reasons why AI-based coding assistants will fail to correctly infer all props from lengthy Markdown documentation, and instead 'hallucinate' others, and how an MCP can remove most or all of these spurious props.

If fed many thousands of lines describing all aspects and variants of a set of components, an AI is unlikely to remember all relevant details applying to any one component, and so fall back on knowledge acquired during prior training. Padamjit Sandhu describes this and other effects, and shows how an MCP returning concise information, and performing various checks, can help. He considers whether and when it may be beneficial to implement an MCP. This is based on his blog post of July 2026 on the PayPal Developer Blog, "Stop Giving AI More Documentation. Give It an API", and on papers at IEEE conferences during 2026. These are all his personal opinions.

Chapters:
- 0:00 The five-inch kitchen binder problem
- 0:31 Why Markdown docs fail on the first compile
- 0:49 Why adding more rules makes output worse
- 1:01 The giant catalog problem and lost-in-the-middle recall
- 1:22 Version drift and training-prior guesses
- 1:44 Querying live build artifacts through an MCP server
- 2:11 Keeping tool responses small and structured
- 2:22 Encoding exact props, ARIA, deprecations, and blocked pairs
- 2:35 Automatic validation before code review
- 2:51 When to skip an MCP server and when it pays off
- 3:18 How to try this on your own codebase
- 3:31 Putting live ingredients on the prep rail

### Why AI Coding Agents Break Real UIs (And How to Benchmark)
- YouTube: https://youtu.be/eT0I7wDe-lI
- Watch Page: https://padamjitsandhu.com/videos/ai-ui-benchmark-screenshot-to-code/
- Duration: 4:07
- Primary reference: IEEE ICCCES 2026: A Review of Screenshot-to-Code Generation Systems (https://doi.org/10.1109/iccces62661.2026.11436626)

Padamjit (Padam) Sandhu describes some failures of current Figma to React code generation from screenshots, the limitations of using SSIM as a measure of success, and other ways to assess the quality of the generated UI.

There are many deficiencies in the UI produced by applying various vision-based models to a screenshot of a design, which simple measures of pixel correspondence will not detect. These include hard-coded widths, incorrect and incomplete tab sequences, lack of appropriate ARIA attributes and values, and colors differing from the design. Padamjit describes a range of tests to apply along 4 dimensions, running in a Render-Inspect-Repair cycle, all headless, including Axe tests for accessibility, and checking correspondence to design tokens. He advocates at least 3 sets of tests to pass in CI. Based on material in his IEEE ICCCES 2026 paper. Opinions are those of the author, not PayPal.

Chapters:
- 0:00 The movie-set storefront illusion
- 0:28 Why fast Figma-to-React code breaks on resize
- 0:51 Why pixel overlap and SSIM benchmarks mislead teams
- 1:18 Four recurring defects in AI UI generation
- 1:49 The 4-axis UI evaluation rubric
- 2:22 Why one-shot image-to-JSX leaves models flying blind
- 2:42 The closed Render-Inspect-Repair browser loop
- 3:08 Grounding UI generation in live design tokens
- 3:22 Three CI gates before merging AI-generated UI
- 3:43 Building real framing behind the paint

### Beyond Vibe Coding: The 6-Check Harness for Real Production
- YouTube: https://youtu.be/WCS4r7g3IAQ
- Watch Page: https://padamjitsandhu.com/videos/beyond-vibe-coding-parity-harness/
- Duration: 4:21
- Primary reference: PayPal Developer Blog: A week to staging with a coordinated agent workflow (https://developer.paypal.com/community/blog/Rebuilding-your-entire-product-in-a-week/)

Padamjit (Padam) Sandhu describes some of the reasons why vibe coding won't work against most current, live web applications, and demonstrates a Plan-Execute-Verify set of agents, with 6 checks to give deterministic parity over live code.

A single agent generating and checking code may be sufficient to put together a demonstration or prototype over a weekend. It is unlikely to be adequate to modify an existing application, with various levels of authorization required to perform different functions and change state, and many special cases. Padamjit Sandhu describes how the functions can be divided between separate planning, execution and verification agents, provision of appropriate context information for each route, detection of unintended changes to application behavior, and a minimum set of 3 checks. This is based on his December 2026 article in the PayPal Developer Blog and his IEEE IDCIoT 2026 paper. The opinions expressed are his alone, and not those of PayPal.

Chapters:
- 0:00 Rebuilding a bridge under live traffic
- 0:25 Why vibe coding breaks on real legacy web apps
- 0:52 The trap of an agent grading its own homework
- 1:12 Splitting Plan, Execute, and Verify across agents
- 1:44 The 6-check deterministic parity harness
- 2:21 Why a week to staging still takes months to production
- 2:48 Why route-scoped context beats giant prompts
- 3:12 Silent regressions caught by parity diffs
- 3:38 The minimum 3-gate harness to start with
- 3:58 Turning fast migrations into repeatable engineering

### Your AGENTS.md Is Hurting Your Coding Agent (Fix This Now)
- YouTube: https://youtu.be/cIBNsyCvWE8
- Watch Page: https://padamjitsandhu.com/videos/agents-md-context-rot/
- Duration: 4:10
- Primary reference: GitHub: fintech-agent-skills repository (https://github.com/PadamSandhu/fintech-agent-skills)

Padamjit (Padam) Sandhu describes some of the problems with long AGENTS.md and CLAUDE.md files, and a solution using 3 levels of context and further linting.

It is easy to add more and more information and fixes for issues encountered when developing with the various AI code-generating tools, so that AGENTS.md, CLAUDE.md and similar files can readily exceed 1,000 lines. As well as making it hard to remember all the relevant instructions applicable to a particular task, this will significantly increase the number, and hence cost, of tokens consumed. Padamjit Sandhu describes how he has factored out much of this information into 3 levels, and added additional linting. The first level applies generally to all code in the repo; the second to all code under a given directory; and the third to specific tasks to be performed by an Agent. Much of the linting previously specified in AGENTS.md is now performed by ESLint and the TypeScript compiler. He then considers whether each instruction and lint rule is beneficial. Based on code in github.com/padamsandhu/fintech-agent-skills and his IEEE IDCIoT 2026 paper. Opinions are his, not PayPal's.

Chapters:
- 0:00 The workshop bench buried in sticky notes
- 0:27 How AGENTS.md and CLAUDE.md quietly bloat
- 0:53 What context rot does to recall and token cost
- 1:19 Three habits that bloat repository instruction files
- 1:47 The 3-layer context stack (Root, Folder, Skills)
- 2:18 Keeping AGENTS.md and CLAUDE.md in sync
- 2:40 Why deterministic linters beat prose rules
- 3:10 Measuring whether your rules file actually helps
- 3:32 A quick cleanup audit for your repo
- 3:50 Clearing the bench for sharper coding agents

### Why OAuth Breaks for AI Agents (And What Replaces It)
- YouTube: https://youtu.be/zaPccVZzvqM
- Watch Page: https://padamjitsandhu.com/videos/oauth-ai-agents/
- Duration: 4:09
- Primary reference: Bootcamp: Consent screens for AI agents (https://medium.com/design-bootcamp/consent-screens-for-ai-agents-4adcd1363948)

Padamjit (Padam) Sandhu describes some problems with using conventional OAuth Bearer Tokens with autonomous agents, one form of Indirect Prompt Injection, and the use of task-specific Mandates instead of general-purpose keys.

Conventional OAuth relies on the user clicking 'Allow' at an appropriate prompt. So if an agent acts on behalf of the user to make, perhaps, tens or hundreds of calls to other services, it will typically be granted quite broad scope, and may receive long-lived Refresh Tokens. This talk, aimed at back-end developers and others with an interest in security and FinTech, covers Indirect Prompt Injection; the inadequacy of 'click to approve' dialogs; checking Mandates at an API Gateway; distinguishing between the identities of the user and their agent; and revoking Mandates. It builds on material in a recent blog post on Consent screens for payment agents acting autonomously, and on work in OpenID Foundation and Kantara. The opinions expressed are Padamjit's, and not those of his employer, PayPal.

Chapters:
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
