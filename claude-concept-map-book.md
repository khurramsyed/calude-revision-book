# Claude Code and Agentic Architecture: A Concept Map

*Map before territory: learn the shape first, then the details.*

---

## How to use this book

Most people learn a tool by reading its documentation from top to bottom. Every new term lands on nothing, and most of it is gone a day later. This book takes the opposite route.

1. **Concept first, tool second.** Every Claude Code feature implements an older idea (an agent loop, a tool, context, a lifecycle hook). Learn the idea, and the feature has somewhere to land.
2. **Core nouns, then the map.** Each chapter names the handful of nouns that matter and draws how they connect on one page. If you can redraw the diagram from memory, you understand the shape.
3. **Decisions, not descriptions.** Most chapters end in a decision: *when* do you use this rather than that? Those decisions are what real design work, and certification exams, actually test.

Each chapter has the same parts:

- **The big idea** in one or two sentences
- **A diagram** (Mermaid; it renders on GitHub, GitLab, Obsidian and most Markdown viewers)
- **Core nouns**: what each one does and which concept it implements
- **How it works**: the rules
- **Common traps**: the wrong answers that look right

The five concepts from Chapter 1 appear in the "Concept" column of every noun table, so you can always see which idea a feature belongs to.

### Contents

**Chapter 0: The learning method behind this book**

**Part 1: Foundations**
1. The concept layer
2. The Claude Code map

**Part 2: Configuring Claude Code**
3. CLAUDE.md, imports and rules
4. Path-specific rules
5. Organising instructions: where each one goes
6. Commands and skills
7. Enforcing a rule: choosing the right mechanism
8. Plan mode and direct execution
9. Incremental investigation with built-in tools
10. Sessions: resume, fork, fresh start or state files
11. Claude Code in CI/CD
12. Configuration drill: which mechanism for each requirement?

**Part 3: Agents and orchestration**
13. Parallel work and subagents
14. Tool call order
15. Multi-issue requests: split, share, parallel, one reply
16. Escalation: when the agent hands over to a human
17. Every session ends resolved or escalated

**Part 4: Tools, MCP and the API**
18. Writing tool descriptions that route correctly
19. `tool_choice`
20. Tool errors
21. Schema design for extraction
22. Schema, Pydantic or retry?
23. Many MCP servers: how tools are registered and chosen
24. MCP resources
25. Message Batches API

**Part 5: Prompts, context and reliability**
26. Iterative refinement and explicit criteria
27. Few-shot examples: aim them where Claude goes wrong
28. Managing context to keep critical facts
29. Measuring extraction quality
30. Confidence calibration and human oversight

**Appendices**
- A. Decision cheat sheet
- B. Glossary

---

## Chapter 0. The learning method behind this book

**The big idea:** Technical material is not a list; it is a graph. Each concept depends on others. Learn the nodes and the links first, and the details have somewhere to land. The book is built on six steps, and you can reuse them for any tool you learn next.

```mermaid
flowchart LR
    S1["1. Concepts first<br/>idea before tool"] --> S2["2. Draw the shape<br/>core nouns on one page"]
    S2 --> S3["3. Problem first<br/>what breaks without it?"]
    S3 --> S4["4. Read to answer<br/>questions, not chapters"]
    S4 --> S5["5. Make it real<br/>one small build"]
    S5 --> S6["6. Teach it back<br/>day 0, day 1, day 7"]
```

### Step 1. Concepts first

Every tool has two layers: the **concept** it is built on and the **tool** that implements it. Learn them in that order. You understand event streaming before Kafka, and the agent loop before Claude Code.

### Step 2. Draw the shape

Don't read documentation; scan it for the **core nouns**, the handful of things everything else refers to. Then draw how they connect, on one page.

> **The one-page rule:** if you can't draw it on one page, you don't understand the shape yet, and you're not ready to go deep.

### Step 3. Problem first

For every feature, ask: **what breaks without it?** The answer tells you why it exists, and its design starts to make sense. Then ask a second question: is that problem relevant to what *you* are doing? Depth costs time; spend it only where it pays.

### Step 4. Read to answer, not to absorb

By now you have questions. Go to the documentation to answer those, not to read it end to end. You remember what you searched for, because each question was a gap you wanted to close. Keep one scratch file of answers in your own words.

### Step 5. Make it real

Understanding is not retention. Within 20 minutes of reading, build one small, realistic, end-to-end use case, then grow it one step at a time. The build surfaces what the docs never mention: the required setting, the confusing error message.

### Step 6. Teach it back

Close everything and explain the topic out loud, start to finish, as if to a class. Wherever you stall is a gap: go back to exactly that spot, then teach it again. Repeat on day 0, day 1 and day 7.

### How the rest of the book applies the method

- Chapter 1 is Step 1: the concepts underneath Claude Code.
- Every chapter's diagram and noun table is Step 2.
- Every "Common traps" box and decision table is Step 3: what breaks if you choose wrongly.
- Appendix A gives you the questions for Step 4, and the diagrams are what you redraw for Step 6.

---

# Part 1: Foundations

## Chapter 1. The concept layer

**The big idea:** Claude Code is one implementation of a single idea, the **agent loop**: a model plans a step, calls a tool, reads the result, and repeats until the task is done. Learn the five concepts below before any Claude Code feature; every feature in this book hangs off one of them.

```mermaid
flowchart LR
    P[Plan the next step] --> A[Act: call a tool]
    A --> O[Observe the result]
    O --> D{Task done?}
    D -- no --> P
    D -- yes --> F[Final answer]
```

| Concept | The idea in one line | Where it shows up in Claude Code |
| --- | --- | --- |
| Agent loop | Plan → act (call a tool) → observe → repeat | Claude Code, Agent SDK, Managed Agents, subagents |
| Tools | The actions the model can take on the world | Built-in tools, MCP servers |
| Context | What the model can see right now; it is finite | Sessions, CLAUDE.md, rules, resources |
| Lifecycle control | Deterministic code that runs at fixed points in the loop, outside the model | Hooks, permissions, plan mode |
| Packaged know-how | Reusable instructions and configuration, loaded only when needed | Skills, commands, plugins |

> **Rule of thumb:** a tool is almost always tied to a concept. Understand event streaming before Kafka; understand the agent loop before Claude Code.

---

## Chapter 2. The Claude Code map

**The big idea:** There are several ways to run the agent loop, and every one of them ends at the Claude API. Claude Code and the Agent SDK share the same set of capabilities; the SDK is that harness packaged as a library.

```mermaid
flowchart TB
    API["Claude API<br/>(the Messages endpoint every surface calls)"]

    CSDK["Client SDK<br/>raw API calls; no loop, no tools"] -- wraps --> API
    CC["Claude Code<br/>ready-made coding agent"] -- calls --> API
    ASDK["Agent SDK<br/>Claude Code's harness as a library"] -- calls --> API
    MA["Managed Agents<br/>agent harness hosted by Anthropic"] -- configured via --> API

    CC -- has --> CAP
    ASDK -- has --> CAP

    subgraph CAP["Capabilities shared by Claude Code and the Agent SDK"]
        direction LR
        T["Tools<br/>Read · Write · Edit · Grep · Glob · Bash<br/>MCP: external tools"]
        C["Context<br/>Sessions<br/>Memory: CLAUDE.md"]
        L["Lifecycle control<br/>Hooks · Permissions"]
        K["Packaged know-how<br/>Skills · Commands<br/>Subagents · Plugins"]
    end

    CAP -- "loaded from" --> DIRS[".claude/ (project, shared via git)<br/>~/.claude/ (user, personal)"]
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Agent | Plans steps and calls tools until the task is done | Agent loop |
| Claude Code | Anthropic's ready-made agent harness for coding (terminal, IDE, web, desktop) | Agent loop |
| Agent SDK | The Claude Code harness as a library (Python/TypeScript) you embed in your own app | Agent loop |
| Managed Agents | Anthropic-hosted agent runtime you configure through the Claude API | Agent loop |
| Claude API | The Messages endpoint every surface ultimately calls | Model access |
| Client SDK | Thin language wrapper for calling the Claude API directly; no loop, no tools built in | Model access |
| Built-in tools | Actions shipped in the box: Read, Write, Edit, Grep, Glob, Bash | Tools |
| MCP | Open protocol that connects the agent to external tools and data | Tools |
| Session | Keeps conversation context across turns; can be resumed or forked | Context |
| Memory (CLAUDE.md) | Standing instructions loaded into every session | Context |
| Hooks | Your own code run at lifecycle events, such as PreToolUse (can block a call), PostToolUse, UserPromptSubmit, Stop, SessionStart | Lifecycle control |
| Permissions (settings.json) | Which tools and commands the agent may use without asking, and which are denied | Lifecycle control |
| Skills | Folders of instructions loaded only when the task needs them | Packaged know-how |
| Commands | Saved prompts you trigger with `/name` | Packaged know-how |
| Subagents | Separate agents with their own context, delegated a sub-task | Agent loop |
| Plugins | One installable package bundling skills, commands, hooks, subagents and MCP servers; installed from a marketplace or a local path | Packaged know-how |

### How it works

- **Where things load from:** CLAUDE.md, skills and commands live in `.claude/` inside the project (shared with the team through git) or in `~/.claude/` in your home folder (personal, every project).
- **Hooks are deterministic.** A prompt can only *ask* Claude to follow a rule; a hook *enforces* it, because it is code that runs every time.
- **Claude Code runs where you run it:** on your machine, or in Anthropic's cloud for Claude Code on the web. Managed Agents is the option where Anthropic hosts the agent runtime and you configure it through the API.

> **One-page check:** if you can redraw this diagram from memory, you are ready for Part 2.

---

# Part 2: Configuring Claude Code

## Chapter 3. CLAUDE.md, imports and rules

**The big idea:** A CLAUDE.md file's **location decides who gets it**: user level is only you; project level is the whole team through git. A large project file is split with `@path` imports or `.claude/rules/` files.

```mermaid
flowchart TB
    ORG["Organisation-managed CLAUDE.md<br/>set centrally by IT; applies to everyone"]
    USER["User level<br/>~/.claude/CLAUDE.md<br/>only you, every project, not in git"]
    PROJ["Project level<br/>./CLAUDE.md or ./.claude/CLAUDE.md<br/>whole team, shared via git"]
    SUB["Subfolder CLAUDE.md<br/>e.g. packages/api/CLAUDE.md<br/>loads when Claude works in that folder"]
    IMP["@path import<br/>@./standards/testing.md<br/>pulls that file's text in"]
    RULES[".claude/rules/*.md<br/>one file per topic"]
    CTX["Loaded into context<br/>(check with /memory)"]

    PROJ --> IMP
    PROJ --> RULES
    ORG --> CTX
    USER --> CTX
    PROJ --> CTX
    IMP --> CTX
    RULES --> CTX
    SUB -. "on demand" .-> CTX
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Organisation-managed CLAUDE.md | Instructions set centrally for everyone in the organisation; sits above user level | Context |
| `~/.claude/CLAUDE.md` | Your personal instructions, loaded in every project | Context |
| `./CLAUDE.md` or `./.claude/CLAUDE.md` | Team instructions for this repository, committed to git | Context |
| Subfolder CLAUDE.md | Instructions for one folder and everything under it | Context |
| `@path` import | Pulls another file's text into CLAUDE.md | Context |
| `.claude/rules/*.md` | Topic files (e.g. `coding-standards.md`, `api-conventions.md`, `testing.md`) loaded like CLAUDE.md | Context |
| `/memory` | Shows which memory files are loaded and opens them for editing | Context |

