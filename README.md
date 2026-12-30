# qnsqy-cbom for AI agents

**qnsqy-cbom is an open-source plugin (Apache 2.0 license) that finds where classical cryptography is used in your project and names the NIST standardized algorithm to move to.**

It is made by Quantum Sequrity and gives your AI agent one skill. With it the agent reads the files of your project, shows each place where cryptography is used with the file and the line, and says what to use instead: ML-KEM, ML-DSA, SLH-DSA, or a current cipher or hash. It makes a plan for the migration, and it writes a Cryptography Bill of Materials (CBOM) in CycloneDX when you ask for the file.

## How to use it

Ask in an open project:

* "Show where classical cryptography is being used in this project."
* "What is weak today, without a quantum computer? Show the file and the line."
* "We need a migration plan. Our data has to stay secret for 10 years, and the migration takes 3 years."
* "Is every algorithm here on the CNSA 2.0 list?"
* "I need the CBOM of this project as a new file."
* "What is new since the CBOM of last month?"

An answer can look like this:

```text
Weak today
  infra/web-server, line 10         TLS 1.0, a retired version. Use TLS 1.3 (RFC 8996).
Secrecy that a quantum computer breaks
  infra/web-server, line 12         X25519, a key exchange. Move to ML-KEM (FIPS 203),
                                    alone or in the hybrid X25519MLKEM768.
Signatures that a quantum computer breaks
  src/orders/receipt.ts, line 42    RSA-2048, a signature. Move to ML-DSA (FIPS 204)
                                    or SLH-DSA (FIPS 205).
```

The folder [skills/qnsqy-cbom](skills/qnsqy-cbom) has the common form of agent skills: one skill file and its pages of reference.

## Add it to Codex

Two commands in a terminal add the plugin. They need Git and a current version of the Codex CLI.

```bash
codex plugin marketplace add quantumsequrity/qnsqy-cbom-plugin
codex plugin add qnsqy-cbom@qnsqy-cbom
```

The first one lets Codex fetch this repository, and the second one adds the plugin. Then start a new Codex session in your project and name the skill in your question, for example, "Use the skill qnsqy-cbom and show where classical cryptography is being used in this project."

## What it covers

Text files: program code, settings, certificates, lists of dependencies and documents. Of the hidden files and folders, only the pipelines that test and deliver the project, such as GitHub Actions. Files that are not text, such as compiled programs and archives, need another way, and the answer names them when they turn up. A result is a list of what the files say. It is not a certification.

## What the plugin runs, changes, sends and fetches

* **Runs:** nothing. The plugin is text and nothing else: one skill with three pages of reference. The agent works with its own tools for searching and reading files.
* **Changes:** nothing in your files. The agent writes a file only when you ask for one, under a new name in the place that you choose.
* **Sends:** nothing to us. What the agent reads goes to the provider of your agent, like everything else that you work on with it. The skill tells the agent to leave private keys, password stores, files with environment variables and other files with secrets closed, and to write down their names only. It also tells the agent to let a search in other files show only the matched words, and not to read lines whose name says that they hold a secret.
* **Fetches:** nothing.

## When something is not right

* **The agent does not use the skill:** name it in your question, for example "Use the skill qnsqy-cbom and look at this project."
* **The project is large:** name one folder, and after it the next one.
* **A finding looks wrong:** ask the agent to explain what the place does.

Questions and problems: [issues](https://github.com/quantumsequrity/qnsqy-cbom-plugin/issues) or support@quantumsequrity.com. Security: security@quantumsequrity.com. [Privacy](PRIVACY.md).

## The sources of the rules

The rules come from the standards of NIST, the NSA and the IETF. The page [what to use instead](skills/qnsqy-cbom/references/what-to-use-instead.md) names its sources.

## License

This plugin is open source, under the [Apache License 2.0](LICENSE). The license covers the whole plugin: the skill, its pages of reference and all other files of this repository.
