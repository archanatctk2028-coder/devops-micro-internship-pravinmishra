# Assignment 5 — AI-Assisted Sprint Health Report via Jira MCP

Part of the DevOps Micro Internship (DMI) with Agentic AI

---

## Purpose

In this assignment, you will connect Claude Code to your Jira board through an MCP server, the same way you connected it to GitHub in Week 2, and build a read-only `/sprint-health` skill. The skill reads your current sprint through Jira's API and reports sprint velocity, stories at risk of missing the sprint, and items missing an estimate — but it must never create, edit, comment on, or transition a single ticket itself. You will prove that boundary holds by making a real change on the board yourself and confirming the skill only ever reports, never acts.

---

# Task 1 — Create a Jira API Token

## Goal

Generate an API token from your Atlassian account that the MCP server will use to authenticate with your Jira site. Do not screenshot the token value itself.

### Evidence

#### Screenshot 1 — Jira API token creation confirmation page showing the token name, with the token value not visible

<img width="1767" height="892" alt="image" src="https://github.com/user-attachments/assets/7f285700-a446-4946-857e-42e0a77da3c5" />


### Notes You Must Write (Very Important):

Why does the MCP server need your site URL and account email in addition to the token?

The MCP server needs the site URL to identify the correct Jira or Atlassian instance and connect to the right workspace. It needs the account email to identify and authenticate the specific user associated with that account. The API token acts as the authentication credential, while the site URL and email tell the MCP server where to connect and which account to access.

All three details are required to establish the correct and secure connection.

---

# Task 2 — Create .mcp.json at the Project Root

## Goal

Create or update `.mcp.json` at your project root with a Jira MCP server block, following the same shape as the GitHub MCP server you configured in Week 2.

### Evidence

#### Screenshot 2 — `.mcp.json` open in VS Code showing the Jira server configuration

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/2bda4326-24c7-4a77-aff7-7d3617b1d888" />


### Notes You Must Write (Very Important):

Compare this jira block to the github block from Week 2 Assignment 5. The GitHub server ran via npx (a Node.js package); this one runs via uvx (a Python package) — what stays exactly the same shape despite that difference, and why doesn't Claude Code care which language a given MCP server is written in?


The Jira and GitHub MCP server configurations follow the same basic structure in `.mcp.json`. Both use the `mcpServers` object, a server name, and configuration details such as the command and arguments.

The main difference is that the GitHub server runs using `npx` (Node.js), while the Jira server runs using `uvx` (Python).

Claude Code does not care which programming language is used because MCP provides a standard communication protocol. It communicates with both servers through the same MCP interface, regardless of their implementation language. This makes MCP flexible and language- independent.
---

# Task 3 — Add Your Credentials to settings.local.json

## Goal

Add your Jira site URL, account email, and API token to `.claude/settings.local.json`, and confirm that file is listed in `.gitignore` so it is never committed.

### Evidence

#### Screenshot 3 — `settings.local.json` open in VS Code showing the `env` section, with the actual token value blurred or covered

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cec65fec-f943-4d48-9e7a-f946ea5034db" />


### Notes You Must Write (Very Important):

Why must JIRA_API_TOKEN live in settings.local.json and never in .mcp.json?


`JIRA_API_TOKEN` must be stored in `settings.local.json` because it contains sensitive authentication information. This file is used to store local environment variables and can be kept private on the developer's machine.

The `.mcp.json` file contains the MCP server configuration, which may be shared with other team members or committed to GitHub.

Keeping the API token in `settings.local.json` helps prevent accidental exposure of credentials, protects the Jira account, and follows security best practices.

**In short:** `.mcp.json` stores server configuration, while `settings.local.json` stores private credentials.

---

# Task 4 — Verify the Connection with /mcp

## Goal

Restart Claude Code and confirm the Jira MCP server shows as connected.

### Evidence

#### Screenshot 4 — `/mcp` output showing `jira: connected`

Add your screenshot here.

---

# Task 5 — Run a Live Query to Prove Real Board Data

## Goal

Ask Claude to list the issues in your current active sprint through the Jira MCP connection, and confirm the result matches what you see on your live board in the browser.

### Evidence

#### Screenshot 5 — Claude's response showing the live sprint issue list retrieved via Jira MCP

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/cdc5b017-0e86-4c12-8f0c-5cae43ed437c" />

### Notes You Must Write (Very Important):

How did you confirm this was real board data and not something Claude guessed?

