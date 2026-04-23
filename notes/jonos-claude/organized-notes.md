# 27 Claude Code Tips — Organized Notes

Source: https://www.youtube.com/watch?v=-IozMG9x0dI  
"27 Claude Code TIPS you didn't know about (in 12 minutes)"

---

## Section 1: Getting Started

- **Use VS Code or Cursor as your IDE**  
  Download VS Code or Cursor (both free). They're code workspaces with Claude Code integration. Just install the Claude Code plugin and you're ready.

- **Ask Claude what questions you should be asking**  
  When starting a new project, don't try to figure out everything yourself. Give Claude context ("I'm building a website from scratch") and ask it what questions you should be asking. It surfaces the right questions, then you answer them to build clarity.

- **Enable auto-save in VS Code/Cursor**  
  By default, VS Code/Cursor doesn't auto-save changes. Go to the config file, search "auto save," and toggle it on. Losing work because files didn't save is a painful mistake to make.

---

## Section 2: Workspace & Productivity

- **Run multiple tabs simultaneously (parallel work)**  
  You can have multiple Claude Code tabs open at once, each running different tasks. Drag a conversation down to create a split screen and work on two projects side by side. You can also stack them horizontally.

- **Message queuing**  
  You can queue multiple messages before Claude finishes its current response. It'll work through them one by one — no need to wait for each reply before sending the next prompt.

- **Escape button + Rewind**  
  If Claude goes off the rails or starts hallucinating, press Escape to immediately interrupt it. You can also click a previous message and use the rewind button to restore the project to an earlier state.

- **Manual compacting with reminders**  
  The context window fills up over time. By default Claude auto-compacts at 100% (losing some detail). Instead, compact it manually before it hits the limit, and add a note reminding Claude of critical details you don't want lost — improving retention of important information.

- **Type "insights" for a lifetime usage report**  
  Type `insights` in Claude Code to open a dashboard of your entire usage history: what you're working on, how you use Claude, highlights, and areas where things went wrong. Useful for reflection and feedback.

---

## Section 3: Project Structure

- **Always have a Claude.md file**  
  Think of Claude.md as onboarding a new employee. It defines how Claude should behave on your project — tone, rules, constraints. Without it, Claude won't perform to its potential. This is a living document that evolves as the project grows.

- **Always have a project_specs file**  
  A companion to Claude.md. Where Claude.md defines behavior, project*specs defines \_what you're building*. Like telling a new hire what the company does. Also a living document.

---

## Section 4: THINGS TO ADD TO YOUR CLAUDE.MD

- **Challenge your direction**  
  Instruct Claude to push back and challenge your thinking, not just agree with everything. Avoids yes-man behavior.

- **Quality gate**  
  Instruct Claude to rate output honestly (not flatter you) and tell you specifically how to improve it from a 3/10 to a 9/10.

- **Test before delivering**  
  Instruct Claude to run and verify its own output before handing it to you. If a site is broken and you have to debug it, that's hours of your time. Claude can do it in seconds. Enforce a rule that it must run tests that simulate the ultimate end product.

- **Context management**  
  Instruct Claude to be mindful of token usage and keep important context top of mind, especially in long conversations where compaction could strip important details.

- **Upgrade suggestions**  
  Instruct Claude to include one improvement suggestion with every response. Surfaces ideas and improvements you wouldn't have thought of yourself.

- **Structured response format**  
  You can customize this to your preferences, but here's a good suggested format:

  Instruct Claude to always respond with:
  - What it did (summary)
  - What it needs from you (action required)
  - Why it matters (explained simply)
  - Next steps
  - Any errors or important context

---

## Section 5: Automation & Workflows

- **Use the auto-research package**  
  A package that lets AI autonomously run testing and upgrades without you needing to be present. Set it and let it run.

- **Use /plugin to install pre-built solutions**  
  Type `/plugin` to browse and install plugins. Example: a front-end design plugin for creating beautiful UIs out of the box.

- **Three-layer project architecture**  
  The creator's recommended structure for any project:

  ![](claude-setup.png)

  | Layer                  | What it is                                | When it runs                  |
  | ---------------------- | ----------------------------------------- | ----------------------------- |
  | **Claude.md**          | Behavior rules                            | Every message, automatically  |
  | **Workflows (Skills)** | Automated repeatable tasks                | On demand, triggered manually |
  | **Reference Files**    | Reusable templates (e.g. your tone/voice) | Referenced by workflows       |

- **Workflows (Skills) for repeatable tasks**  
  Set up custom skills for repeated tasks like drafting emails, writing LinkedIn posts, or creating proposals. You define it once, then invoke it on demand. The skill improves over iterations — the 100th run is far better than the first.

- **Reference files as a single source of truth**  
  Reference files hold shared assets (e.g. your writing tone) that multiple workflows use. Change the reference file once, and all workflows that use it are updated. Avoids duplicating logic across skills.

- **Sub-agents for parallel work**  
  Instead of building a 5-page website page-by-page, use parallel sub-agents. Claude delegates each page to a separate agent (homepage, about, contact, etc.) running simultaneously. Result: faster output with better focus per agent.

---

## Section 6: Memory

- **Claude has persistent cross-project memory**  
  Claude maintains a hidden memory file (not in your project folder) that persists across every project. You can add, update, and delete entries. Example use: telling Claude your name once and having it remember it in all future projects.

---

## Section 7: Design & UI

- **Clone beautiful designs from Dribbble or URLs**  
  To avoid AI-looking sites:
  - Browse [Dribbble](https://dribbble.com) for design inspiration, screenshot something you like, and paste it into Claude Code to clone pixel-for-pixel
  - Paste a URL and Claude will study and duplicate the site
  - Example shown: cloning the Railway website

- **Add 3D graphics with Spline**  
  Use [Spline](https://spline.design) to import free 3D elements (e.g. animated cubes or balls that follow the cursor). Makes a site look significantly more polished.

---

## Quick Reference

- Use VS Code or Cursor — _Setup_
- Clone designs from Dribbble / URLs; use Spline for 3D — _Design_
- Run multiple tabs in parallel / split screen — _Productivity_
- Ask Claude what questions you should be asking — _Getting Started_
- Always use Claude.md + project*specs files — \_Project Structure*
- Claude.md rule: challenge your direction — _Claude.md_
- Claude.md rule: quality gate with honest scoring — _Claude.md_
- Claude.md rule: test before delivering — _Claude.md_
- Claude.md rule: context management — _Claude.md_
- Claude.md rule: upgrade suggestions each reply — _Claude.md_
- Use the auto-research package — _Automation_
- Use Claude's persistent cross-project memory — _Memory_
- Claude.md rule: structured response format — _Claude.md_
- Message queuing — send multiple prompts at once — _Productivity_
- Install plugins via /plugin — _Automation_
- Three-layer architecture: Claude.md / Workflows / Reference Files — _Automation_
- Build reusable workflows (Skills) for repeatable tasks — _Automation_
- Use reference files as a single source of truth — _Automation_
- Use parallel sub-agents for complex builds — _Automation_
- Escape to interrupt; rewind button to restore — _Productivity_
- Enable auto-save in VS Code/Cursor — _Setup_
- Compact manually with reminders before hitting limit — _Productivity_
- Type "insights" for a usage report — _Productivity_
