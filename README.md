# qnsqy-cbom for AI agents

**Ask your AI agent where classical cryptography is being used in your systems, and what to use instead.**

This plugin teaches an AI agent to work with [qnsqy-cbom](https://github.com/quantumsequrity/qnsqy-cbom), the open-source CBOM tool of Quantum Sequrity. The agent scans a folder on your device, explains each finding with the file and the line, writes a Cryptography Bill of Materials (CBOM) in CycloneDX, and makes a plan for the move to post-quantum cryptography such as ML-KEM, ML-DSA and SLH-DSA.

## 1. What you need

* **The program:** [qnsqy-cbom](https://github.com/quantumsequrity/qnsqy-cbom#install), on Linux, on 64-bit Intel, AMD and ARM. You install it yourself, once.
* **This plugin:** in Claude Code, `/plugin install qnsqy-cbom --marketplace quantumsequrity/qnsqy-cbom-plugin`. For Codex, Gemini CLI and Antigravity: [how to add it](https://github.com/quantumsequrity/qnsqy-cbom/blob/main/docs/AI-AGENTS.md#the-plugin). Any other agent that reads skills can use the folder [`skills/qnsqy-cbom`](skills/qnsqy-cbom).

## 2. Ask

* "Scan this project. Where is classical cryptography being used?"
* "Which findings are broken today, without a quantum computer? Show the file and the line."
* "Make a migration plan. Our data has to stay secret for 10 years, and the migration takes 3 years."
* "Is every algorithm here on the CNSA 2.0 list?"
* "Compare last month's CBOM with today's. What is new?"

## What the plugin runs, sends and fetches

* **Runs:** the plugin itself holds only instructions: one skill, without scripts or hooks. The agent runs the program `qnsqy-cbom` that you installed. It reads the files that you name and changes nothing in them. Results are written as new files, and a file that exists is not replaced.
* **Sends:** nothing. The program opens no network connection, has no account and no usage counter. What the agent reads of a report goes to the provider of your agent, like everything else that you work on with it. A report names files, algorithms, and names in certificates. It never holds key material.
* **Fetches:** nothing. The plugin does not install or update the program.

## Help

Questions and problems: [issues](https://github.com/quantumsequrity/qnsqy-cbom/issues) or support@quantumsequrity.com. Security: security@quantumsequrity.com. [Privacy](PRIVACY.md).

Apache-2.0
