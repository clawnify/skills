# Clawnify for Claude

Work on your [Clawnify](https://clawnify.com) organization from Claude. This
plugin connects Claude to your organization's company knowledge, project
reference, memory, AI agents, apps and flows, and adds skills that teach Claude
how to build and run things on Clawnify. It works in Claude chat, Cowork and
Claude Code.

## What you get

- **The Clawnify connector** (`https://mcp.clawnify.com/mcp`):
  - **Read and search:** look up Clawnify product docs, search and read Company
    Knowledge, client projects, shared memories, apps, agents, transcripts,
    flows, tasks, connected integrations, and credit usage.
  - **Create, edit, and publish:** create and update apps, flows, tasks,
    project documents, and memories; propose, write, review, and **publish**
    Company Knowledge documents, apps, and flows (publishing makes apps and
    flows live and makes knowledge citable across your organization).
  - **Delete and archive:** permanently **delete** apps (with their database
    and source), app records, memories, project documents, tasks, and records
    in connected services; **archive** and restore Company Knowledge documents.
  - **Send messages, act in connected services, and spend metered usage:**
    **send** emails or messages, run integration actions and API requests in
    connected third-party services (including **paid/metered** API calls such
    as DataForSEO), trigger agent flows and Decision Mode runs (which call
    connected services and drive a browser on your workspace agent), and spend
    organization AI credits on Decision Mode runs, builds, flows, and agent
    tasks.
  - **Change agent behavior, document visibility, and run code:** rewrite an
    agent's instructions (`clawnify_set_agent_instructions`), change which
    company documents are live, verified, or withheld from agents
    (`company_knowledge_publish`, `company_knowledge_review`,
    `company_knowledge_archive`), and run code inside your organization when
    your org has opted in (`clawnify_execute`). Every action is scoped to the
    signed-in person's workspace role and permissions, and destructive or
    external tools are marked accordingly so Claude can prompt for confirmation
    subject to your permission settings.
- **Skills** that load when the task calls for them:

| Skill | Use it to |
|-------|-----------|
| [`clawnify-knowledge`](https://github.com/clawnify/skills/blob/main/skills/clawnify-knowledge/SKILL.md) | Pick the right knowledge source (product docs, company knowledge, a project, memory) before answering, and cite what it found. |
| [`fix-a-clawnify-agent`](https://github.com/clawnify/skills/blob/main/skills/fix-a-clawnify-agent/SKILL.md) | Find out why an agent ignores its instructions, forgets, repeats itself or costs too much, and fix the cause. |
| [`organize-company-knowledge`](https://github.com/clawnify/skills/blob/main/skills/organize-company-knowledge/SKILL.md) | Turn a dump of company files into a clean, foldered, citable knowledge base, proposed for a person to publish. |
| [`build-a-clawnify-app`](https://github.com/clawnify/skills/blob/main/skills/build-a-clawnify-app/SKILL.md) | Build an app on the Clawnify stack: Hono, React, `@clawnify/db`, typed routes and platform identity. |
| [`build-a-clawnify-website`](https://github.com/clawnify/skills/blob/main/skills/build-a-clawnify-website/SKILL.md) | Build and ship an Astro website with built-in forms and the draft-then-publish flow. |
| [`use-the-clawnify-cli`](https://github.com/clawnify/skills/blob/main/skills/use-the-clawnify-cli/SKILL.md) | Drive the `clawnify` CLI from a terminal: sign in, scaffold, run locally, deploy. |

## Install

**Claude (chat and Cowork):** in **Customize > Plugins**, add Clawnify from the
directory, or choose **Add > Add marketplace** and enter `clawnify/skills`.
Then open the plugin's **Connectors** tab and connect Clawnify, signing in with
your Clawnify account.

**Claude Code:**

```bash
/plugin marketplace add clawnify/skills
/plugin install clawnify@clawnify
```

Then run `/mcp`, pick `clawnify`, and sign in with your Clawnify account in
the browser window that opens.

**Skills only, any coding agent:** the skills also install on their own, with
no Clawnify account, through [`npx skills`](https://github.com/vercel-labs/skills):

```bash
npx skills add https://github.com/clawnify/skills --skill build-a-clawnify-app
```

## Use it

Ask Claude about your company ("what's our refund policy?"), a client ("what
did we agree with Acme on scope?"), or your agents ("why does my support agent
keep ignoring the escalation rule?"). Claude picks the matching skill, calls the
Clawnify connector, and cites company knowledge as `Per <Title> v<N>`.

## Data

The plugin holds no data of its own. When Claude calls a Clawnify tool, the
request, including the text of your question or the content Claude is writing,
goes to `mcp.clawnify.com`, Clawnify's server, signed in as you. Every request
is scoped to your organization and your role in it.

The skills are plain instructions. Four of them (`build-a-clawnify-app`,
`build-a-clawnify-website`, `use-the-clawnify-cli` and `fix-a-clawnify-agent`)
tell the agent to run the Clawnify CLI, which sends what you ask it to, such as
an app's or website's source when you deploy or an agent's instructions when
you push them, to Clawnify's own servers (`app.clawnify.com`,
`provision.clawnify.com`, `services.clawnify.com`), signed in as you. No skill
sends data anywhere else. Clawnify's
[privacy policy](https://app.clawnify.com/privacy) covers how that data is handled.

## License

MIT, see [LICENSE](./LICENSE).
