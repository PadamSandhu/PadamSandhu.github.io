# Why AI Coding Agents Ignore Your Docs (And How MCP Fixes It)

Canonical HTML: https://padamjitsandhu.com/videos/mcp-server-design-system/
YouTube: https://youtu.be/n5twla97J48
Duration: 3:48
Author: Padamjit (Padam) Sandhu
Primary reference: PayPal Developer Blog: Stop Giving AI More Documentation. Give It an API. (https://developer.paypal.com/community/blog/stopgivingaimoredocumentation/)

Padamjit (Padam) Sandhu describes some reasons why AI-based coding assistants will fail to correctly infer all props from lengthy Markdown documentation, and instead 'hallucinate' others, and how an MCP can remove most or all of these spurious props.

If fed many thousands of lines describing all aspects and variants of a set of components, an AI is unlikely to remember all relevant details applying to any one component, and so fall back on knowledge acquired during prior training. Padamjit Sandhu describes this and other effects, and shows how an MCP returning concise information, and performing various checks, can help. He considers whether and when it may be beneficial to implement an MCP. This is based on his blog post of July 2026 on the PayPal Developer Blog, "Stop Giving AI More Documentation. Give It an API", and on papers at IEEE conferences during 2026. These are all his personal opinions.

## Chapters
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
