# Beyond Vibe Coding: The 6-Check Harness for Real Production

Canonical HTML: https://padamjitsandhu.com/videos/beyond-vibe-coding-parity-harness/
YouTube: https://youtu.be/WCS4r7g3IAQ
Duration: 4:21
Author: Padamjit (Padam) Sandhu
Primary reference: PayPal Developer Blog: A week to staging with a coordinated agent workflow (https://developer.paypal.com/community/blog/Rebuilding-your-entire-product-in-a-week/)

Padamjit (Padam) Sandhu describes some of the reasons why vibe coding won't work against most current, live web applications, and demonstrates a Plan-Execute-Verify set of agents, with 6 checks to give deterministic parity over live code.

A single agent generating and checking code may be sufficient to put together a demonstration or prototype over a weekend. It is unlikely to be adequate to modify an existing application, with various levels of authorization required to perform different functions and change state, and many special cases. Padamjit Sandhu describes how the functions can be divided between separate planning, execution and verification agents, provision of appropriate context information for each route, detection of unintended changes to application behavior, and a minimum set of 3 checks. This is based on his December 2026 article in the PayPal Developer Blog and his IEEE IDCIoT 2026 paper. The opinions expressed are his alone, and not those of PayPal.

## Chapters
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