### How it works

- Every level is loaded into context. The project level is the only one the whole team receives automatically.
- An `@path` import is **always** pulled in. A rules file is loaded every session too, unless it has `paths:` frontmatter (Chapter 4).
- When an instruction seems to be ignored, run `/memory` to see what is actually loaded.

### Common traps

- **"A new teammate doesn't get an instruction."** It was put in `~/.claude/CLAUDE.md`, which only one person sees. Move it to the project CLAUDE.md.
- **Splitting a file doesn't save tokens by itself.** Imports and plain rules files still load every session. Only `paths:`-scoped rules and skills load on demand.

---

## Chapter 4. Path-specific rules

**The big idea:** A rule file with `paths:` frontmatter loads **only when Claude works on a file that matches its glob**, so unrelated sessions never pay for it in tokens.

```mermaid
flowchart LR
    R["Rule file<br/>paths: **/*.test.ts"] --> O["Claude reads<br/>or edits a file"]
    O --> Q{"File matches<br/>the glob?"}
    Q -- yes --> L["Rule loads into context"]
    Q -- no --> S["Rule stays out<br/>tokens and cost saved"]
```

```markdown
---
paths:
  - "**/*.test.ts"
  - "src/api/**"
---
# Testing conventions
- Use the shared fixtures in test/fixtures; never hit the real API.
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| `paths:` frontmatter | Glob list at the top of a rule file | Context |
| Glob pattern | Matches files by pattern across any folder, including folders created later; paths are relative to the folder that holds the rule's `.claude/` folder | Context |
| Trigger | The rule loads when Claude reads, writes or edits a matching file (including `cat` or `head` on one file), not at session start | Context |
| Rule file without `paths:` | Loads every session, exactly like CLAUDE.md | Context |
| `~/.claude/rules/` | Personal rules for every project; they load before project rules, and neither overrides the other | Context |

### How it works

- The rule loads when Claude **reads, writes or edits a matching file**, not when the session starts.
- No `paths:` means no scoping: the rule loads every session.
- `paths` is the only frontmatter field a rule file reads. If the YAML doesn't parse, the rule loads as if it had no `paths:`, so a typo silently makes it load everywhere.

### Common traps

- **Path rule or subfolder CLAUDE.md?** A subfolder CLAUDE.md covers one folder. A glob crosses folders. If the convention covers a file type spread across the codebase (every test file), use a path rule.

---

## Chapter 5. Organising instructions: where each one goes

**The big idea:** Four places can hold an instruction. Choose by **who it applies to and which files it covers**.

| Where | What it is for | When it loads |
| --- | --- | --- |
| CLAUDE.md (project root) | Main project instructions for everyone | Every session |
| `.claude/rules/*.md` | The same kind of instructions, split into one file per topic | Every session |
| Rule with `paths:` frontmatter | A rule for one file pattern, in any folder (e.g. `**/*.test.ts`) | Only when Claude works on a matching file |
| Subfolder CLAUDE.md (e.g. `packages/api/CLAUDE.md`) | Instructions for one folder and everything under it | When Claude works in that folder |

### Where does this instruction go?

Ask one question: **what does the instruction cover?**

```mermaid
flowchart LR
    Q(["What does the<br/>instruction cover?"])
    Q -- "Only the current user<br/><i>e.g. the team lead only</i>" --> A0["~/.claude/CLAUDE.md"]
    Q -- "Whole team<br/><i>e.g. every team member</i>" --> A4["Project CLAUDE.md"]
    Q -- "One big topic<br/><i>e.g. testing, API conventions</i>" --> A3[".claude/rules/testing.md<br/>.claude/rules/api-conventions.md"]
    Q -- "One folder<br/><i>e.g. packages/payments</i>" --> A2["packages/payments/CLAUDE.md"]
    Q -- "One file type, any folder<br/><i>e.g. every *.test.ts file</i>" --> A1["Rule with paths: **/*.test.ts"]
```

**One folder or one file type?** One package or service → a CLAUDE.md in that folder. Every test file, wherever it lives → a `paths:` rule.

---

## Chapter 6. Commands and skills

**The big idea:** The same rule as CLAUDE.md applies: **`.claude/` is shared with the team, `~/.claude/` is personal**. Frontmatter at the top of the file controls how a command or skill runs.

```mermaid
flowchart TB
    subgraph CMD["Commands: you type /name"]
        C1[".claude/commands/<br/>project, shared via git<br/>one .md file per command"]
        C2["~/.claude/commands/<br/>personal, every project"]
    end
    subgraph SK["Skills: Claude loads them when relevant, or you type /name"]
        S1[".claude/skills/name/<br/>project, shared via git<br/>one folder: SKILL.md + files"]
        S2["~/.claude/skills/name/<br/>personal, every project"]
    end
    CMD --> FM
    SK --> FM
    subgraph FM["Frontmatter at the top of the file"]
        F1["context: fork<br/>runs in an isolated subagent; only the result comes back"]
        F2["allowed-tools<br/>tools it may use without a permission prompt"]
        F3["argument-hint<br/>placeholder shown after /name, e.g. [issue-number]"]
    end
```

```markdown
---
description: Review a pull request for security issues
allowed-tools: Read, Grep, Glob
argument-hint: [pr-number]
context: fork
---
Review PR $ARGUMENTS. Report only security findings with file and line.
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Command | A saved prompt you run on purpose with `/name` | Packaged know-how |
| Skill | A folder (SKILL.md plus scripts or templates) Claude loads when its description fits the task | Packaged know-how |
| `context: fork` | Runs the command or skill in an isolated subagent; its noisy output stays out of your main session | Context |
| `allowed-tools` | Pre-approves the tools it may use without a permission prompt | Lifecycle control |
| `argument-hint` | Shows the expected arguments in autocomplete | Packaged know-how |
| `$ARGUMENTS` | Where the text typed after `/name` is inserted | Packaged know-how |

### How it works

- Commands live only in the commands folders and skills only in the skills folders.
- **You invoke a command; Claude can pick up a skill on its own** when the skill's description fits the task. That is the main reason to choose a skill.
- `context: fork` is not a new session you switch to. It runs in a separate subagent context and only the result returns. Use it when a skill would flood the main context with output.

### Common traps

- **`argument-hint` does not prompt for or enforce an argument.** It only shows a hint. Frontmatter has no setting that makes an argument mandatory. To require one:
    1. **Guard in the body (guidance):** start the command with *"If `$ARGUMENTS` is empty, stop and ask for the PR number. Do nothing else."* This works in practice, but it is a prompt, so it isn't guaranteed.
    2. **Validate where the argument is used (enforced):** if the command runs a script or calls a tool, have that script or tool reject a missing or malformed value with a clear validation error (Chapter 20). Code checks every time; a prompt only asks.
- **`allowed-tools` only affects that command or skill.** It does not restrict a normal session (see Chapter 7).

---

## Chapter 7. Enforcing a rule: choosing the right mechanism

**The big idea:** For a rule that must always hold, pick the **narrowest mechanism that applies every time**, without anyone having to remember to use it. If more than one answer fits, pick the one nearest the top: it is enforced more strictly.

```mermaid
flowchart LR
    Q(["What must the<br/>rule do?"])
    Q -- "Block a tool or file<br/><i>e.g. never run terraform apply</i>" --> A1["Permissions deny<br/>.claude/settings.json"]
    Q -- "Check an action before it runs<br/><i>e.g. refunds over a limit</i>" --> A2["PreToolUse hook"]
    Q -- "Apply to some files only<br/><i>e.g. every *.test.ts file</i>" --> A3["Rule with paths:"]
    Q -- "Help with one task<br/><i>e.g. the release runbook</i>" --> A4["Skill"]
    Q -- "Guide every session<br/><i>e.g. team coding style</i>" --> A5["Project CLAUDE.md"]
```

| Outcome | Why it's right there | Common wrong answer |
| --- | --- | --- |
| Settings permissions deny | Enforced in every session, even when someone asks directly; committed, so new people get it automatically | A skill's `allowed-tools` (only restricts the skill); a CLAUDE.md line (guidance only); a personal `~/.claude/settings.json` (one person) |
| PreToolUse hook | Runs before the call and blocks it with exit code 2, telling Claude why | PostToolUse (runs after the change); a rule in capitals in CLAUDE.md |
| Rule with a paths glob | Loads only for matching files, in any folder, including new ones | A CLAUDE.md in every folder; an `@import` (still loads every session) |
| Skill | Loads only when the task is run | A runbook in CLAUDE.md (loads every session) |
| Project CLAUDE.md | Always-on guidance for the whole team and CI | `~/.claude/CLAUDE.md` (only one person sees it) |

