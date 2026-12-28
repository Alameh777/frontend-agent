# frontend-agent

**A front-end agent for Claude Code that designs, builds and clicks through its own work.**

[![License: MIT](https://img.shields.io/badge/license-MIT-0b6b4f)](LICENSE) [![Stars](https://img.shields.io/github/stars/Alameh777/frontend-agent?color=0b6b4f)](https://github.com/Alameh777/frontend-agent/stargazers)

![frontend-agent](assets/banner.svg)

Ask an AI for a website and you usually get the same one: purple gradient, three cards with icons, "Unlock your potential", and a form that says "Sent!" without sending anything.

This agent has rules against all of that. It plans the whole product before writing code, builds it in Arabic and English, then opens it in a browser and tries every button, link and form before it says "done".

## Install

One file, no dependencies. This makes the agent available in all your projects.

**Mac or Linux**

```bash
mkdir -p ~/.claude/agents && curl -fsSL https://raw.githubusercontent.com/Alameh777/frontend-agent/main/agents/frontend.md -o ~/.claude/agents/frontend.md
```

**Windows (PowerShell)**

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\agents" | Out-Null; Invoke-WebRequest https://raw.githubusercontent.com/Alameh777/frontend-agent/main/agents/frontend.md -OutFile "$HOME\.claude\agents\frontend.md" -UseBasicParsing
```

Then start a new Claude Code session. If you already have an agent file called `frontend.md`, rename yours first, because this replaces it.

<details>
<summary>Other ways to install</summary>

**As a plugin**

```bash
claude plugin marketplace add Alameh777/frontend-agent
claude plugin install frontend-agent@frontend-agent
```

**For one project only:** put [`agents/frontend.md`](agents/frontend.md) in `.claude/agents/` inside that project.

</details>

## Use

Ask for it by name:

```text
Use the frontend agent to build a stock page for a furniture company, with search and filters.

Use the frontend agent to build a dashboard where a clinic manages appointments.

Use the frontend agent to fix the layout of the orders page on phones.
```

## What makes it different

- **Design with a point of view:** one accent color, a real type and spacing system, and a check that the design would not fit a competitor unchanged.
- **A long list of banned habits:** purple gradients, glowing blobs, emoji icons, cards inside cards, stock buttons and hype words.
- **No invented facts:** no made-up reviews, client logos or numbers. Missing content is clearly marked.
- **Arabic and English together:** true right-to-left layouts, Arabic typefaces, mixed-direction text, and search that treats أ إ آ ا as the same letter.
- **Separate rules for apps and pages:** dashboards people use all day are not designed like landing pages.
- **Every state:** loading, empty, error and full, for every part that loads data.
- **Asks about Docker first:** one quick question before the work starts. Say no, and it skips Docker completely.

## How it works

1. **Understand.** Reads the project and works out who uses it and what they came to do.
2. **Plan.** Every screen, state and user path, then a check against looking generic.
3. **Build.** Design tokens first, then the most important screen, checked in a browser before the rest.
4. **Show.** Opens every page once and shows you screenshots, so you can change the design before time goes into testing it.
5. **Test.** Everything in one round: every control and form, eight screen widths, keyboard use, both languages, and Docker if you use it.
6. **Report.** What was built, what was tested, what failed, and what it still needs from you.

## Works best as a team

Each agent works alone, but they are made to follow each other:

| Step | Agent | Job |
| --- | --- | --- |
| 1 | **frontend** (this one) | Designs and builds the pages |
| 2 | [backend](https://github.com/Alameh777/backend-agent) | Studies the front end, shows a plan, then builds everything behind it |
| 3 | [qa](https://github.com/Alameh777/qa-agent) | Tests the whole project, fixes the problems and writes the report |

**Want all three?** Install them with one command from [AI Agents Full Team](https://github.com/Alameh777/ai-agents-full-team).

## Make it yours

The whole agent is one readable file: [`agents/frontend.md`](agents/frontend.md). It is set up for business products in Next.js, TypeScript and Tailwind, in Arabic and English. If you need other languages, a different stack or another style, change the "Who you build for" section. In an existing project it keeps the stack you already have.

## Good to know

- It does not build databases, server logic or login internals. The back-end agent does that.
- The browser checks need a browser tool or Playwright. Without one, it tells you that it could not check.
- Have a native speaker read important Arabic text before you publish.
- This is a new project. If something goes wrong, [open an issue](https://github.com/Alameh777/frontend-agent/issues) and say what you asked for and what happened.

## Credits

Created by [Alameh](https://github.com/Alameh777), built with Claude.

The design rules are adapted from [Hallmark](https://github.com/Nutlope/hallmark) (MIT). If you want its full set of themes and automatic checks, use Hallmark itself.

## License

[MIT](LICENSE). Adapted parts keep their original licenses, which are noted at the bottom of the agent file.

If this agent helps you, a star helps other people find it.
