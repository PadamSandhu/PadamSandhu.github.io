# Your AGENTS.md Is Hurting Your Coding Agent (Fix This Now)

Canonical HTML: https://padamjitsandhu.com/videos/agents-md-context-rot/
YouTube: https://youtu.be/cIBNsyCvWE8
Duration: 4:10
Author: Padamjit (Padam) Sandhu
Primary reference: GitHub: fintech-agent-skills repository (https://github.com/PadamSandhu/fintech-agent-skills)

Padamjit (Padam) Sandhu describes some of the problems with long AGENTS.md and CLAUDE.md files, and a solution using 3 levels of context and further linting.

It is easy to add more and more information and fixes for issues encountered when developing with the various AI code-generating tools, so that AGENTS.md, CLAUDE.md and similar files can readily exceed 1,000 lines. As well as making it hard to remember all the relevant instructions applicable to a particular task, this will significantly increase the number, and hence cost, of tokens consumed. Padamjit Sandhu describes how he has factored out much of this information into 3 levels, and added additional linting. The first level applies generally to all code in the repo; the second to all code under a given directory; and the third to specific tasks to be performed by an Agent. Much of the linting previously specified in AGENTS.md is now performed by ESLint and the TypeScript compiler. He then considers whether each instruction and lint rule is beneficial. Based on code in github.com/padamsandhu/fintech-agent-skills and his IEEE IDCIoT 2026 paper. Opinions are his, not PayPal's.

## Chapters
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
