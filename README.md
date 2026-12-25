# Hi, I'm PyGuru

**Product Verification Engineer · Electronic Design Automation (EDA)**

I build Python tools to evaluate AI agents in chip design workflows. My goal is to give engineers a way to replay a failure, inspect the evidence, and tell whether the next agent did better.

![Python](https://img.shields.io/badge/Python-306998?style=flat-square&logo=python&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-075985?style=flat-square&logo=pytest&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2355AB?style=flat-square&logo=githubactions&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-344154?style=flat-square&logo=opentelemetry&logoColor=white)

## Who verifies the agent?

An agent reports **“all tests passed.”** The last test command exited with **code 1**. Which result makes it into the release report?

[**Agent Evaluation Harness**](https://github.com/PyCodeGuru/agent-evaluation-harness) flags that contradiction. It reads execution traces, distinguishes missing evidence from failed checks, and compares runs against a baseline.

[Try the demo](https://cheng-dev.loc.cc/agent-evaluation-harness/) · [Read the evaluation rules](https://github.com/PyCodeGuru/agent-evaluation-harness/blob/main/docs/methodology.md)

**What I’m exploring next** · How can we reproduce a failure when one agent runs a simulation, another interprets the log, and a third writes the verdict?

## Tools I use to learn

I learn by rebuilding the smallest part of a system that explains how it works. I automate the repetitive parts so I can spend more time running experiments.

- **[x2doc](https://github.com/PyCodeGuru/x2doc)** saves X articles as local Markdown, PDFs, and images for close reading.
- **[Project Lab](https://github.com/PyCodeGuru/project-lab)** is where I trace code paths and test ideas with minimal reproductions.

[Writing in Chinese](https://cheng-dev.loc.cc/) · [Python 第一课](https://cheng-dev.loc.cc/2024/09/27/Python第一课/) · [十分钟学会 Markdown 语法](https://cheng-dev.loc.cc/2024/09/24/十分钟学会Markdown语法/)