I confirmed it was real board data by checking the Jira board directly. I compared Claude’s output with the actual issues, their titles, statuses, and story points in Jira. The details matched the board, so I knew Claude was retrieving real Jira data instead of guessing.

---

# Task 6 — Build the /sprint-health Skill

## Goal

Create a `/sprint-health` skill restricted to read-only Jira tools plus `Read`, with no issue-mutating tools and no `Write`. Run it and confirm it produces a report covering sprint velocity, at-risk stories, and items missing an estimate.

### Evidence

#### Screenshot 6 — `SKILL.md` frontmatter showing `allowed-tools` limited to read-only Jira tools plus `Read`, with `disable-model-invocation: true`

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0f7c3fab-ec9f-4e37-a673-eb259fd332bf" />


#### Screenshot 7 — `/sprint-health` output showing the full triage report against your real sprint

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/7ec7553b-e393-4e59-ab71-f8e1dde04edc" />


### Notes You Must Write (Very Important):

1. Which Jira MCP tools does this skill's allowed-tools list include, and which mutating tools (create issue, update issue, transition issue, add comment) does it deliberately exclude?

The skill allows only read-only Jira MCP tools to retrieve sprint and issue information, along with the Read tool. It deliberately excludes mutating tools such as create issue, update issue, transition issue, and add comment to prevent accidental changes to Jira data.

2. Why does a Scrum Master need this restriction more than almost any other role in this course?

A Scrum Master monitors sprint progress, identifies blockers, and supports the team. The role requires observing and reporting accurate information without changing team tasks or sprint data. Read-only access prevents accidental modifications and maintains transparency and trust.

---

# Task 7 — Prove the Skill Never Mutates the Board

## Goal

Manually update one ticket on your board in the browser (for example, move a story to "Done" or add a missing estimate), then run `/sprint-health` again and confirm the new report reflects your change — proving the skill only ever reads live state and never wrote to the board itself.

### Evidence

#### Screenshot 8 — Second `/sprint-health` run showing the report now reflects your manual board change

Add your screenshot here.

### Notes You Must Write (Very Important):

Map this assignment to Gather → Analyze → Human Act → Verify from Week 3 Assignment 6. Which step did you perform manually in the browser, and why must that step stay human?

Add your answer here

---

# Submission Instructions

Complete all tasks in sequence.

Your submission must include:
- All 8 required screenshots
- All the required notes

---

# Completion Checklist

- [ ] Task 1: Jira API token created, value never screenshotted (Screenshot 1)
- [ ] Task 2: `.mcp.json` has the Jira server block (Screenshot 2)
- [ ] Task 3: Credentials stored in `settings.local.json`, token blurred, file gitignored (Screenshot 3)
- [ ] Task 4: `/mcp` shows the Jira server connected (Screenshot 4)
- [ ] Task 5: Live query returned real sprint data, verified against the browser (Screenshot 5)
- [ ] Task 6: `/sprint-health` skill created with correct read-only `allowed-tools`, and produced a full report (Screenshots 6–7)
- [ ] Task 7: A manual board change was reflected in a second `/sprint-health` run (Screenshot 8)
- [ ] Skill never created, edited, transitioned, or commented on any issue
- [ ] Reflection answered (Notes)
- [ ] No API token value exposed

---

## 📌 About DMI & CloudAdvisory

DevOps Micro Internship (DMI) is a project-based DevOps program run by Pravin Mishra (The CloudAdvisory) focused on real-world execution, systems thinking, and career readiness.

It helps learners build strong DevOps foundations with hands-on experience.

---

## 📌 Resources

- 🌐 DMI Official Website: https://dmi.pravinmishra.com?utm_source=github&utm_medium=readme  
- 🎓 University: https://university.pravinmishra.com?utm_source=github&utm_medium=readme  
- 💬 Discord Community: https://discord.pravinmishra.com?utm_source=github&utm_medium=readme  
- 📝 Blog: https://dmi.pravinmishra.com/blog?utm_source=github&utm_medium=readme  
- ▶️ YouTube Playlist: https://www.youtube.com/playlist?list=PLFeSNDtI4Cho  
- 🔗 Pravin Mishra (LinkedIn): https://www.linkedin.com/in/pravin-mishra-aws-trainer/  
- 🏢 CloudAdvisory (LinkedIn): https://www.linkedin.com/company/thecloudadvisory/

---

*This submission is part of DevOps Micro Internship (DMI) — Agentic AI Track.*
