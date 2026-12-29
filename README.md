# Awesome Paperclip Plugins

A list of 128 plugins for [Paperclip](https://github.com/paperclipai/paperclip), the open source app for running a team of AI agents. Every entry links to its source code. [Browse them with screenshots and setup steps](https://paperclip.businesspress.io).

Updated 2026-12-29. This is an independent list, not run by the Paperclip team.

- [Agent safety & identity](#agent-safety--identity) (3)
- [Agent tools](#agent-tools) (15)
- [Analytics & reporting](#analytics--reporting) (5)
- [Approvals & decisions](#approvals--decisions) (7)
- [Company operations](#company-operations) (15)
- [Dashboards & views](#dashboards--views) (13)
- [Issue sync](#issue-sync) (9)
- [Memory & knowledge](#memory--knowledge) (6)
- [Messaging](#messaging) (14)
- [Plugin development](#plugin-development) (3)
- [Sandboxes](#sandboxes) (14)
- [Self-hosted tools](#self-hosted-tools) (5)
- [Usage & cost](#usage--cost) (10)
- [Voice & display](#voice--display) (7)
- [More plugins](#more-plugins) (2)
- [Not listed yet](#not-listed-yet) (24)

## Install a plugin

In Paperclip, open **Settings → System plugins → Install system plugin** and paste the npm name. Or use a terminal:

```sh
npx paperclipai plugin install <npm name>
```

Plugins marked “From source” aren’t on npm. Follow the steps in their README. New to Paperclip? Read [Getting started](https://paperclip.businesspress.io/getting-started).

**Read this first.** A plugin runs as code on your Paperclip server. The Review column says how far we got, and none of it is a security check:

- **Tested**: we installed it and tried it.
- **Docs reviewed**: we read its code and docs, but didn’t install it.
- **Official example**: sample code from the Paperclip repo.

## Agent safety & identity

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [AgentVeil Advisory Signals](https://github.com/agentveil-protocol/paperclip-plugin-avp) | Add advisory reputation and delegation signals to agent workflows. | `paperclip-plugin-avp` | [Docs reviewed](https://paperclip.businesspress.io/plugins/agentveil) |
| [MolTrust](https://github.com/MoltyCel/paperclip-moltrust) | Give each agent a DID and check every spend against the company budget. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/moltrust) |
| [Nextcloud identity](https://github.com/deltadrai/paperclipped-nextcloud) | Give each agent its own Nextcloud account, mailbox and MCP connection. | `paperclipped-nextcloud` | [Docs reviewed](https://paperclip.businesspress.io/plugins/nextcloud-identity) |

## Agent tools

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Agent computer](https://github.com/hmseeb/paperclip-plugin-agent-computer) | Give each agent a browser that keeps its logins, and take over when it needs you. | `paperclip-plugin-agent-computer` | [Docs reviewed](https://paperclip.businesspress.io/plugins/agent-computer) |
| [Datacircle](https://github.com/waynehamadi/paperclip-datacircle) | Lets agents compare sales and marketing data APIs by score and price. | `@datacircle/paperclip` | [Docs reviewed](https://paperclip.businesspress.io/plugins/datacircle) |
| [Fan-out](https://github.com/Crowd-Cow/paperclip-plugin-fan-out) | Run one skill over many items from a single primed Claude Code session. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/fan-out) |
| [GitHub](https://github.com/alvarosanchez/paperclip-github-plugin) | Gives agents one GitHub App identity, GitHub tools and webhook wakes. | `paperclip-github-plugin` | [Docs reviewed](https://paperclip.businesspress.io/plugins/github-app) |
| [GitHub Pull Requests](https://github.com/OneNomad-LLC/paperclip-plugin-github) | See a task’s pull requests, and let its agent open one. | `@onenomad/paperclip-plugin-github` | [Docs reviewed](https://paperclip.businesspress.io/plugins/github-pull-requests) |
| [Glasser](https://github.com/glasser-ai/paperclip-plugin-glasser) | Give agents web, company, contact, SEO and social research tools. | `paperclip-plugin-glasser` | [Docs reviewed](https://paperclip.businesspress.io/plugins/glasser) |
| [Graphify](https://github.com/croakingtoad/paperclip-graphify-plugin) | Shows a project’s code as a map, and lets agents ask it questions. | `@mosquitohawk/paperclipai-graphify-plugin` | [Docs reviewed](https://paperclip.businesspress.io/plugins/graphify) |
| [Instantly](https://github.com/domgolonka/paperclip-plugin-instantly) | Let agents work your Instantly campaigns and turn lead replies into issues. | `@domgolonka/paperclip-plugin-instantly` | [Docs reviewed](https://paperclip.businesspress.io/plugins/instantly) |
| [Kujo — Reviewable Agent Work](https://github.com/kujolang/paperclip) | Helps agents pick context and helps you review what they changed. | `@kujolang/paperclip` | [Docs reviewed](https://paperclip.businesspress.io/plugins/kujo) |
| [Orca worker bridge](https://github.com/Alroze/paperclip-plugin-orca) | Agents start Orca coding workers and get woken up when one finishes. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/orca-bridge) |
| [Paperclip Browser](https://github.com/deadfish-labs/paperclip-plugin-browser) | A real Chromium on your Paperclip server that you and your agents both use. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/paperclip-browser) |
| [Sanity](https://github.com/domgolonka/paperclip-plugin-sanity) | Let agents query, draft and publish content in Sanity. | `@domgolonka/paperclip-plugin-sanity` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sanity) |
| [TwexAPI for X](https://github.com/twexapi-dev/paperclip-plugin-x-api-scraper) | Lets agents search X posts, profiles and trends. | `@twexapi-dev/paperclip-plugin-x-api-scraper` | [Docs reviewed](https://paperclip.businesspress.io/plugins/twexapi) |
| [Visibly AI](https://github.com/AntonioBlago/paperclip-plugin-visibly-ai) | Give agents live SEO data: Search Console, keywords, SERPs, backlinks and PageSpeed. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/visibly-ai) |
| [Xquik](https://github.com/Xquik-dev/paperclip-plugin-xquik) | Lets agents search posts, profiles and trends on X. | `@xquik/paperclip-plugin-xquik` | [Docs reviewed](https://paperclip.businesspress.io/plugins/xquik) |

## Analytics & reporting

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Agent Analytics Live](https://github.com/Agent-Analytics/paperclip-live-analytics-plugin) | See live website traffic in a page and widget. Each company has its own settings. | `@agent-analytics/paperclip-live-analytics-plugin` | [Docs reviewed](https://paperclip.businesspress.io/plugins/agent-analytics-live) |
| [AI CLI Usage](https://github.com/eimkasp/paperclip-plugin-ai-usage) | Check weekly Codex CLI and Claude Code usage in Paperclip. | From source | [Tested](https://paperclip.businesspress.io/plugins/ai-usage) |
| [Goals Workspace](https://github.com/marospekarik/paperclip-goals-workspace) | Manage goal owners, hierarchy, linked work and progress in one workspace. | `paperclip-goals-workspace` | [Tested](https://paperclip.businesspress.io/plugins/goals-workspace) |
| [Progress Reports](https://github.com/eimkasp/paperclip-plugin-progress-reports) | See task completion, trends and forecasts without changing your board. | From source | [Tested](https://paperclip.businesspress.io/plugins/progress-reports) |
| [Web Analytics](https://github.com/eimkasp/paperclip-plugin-web-analytics) | Plausible and Google Analytics traffic in your dashboard, with independent connections for every company. | From source | [Tested](https://paperclip.businesspress.io/plugins/web-analytics) |

## Approvals & decisions

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Approvals Button](https://github.com/Nevysha/paperclip-plugins) | An Approvals button in the header with a count of what’s waiting. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/approvals-button) |
| [BotArmor Gate](https://github.com/sidorenkav-collab/paperclip-plugin-botarmor) | Audit a new agent’s instructions before you approve the hire. | `paperclip-plugin-botarmor` | [Docs reviewed](https://paperclip.businesspress.io/plugins/botarmor-gate) |
| [Decision Log](https://github.com/Nevysha/paperclip-plugins) | Review the decisions agents made without asking you, and overturn the wrong ones. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/decision-log) |
| [Decision Triage](https://github.com/LiterallyBlah/paperclip-plugin-decision-triage) | Hand new board decisions to a triage agent before they wait on a person. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/decision-triage) |
| [ntfy Decision Notifier](https://github.com/LiterallyBlah/paperclip-plugin-ntfy) | Get a phone push from ntfy when a decision is waiting for you. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/ntfy-decision-notifier) |
| [Paperclip Aperture](https://github.com/tomismeta/paperclip-aperture) | Sort approvals and activity into now, next and ambient in the Focus view. | `@tomismeta/paperclip-aperture` | [Tested](https://paperclip.businesspress.io/plugins/aperture) |
| [Tickler](https://github.com/nickallevato/paperclip-tickler) | See approvals, questions and stalled work across companies in one queue. | `paperclip-plugin-tickler` | [Tested](https://paperclip.businesspress.io/plugins/tickler) |

## Company operations

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Boardroom](https://github.com/MdAamirG/paperclip-plugin-boardroom) | Put several agents in one discussion, run it in rounds and record the decision. | `paperclip-plugin-boardroom` | [Tested](https://paperclip.businesspress.io/plugins/boardroom) |
| [Bulk Model Switcher](https://github.com/herrhelms/bulk-model-switcher) | Change the model or effort of many agents at once. | `@herrhelms/bulk-model-switcher` | [Docs reviewed](https://paperclip.businesspress.io/plugins/bulk-model-switcher) |
| [Company Wizard](https://github.com/Yesterday-AI/paperclip-plugin-company-wizard) | Build companies from modular templates, roles, workflows and tasks. | `@yesterday-ai/paperclip-plugin-company-wizard` | [Docs reviewed](https://paperclip.businesspress.io/plugins/company-wizard) |
| [Company Wizard (starlein fork)](https://github.com/starlein/paperclip-plugin-company-wizard) | A maintained fork of Company Wizard: build an agent company from templates. | `@starlein/paperclip-plugin-company-wizard` | [Docs reviewed](https://paperclip.businesspress.io/plugins/company-wizard-community) |
| [Goal Issues](https://github.com/robertdevore/paperclip-goal-issues) | See and link the tasks behind each goal. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/goal-issues) |
| [Investigations](https://github.com/Matt-Mc/Paperclip-Investigations) | Keeps one agent in charge while others gather evidence. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/investigations) |
| [Jev Issue Triage](https://github.com/zczy318-products/paperclip-plugin-jev) | Suggests who should take a new task and how urgent it is. | `paperclip-plugin-jev` | [Docs reviewed](https://paperclip.businesspress.io/plugins/jev-triage) |
| [Organization File Manager](https://github.com/stephpaso/paperclip-org-file-manager) | Browse and edit a company’s workspaces, agent instructions and artifacts on one page. | `paperclip-plugin-organization-file-manager` | [Docs reviewed](https://paperclip.businesspress.io/plugins/org-file-manager) |
| [Personal Task Board](https://github.com/srahmel/paperclip-personal-todo) | A private to-do board inside Paperclip, fed by an agent from Outlook, Teams and Fyxer. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/personal-task-board) |
| [Routines Calendar](https://github.com/calonmerc/paperclip-routines-calendar) | See when your routines are scheduled to run, by month, week or day. | `paperclip-routines-calendar` | [Tested](https://paperclip.businesspress.io/plugins/routines-calendar) |
| [Scheduled Tasks](https://github.com/TrasteCC/paperclip-plugin-task-scheduler) | Write a task now and have its agent start it on the date you pick. | `paperclip-plugin-task-scheduler` | [Tested](https://paperclip.businesspress.io/plugins/scheduled-tasks) |
| [Starred Issues](https://github.com/robertdevore/paperclip-starred-issues) | Star tasks for yourself and open them from one list. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/starred-issues) |
| [Task Outcomes](https://github.com/srahmel/paperclip-task-outcomes) | Checks what a finished task delivered and what’s blocking the rest. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/task-outcomes) |
| [Vigilante](https://github.com/jstm-co/paperclip-plugin-vigilante) | Find the one issue a chain of blocked work is stuck behind. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/vigilante) |
| [Workflow Studio](https://github.com/Vladick-Pick/paperclip-plugin-workflow-studio) | Design visual workflows and publish them as company skills. | `@vlbog/paperclip-plugin-workflow-studio` | [Docs reviewed](https://paperclip.businesspress.io/plugins/workflow-studio) |

## Dashboards & views

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Agent Pixels](https://github.com/gcampton/Agent-Pixels) | Watch Paperclip agents work and idle in a pixel-art office. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/agent-pixels) |
| [Agents 3D](https://github.com/salocin0430/paperclip-plugin-agents-3d) | Your agents and tickets as a small, live 3D village. | `paperclip-plugin-agents-3d` | [Docs reviewed](https://paperclip.businesspress.io/plugins/agents-3d) |
| [Board global](https://github.com/jstm-co/paperclip-plugin-board-global) | See issues and dashboards from every company on one board. | `paperclip-plugin-board-global` | [Tested](https://paperclip.businesspress.io/plugins/board-global) |
| [Cubicle](https://github.com/caglarutkuguler/cubicle) | A pixel-art office where agents sit down, work and raise a hand. | `@caglarutkuguler/cubicle` | [Docs reviewed](https://paperclip.businesspress.io/plugins/cubicle) |
| [Dependency Graph](https://github.com/Nevysha/paperclip-plugins) | See which tasks block which as a graph, and find the chains that are stuck. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/dependency-graph) |
| [Design Viewer](https://github.com/OneNomad-LLC/paperclip-plugin-design) | Look at agent-made designs in Paperclip and pin feedback on them. | `@onenomad/paperclip-plugin-design` | [Docs reviewed](https://paperclip.businesspress.io/plugins/design-viewer) |
| [GSD Progress](https://github.com/AhsanAyaz/paperclip-plugin-gsd) | Shows GSD phases, milestones and checks inside Paperclip. | `@codewithahsan/paperclip-plugin-gsd` | [Docs reviewed](https://paperclip.businesspress.io/plugins/gsd-progress) |
| [Office](https://github.com/Kshitijm7/paperclip-office) | Watch your agents in a pixel-art office and answer what they’re waiting on. | `paperclip-office` | [Tested](https://paperclip.businesspress.io/plugins/paperclip-office) |
| [Oficina global](https://github.com/jstm-co/oficina-global) | See agents from every company in a pixel-art office and answer them there. | `paperclip-plugin-oficina-global` | [Tested](https://paperclip.businesspress.io/plugins/oficina-global) |
| [Org Flow](https://github.com/franciuto/paperclip-org-flow) | A live org chart showing who’s working on what, with animated handoffs. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/org-flow) |
| [Overlord](https://github.com/axlroden/paperclip-overlord) | Watch your agents work in a pixel-art god game and command them from it. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/overlord) |
| [Project overview](https://github.com/Alroze/paperclip-plugin-portfolio) | A plain-language status page for each project, and one rollup of them all. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/project-overview) |
| [Task Graph](https://github.com/Yuri-Gabriel/paperclip-task-graph) | See your projects, tasks, subtasks and blockers as an Obsidian-style graph. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/task-graph) |

## Issue sync

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Atlassian Source Intake](https://github.com/dalebaldwin/paperclip-plugin-atlassian) | Keeps track of new comments on the Jira and Confluence pages your agents work from. | `paperclip-plugin-atlassian` | [Docs reviewed](https://paperclip.businesspress.io/plugins/atlassian-intake) |
| [Azure DevOps](https://github.com/mzaferyahsi/paperclip-plugin-azure-devops) | Bring Azure DevOps pull requests, work items and builds into Paperclip issues. | `paperclip-plugin-azure-devops` | [Docs reviewed](https://paperclip.businesspress.io/plugins/azure-devops) |
| [Crashdesk](https://github.com/ozgurlg/paperclip-plugin-crashdesk) | See your top Sentry errors in Paperclip and hand any of them to an agent. | `paperclip-plugin-crashdesk` | [Docs reviewed](https://paperclip.businesspress.io/plugins/crashdesk) |
| [Forgejo](https://github.com/thomas-elliott/paperclip-plugin-forgejo) | Gives agents tools for Forgejo issues, pull requests and files. | `@thomas-elliott/paperclip-plugin-forgejo` | [Docs reviewed](https://paperclip.businesspress.io/plugins/forgejo) |
| [Gitea](https://github.com/namhtpyn/paperclip-plugin-gitea) | Turn Gitea issues and pull requests into linked Paperclip issues. | `paperclip-plugin-gitea` | [Docs reviewed](https://paperclip.businesspress.io/plugins/gitea) |
| [GitHub Issues Sync](https://github.com/mvanhorn/paperclip-plugin-github-issues) | Link selected GitHub issues to Paperclip. Sync status and, optionally, comments. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/github-issues-sync) |
| [Linear](https://github.com/Oldharlem/paperclip-linear-plugin) | Push and import Linear issues. Sync comments and show Linear references in Paperclip. | `@oldharlem/paperclip-plugin-linear` | [Docs reviewed](https://paperclip.businesspress.io/plugins/linear) |
| [Trello Sync](https://github.com/Wizarck/paperclip-plugin-trello-2way-sync) | Keep Paperclip issues and Trello cards in sync. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/trello-sync) |
| [WritBase Connector](https://github.com/Writbase/paperclip-plugin-writbase) | Sync Paperclip issues and WritBase tasks in one or both directions. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/writbase) |

## Memory & knowledge

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [CodeGraph](https://github.com/conreo/paperclip-codegraph) | Let agents explore indexed code with company and project access rules. | `paperclip-codegraph` | [Docs reviewed](https://paperclip.businesspress.io/plugins/codegraph) |
| [Docs](https://github.com/xzamiska/paperclip-plugin-docs) | Read project Markdown docs inside Paperclip and through agent tools. | `@zaso/paperclip-plugin-docs` | [Docs reviewed](https://paperclip.businesspress.io/plugins/docs) |
| [Hindsight Memory](https://github.com/vectorize-io/hindsight) | Recall context before agent runs and retain comments in persistent memory. | `@vectorize-io/hindsight-paperclip` | [Docs reviewed](https://paperclip.businesspress.io/plugins/hindsight) |
| [Honcho Memory](https://github.com/plastic-labs/paperclip-honcho) | Sync issue memory to Honcho and retrieve it through agent tools. | `@honcho-ai/paperclip-honcho` | [Docs reviewed](https://paperclip.businesspress.io/plugins/honcho-memory) |
| [Knowledge Base](https://github.com/senadaruc/paperclip-knowledge-base) | Manage searchable company documents and collection access from Paperclip. | `paperclip-plugin-knowledge-base` | [Docs reviewed](https://paperclip.businesspress.io/plugins/knowledge-base) |
| [Obsidian Paperclip](https://github.com/istib/obsidian-paperclip) | Browse issues, add comments, assign issues and use a kanban view in Obsidian. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/obsidian-paperclip) |

## Messaging

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [ACP Runtime](https://github.com/mvanhorn/paperclip-plugin-acp) | Run coding-agent sessions from chat through Agent Client Protocol. | `paperclip-plugin-acp` | [Docs reviewed](https://paperclip.businesspress.io/plugins/acp-runtime) |
| [Chat](https://github.com/webprismdevin/paperclip-plugin-chat) | Chat through Paperclip agent sessions with threads, slash commands and streamed responses. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/chat) |
| [Discord Bot](https://github.com/mvanhorn/paperclip-plugin-discord) | Get Discord notifications, run slash commands, handle approvals and map channels to companies. | `paperclip-plugin-discord` | [Docs reviewed](https://paperclip.businesspress.io/plugins/discord) |
| [Google Chat](https://github.com/measured-assets/paperclip-plugin-google-chat) | Send Paperclip notifications and briefings to Google Chat spaces. | `paperclip-plugin-google-chat` | [Docs reviewed](https://paperclip.businesspress.io/plugins/google-chat) |
| [LINE Bridge](https://github.com/Bandruption-Platform/paperclip-plugin-line) | Connects LINE chats to Paperclip tasks and agents. | `paperclip-plugin-line` | [Docs reviewed](https://paperclip.businesspress.io/plugins/line) |
| [Matrix Chat Bridge](https://github.com/namhtpyn/paperclip-plugin-matrix-chat) | Chat with your Paperclip agents in Matrix rooms and DMs. | `paperclip-plugin-matrix-chat` | [Docs reviewed](https://paperclip.businesspress.io/plugins/matrix-chat) |
| [Mattermost agent](https://github.com/valuaid/paperclip-plugin-mattermost-agent) | Talk to your Paperclip agents from Mattermost with mentions and direct messages. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/mattermost-agent) |
| [Phone notifications](https://github.com/guilherme439/paperclip-plugin-notify) | Push alerts on your phone through ntfy when an agent needs you. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/phone-notify) |
| [Postyard](https://github.com/postyard-mail/paperclip-plugin) | Lets agents read your mailboxes and write reply drafts you send yourself. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/postyard) |
| [Slack (Socket Mode)](https://github.com/0xCVH/paperclip-plugin-slack-socket) | Chat with agents and handle Paperclip updates in Slack over Socket Mode. | `paperclip-plugin-slack-socket` | [Docs reviewed](https://paperclip.businesspress.io/plugins/slack-socket) |
| [Slack Chat OS](https://github.com/mvanhorn/paperclip-plugin-slack) | Get notifications, handle approvals, run commands and talk to agents in Slack. | `paperclip-plugin-slack` | [Docs reviewed](https://paperclip.businesspress.io/plugins/slack) |
| [Telegram Bot](https://github.com/mvanhorn/paperclip-plugin-telegram) | Get Telegram notifications, run bot commands, handle approvals and route replies. | `paperclip-plugin-telegram` | [Docs reviewed](https://paperclip.businesspress.io/plugins/telegram) |
| [Telegram Enhanced](https://github.com/odience-network/paperclip-plugin-telegram-enhanced) | A Telegram bot with approvals, voice notes, group topics and your own commands. | `@odience-network/paperclip-plugin-telegram-enhanced` | [Docs reviewed](https://paperclip.businesspress.io/plugins/telegram-enhanced) |
| [WhatsApp (Evolution API)](https://github.com/maciek1992/paperclip-plugin-whatsapp-evolution) | Agents ask questions in a WhatsApp group and get your answer back on the task. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/whatsapp-evolution) |

## Plugin development

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [File Browser](https://github.com/undefined) | Browse and edit project workspace files from a project tab. | From source | [Official example](https://paperclip.businesspress.io/plugins/file-browser) |
| [Hello World](https://github.com/undefined) | Start with a minimal plugin that adds one dashboard widget. | From source | [Official example](https://paperclip.businesspress.io/plugins/hello-world) |
| [Kitchen Sink](https://github.com/undefined) | Explore plugin pages, widgets, settings, jobs and webhooks in one development example. | From source | [Official example](https://paperclip.businesspress.io/plugins/kitchen-sink) |

## Sandboxes

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [AWS SSM Environment](https://github.com/tylerwalts/paperclip-plugin-aws-ssm-environment) | Runs agents on your own AWS server, with no open ports or SSH keys. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/aws-ssm) |
| [boxd Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents on boxd machines. | `@paperclipai/plugin-boxd` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-boxd) |
| [Cloudflare Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents in Cloudflare sandboxes. | `@paperclipai/plugin-cloudflare-sandbox` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-cloudflare) |
| [Daytona Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents in Daytona sandboxes. | `@paperclipai/plugin-daytona` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-daytona) |
| [Dokploy Sandbox Provider](https://github.com/satriachandrayw/paperclip-plugin-dokploy-sandbox) | Runs agent work in short-lived containers on your Dokploy server. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/dokploy-sandbox) |
| [E2B Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents in E2B cloud sandboxes. | `@paperclipai/plugin-e2b` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-e2b) |
| [exe.dev Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents on exe.dev virtual machines. | `@paperclipai/plugin-exe-dev` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-exe-dev) |
| [Hermes Kubernetes](https://github.com/arretadobit/paperclip-hermes-kubernetes) | Runs each Hermes agent in its own Kubernetes pod, managed from Paperclip. | `@arretadobit/paperclip-hermes-kubernetes` | [Docs reviewed](https://paperclip.businesspress.io/plugins/hermes-kubernetes) |
| [Kubernetes Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents in your Kubernetes cluster. | `@paperclipai/plugin-kubernetes` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-kubernetes) |
| [Modal Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents in Modal sandboxes. | `@paperclipai/plugin-modal` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-modal) |
| [Novita Sandbox](https://github.com/paperclipai/paperclip) | Paperclip’s own plugin for running agents in Novita sandboxes. | `@paperclipai/plugin-novita-sandbox` | [Docs reviewed](https://paperclip.businesspress.io/plugins/sandbox-novita) |
| [OpenClaw Kubernetes](https://github.com/arretadobit/paperclip-openclaw-kubernetes) | Runs each OpenClaw agent in its own Kubernetes pod, managed from Paperclip. | `@arretadobit/paperclip-openclaw-kubernetes` | [Docs reviewed](https://paperclip.businesspress.io/plugins/openclaw-kubernetes) |
| [OpenShell Sandbox Provider](https://github.com/everlastingcrown/paperclip-openshell-sandbox) | Run Paperclip sandbox environments on NVIDIA OpenShell. | `@everlastingcrown/paperclip-openshell-sandbox` | [Docs reviewed](https://paperclip.businesspress.io/plugins/openshell-sandbox) |
| [Podman Sandbox](https://github.com/reytech-foundry/paperclip-podman-adapter) | Runs each agent run in its own rootless Podman container on your server. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/podman-sandbox) |

## Self-hosted tools

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Beads (bd) status](https://github.com/Kaimoku-Technologies/paperclip-beads) | Shows the live status of beads issues next to your Paperclip tasks. | `@kaimoku/paperclip-beads-plugin` | [Docs reviewed](https://paperclip.businesspress.io/plugins/beads-status) |
| [Code Server](https://github.com/qnnp-me/paperclip-plugin-codeserver) | Open a task’s or project’s workspace in code-server without leaving Paperclip. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/code-server) |
| [Matrix](https://github.com/thomas-elliott/paperclip-plugin-matrix) | Follow issues, decide approvals and ask for work from Matrix rooms. | `@thomas-elliott/paperclip-plugin-matrix` | [Docs reviewed](https://paperclip.businesspress.io/plugins/matrix) |
| [Mattermost](https://github.com/hmseeb/paperclip-plugin-mattermost) | Give every agent its own Mattermost bot, with approval buttons and live progress. | `paperclip-plugin-mattermost` | [Docs reviewed](https://paperclip.businesspress.io/plugins/mattermost) |
| [n8n](https://github.com/domgolonka/paperclip-plugin-n8n) | Let agents run n8n workflows, and let n8n open issues in Paperclip. | `@domgolonka/paperclip-plugin-n8n` | [Docs reviewed](https://paperclip.businesspress.io/plugins/n8n) |

## Usage & cost

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Advanced Budgeting](https://github.com/mzaferyahsi/paperclip-plugin-advanced-budgeting) | Set monthly budgets per project for API spend and subscription plans. | `paperclip-plugin-advanced-budgeting` | [Tested](https://paperclip.businesspress.io/plugins/advanced-budgeting) |
| [Agent Ledger](https://github.com/mzaferyahsi/paperclip-plugin-agent-ledger) | See each agent’s models, token use and estimated cost, rolled up the org chart. | `paperclip-plugin-agent-ledger` | [Tested](https://paperclip.businesspress.io/plugins/agent-ledger) |
| [Agent Usage Tracker](https://github.com/lacymorrow/paperclip-plugin-agent-usage) | Shows how much of your Claude plan is left, to you and to your agents. | `paperclip-plugin-agent-usage` | [Docs reviewed](https://paperclip.businesspress.io/plugins/agent-usage-tracker) |
| [Claude Accounts](https://github.com/rovshan/paperclip-plugin-claude-accounts) | Track usage and spend per Claude subscription account, and switch the default. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/claude-accounts) |
| [Reference AI connection router](https://github.com/LiterallyBlah/paperclip-plugin-ai-connection-router) | Spreads new tasks over a pool of AI accounts. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/ai-connection-router) |
| [Run queue](https://github.com/CodeRunShip/paperclip-run-queue) | Limits how many tasks run at once in a project and queues the rest. | `@coderunship/paperclip-run-queue` | [Docs reviewed](https://paperclip.businesspress.io/plugins/run-queue) |
| [Smart Router](https://github.com/qadanm/paperclip-router) | Pick the pool account and model for each new task, and see why it was chosen. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/smart-router) |
| [Smart Router (srahmel)](https://github.com/srahmel/paperclip-smart-router) | Moves agents to another model or CLI when a subscription runs out. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/smart-router-srahmel) |
| [Token Lens](https://github.com/Nevysha/paperclip-plugins) | Price subscription Claude usage at API rates, per agent, task, tool and merged line. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/token-lens) |
| [Usage Pricing](https://github.com/Alroze/paperclip-plugin-usage-pricing) | Puts a price on agent usage that Paperclip shows as $0. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/usage-pricing) |

## Voice & display

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Clippy](https://github.com/alvarosanchez/paperclip-clippy-plugin) | Turns Paperclip’s pop-up messages into a Clippy-style assistant. | `paperclip-clippy-plugin` | [Docs reviewed](https://paperclip.businesspress.io/plugins/clippy) |
| [Open in Editor](https://github.com/alvarosanchez/paperclip-editor-plugin) | Open a task’s folder in IntelliJ IDEA or VS Code. | `paperclip-editor-plugin` | [Docs reviewed](https://paperclip.businesspress.io/plugins/open-in-editor) |
| [Org Accent](https://github.com/TrasteCC/paperclip-plugin-org-accent) | Give each company its own accent color so you always know where you are. | `paperclip-plugin-org-accent` | [Tested](https://paperclip.businesspress.io/plugins/org-accent) |
| [Paperclip Dictation](https://github.com/onpaj/paperclip-dictation) | Speak into any Paperclip text field. The speech is recognised on your own server. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/paperclip-dictation) |
| [Paperclip Lang](https://github.com/hinet/paperclip-lang) | Shows Paperclip in Chinese, Japanese, Korean, German or French. | `paperclip-lang` | [Docs reviewed](https://paperclip.businesspress.io/plugins/paperclip-lang) |
| [Paperclip Voice (Local)](https://github.com/srahmel/paperclip-voice) | Dictate comments and hear agent replies with local Whisper and Piper. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/paperclip-voice) |
| [Text to Speech](https://github.com/denour/paperclip-plugin-tts) | A play button that reads tasks and comments aloud. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/text-to-speech) |

## More plugins

| Plugin | What it does | npm name | Review |
| --- | --- | --- | --- |
| [Image review](https://github.com/srahmel/paperclip-image) | Zoom into task images, mark them up and send the annotated copy back to the task. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/image-review) |
| [Paperclip for Raycast](https://github.com/istib/raycast-paperclipai) | Search, review and create Paperclip issues from Raycast. | From source | [Docs reviewed](https://paperclip.businesspress.io/plugins/raycast-paperclip) |

## Not listed yet

We’ve seen these but haven’t added them. The reason is next to each one, as of 2026-12-29. Fixed it? [Open an issue](https://github.com/eimkasp/awesome-paperclip-plugins/issues/new/choose) and we’ll look again.

- [Model Capacity](https://github.com/coma-toast/paperclip-model-capacity): a queue for local models. Its README says it’s still being designed.
- [bf16.ai](https://github.com/BF16-AI/bf16-paperclip-plugin): made by an AI model seller to show your balance with them. It isn’t on npm.
- [Compass](https://github.com/Tr1ckyMag1ca1/paperclip-plugin-compass): the version on npm is newer than the public code, so we couldn’t read what you’d install.
- [Microsoft 365 connectors](https://github.com/ellwoodevidence/paperclip-plugin-microsoft-365): new on 20 December, but made for one company and without a licence.
- [Telegram Command Center](https://github.com/yuanweize/paperclip-telegram-command-center): a beta that its author hasn’t finished testing on a live Paperclip.
- [Paperclip Questions](https://github.com/BranchBrace/paperclip-questions): you need a GitHub token to download the package, and the screens are in French.
- [Agent Chat Voice](https://github.com/devmwall/paperclip-agent-chat-voice): it changes Paperclip’s own interface files, and it only supports Linux with Tailscale.
- [Quota Router](https://github.com/danieltwcom/paperclip-quota-router): it reads the sign-in files of your local AI tools, and the package is marked private.
- [Account Router](https://github.com/kennyluu123/paperclip-account-router): the install steps still have a placeholder where the repo address should be.
- [Capability Hub](https://github.com/moulikjain87/paperclip-capability-hub): it installs skills and MCP servers from other places, so it needs a longer look.
- [PII Proxy](https://github.com/whitestag-ai/paperclip-plugin-pii-proxy): it depends on a hook that Paperclip doesn’t have yet.
- [Clipville](https://github.com/staux-dev/clipville): a town view that has to be built into your Paperclip Docker image.
- [paperclip-cfbridge](https://github.com/satriachandrayw/paperclip-cfbridge): a fork of Paperclip’s own Cloudflare sandbox plugin, which we already list.
- [Transition Guard](https://github.com/mpodreshetnikov/paperclip-transition-guard): workflow rules written for one project.
- [Ordered Failover](https://github.com/Strapats/paperclip-plugin-ordered-failover): the package is marked private.
- [Plugins without a licence](https://github.com/fabio13araujo/octopuscms-paperclip-plugin): OctopusCMS, Kittu and a few more have no licence file, so we can’t list them.
- [cedricziel/paperclip-plugins](https://github.com/cedricziel/paperclip-plugins): several plugins in one repo, without a licence.
- [Vercel Sandbox](https://github.com/kaylarose/paperclip-plugin-vercel-sandbox): no licence yet.
- [CoDRAG](https://github.com/MagneticAnomaly/paperclip-plugin-codrag): no licence file.
- [Matrix](https://github.com/scottgl9/paperclip-matrix-plugin): not on npm. The directory already lists two other Matrix plugins.
- [Forgejo](https://github.com/scottgl9/paperclip-forgejo-plugin): not on npm. The directory already lists another Forgejo plugin.
- [Workspace Browser](https://github.com/fob92/paperclip-workspace-browser): the version on npm is newer than the public code.
- [Slack](https://github.com/everlastingcrown/paperclip-slack-plugin): the version on npm is newer than the public code.
- [Pixel Guild](https://github.com/iamvaar-dev/paperclip-plugin-pixel-guild): it still uses the plugin id from the starter template.

## Add a plugin

[Open an issue](https://github.com/eimkasp/awesome-paperclip-plugins/issues/new/choose) or use the [submission form](https://paperclip.businesspress.io/submit). We need public source code, a licence, a Paperclip plugin manifest and install steps. If it’s on npm, the package has to match the repo.

The tables come from the directory’s catalogue, so please don’t edit this file by hand. The same data is in [plugins.json](plugins.json).

## Licence

This list and plugins.json are under [CC BY 4.0](LICENSE). You can reuse and change them, also commercially, as long as you credit [Paperclip Plugins](https://paperclip.businesspress.io), link to the licence and say if you changed anything. The plugins themselves have their own licences.
