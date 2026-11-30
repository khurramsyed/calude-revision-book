# Claude Code and Agentic Architecture: A Concept Map
 
A study book that teaches Claude Code and agentic system design **map first**: the core concepts and how they connect, before the details. Every chapter has a one-page diagram, a table of core terms, the rules, and the common traps that catch people out in real projects and on the exam.
 
📖 **Start here:** [claude-code-concept-map-book.md](claude-code-concept-map-book.md)
 
---
 
## Who this book is for
 
**Read this book if you are:**
 
- **Preparing for the Claude Certified Architect – Foundations (CCA-F) exam.** The chapters cover all five exam domains, and the "Common traps" boxes and the decision cheat sheet (Appendix A) target the kind of scenario questions the exam asks.
- **A solution architect or tech lead** designing agents, tool integrations or Claude Code workflows for a team, who wants clear rules for *when* to use which mechanism.
- **A developer already using Claude Code** who wants to understand how CLAUDE.md, rules, skills, hooks, subagents and sessions fit together, rather than learning them one by one.
- **A trainer or team lead** who needs a structured, diagram-led resource to teach agentic AI concepts to others.
**This book is probably not for you if** you have never written code or used an AI assistant. Start with the prerequisites below first.
 
---
 
## Prerequisites
 
You don't need to be an expert in any of these, but the book assumes you are comfortable with them.
 
### Must have
 
| Area | What you should already know |
| --- | --- |
| Programming | Read and write basic code in Python or TypeScript/JavaScript |
| JSON | Read and write JSON; know what an object, array and `null` are |
| Command line | Run commands in a terminal; use flags such as `--help` |
| Git | Clone, commit and push; know what "committed to the repo" means |
| APIs | What an HTTP API request and response are |
| LLM basics | What a prompt, a system prompt, a token and a context window are |
 
### Strongly recommended
 
| Area | Why it helps |
| --- | --- |
| Hands-on time with Claude Code | Install it and complete a few real tasks. The book explains *why* features work as they do; using them makes it stick. |
| A call to the Claude API | Send one Messages API request with a tool defined. Chapters 13–24 build on tool use. |
| JSON Schema basics | `type`, `properties`, `required`, `enum`. Needed for Chapters 11, 21 and 22. |
| CI/CD basics | What a pipeline job is (GitHub Actions, GitLab CI or similar). Needed for Chapter 11. |
 
### Nice to have
 
- Familiarity with the **Model Context Protocol (MCP)** at the level of "it connects AI apps to external tools and data".
- Experience reviewing **extraction or classification output** (accuracy, false positives), which helps with Chapters 21, 22 and 28–29.
---
 
## How the book maps to the CCA-F exam domains
 
| Exam domain | Weight | Chapters |
| --- | --- | --- |
| Agentic Architecture & Orchestration | 27% | 1, 2, 10, 13, 14, 15, 16, 17 |
| Tool Design & MCP Integration | 18% | 9, 18, 19, 20, 23 |
| Claude Code Configuration & Workflows | 20% | 3, 4, 5, 6, 7, 8, 11, 12 |
| Prompt Engineering & Structured Output | 20% | 21, 22, 24, 25, 26 |
| Context Management & Reliability | 15% | 27, 28, 29 |
 
Some chapters touch more than one domain; the table lists each chapter where it fits best.
 
---
 
## How to use it
 
1. **Read Chapter 0** for the learning method the book is built on.
2. **Work through Parts 1–5 in order.** Later chapters build on the concepts from Chapter 1.
3. **After each chapter, close the book and redraw its diagram from memory.** Where you stall is what to reread.
4. **Use Appendix A (decision cheat sheet)** for revision in the last days before the exam.
5. **Do real practice questions** alongside the book. Understanding the concepts and answering scenario questions under time pressure are different skills.
The diagrams are written in [Mermaid](https://mermaid.js.org/) and render directly on GitHub. In a viewer without Mermaid support, they appear as code blocks.
 
---
 
## What this book is not
 
- **Not official.** This is an independent study resource. It is not produced, reviewed or endorsed by Anthropic.
- **Not a substitute for the official documentation or exam guide.** Claude and Claude Code change quickly. Where the book and the [official docs](https://docs.claude.com) disagree, the docs win.
- **Not a guarantee of passing.** It gives you the concepts and decision rules; passing also takes hands-on practice and practice questions.
---
 
## Contributing
 
Found an error, an outdated flag or a missing trap? Open an issue or a pull request. Please include a link to the official documentation that supports the change.
 
