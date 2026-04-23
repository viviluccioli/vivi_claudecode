# Claude Code: Key Techniques (from Edmunds YT video)
> Source: YouTube walkthrough by a solo developer with 800+ hours in Claude Code.
> Six core features + mindset — distilled for quick reference and CLAUDE.md reuse.

---

## Memory & CLAUDE.md

- Press `#` mid-session to add instruction snippets to Claude's memory
- Choose **local** (current project only) or **global** (all Claude sessions) scope
- Instructions are saved to `CLAUDE.md` — edit or remove them there directly
- Use this to stop repeating yourself on project conventions, preferences, recurring rules

---

## Custom Slash Commands

- Create `.claude/commands/<name>.md` — that file becomes a `/name` command
- Commands can **accept arguments**, making them flexible and reusable across scenarios
- Use **subdirectories** inside `.claude/commands/` to organize a growing library
- Workflow: notice what you prompt over and over → turn it into a command
- Example use cases: "create a new API endpoint with error handling and type interfaces", "run TS lint and fix all errors"
- A community GitHub repo of useful ready-made commands exists (search for it)

---

## MCP Servers

- **What they are:** connectors that give Claude access to external tools and services (DBs, APIs, remote code execution, etc.)
- **How to use:** add the server config to your Claude setup; invoke via natural language in prompts

### Recommended servers

| Server | Use case |
|---|---|
| **Context7** | Up-to-date library/framework docs. Invoke by adding "use Context7" to any prompt. |
| **Supabase** | Query app DB directly, run migrations, create tables for new features |
| **Chrome DevTools / Playwright** | Autonomous front-end debugging — lets Claude control the browser, inspect DOM and console logs |
| **Stripe** | Anything touching payments in your app |
| **Vercel** | Latest Vercel docs, project settings changes |

- Browse community repos to find more MCP servers for your stack

---

## Sub-agents

- **What they are:** isolated Claude instances that run in parallel, each with their own context window, system prompt, and tool permissions
- Report results back to the main orchestrator agent when done
- Main benefit: offload specific tasks without polluting the main context window

### Do this
- Assign sub-agents to **specific tasks**: code cleanup/optimization, doc generation, UI/UX review, web research
- Example: a UI/UX review agent connects to Playwright, inspects components in the browser, returns design + usability feedback

### Don't do this
- Assign role-personas (front-end dev, PM, designer) — poor results compared to no agent instructions at all

### How to create
`/agents` → Create new agent → Choose project or personal → Generate with Claude → Describe the task → Set tool permissions → Save

### How to invoke
- Natural language in your prompt, or
- `@agent-name` to call it directly

---

## Plugins

- **What they are:** bundles that package slash commands + sub-agents + MCP server configs into one installable unit
- Let you clone another power user's entire Claude workflow with a single command
- The video author has a published plugin marketplace (search for it or check the video description)
- Install selectively — pick only what fits your workflow

---

## Mindset & Best Practices

- **Garbage in = garbage out.** If you can't write a clear prompt, you don't know what you want — the AI definitely won't either. Learn basic prompt engineering; it forces you to break problems into smaller pieces.
- **Use plan mode for vague ideas.** Before writing any code, run a Q&A session in plan mode: have Claude ask clarifying questions until you're both aligned.
- **Humans own the code.** Before pushing to production, start a *fresh session* and ask Claude to review files it recently touched. Don't rely on the same context window that wrote the code.
- **Don't let AI make you lazy** about security, performance, and error handling. If you ignore these, vulnerabilities and bugs accumulate silently.
- Speed means nothing if the app is buggy or insecure.
