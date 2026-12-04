# Mission Ready:  A Nonprofit GRC Toolkit

A collection of free, privacy-first governance, risk, and compliance (GRC) tools built for small nonprofits. Each tool lives in its own repository and is linked here as a Git submodule.

All tools are mapped to the **CIS Critical Security Controls v8.1 (Implementation Group 1)** and the **NIST Cybersecurity Framework (CSF) 2.0**, and run entirely in your browser — nothing is saved or sent online.

## Tools

| Tool | Description |
|------|-------------|
| [nonprofit&#8209;policy&#8209;builder](https://github.com/SBecraft/nonprofit-policy-builder) | Creates tailored security policies and forms for small nonprofits. Use it online or download it to run on your own computer. |
| [nonprofit&#8209;cyber&#8209;report](https://github.com/SBecraft/nonprofit-cyber-report) | Turns technical cybersecurity findings into plain-language risk ratings and a printable board report. |

## Getting Started

Clone the toolkit with all tools included:

```bash
git clone --recurse-submodules https://github.com/SBecraft/nonprofit-grc-toolkit.git
```

Already cloned without submodules?

```bash
git submodule update --init --recursive
```

Pull the latest version of every tool:

```bash
git submodule update --remote --merge
```