```json
{
  "permissions": {
    "deny": ["Bash(terraform apply:*)", "Read(./.env)"]
  }
}
```

> **Example:** blocking `terraform apply` for the whole team, even when someone asks for it, is tool access. It belongs in a deny rule in the committed project `.claude/settings.json`.

### Why only project settings meets every requirement

The tempting wrong answer is a skill with `allowed-tools`. It really does restrict what Claude can run, but only while the skill is running. A developer who types "apply the staging changes" in a normal session never enters the skill, so nothing stops Claude.

| Requirement | CLAUDE.md line | Personal settings | Project settings deny | Skill with allowed-tools |
| --- | --- | --- | --- | --- |
| Actually blocks the command | No, guidance only | Yes | Yes | Only inside the skill |
| Even when a developer asks directly | No | Yes | Yes | No |
| Everyone in the repo | Yes | Only if each person sets it up | Yes | Only when someone uses the skill |
| New members get it automatically | Yes | No | Yes, it's committed | Partly |

A deny rule in settings is enforced by Claude Code itself, not by Claude's judgement, and committing `.claude/settings.json` shares it with everyone.

**Words to spot:** "even when a developer asks directly", "for anyone in the repository", "new team members automatically".

### Permissions, hook or something else?

Read what has to be decided, and when. The signal words usually give it away.

| Choose | When the question says… | Typical example |
| --- | --- | --- |
| Permissions deny (project `.claude/settings.json`) | "never", "for everyone", "even when a developer asks", and the thing to block is a whole tool, command or file pattern with a simple yes or no | `Bash(terraform apply:*)`, `Read(./.env)` |
| `--allowedTools` patterns | An unattended CI job that must run only certain commands and never wait for approval | `Bash(npm test:*)` |
| PreToolUse hook (exit 2) | The decision needs logic on the call's input (a folder, an amount, a field value), or Claude must be told why so it can do something else | Block edits inside `db/migrations/applied/`; block refunds over £200 |
| PostToolUse hook | Something must happen after a call: trim, normalise or check the result. It can't prevent the call | Trim a 40-field tool result to 5 fields |
| Code check in your own tool | An app built on the API or Agent SDK where money or identity depends on call order | Reject `apply_credit` unless the ID came from `get_account` |
| CLAUDE.md | Guidance and conventions ("should", "prefer"), not guarantees | Coding standards |
| Skill with allowed-tools | A task-specific workflow; its limits apply only while the skill runs | A read-only review command |

**Tie-breakers**

- **Simple pattern vs logic:** if a command or path pattern can express the block, it's permissions. If the decision has to look inside the call (an amount, a computed condition) or explain itself to Claude, it's a hook.
- **Before vs after:** "must never happen" means before the call, so a deny rule or a PreToolUse hook. A PostToolUse hook runs after the damage is done.
- **Guaranteed vs guided:** anything that "must" hold is never a CLAUDE.md line, however strongly it's worded.
- **Who it covers:** the project file (committed) covers the team and new members. `~/.claude/` covers one person only. A skill covers only the people who run it.
- **Claude Code vs your own app:** permissions and hooks are Claude Code features. In an agent you build with the API or Agent SDK, enforce rules in your tool code.

---

## Chapter 8. Plan mode and direct execution

**The big idea:** One question picks the mode: **is the solution known and the change small?** If not, plan first in read-only mode, get approval, then execute. The two modes are steps in order, not alternatives.

```mermaid
flowchart TB
    Q{"Is the solution known<br/>and the change small?"}
    Q -- no --> P["Plan mode (discovery, design)<br/>read-only: explores, then proposes a plan<br/>use when: unfamiliar codebase · large number of files ·<br/>complex task or several valid approaches ·<br/>change needs sign-off before edits"]
    Q -- yes --> E["Direct execution (pilot, build)<br/>edits and runs commands straight away<br/>use when: solution is known · small number of files ·<br/>single change, e.g. a one-file fix with a clear stack trace"]
    P -- approved --> E
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Plan mode | Read-only: Claude reads and searches, then proposes a plan; no edits until you approve | Lifecycle control |
| Direct execution | The normal mode: Claude edits files and runs commands straight away | Agent loop |
| Explore subagent | Searches the codebase in its own context, so the main session receives only the summary | Context |

### How it works

- Plan mode can read, grep and explore, but cannot change files until you approve the plan.
- Heavy discovery in a large codebase belongs in the **Explore subagent**, so the main context stays clean.
- There is no mode called "execute mode"; it is the normal mode, often called direct execution.

---

## Chapter 9. Incremental investigation with built-in tools

**The big idea:** Don't read the whole codebase up front. **Search for entry points, read those, follow what they reference**, then change code with the smallest tool that works.

```mermaid
flowchart LR
    S["Grep / Glob<br/>find the entry points"] --> R["Read<br/>then follow the imports"]
    R --> E["Edit<br/>replace one exact, unique string"]
    E -- fails --> U["Match not unique?<br/>include surrounding lines"]
    U -- still fails --> W["Read + Write<br/>rewrite the whole file"]
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Grep | Searches file **contents** for a pattern (a function name, an error string) | Tools |
| Glob | Finds files by **name** pattern, e.g. `**/*.test.ts` | Tools |
| Read | Loads one file into context | Tools |
| Edit | Replaces one exact string; fails if the string isn't found or isn't unique | Tools |
| Write | Replaces a whole file with new content | Tools |

### How it works

- Following imports from the entry points is what makes the investigation incremental.
- **Edit comes first.** Write replaces the entire file, so a small slip in the rewrite can silently drop code that Edit would have left untouched.
- When Edit fails because the text matches in more than one place, first add surrounding lines to make the match unique. Read + Write is the fallback after that.

### Common traps

- **Grep vs Glob:** Grep searches inside files; Glob finds files by name. Questions often swap them.

---

## Chapter 10. Sessions: resume, fork, fresh start or state files

**The big idea:** Resume is the default. Anything that breaks the baseline needs another path. If more than one answer fits, pick the one nearest the top.

```mermaid
flowchart LR
    Q(["What happened to<br/>the last session?"])
    Q -- "It was interrupted<br/><i>e.g. crash, moved to another machine</i>" --> A1["State files + manifest"]
    Q -- "Its context is stale<br/><i>e.g. many files changed since</i>" --> A2["Fresh session + summary"]
    Q -- "Want to try two approaches<br/><i>e.g. two fixes from the same point</i>" --> A3["Fork the session"]
    Q -- "Nothing broke<br/><i>e.g. picking up after lunch</i>" --> A4["Resume the session"]
```

**Commands:** resume with `claude --resume`, and tell Claude exactly which files changed. Fork with `claude --resume --fork-session`.

| Outcome | Why it's right there | Common wrong answer |
| --- | --- | --- |
| State files + manifest | The session itself is gone; only what was saved to durable storage survives | Resume (there is no live session to resume) |
| Fresh session + structured summary | Stale facts and failed ideas would mislead Claude; the summary carries over only what is still true | Fork (a fork copies the stale context too) |
| Fork | Both branches start from the same good baseline, then diverge independently | Fresh start (throws away a valid baseline) |
| Resume + name what changed | Context is still valid; naming the changed files stops Claude relying on old reads | Fresh start (wastes good context) |

> **Key point:** forking does **not** cure staleness. If the baseline is stale, start fresh with a summary. Fork only from a baseline that is still valid.

> **Example:** a container running a long job is moved to another machine. The session's history went with the old machine, so `--resume` can't help. State files and a manifest in durable storage can.

### What a structured summary should contain

- The goal and the decisions made so far
- What is done, what is in progress, what is left
- Exact facts that must survive (IDs, amounts, dates, file paths)
- Approaches that failed, and why, so they are not retried

### Session ID vs manifest and state files

Both are "something saved to a file", but they save very different things.

- **A session ID is a pointer to a conversation.** It's just a label. The conversation it points to (every message, tool call and reply) is stored by Claude Code on the machine where the session ran, under `~/.claude/`. Saving the ID saves the label, not the conversation, so on a new machine it points at nothing.
- **A manifest and state files are your own record of progress.** You design them as structured data, and your code writes them after each unit of work to storage every machine can reach (S3, a database, a shared volume):

```json
// manifest.json
{ "run_id": "competitors-2026-11", "status": "in_progress",
  "agents": { "agent-1": "agent-1.json", "agent-2": "agent-2.json" } }

// agent-1.json
{ "reports": [
    { "id": "acme-2025",    "status": "done",    "result": { "revenue": "..." } },
    { "id": "globex-2025",  "status": "done",    "result": { "...": "..." } },
    { "id": "initech-2025", "status": "pending" } ] }
```

On restart, the code reads the manifest, skips every report marked `done` and carries on from `pending`.

| | Session ID + `--resume` | Manifest + state files |
| --- | --- | --- |
| What's saved | A label pointing to a conversation | Exactly which items are done, with their results |
| Where the real data lives | On the machine where the session ran | In shared durable storage |
| After moving to another machine | Nothing to resume | Read straight from storage |
| How progress is worked out | Claude would have to infer it from chat history, if the history even contained it | Code reads it directly: done or pending |
| What it covers | Only the coordinator's conversation | Every subagent's work, including results that never appeared in the coordinator's chat |

**Analogy:** the session ID is like writing down "my notes are in the blue notebook on desk 4". If you're moved to another office, the note is useless, because the notebook stayed on desk 4. A manifest is a shared checklist on the team drive with each finished item's results attached: anyone, at any desk, can open it and carry on.

