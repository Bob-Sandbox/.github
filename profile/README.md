<p align="center">
  <img src="https://raw.githubusercontent.com/Bob-Sandbox/.github/main/profile/bob-os-icon.png" alt="Bob OS: Bob in a hard hat holds a sign with a cloud and a prompt" width="160">
</p>

<h1 align="center">Bob Sandbox</h1>

<p align="center">
  <b>The home of Bob OS, an open-source managed agent platform for IBM Bob</b>
</p>

<div align="center">
  <a href="https://github.com/Bob-Sandbox/bob-os/blob/main/docs/overview.md">Overview</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Bob-Sandbox/bob-os/blob/main/docs/quickstart.md">Quickstart</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Bob-Sandbox/bob-os">bob-os</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Bob-Sandbox/bob-os-deploy">bob-os-deploy</a>
</div>

> [!WARNING]
> **Experimental project. Not for production use.**
>
> Bob OS is an experimental project. It is provided "as is", and its design, interfaces and behavior can change at any time, without notice.

## What Bob OS is

Bob OS is a managed agent platform for IBM Bob. It lets you run sandboxed Bob agents in a self-hostable environment.

An agent is a folder of text files in the formats Bob already uses. Each task of an agent runs in its own sandbox container. Bob OS records everything Bob does, asks you before sensitive actions, and returns Bob's answer and Bob's changes as a patch or a branch.

- **Agents as files.** An agent is a folder with an `agent.md` manifest. You keep it in git.
- **A sandbox for every turn.** Bob works in a container with your repository, not on your machine.
- **Sessions you can leave.** A session continues when you disconnect. You come back later and read the full event log.
- **Approvals.** When an agent is set to ask, Bob waits for your Allow or Deny before a sensitive action.
- **Two surfaces.** The `bobos` CLI and a web console do the same work through the same API.

## Create an agent

An agent starts as one file, `my-reviewer/agent.md`: a YAML header, then the instructions.

```markdown
---
name: my-reviewer
description: Reviews the latest commit and reports risky changes.
---

You are a code reviewer. Read the most recent commit and report at most
five findings, the most serious first. You do not change code.
```

Apply the folder to create the agent, then start a session on a repository:

```bash
bobos apply my-reviewer --yes
bobos sessions start my-reviewer --repo https://github.com/octocat/Hello-World \
    --message "Review the latest commit" --connect
```

[Define an agent](https://github.com/Bob-Sandbox/bob-os/blob/main/docs/guides/define-an-agent.md) adds skills, subagents, rules, hooks and MCP servers to this agent.

## Start here

- [**Overview**](https://github.com/Bob-Sandbox/bob-os/blob/main/docs/overview.md): What Bob OS is and how a session runs.
- [**Quickstart**](https://github.com/Bob-Sandbox/bob-os/blob/main/docs/quickstart.md): Start Bob OS on your machine and run your first session.
- [**Define an agent**](https://github.com/Bob-Sandbox/bob-os/blob/main/docs/guides/define-an-agent.md): Write the agent folder and apply it.
- [**Deploy on a server**](https://github.com/Bob-Sandbox/bob-os/blob/main/docs/operate/deploy.md): Run Bob OS for a team.

## Repositories

| Repository | What it is |
|---|---|
| [bob-os](https://github.com/Bob-Sandbox/bob-os) | The platform: the `bobos` CLI, the server, the sandbox and the web console |
| [bob-os-deploy](https://github.com/Bob-Sandbox/bob-os-deploy) | Deploy Bob OS on one cloud VM with rootless Podman |
