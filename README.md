# qnsqy-cbom for AI agents

**Ask your AI agent where classical cryptography is being used in your systems, and what to use instead.**

This plugin teaches an AI agent to work with [qnsqy-cbom](https://github.com/quantumsequrity/qnsqy-cbom), the open-source CBOM tool of Quantum Sequrity. The agent scans a folder on your device, explains each finding with the file and the line, writes a Cryptography Bill of Materials (CBOM) in CycloneDX, and makes a plan for the move to post-quantum cryptography such as ML-KEM, ML-DSA and SLH-DSA.

## 1. Install the program

qnsqy-cbom runs on Linux, on 64-bit Intel, AMD and ARM. The shortest way, with Node.js 18 or newer:

```sh
npm install --global qnsqy-cbom
```

There are also packages for apt, dnf, zypper and Homebrew: [all ways to install it](https://github.com/quantumsequrity/qnsqy-cbom#install).

## 2. Add the plugin to your agent

| Agent | Commands |
|---|---|
| Claude Code | `claude plugin marketplace add quantumsequrity/qnsqy-cbom-plugin`<br>`claude plugin install qnsqy-cbom@qnsqy-cbom` |
| Codex | `codex plugin marketplace add quantumsequrity/qnsqy-cbom-plugin`<br>`codex plugin add qnsqy-cbom@qnsqy-cbom` |
| Gemini CLI | `gemini extensions install https://github.com/quantumsequrity/qnsqy-cbom-plugin` |
| Antigravity | `agy plugin install https://github.com/quantumsequrity/qnsqy-cbom-plugin` |

Any other agent that reads skills can use the folder [`skills/qnsqy-cbom`](skills/qnsqy-cbom).

## 3. Ask

* "Scan this project. Where is classical cryptography being used?"
* "Which findings are broken today, without a quantum computer? Show the file and the line."
* "Make a migration plan. Our data has to stay secret for 10 years, and the migration takes 3 years."
* "Is every algorithm here on the CNSA 2.0 list?"
* "Compare last month's CBOM with today's. What is new?"

## The tools inside the program

qnsqy-cbom also has a server for AI agents (MCP) built in. With it the agent can read only the folder that you name, and nothing else. This is optional:

```sh
claude mcp add qnsqy-cbom -- qnsqy-cbom mcp --root /srv/app
codex mcp add qnsqy-cbom -- qnsqy-cbom mcp --root /srv/app
```

[More about the server, and the settings for other agents](https://github.com/quantumsequrity/qnsqy-cbom/blob/main/docs/AI-AGENTS.md)

## What the plugin runs, sends and fetches

* **Runs:** the plugin itself holds only instructions: one skill, without scripts or hooks. The agent runs the program `qnsqy-cbom` that you installed. It reads the files that you name and changes nothing in them. Results are written as new files, and a file that exists is not replaced.
* **Sends:** nothing. The program opens no network connection, has no account and no usage counter. What the agent reads of a report goes to the provider of your agent, like everything else that you work on with it. A report names files, algorithms, and names in certificates. It never holds key material.
* **Fetches:** nothing. The plugin does not install or update the program.

## Help

Questions and problems: [issues](https://github.com/quantumsequrity/qnsqy-cbom/issues) or support@quantumsequrity.com. Security: security@quantumsequrity.com. [Privacy](https://quantumsequrity.com/privacy).

Apache-2.0