**When each is right:** use `--resume` on the same machine when the session still exists and you want to continue the conversation (a developer picking up yesterday's Claude Code session). Use a manifest and state files for a long automated run that can be interrupted, moved or restarted, where you need to know which work is finished.

**Words to spot:** "interrupted", "evicted", "restarts on another machine", "without repeating finished work".

---

## Chapter 11. Claude Code in CI/CD

**The big idea:** `-p` is what makes Claude Code safe to run in a pipeline: it runs once, prints and exits. `--output-format json` plus `--json-schema` turn the answer into something the pipeline can parse.

```mermaid
flowchart TB
    P["-p / --print<br/>never waits for input; prints, then exits"] --> R
    J["--output-format json<br/>JSON envelope; review still free text"] --> R
    S["--json-schema '{...}'<br/>checks the output against your schema"] --> R
    T["--allowedTools<br/>pre-approves tools: nobody is there to click"] --> R
    R["Structured result the pipeline can parse<br/>schema-checked fields land in structured_output"]
    R --> RV
    subgraph RV["Code review practice in CI"]
        I["Independent reviewer<br/>a fresh session, not the one that wrote the code"]
        RR["Re-review<br/>pass in prior comments; report only new or unresolved issues"]
    end
```

```bash
claude -p "Review this PR" \
  --output-format json \
  --json-schema '{"type":"object", ...}' \
  --allowedTools "Read,Grep,Glob"
```

### Parallel work in a CI run

There is no CLI flag that switches parallel tool use on or off: Claude decides it, exactly as in an interactive session (Chapter 13). The API's `disable_parallel_tool_use` parameter (Chapter 19) is not exposed in Claude Code. In a pipeline you can get parallelism at three levels.

```mermaid
flowchart TB
    subgraph L1["1. Parallel tool calls (inside one run)"]
        A1["claude -p 'Review these 5 files'"] --> B1["Read · Read · Grep<br/>in one turn, run side by side"]
    end
    subgraph L2["2. Parallel subagents (inside one run)"]
        A2["claude -p 'Use one subagent per service'"] --> B2["Subagent: api"]
        A2 --> C2["Subagent: web"]
        A2 --> D2["Subagent: worker"]
    end
    subgraph L3["3. Parallel CI jobs (separate runs)"]
        A3["CI matrix"] --> B3["claude -p ... (service: api)"]
        A3 --> C3["claude -p ... (service: web)"]
        B3 --> M3["Merge step combines<br/>the JSON outputs"]
        C3 --> M3
    end
```

| Level | How you get it | Use when |
| --- | --- | --- |
| Parallel tool calls | Automatic. Ask for independent lookups in one prompt; read-only calls such as Read and Grep run side by side, while edits run one at a time | One job needs several independent reads |
| Parallel subagents | Ask in the prompt for one subagent per independent part, and make sure the subagent tool is in `--allowedTools` | One job splits into independent parts, each with a lot to read |
| Parallel CI jobs | Run several `claude -p` processes at once (e.g. a CI matrix), each a separate session; a final step merges their JSON | Parts are fully independent and you want separate logs, costs and retries |

The rule from Chapter 13 still applies at every level: run things in parallel only when they are independent. Separate CI jobs share no context, so each prompt must contain everything that job needs.

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| `-p` / `--print` | Non-interactive run: prints to stdout and exits, never waits for input | Agent loop |
| `--output-format json` | Returns a JSON envelope: the result text plus metadata such as session_id and cost; the review itself is still free text | Tools |
| `--json-schema` | Validates the final output against your schema; it arrives in the `structured_output` field | Tools |
| `--allowedTools` | Pre-approves the tools the job may use, since nobody is there to approve them | Lifecycle control |
| Independent reviewer | A separate session reviews code it did not write, so it isn't marking its own homework | Context |
| Re-review with prior findings | Gives the reviewer the earlier comments so it reports only new or unresolved issues, and no duplicate comments on fixed ones | Context |

### How it works

- The project CLAUDE.md gives CI runs the team's testing standards and review criteria.
- For a review job, allow read-only tools only.

### Common traps

- **"The CI job hangs."** `-p` is missing, so Claude is waiting for input.
- **`--output-format json` alone is not structured output.** It wraps the answer; the schema is what gives fields CI can rely on.

---

## Chapter 12. Configuration drill: which mechanism for each requirement?

**The big idea:** Part 2 gave you many places to put a rule. This chapter is practice. Cover the middle column and answer each row out loud before you look.

| Requirement | Mechanism | Why not the runner-up |
| --- | --- | --- |
| Team coding standards for every file, in every session, including CI | Project CLAUDE.md, committed | `~/.claude/CLAUDE.md` reaches only one person |
| My own preference for short answers | `~/.claude/CLAUDE.md` | The project file would impose it on the team |
| Conventions for every `*.tf` file across 30 folders, including new ones | `.claude/rules/` file with `paths: ["**/*.tf"]` | A CLAUDE.md in each folder means 30 copies, and new folders get missed |
| Conventions only for code under `services/billing/` | CLAUDE.md in `services/billing/` (or a rule scoped to that path) | The root CLAUDE.md loads them for everyone |
| A release checklist used once a month, on request | A skill (or slash command) in `.claude/skills/` | CLAUDE.md would load it in every session |
| That release skill must be read-only and show which argument it expects | Skill frontmatter: `allowed-tools` and `argument-hint` | A line in the skill's text isn't enforced |
| That skill's long output shouldn't fill the main conversation | Skill frontmatter: `context: fork` | Running it inline keeps all its output in context |
| Never read `.env` files, for anyone, even on request | Permissions deny `Read(./.env)` in project `.claude/settings.json` | CLAUDE.md is guidance only |
| Never edit `db/migrations/applied/`, and tell Claude to create a new migration instead | PreToolUse hook, exit 2 with the reason on stderr | A deny rule blocks it but doesn't explain what to do instead |
| Run the formatter after every file edit | PostToolUse hook | A CLAUDE.md reminder gets skipped |
| CLAUDE.md is 600 lines, all of it relevant in every session | Split it with `@path` imports | Imports organise; they don't make anything load less |
| An unattended CI job may only run `npm test` | `--allowedTools "Read,Bash(npm test:*)"` | `--dangerously-skip-permissions` allows everything |
| A personal MCP server I'm experimenting with | User-scope MCP config | `.mcp.json` in the repo shares it with the whole team |

**The four questions behind every row**

1. **Must it never happen?** Permissions or a hook.
2. **Does it apply always, to certain paths, or on request?** CLAUDE.md, a rule with `paths:`, or a skill.
3. **Who must it reach?** The project for the team; `~/.claude/` for one person.
4. **Is it about organising rather than loading?** `@path` imports.

---

# Part 3: Agents and orchestration

## Chapter 13. Parallel work and subagents

**The big idea:** Parallel always means **many calls issued in one turn**. At the tool level the results come back in one message. At the agent level each subagent works in its own context and reports back only to the coordinator.

```mermaid
flowchart TB
    subgraph TL["Parallel tool calls"]
        R1["Claude's response<br/>several tool_use blocks in ONE turn"] --> X["Your app runs them<br/>e.g. Read, Grep, Bash side by side"]
        X --> M["ONE user message back<br/>holding every tool_result"]
    end
    subgraph AL["Parallel subagents"]
        CO["Coordinator<br/>several Task calls in ONE turn"] --> SA["Subagent A<br/>own context only"]
        CO --> SB["Subagent B<br/>own context only"]
        SA --> MG["Coordinator merges<br/>each subagent returns only its result"]
        SB --> MG
    end
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Parallel tool calls | Several tool_use blocks in one response; all results returned in one message | Tools |
| Coordinator | Splits the task, writes each subagent's brief, waits for all results, merges them | Agent loop |
| Subagent | Runs one sub-task in a fresh, isolated context and returns a result | Context |
| Task tool | The tool the coordinator calls to start a subagent | Tools |

### How it works

- Put every tool_result in **one** user message. If you split them, Claude learns to stop calling tools in parallel.
- Subagents are independent: they cannot see each other and don't wait for each other's responses.
- A subagent **does not inherit the coordinator's context**. It knows only what the coordinator writes in its brief, so anything it needs must be passed in explicitly. It returns its result to the coordinator, never to another subagent.
- **Run things in parallel only when they are independent.** If step B needs step A's output, run them in sequence.

---

## Chapter 14. Tool call order

**The big idea:** Parallel is the default for independent calls. When one call needs another's output, run them in order. When a wrong call costs money or exposes identity, make the order impossible to skip.

```mermaid
flowchart TB
    Q1{"Are the calls independent?<br/>none needs another call's output"}
    Q1 -- yes --> A1["Run in parallel<br/>several tool_use blocks in one response"]
    Q1 -- no --> Q2{"Is money, identity or safety at stake?<br/>refunds, credits, address changes, deletes"}
    Q2 -- yes --> A2["Enforce the order in code<br/>reject with a structured error"]
    Q2 -- no --> A3["Run in order<br/>state the dependency in the tool description"]
```

| Outcome | Why it's right there | Common wrong answer |
| --- | --- | --- |
| Run in parallel | Several tool_use blocks in one response, all tool_results back in one user message | Separate turns; a merged tool; turning parallel calls off |
| Enforce the order in code | A precondition check rejects a call whose input didn't come from the earlier call, with a structured error saying what to call first | `disable_parallel_tool_use` (loses speed and still allows a guessed ID); a prompt line; retrying after a failure |
| Run in order, say so in the description | Low-risk dependent calls: the description tells Claude the order | Guessing the missing value |

> **Example:** turning parallel calls off does not stop `apply_credit` running with a guessed account ID, and it throws away the speed you wanted to keep. Describe the dependency in the tool description, and check it in code.

### What the code check does

Turning parallel calls off looks like a fix, because the bad case showed up when both calls were in one response. But sequential isn't the same as in the right order: Claude can still call `apply_credit` on its own with a guessed ID. And the team wanted to keep parallel speed for everything else.

```mermaid
flowchart LR
    C["Claude calls apply_credit<br/>with an account_id"] --> Q{"Did the ID come<br/>from get_account?"}
    Q -- yes --> OK["Credit applied<br/>only with a verified ID"]
    Q -- "no: guessed or made up" --> E["Structured error<br/>'call get_account first'"]
    E --> L["get_account(email)<br/>returns the real ID"]
    L -- "retry with the real ID" --> C
```

| Layer | What it does |
| --- | --- |
| Tool description | Tells Claude the dependency, so it usually gets the order right first time, and parallel calls stay on everywhere else |
| Code check | Guarantees it: any `account_id` that didn't come from a real `get_account` result is rejected, so a guessed ID can never credit anyone |
| Structured error | Tells Claude exactly what to do instead, so it recovers on its own |

| Wrong option | Why it fails |
| --- | --- |
| `disable_parallel_tool_use` | Doesn't check the ID is real, and removes parallel speed everywhere |
| Retry after a failure | Only helps when the guess fails; the dangerous case is a guess that succeeds |
| Prompt instruction | Makes the order more likely, doesn't guarantee it, with money at stake |

**How to check an option:** ask whether it *guarantees* the order or only makes it more likely, and whether it keeps every requirement (here, parallel speed).

---

## Chapter 15. Multi-issue requests: split, share, parallel, one reply

**The big idea:** When one customer message contains several issues, **split it, share the common data, run the independent parts in parallel, and send one reply**. Each step fixes a problem that shows up in the logs when an agent handles several issues as one blob.

```mermaid
flowchart LR
    M["One message,<br/>three issues"] --> S["Split into<br/>separate issues"]
    S --> F["Fetch shared data once<br/>e.g. the customer record"]
    F --> P1["Issue 1"]
    F --> P2["Issue 2"]
    F --> P3["Issue 3"]
    P1 --> R["One reply<br/>covering every issue"]
    P2 --> R
    P3 --> R
```

| Problem in the logs | Fix |
| --- | --- |
| One issue gets forgotten | Split the message into separate issues first, so each one is tracked |
| The same customer record is fetched again for each issue | Fetch the shared data once and give it to every issue |
| Too many tool calls, slow | Investigate the independent issues in parallel |
| The customer gets a partial or fragmented answer | Send one reply that covers every issue |

### Common traps

- **Separate tickets that run as new conversations** look right, but each conversation fetches the customer again, and the customer gets three replies to one message. Check what an option does *after* its first good step, and pick the one that fixes every problem the logs name.
- **Only run issues one after another when one needs another's result.**

---

## Chapter 16. Escalation: when the agent hands over to a human

**The big idea:** The agent never makes a policy decision it hasn't been given, and an explicit request for a human comes before everything else.

```mermaid
flowchart LR
    Q(["What is the<br/>situation?"])
    Q -- "Customer asks for a human<br/><i>e.g. 'can I talk to a person?'</i>" --> A1["Escalate straight away<br/>structured handoff, no offer first"]
    Q -- "Policy forbids it<br/><i>e.g. a written rule says no</i>" --> A2["Decline politely<br/>explain the rule"]
    Q -- "Policy says nothing<br/><i>e.g. similar to a rule, not covered</i>" --> A3["Escalate with a handoff<br/>the human makes the call"]
    Q -- "Customer is frustrated<br/><i>but hasn't asked for a human</i>" --> A4["Acknowledge, then resolve<br/>escalate if they insist"]
    Q -- "Covered and allowed<br/><i>e.g. within the refund policy</i>" --> A5["Resolve it"]
```

If more than one answer fits, pick the one nearest the top: an explicit request for a human wins over everything, including what the policy allows.

### What the policy says decides

| The policy… | The agent should… |
| --- | --- |
| Covers it and allows it | Do it |
| Explicitly forbids it | Decline politely |
| Says nothing about it | Escalate with a structured handoff |

> **Example:** a delivery arrived on the promised date but outside the booked time slot, and the policy only covers *late* deliveries. Declining treats the silence as a "no"; issuing the voucher applies the rule by analogy. Both invent policy. Escalate with a structured handoff.

### When the customer asks for a human

| The customer… | The agent should… |
| --- | --- |
| Explicitly asks for a human | Escalate straight away, with a structured handoff |
| Is frustrated but hasn't asked for a human | Acknowledge it, try to resolve it, and escalate if they insist |
| Is calm, and the request is within policy | Resolve it |

### Common traps

- **Words to spot:** "I'd like to speak to a human", "can I talk to a person", "get me a manager". Once those appear, any option that offers, asks or tries something first is wrong, however helpful it sounds.
- **Resolving it directly is wrong too:** being faster doesn't override what the customer explicitly asked for. The handoff can still include the fix the agent found, so the human can resolve it in one step.

---

## Chapter 17. Every session ends resolved or escalated

**The big idea:** The orchestration layer, not the model, guarantees how a session ends. Whatever stops the loop, the code runs one **completion check**. Only a session that passes it returns a result; every other ending becomes a human escalation with a structured handoff. Put the check on every exit path (like a `finally` block), so no path can skip it.

```mermaid
flowchart LR
    Q(["How did the<br/>loop stop?"])
    Q -- "end_turn, check passes<br/><i>resolution recorded</i>" --> A1["Return the result<br/>the only path that skips a human"]
    Q -- "Cut off<br/><i>max_turns, max_tokens, timeout</i>" --> A2["Escalate with a handoff<br/>include the progress so far"]
    Q -- "A tool or the API failed<br/><i>after retrying retryable errors</i>" --> A3["Escalate with a handoff<br/>error category and what was tried"]
    Q -- "Ended but unresolved<br/><i>'I'm unable to help'</i>" --> A4["Escalate<br/>never just return the last message"]
```

| How the loop stopped | Risk if nothing checks | Safeguard |
| --- | --- | --- |
| `end_turn`, task resolved and recorded | None | Return the result |
| `end_turn`, but nothing resolved ("I'm unable to help", or a question left unanswered) | The customer is left without a resolution, and nobody knows | Completion check fails, so escalate |
| `max_turns` or an iteration cap reached | Work half done, possibly a stuck loop | Escalate with the progress so far |
| `stop_reason: max_tokens` | A truncated answer | Continue the response or escalate; never return it cut off |
| Tool error, API error or timeout | A silent failure | Retry retryable errors, then escalate with the error category and what was tried |

### Common traps

- **A prompt line** such as "always escalate if you can't resolve": it relies on the model, and doesn't cover a crash or a cut-off.
- **Raising `max_turns`:** delays the problem.
- **Logging failures for later review:** the customer is still left hanging.
- **Returning the last assistant message, whatever it says.**

> **Words to spot:** "regardless of how the agentic loop terminates" points to code that wraps the loop, not to the prompt.

---

# Part 4: Tools, MCP and the API

## Chapter 18. Writing tool descriptions that route correctly

**The big idea:** Claude chooses a tool mostly from its **name and description**. When it picks the wrong one, fix the descriptions first: it's the cheapest change and goes to the root cause. Few-shot examples come after, for the cases that are still ambiguous.

```mermaid
flowchart LR
    Q(["Why does Claude<br/>pick the wrong tool?"])
    Q -- "Descriptions vague or near-identical<br/><i>e.g. copied from a template</i>" --> A1["Rewrite the descriptions<br/>purpose, when not, inputs, example"]
    Q -- "Wrong only on ambiguous requests<br/><i>clear ones already route correctly</i>" --> A2["Add few-shot examples<br/>at the boundary, with a reason"]
    Q -- "Two tools really do the same job<br/><i>overlapping data or purpose</i>" --> A3["Rename, split or merge<br/>one distinct job per tool"]
    Q -- "None of these<br/><i>descriptions are already clear</i>" --> A4["Check the system prompt<br/>a line that pulls every request to one tool"]
```

If more than one answer fits, pick the one nearest the top.

### What a good description includes

| A good description includes | Example for `search_returns` |
| --- | --- |
| What it does, in plain words | Finds the status of a return or refund the customer has already started |
| When to use it, with typical requests | "Where is my return?", refund status, return labels |
| When not to use it, and which tool instead | Not for the original order's delivery: use `search_orders` |
| Input format | `order_id` such as ORD-48213, or `return_id` such as RET-1180 |
| What it returns | Return status, refund amount, key dates |

### Common traps

- Adding few-shot examples while the descriptions are still near-identical.
- A separate routing classifier model.
- Merging the tools into one broad tool.
- A system prompt line asking Claude to "choose carefully".

> **Rule:** if the descriptions are the weak part, expand them (use-case examples, input formats, and explicit guidance on how similar tools differ) before reaching for any heavier mechanism.

---

## Chapter 19. `tool_choice`

**The big idea:** Each setting answers one question: **must Claude call a tool, and who picks which one?** `auto` = maybe, Claude picks; `any` = yes, Claude picks; forced = yes, you pick.

In short:

- **`auto`**: Claude decides whether to call a tool or answer in text.
- **`any`**: Claude must call a tool, and picks whichever one is relevant.
- **`tool` (forced)**: Claude must call the one specific tool you name.
- **`none`**: Claude can't call any tool.

> **Memory hook:** **auto** = *auto-decide*: a tool or text. **any** = *any available, relevant tool*, but a tool it must be.

```mermaid
flowchart TB
    TC["tool_choice"]
    TC --> AU["auto (default)<br/>Claude decides: a tool call or a text answer<br/>use: normal agent turns"]
    TC --> AN["any<br/>must call a tool; Claude picks which one<br/>use: guaranteed structured output, document type unknown"]
    TC --> FO["tool (forced by name)<br/>must call THIS tool<br/>use: one step must run first, e.g. extract before enrich"]
    TC --> NO["none<br/>no tool calls at all"]
```

```json
{"tool_choice": {"type": "auto"}}
{"tool_choice": {"type": "any"}}
{"tool_choice": {"type": "tool", "name": "extract_metadata"}}
{"tool_choice": {"type": "none"}}
```

### How it works

- `any` guarantees a tool call instead of a text answer, but Claude still picks *which* tool. That is the difference from forcing one by name.
- Forcing a tool guarantees **one specific tool on this turn**. Use it to make a step run first (e.g. `extract_metadata` before enrichment), then switch back to `auto` for the later turns.

### Turning parallel tool calls off

Parallel tool use is on by default. When you call the API directly, you can turn it off with `disable_parallel_tool_use: true`. It goes **inside** the `tool_choice` object, not at the top level of the request.

```json
{"tool_choice": {"type": "auto", "disable_parallel_tool_use": true}}
{"tool_choice": {"type": "any",  "disable_parallel_tool_use": true}}
```

| `tool_choice` type | Effect of `disable_parallel_tool_use: true` |
| --- | --- |
| `auto` | At most one tool per response (Claude can still answer in text) |
| `any` or a named tool | Exactly one tool per response |

Claude Code has no CLI flag or setting for this parameter (see Chapter 11).

> **Use it rarely.** Turning parallel calls off costs speed and does not enforce order: a dependent call can still run with a guessed value. To make one call wait for another, describe the dependency and check it in code (Chapter 14).

### Common traps

- **"Several extraction schemas are offered as tools and the document type is unknown."** Use `any`: it guarantees structured output while letting Claude choose the right schema.
- **"Forced ensures execution order."** Only for the turn where it is set. Later steps need their own control.

---

## Chapter 20. Tool errors

**The big idea:** A tool should never return a generic *"operation failed"*: Claude then can't choose between retrying, fixing the input or escalating. Return **`isError: true` plus a category and `isRetryable`**, and keep a valid empty result separate from a failure.

```mermaid
flowchart TB
    T["Tool call result"]
    T --> E["Valid empty result<br/>isError: false; not a failure"]
    T --> F["Access failure: isError: true<br/>plus errorCategory, isRetryable and a clear message"]
    F --> TR["Transient<br/>timeout, service down<br/>isRetryable: true<br/>retry with backoff"]
    F --> VA["Validation<br/>bad or missing input<br/>isRetryable: false<br/>fix the input first"]
    F --> BU["Business<br/>policy violation<br/>isRetryable: false<br/>explain or escalate"]
    F --> PE["Permission<br/>access denied<br/>isRetryable: false<br/>escalate, don't retry"]
```

```json
{
  "isError": true,
  "content": [{
    "type": "text",
    "text": "{\"errorCategory\": \"transient\", \"isRetryable\": true, \"message\": \"Orders service timed out after 10s\"}"
  }]
}
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| `isError: true` | Marks the tool result as a failure (MCP) | Tools |
| errorCategory | transient, validation, business or permission | Tools |
| isRetryable | Tells Claude whether retrying the same call can work | Tools |
| Valid empty result | A successful call that found nothing; `isError: false` | Tools |

### How it works

- **Transient** is the only category that is retryable. Validation fails again until the input is fixed; business and permission errors need explanation or escalation.
- **Recover locally.** A subagent retries transient errors itself and passes up only what it can't fix, together with what it tried and any partial results.

### Common traps

- **"No customer found."** That is `isError: false` with an empty result. Claude must not retry it or report it as a failure.

---

## Chapter 21. Schema design for extraction

**The big idea:** Every rule here exists for one reason: **give Claude an honest way to say "not there" or "doesn't fit"**, so it never has to invent a value to satisfy the schema. A forced tool call must fill every required, non-nullable field, so a value the document doesn't have gets invented.

```mermaid
flowchart TB
    Q1{"Must a missing value stop the record?<br/>e.g. no invoice number = not a valid invoice"}
    Q1 -- yes --> A1["Nullable + reject null in code<br/>Claude reports absence honestly; code fails loudly"]
    Q1 -- no --> Q2{"Can the value be missing from the source?<br/>e.g. VAT number, PO number, renewal date"}
    Q2 -- yes --> A2["Nullable<br/>described as 'null if not stated'"]
    Q2 -- no --> Q3{"Can it be vague or outside the list?<br/>enum fields: terms, categories, statuses"}
    Q3 -- yes --> A3["Enum + 'other' + detail field,<br/>and 'unclear' for ambiguous evidence"]
    Q3 -- no --> A4["Required, non-nullable field<br/>only for values every valid document has"]
```

| Rule | What breaks without it | Schema shape |
| --- | --- | --- |
| Required only if always present | Claude fabricates a value to fill a field the source doesn't have | `"required": ["invoice_number"]` |
| Nullable field | No legal way to say "not in the document", so Claude guesses | `"type": ["string", "null"]` |
| Enum + "other" + detail | Data outside your categories is forced into the wrong one, or lost | `"enum": [..., "other"]` + `category_detail` |
| "unclear" value | Ambiguous evidence gets a confident but wrong category | `"enum": [..., "other", "unclear"]` |

```json
{
  "type": "object",
  "properties": {
    "invoice_number": { "type": ["string", "null"], "description": "null if not printed; code rejects null" },
    "total":          { "type": ["number", "null"], "description": "null if not printed; code rejects null" },
    "vat_number":     { "type": ["string", "null"], "description": "null if not printed" },
    "category":       { "enum": ["hardware", "software", "services", "other", "unclear"] },
    "category_detail":{ "type": ["string", "null"], "description": "fill when category is other" }
  },
  "required": ["invoice_number", "total", "vat_number", "category", "category_detail"]
}
```

### How it works

- **Nullability is what matters.** A field may be listed in `required` (so the key is always present) as long as it is nullable: `null` then clearly means "looked, not found".
- **"other" vs "unclear":** *other* = the evidence is clear but fits no listed category. *unclear* = the evidence itself is ambiguous or conflicting.
- **A schema guarantees structure, not correctness.** Checks like "line items add up to the total" belong in your code, followed by a retry that sends the error back to Claude.

### Common traps

- **"Required" doesn't make extraction fail loudly.** It makes Claude invent a value. Make the field nullable and reject null in code.
- **"N/A" in a required string field** is still a fake value, just in another form.
- **Making everything nullable** hides real errors; keep required, non-nullable fields for values every valid document has.

---

## Chapter 22. Schema, Pydantic or retry?

**The big idea:** Three tools fix three different kinds of failure. **A forced schema fixes the shape**, **Pydantic catches wrong values**, and **a retry helps only when the answer is in the source**. Match the symptom to the fix.

```mermaid
flowchart LR
    Q(["What went wrong?"])
    Q -- "Malformed JSON or missing fields" --> A1["Forced schema<br/>tool_use + JSON schema"]
    Q -- "Text reply or wrong tool order" --> A2["Set tool_choice<br/>any, or a forced tool"]
    Q -- "Timeout, 503 or rate limit" --> A3["Retry with backoff<br/>exponential, inside the tool"]
    Q -- "Policy or permission block" --> A4["Explain or escalate<br/>never retry"]
    Q -- "Wrong value, answer is in the source" --> A5["Pydantic + retry<br/>with specific feedback"]
    Q -- "Answer is not in the source" --> A6["Nullable field or human review<br/>never retry"]
```

### Symptom, fix and whether to retry

| Group | Symptom | Fix | Retry? |
| --- | --- | --- | --- |
| 1. Output structure | Invalid JSON, prose around it | `tool_use` + JSON schema | No: design fix |
| | Missing field, wrong type, bad enum value | `tool_use` + JSON schema | No: design fix |
| 2. Tool selection and order | Plain text instead of a tool call | `tool_choice: any` or a forced tool | No: design fix |
| | Several document types and schemas | `tool_choice: any` | No: design fix |
| | One tool must always run first | Force that tool by name | No: design fix |
| 3. Semantic correctness | Totals don't add up, dates out of order, value in the wrong field | Pydantic validator | Yes, with the validation error as feedback |
| | Wrong format ("5 March" instead of ISO 8601) | Pydantic validator | Yes, with the validation error as feedback |
| 4. Missing information | Data not in the document | Nullable field, "unclear", or human review | Never |
| | Data in an external document | Supply that document, or route to a human | Never |
| | Invented values in required fields | Make those fields nullable | Never |
| 5. Runtime and tool errors | Timeout, 503, rate limit | Retry inside the tool or subagent | Yes, with backoff |
| | Malformed tool parameter | Correct the request | Not as-is |
| | Policy or business-rule violation | Explain to the user, or escalate | Never |
| | Permission denied | Escalate | Never |

### How it works

- **A retry with feedback** sends Claude the original document, its previous output and the exact validation error. Without the error, it tends to repeat the same mistake.
- **Never retry when the information isn't there.** Asking again only pushes Claude to invent a value.
- **Extraction retries and infrastructure retries are different.** Extraction retries add feedback; infrastructure retries (timeouts, 503s) repeat the same call with exponential backoff.

---

## Chapter 23. Many MCP servers: how tools are registered and chosen

**The big idea:** Claude Code connects to each MCP server separately and gives every tool its server's name as a prefix. **Claude, not a router, picks the tool** from its name and description. When there are many tools, their full definitions are only loaded when Claude searches for them.

```mermaid
sequenceDiagram
    participant G as github server
    participant J as jira server
    participant CC as Claude Code (MCP client)
    participant C as Claude
    CC->>G: tools/list
    G-->>CC: search, create_issue, ...
    CC->>J: tools/list
    J-->>CC: search, create_ticket, ...
    Note over CC: 1. Prefix names: mcp__github__search, mcp__jira__search
    Note over CC,C: 2. Tool search: Claude sees only the names at first
    C->>CC: search for "jira ticket"
    CC-->>C: full definition of mcp__jira__create_ticket
    Note over C: 3. Picks the tool from its name, description and server instructions
    C->>CC: call mcp__jira__create_ticket
    CC->>J: 4. tools/call create_ticket (routed by the prefix)
    J-->>CC: result
    CC-->>C: tool_result
    J-->>CC: notifications/tools/list_changed (tools changed)
    CC->>J: tools/list again
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| MCP client (Claude Code) | Keeps one connection to each configured server | Tools |
| `tools/list` | Asks a server for its tools: name, description, input schema | Tools |
| `mcp__<server>__<tool>` | The prefixed name Claude sees, so two servers' `search` tools don't clash | Tools |
| Tool search | Holds back full tool definitions and loads the ones Claude finds by searching | Context |
| `ENABLE_TOOL_SEARCH` | Environment variable that controls whether and when definitions are held back | Context |
| `alwaysLoad` | A server or tool setting that keeps its definition loaded on every turn | Context |
| Server instructions | A server-level description that helps Claude know when to search for that server's tools | Tools |
| `tools/call` | Runs the chosen tool on the server named in its prefix | Tools |
| `list_changed` | A server's notice that its tools changed; Claude Code lists them again | Tools |

### How it works

1. **Register:** you list the servers in `.mcp.json` (shared with the team through the repo) or in your user or local config (only you). When a session starts, Claude Code connects to each one and calls `tools/list`.
2. **Prefix:** every tool is renamed `mcp__<server>__<tool>`, so names never clash across servers.
3. **Defer:** each tool definition costs tokens (often a few hundred), so with many servers Claude Code holds the full definitions back behind tool search. Claude sees the names, searches by keyword, and only the matching definitions are loaded.
4. **Choose:** there is no router. Claude reads the names and descriptions it can see and picks one, the same as for built-in tools.
5. **Route:** Claude Code reads the server from the prefix and sends `tools/call` to that server. The answer comes back to Claude as a `tool_result`.

**Permissions use the same names:** `mcp__github__create_issue` covers one tool, and `mcp__github` covers the whole server.

### Common traps

- **Similar tools on two servers**, such as two `search` tools, get mixed up when their descriptions overlap. Fix the descriptions first (Chapter 18).
- **Too many servers fill the context** with tool definitions. Rely on tool search, and keep only the tools you use on every turn always loaded.
- **Changing the system prompt to force a server** treats the symptom. The cause is usually the descriptions or a missing server instruction.

> **Key point:** when an agent has tools from several MCP servers and picks the wrong one, the answer is to make the descriptions clearer, not to add a routing model or merge the servers.

---

## Chapter 24. MCP resources

**The big idea:** Resources are the MCP primitive for **read-only context** (files, database schemas, app data), each named by a URI. They are **application-driven**: the host app decides what to show or attach, unlike tools, which the model chooses to call.

```mermaid
sequenceDiagram
    participant C as Client (host app)
    participant S as MCP server
    S-->>C: declares capability: resources (subscribe, listChanged optional)
    C->>S: resources/list
    S-->>C: each resource: uri, name, mimeType
    C->>S: resources/templates/list
    S-->>C: parameterised URIs, e.g. db://{table}/schema
    C->>S: resources/read (uri)
    S-->>C: contents: text or binary blob
    C->>S: resources/subscribe (uri)
    S-->>C: notifications/resources/updated (that resource changed)
    S-->>C: notifications/resources/list_changed (resources added or removed)
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Resource | Read-only data the server exposes, identified by a URI (e.g. `file:///docs/api.md`) | Context |
| `resources` capability | What the server must declare before clients can use resources | Tools |
| resources/list · resources/read | Discover what exists, then fetch one by its URI | Context |
| Resource template | A parameterised URI (e.g. `db://{table}/schema`), listed via resources/templates/list | Context |
| subscribe · listChanged | Optional: notify when one resource's content changes, or when resources are added or removed | Context |

### Who controls each MCP primitive

| Primitive | Controlled by | Example |
| --- | --- | --- |
| Tools | The **model** decides when to call them | `search_orders` |
| Resources | The **application** decides what to attach | A schema the user picks from a searchable list |
| Prompts | The **user** chooses them | A `/summarise-ticket` prompt template |

### How it works

- A typical UI lets the user search and filter the available resources and attach the ones they need.
- **Expose a catalogue as resources** (available documents, schemas) so the agent sees what exists up front instead of making exploratory tool calls.

---

## Chapter 25. Message Batches API

**The big idea:** A batch is many **independent** requests submitted together and processed asynchronously, at **half the price**. Each item in a batch is one request and one response. Two tests must both pass before you batch: **nothing is waiting on the result**, and **the work fits in a single turn**.

```mermaid
flowchart LR
    Q(["What does the<br/>work need?"])
    Q -- "Someone or something is waiting<br/><i>a user, a pre-merge check, the next step</i>" --> A1["Standard Messages API<br/>low latency, can stream"]
    Q -- "A tool loop or several turns<br/><i>call a tool, read, decide the next step</i>" --> A2["Keep the loop on the standard API<br/>batch only the single-turn steps"]
    Q -- "Must finish within 24 hours<br/><i>a batch can take up to 24 hours</i>" --> A3["Standard Messages API<br/>batches have no speed guarantee"]
    Q -- "None of these<br/><i>overnight reports, backfills</i>" --> A4["Message Batches API<br/>50% cheaper; match results by custom_id"]
```

If more than one answer fits, pick the one nearest the top.

| The Batch API can | The Batch API can't |
| --- | --- |
| Process many independent requests at 50% of the standard price | Continue a conversation inside a request: nothing can feed a `tool_result` back, so there's no tool loop or agent loop in a batch item |
| Use the same request features as the Messages API: system prompt, tools and `tool_choice` (including a forced tool call for structured extraction), images and documents | Promise a quick answer: results can take up to 24 hours, so it's unsuitable when someone is waiting |
| Match each result to its request with `custom_id` (results can come back in any order) | Stream a response |
| Run overnight or weekend jobs, backfills and bulk extraction where every item stands alone | Turn `custom_id` into multi-turn: it only labels results, it doesn't link turns of a conversation |

Continuing a tool loop would mean submitting a new batch for every turn, each taking up to 24 hours, which is impractical. That's why a tool loop is a "no" for batches.

### The blocking test

Ask whether anything waits on the result. If a person, a pre-merge check, a deploy gate or the next step of a pipeline is blocked until the answer arrives, use the synchronous Messages API, even for a large volume. Batches suit work where nothing is blocked: overnight reports, backfills, weekly re-scoring.

### Common traps

- **The 24-hour window fitting the deadline only passes one test.** Research subagents that search, read and decide what to search next are a tool loop, so they stay on the standard API. Only the single-request formatting step goes to batches.
- **Mixed workflows are usually split:** the blocking or looping part on the standard API, the rest in a batch.

---

# Part 5: Prompts, context and reliability

## Chapter 26. Iterative refinement and explicit criteria

**The big idea:** Each refinement technique fixes a specific failure, so the question is always **which situation are you in?**

| Technique | Use when | What it fixes |
| --- | --- | --- |
| Concrete examples (input → output) | Prose descriptions get interpreted differently each time | Inconsistent output format or judgement |
| Test-driven iteration | You can state "done" as tests | Vague progress; share the failing tests and iterate |
| Interview pattern | Unfamiliar domain, non-obvious implications, several viable approaches | Claude builds on assumptions it never surfaced |
| All issues in one message | The issues are **interdependent**: fixing one changes another | Fixes that undo each other across turns |
| Issues one at a time | The issues are **independent** | Overloaded turns; each fix verified on its own |
| Explicit criteria | Instructions like "be conservative" or "only high-confidence" | Vague rules applied inconsistently |
| Few-shot examples | Ambiguous cases the criteria still don't settle | Borderline calls going either way |
| Temporarily disable a category | One category produces many false positives | Lost trust in every finding while you fix that category's prompt |

### Choosing a refinement technique

Each technique replaces vague feedback ("still not right") with something Claude can't misread.

```mermaid
flowchart LR
    Q(["What is still<br/>going wrong?"])
    Q -- "Key requirements are open<br/><i>decisions only the person can make</i>" --> A1["Interview first<br/>targeted questions before any code"]
    Q -- "Success can be checked<br/><i>tests, a benchmark, a validator</i>" --> A2["Tests or a benchmark first<br/>feed back failing output each round"]
    Q -- "Prose is read differently<br/><i>formats, field mappings</i>" --> A3["Input and output examples<br/>2 or 3 pairs covering each failure"]
    Q -- "Fixes affect each other<br/><i>changing one breaks another</i>" --> A4["Send them in one message<br/>with the right order of steps"]
    Q -- "Separate, unrelated issues" --> A5["Fix one issue at a time<br/>check each before the next"]
```

If more than one answer fits, pick the one nearest the top.

> **Example:** written rules for an XML-to-JSON conversion were misread twice: wrong nesting, phone numbers not in E.164, and an empty middle name output as `""` instead of being left out. The fix is two or three concrete input and output pairs covering each failing case. A JSON schema is the trap here: it checks the *shape* of the output, not whether the conversion was right, and `""` is still a valid string.

### Explicit criteria or few-shot examples?

```mermaid
flowchart LR
    I["Instruction or rule"] --> Q1{"Is it clear?"}
    Q1 -- no --> C["Rewrite as explicit criteria<br/>what to report, what to skip"]
    C --> Q1
    Q1 -- yes --> Q2{"Borderline cases<br/>still go both ways?"}
    Q2 -- yes --> F["Add 2–4 few-shot examples<br/>of exactly those cases"]
    Q2 -- no --> D["Done<br/>more examples only add tokens"]
```

Criteria come first; examples fix what the criteria can't settle.

### How it works

- **Interdependent issues together, independent issues one by one.** If the issues are tangled, hand them over together.
- **Why disable a noisy category:** false positives in one category make reviewers distrust *all* findings, including the accurate ones. Turn it off while you improve its prompt, then turn it back on.

---

## Chapter 27. Few-shot examples: aim them where Claude goes wrong

**The big idea:** Few-shot examples work best at the **ambiguous boundary**, between two choices Claude keeps confusing, with **a short reason for each choice**. The reason teaches the rule behind it, so Claude can apply it to cases it hasn't seen.

| Ask | Good examples | Weak examples |
| --- | --- | --- |
| Where are they aimed? | At the cases that are going wrong (the ambiguous boundary) | At cases that already work |
| Do they explain? | Each one gives a short reason for the choice | They only show the answer |
| How many? | A few targeted ones (2 to 6) | Many generic ones, or one long walkthrough |

```text
Request: "My order arrived but one item is broken."
Tool: create_return
Reason: the customer wants to send an item back. Use search_orders only
        when they ask where an order is.
```

### Examples or explicit criteria?

- **A clear standard already exists** (good tool descriptions, a written policy) and only the borderline cases fail → add examples at the boundary.
- **The standard itself is vague** ("accurate", "high risk", "complex") → write explicit criteria first (Chapter 26).

### Common traps

- **Read what the question says already works.** If clear requests succeed 97% of the time and only vague ones fail, examples grouped neatly by tool mostly repeat the clear cases. Choose the set that targets the failing cases and explains each choice.

---

## Chapter 28. Managing context to keep critical facts

**The big idea:** Context loses facts in three ways, and each has a **structural** fix. Telling Claude to "be careful" or "read everything" fixes none of them.

```mermaid
flowchart LR
    P1["Progressive summarisation<br/>exact numbers and dates blur into vague text"] --> F1["Persistent facts block<br/>amounts, dates, IDs kept verbatim every turn,<br/>outside the summary"]
    P2["Lost in the middle<br/>long inputs: start and end recalled best"] --> F2["Key findings at the start<br/>plus clear section headers"]
    P3["Verbose tool results<br/>40 fields fill the context budget unnoticed"] --> F3["Trim to the relevant fields<br/>e.g. 40 fields to 2, in a PostToolUse hook<br/>or in the tool itself"]
```

### Core nouns

| Core noun | What it does | Concept |
| --- | --- | --- |
| Persistent facts block | A fixed section of exact values (amounts, dates, order IDs) carried unchanged into every turn, outside the summary | Context |
| Lost-in-the-middle effect | Models recall the start and end of long input best, the middle worst | Context |
| Trimming tool results | Keep only the fields the task needs before the result enters context | Context |
| PostToolUse hook | Runs your code after a tool returns, so it can trim the result deterministically | Lifecycle control |

### Common traps

- **A "read everything carefully" reminder doesn't help** with lost-in-the-middle. Move the key findings to the start and add headers.
- **Can't change the tool** (e.g. a third-party MCP server)? Trim its results in a PostToolUse hook.

### Rule for long inputs

Put the **document first and the instructions last**. Keep key information near the start or end, with a summary at the top and clear section headers. If the middle is still being missed, **split the middle into its own requests** and merge the results in code. Prompt instructions like "read carefully" don't fix it.

> **Example:** 25 fields extracted from 300-page claim files were accurate at the front and back but missed in pages 90 to 180, even though the files fit in the context window. Repeating the instructions at the top only adds weight to the start, and raising `max_tokens` changes the length of the *output*, not how the input is read. The fix: document first, instructions last, plus extra requests on the middle pages, merged in code.

---

## Chapter 29. Measuring extraction quality

**The big idea:** A single accuracy number can hide a category that is failing badly, so **break the metric down, and sample the outputs you'd otherwise never look at**.

```mermaid
flowchart LR
    AG["Aggregate metric<br/>e.g. 95% overall"] -- "can mask" --> PP["Poor performance<br/>in one category or field"]
    CL["Category-level metrics"] -- reveal --> PP
    FL["Field-level metrics"] -- reveal --> PP
    SR["Stratified random sampling<br/>every category and confidence band,<br/>including high-confidence items"] -- detects --> NE["New error patterns"]
```

| Core noun | What it does | Concept |
| --- | --- | --- |
| Aggregate metric | One overall score, e.g. 95% accuracy | Evaluation |
| Category-level / field-level metric | Accuracy per document type or per field, e.g. invoices 99% but receipts 70% | Evaluation |
| Stratified random sampling | Random samples drawn from every category and confidence band, including high-confidence ones | Evaluation |
| Confidence calibration | Checking that "90% confident" really is right about 90% of the time, against a labelled set | Evaluation |

### How it works

- Sample **high-confidence, auto-approved items** too. Nobody reviews them otherwise, so new errors there go unseen.
- Before confidence scores route work (auto-approve vs human review), check them against a labelled validation set (Chapter 30).

---

## Chapter 30. Confidence calibration and human oversight

**The big idea:** Confidence scores may only route work once they are **calibrated**: checked against a labelled set, so that "high confidence" really means high accuracy.

```mermaid
flowchart TB
    FC["Field-level confidence"] --> CAL
    DC["Document-type confidence"] --> CAL
    CAL["Calibrate thresholds on a labelled validation set<br/>separate threshold per field or document type"] --> Q{"High confidence and<br/>stable accuracy?"}
    Q -- no --> HR["Human review<br/>low score, ambiguous, conflicting sources"]
    Q -- yes --> AP["Automated processing<br/>no person checks each item"]
    AP -. "ongoing stratified sample" .-> HR
```

### How it works

- **Thresholds are per field or document type.** A threshold that is safe for invoices may not be safe for receipts.
- **Keep the feedback loop.** A stratified sample of auto-processed items keeps going to people; without it, a drop in accuracy on the automated path is never noticed.
- **Humans get more than low scores:** ambiguous cases and sources that contradict each other also go to review.

---

# Appendix A. Decision cheat sheet

| If the question is… | The answer is… | Chapter |
| --- | --- | --- |
| A teammate doesn't get an instruction | It's in `~/.claude/CLAUDE.md`; move it to the project CLAUDE.md | 3 |
| A convention covers every test file across many folders | Rule with `paths:` glob | 4 |
| A convention covers one package | Subfolder CLAUDE.md | 5 |
| Block a command for the whole team, even on request | Deny rule in the committed `.claude/settings.json` | 7 |
| Check an action's arguments before it runs | PreToolUse hook, exit code 2 | 7 |
| A workflow needed only on request | Skill | 7 |
| A skill would flood the main context | `context: fork` | 6 |
| Unfamiliar codebase, several valid approaches | Plan mode, then direct execution | 8 |
| Edit fails: text matches more than once | Add surrounding lines; then Read + Write | 9 |
| The run crashed or moved machines | State files + manifest | 10 |
| Context is stale | Fresh session + structured summary | 10 |
| Compare two approaches from a good baseline | Fork the session | 10 |
| The CI job hangs | Add `-p` | 11 |
| CI needs parseable fields | `--output-format json` + `--json-schema` | 11 |
| The same session reviewed its own code | Use an independent session | 11 |
| Several independent lookups | Parallel tool calls, results in one message | 13 |
| A subagent lacks information | Put it in the coordinator's brief; subagents don't inherit context | 13 |
| A wrong call costs money | Enforce the order in code with a structured error | 14 |
| Must get structured output, schema unknown | `tool_choice: any` | 19 |
| A step must run first | Force that tool by name, then back to `auto` | 19 |
| Generic "operation failed" errors | `isError` + errorCategory + isRetryable | 20 |
| "No results found" | Not an error: `isError: false` | 20 |
| Claude invents missing values | Make the field nullable | 21 |
| Category doesn't fit the enum | "other" + detail field | 21 |
| Two MCP servers both have a `search` tool | Prefixed names keep them apart; clear descriptions decide which is picked | 23 |
| Many MCP servers fill the context | Tool search: definitions load on demand | 23 |
| Avoid exploratory tool calls | Expose a catalogue as MCP resources | 24 |
| Interdependent issues to fix | All in one message | 26 |
| One category floods reviewers with false positives | Temporarily disable it | 26 |
| Exact numbers lost in summaries | Persistent facts block | 28 |
| Middle of long input ignored | Key findings first + section headers | 28 |
| Verbose third-party tool output | Trim in a PostToolUse hook | 28 |
| High overall accuracy hides problems | Category/field metrics + stratified sampling | 29 |
| Deciding what skips human review | Calibrated thresholds + ongoing sampling | 30 |
| A long automated run restarts on another machine | Manifest + state files, not a session ID | 10 |
| Block edits in one folder and tell Claude what to do instead | PreToolUse hook (a deny rule can't explain) | 12 |
| One message contains three issues | Split, share data once, run in parallel, one reply | 15 |
| The customer asks for a human | Escalate straight away with a structured handoff | 16 |
| The policy says nothing about the case | Escalate; don't decline or apply a rule by analogy | 16 |
| Sessions can end without resolution | A completion check in code on every exit path | 17 |
| Claude picks the wrong one of two similar tools | Rewrite the tool descriptions first | 18 |
| Totals don't add up in extracted data | Pydantic validator + retry with the error as feedback | 22 |
| The value isn't in the document | Nullable field or human review; never retry | 22 |
| Bulk work where nothing is waiting | Message Batches API (50% cheaper) | 25 |
| A tool loop or a blocking check | Standard Messages API, not batches | 25 |
| Prose rules are misread | 2–3 concrete input and output examples | 26 |
| Few-shot examples aren't helping | Aim them at the failing boundary, each with a reason | 27 |
| Fields missed in the middle of a long document | Document first, instructions last; split the middle | 28 |

---

# Appendix B. Glossary

| Term | Meaning |
| --- | --- |
| Agent loop | Plan → act → observe → repeat until done |
| Agent SDK | Claude Code's agent harness as a Python/TypeScript library |
| `allowed-tools` | Frontmatter that pre-approves tools for one command or skill |
| `argument-hint` | Frontmatter that shows expected arguments in autocomplete |
| CLAUDE.md | Markdown file of standing instructions loaded into context |
| Client SDK | Language wrapper for calling the Claude API directly |
| Command | Saved prompt run with `/name` |
| `context: fork` | Frontmatter that runs a command or skill in an isolated subagent |
| Coordinator | The agent that splits work among subagents and merges results |
| Explore subagent | Built-in subagent for searching a codebase in its own context |
| Fork (session) | A new session branched from an existing one's history |
| Glob | Tool that finds files by name pattern |
| Grep | Tool that searches file contents |
| Hook | Your code run at a lifecycle event (PreToolUse, PostToolUse, Stop…) |
| `isError` | MCP flag marking a tool result as a failure |
| Lost in the middle | Weaker recall of the middle of long inputs |
| Managed Agents | Anthropic-hosted agent runtime configured through the API |
| MCP | Model Context Protocol: standard for connecting tools, resources and prompts |
| Path-specific rule | Rule file with `paths:` frontmatter, loaded only for matching files |
| Persistent facts block | Exact values kept verbatim outside any summary |
| Plan mode | Read-only mode that proposes a plan before any edit |
| Plugin | Installable bundle of skills, commands, hooks, subagents and MCP servers |
| Resource (MCP) | Read-only data exposed by an MCP server, identified by a URI |
| Skill | Folder with SKILL.md that Claude loads when relevant |
| Stratified sampling | Random samples drawn from every category and confidence band |
| Subagent | Agent with its own isolated context, given one sub-task |
| `tool_choice` | API setting: auto, any, a forced tool, or none |
