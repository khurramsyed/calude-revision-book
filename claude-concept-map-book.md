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

**Part 3: Agents and orchestration**
12. Parallel work and subagents
13. Tool call order

**Part 4: Tools and MCP**
14. `tool_choice`
15. Tool errors
16. Schema design for extraction
17. MCP resources

**Part 5: Prompts, context and reliability**
18. Iterative refinement and explicit criteria
19. Managing context to keep critical facts
20. Measuring extraction quality
21. Confidence calibration and human oversight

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
| Glob pattern | Matches files by pattern across any folder, including folders created later | Context |
| Rule file without `paths:` | Loads every session, exactly like CLAUDE.md | Context |

### How it works

- The rule loads when Claude **reads or edits a matching file**, not when the session starts.
- No `paths:` means no scoping: the rule loads every session.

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

**Choosing between the last two:** a convention tied to one folder (one package, one service) goes in a subfolder CLAUDE.md. A convention for a file type scattered across many folders goes in a `paths:` rule.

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
    2. **Validate where the argument is used (enforced):** if the command runs a script or calls a tool, have that script or tool reject a missing or malformed value with a clear validation error (Chapter 15). Code checks every time; a prompt only asks.
- **`allowed-tools` only affects that command or skill.** It does not restrict a normal session (see Chapter 7).

---

## Chapter 7. Enforcing a rule: choosing the right mechanism

**The big idea:** For a rule that must always hold, pick the **narrowest mechanism that applies every time**, without anyone having to remember to use it. Ask the questions in order; the first "yes" decides.

```mermaid
flowchart TB
    Q1{"Is it tool or file access to block?<br/>e.g. never run terraform apply, never read .env"}
    Q1 -- yes --> A1["Settings permissions deny<br/>in the committed .claude/settings.json"]
    Q1 -- no --> Q2{"Must an action be checked before it runs?<br/>logic can test it: a path, an amount, a field"}
    Q2 -- yes --> A2["PreToolUse hook<br/>exit code 2 + reason on stderr blocks the call"]
    Q2 -- no --> Q3{"Does it apply only to certain files?<br/>one file type or folder, wherever it lives"}
    Q3 -- yes --> A3["Rule with a paths glob<br/>a file in .claude/rules/"]
    Q3 -- no --> Q4{"Is it needed only for one task?<br/>a runbook or workflow run on request"}
    Q4 -- yes --> A4["Skill<br/>a SKILL.md in .claude/skills/"]
    Q4 -- no --> A5["Project CLAUDE.md<br/>always-on guidance, committed"]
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

**The big idea:** Resume is the default. Anything that breaks the baseline needs another path. Ask the three questions in order; the first "yes" decides.

```mermaid
flowchart TB
    Q1{"Was the run interrupted?<br/>crash, eviction, moved to another machine"}
    Q1 -- yes --> A1["State files + manifest<br/>durable storage; skip what's done"]
    Q1 -- no --> Q2{"Is most of the context stale?<br/>many files changed, failed ideas in history"}
    Q2 -- yes --> A2["Fresh session + structured summary<br/>then re-read the current files"]
    Q2 -- no --> Q3{"Two approaches to compare<br/>from the same, still-valid baseline?"}
    Q3 -- yes --> A3["Fork the session<br/>--resume with --fork-session"]
    Q3 -- no --> A4["Resume the session<br/>--resume; tell Claude exactly what changed"]
```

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

There is no CLI flag that switches parallel tool use on or off: Claude decides it, exactly as in an interactive session (Chapter 12). The API's `disable_parallel_tool_use` parameter (Chapter 14) is not exposed in Claude Code. In a pipeline you can get parallelism at three levels.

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

The rule from Chapter 12 still applies at every level: run things in parallel only when they are independent. Separate CI jobs share no context, so each prompt must contain everything that job needs.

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

# Part 3: Agents and orchestration

## Chapter 12. Parallel work and subagents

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

## Chapter 13. Tool call order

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

---

# Part 4: Tools and MCP

## Chapter 14. `tool_choice`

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

> **Use it rarely.** Turning parallel calls off costs speed and does not enforce order: a dependent call can still run with a guessed value. To make one call wait for another, describe the dependency and check it in code (Chapter 13).

### Common traps

- **"Several extraction schemas are offered as tools and the document type is unknown."** Use `any`: it guarantees structured output while letting Claude choose the right schema.
- **"Forced ensures execution order."** Only for the turn where it is set. Later steps need their own control.

---

## Chapter 15. Tool errors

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

## Chapter 16. Schema design for extraction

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

## Chapter 17. MCP resources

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

# Part 5: Prompts, context and reliability

## Chapter 18. Iterative refinement and explicit criteria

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

## Chapter 19. Managing context to keep critical facts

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

---

## Chapter 20. Measuring extraction quality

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
- Before confidence scores route work (auto-approve vs human review), check them against a labelled validation set (Chapter 21).

---

## Chapter 21. Confidence calibration and human oversight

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
| Several independent lookups | Parallel tool calls, results in one message | 12 |
| A subagent lacks information | Put it in the coordinator's brief; subagents don't inherit context | 12 |
| A wrong call costs money | Enforce the order in code with a structured error | 13 |
| Must get structured output, schema unknown | `tool_choice: any` | 14 |
| A step must run first | Force that tool by name, then back to `auto` | 14 |
| Generic "operation failed" errors | `isError` + errorCategory + isRetryable | 15 |
| "No results found" | Not an error: `isError: false` | 15 |
| Claude invents missing values | Make the field nullable | 16 |
| Category doesn't fit the enum | "other" + detail field | 16 |
| Avoid exploratory tool calls | Expose a catalogue as MCP resources | 17 |
| Interdependent issues to fix | All in one message | 18 |
| One category floods reviewers with false positives | Temporarily disable it | 18 |
| Exact numbers lost in summaries | Persistent facts block | 19 |
| Middle of long input ignored | Key findings first + section headers | 19 |
| Verbose third-party tool output | Trim in a PostToolUse hook | 19 |
| High overall accuracy hides problems | Category/field metrics + stratified sampling | 20 |
| Deciding what skips human review | Calibrated thresholds + ongoing sampling | 21 |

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
