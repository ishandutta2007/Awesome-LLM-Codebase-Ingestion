![Awesome LLM Codebase Ingestion Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🧠 Awesome-LLM-Codebase-Ingestion

## 🚀 Top LLM Codebase Ingestion Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Repository-to-Prompt Packing, AST/Tree-Sitter Code Compression, Token Counting & Context Window Optimization*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / hosted web utilities** and **open-source projects** for **LLM Codebase Ingestion**. These tools transform local directories, Git repositories, pull requests, and documentation trees into structured, token-efficient Markdown, XML, or plain-text prompts—featuring `.gitignore` filtering, tiktoken/LLM token counting, Tree-sitter AST skeleton compression, secret redaction, and MCP server integration.

**Examples** include `gitingest.com`, Repomix, Repo2Txt, RepoPrompt, CodeWeaver, `files-to-prompt`, Code2Prompt, `uithub`, OneFileLLM, and Context7 (the category leaders and popular developer utilities).

**Open-source emphasis**: This section is heavily expanded with every major active project for CLI/Python/Rust repository packers (`gitingest`, `repomix`, `code2prompt`, `files-to-prompt`, `onefilellm`, `yek`, `repo2file`), Tree-sitter AST code map generators (`Aider RepoMap`, `tree-sitter`), and MCP codebase context servers — ideal for AI software engineers, prompt architects, and developers building coding agents.

🤝 Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents
- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)

## 📊 Sector Overview & Market Dynamics

The LLM codebase ingestion and context-engineering tooling sector is an emerging, high-growth niche within the broader **$5B+ AI developer tools market**, driven by the rapid adoption of AI coding assistants and agentic workflows. The sector is **moderately fragmented** rather than winner-take-all: while open-source CLI packers (`repomix`, `gitingest`, `code2prompt`) and MCP documentation servers (`Context7`) lead developer mindshare, dozens of specialized utilities coexist across local AST compression, secret redaction, and hosted web wrappers.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Context7 (`context7.com` by Upstash)](https://context7.com)** | Hosted documentation and codebase ingestion API and MCP server injecting up-to-date, version-specific library docs and code examples directly into AI coding editors. | **$10/seat/mo** (Pro); $30/user/mo (Teamspaces) | **$0 forever**: 1,000 API calls/mo (public libraries & MCP/CLI/REST API) | **>$1M ARR** ($11.9M total funding raised; Series A led by a16z & Earlybird) |
| **[Gitingest (`gitingest.com`)](https://gitingest.com)** | Instant web utility converting any public or private GitHub repository into a clean, prompt-friendly text digest by replacing `hub` with `ingest` in the URL. | **$0** (100% Free & Open Source, MIT) | **$0 forever**: Unlimited public repo digests (subject to public server rate limits; unlimited if self-hosted) | **Early-stage startup** (Coderamp; undisclosed seed/angel funding from Kima Ventures) |
| **[Repomix Web (`repomix.com`)](https://repomix.com)** | Hosted web interface and cloud companion for Repomix enabling browser-based repository packing into AI-optimized XML, Markdown, or JSON formats with token counts. | **$0** (100% Free & Open Source, MIT) | **$0 forever**: Unlimited browser-based & CLI repository packing | **Indie / Open-Source** (Undisclosed; community-maintained) |
| **[RepoPrompt](https://repoprompt.com)** | Native macOS AI context engineering workspace combining interactive file-tree selection, visual diff application, code maps, and MCP server tools for frontier LLMs. | **$0** (Free Community Edition; bring your own LLM API keys) | **$0 forever**: Full macOS app & MCP workflows free (external LLM API costs apply) | **Indie / Open-Source** (Undisclosed; transitioned from paid to free CE) |
| **[uithub (`uithub.com`)](https://uithub.com)** | URL-hack web service (`github.com` -> `uithub.com`) rendering entire GitHub repositories as clean, LLM-ready Markdown or JSON with file extension filters and max-token caps. | **$0** (Free developer utility) | **$0 forever**: Free public repo rendering & MCP/CLI access (GitHub auth/token limits apply for API) | **Indie / Solo Developer** (Created by Jan Wilmake; undisclosed) |
| **[Code2Prompt Web](https://code2prompt.dev)** | Hosted web companion for the Rust-based Code2Prompt engine generating structured Handlebars-templated prompts from GitHub URLs. | **$0** (100% Free & Open Source, MIT) | **$0 forever**: Unlimited codebase conversions, token counting & Handlebars templates | **Indie / Open-Source** (Undisclosed; community-maintained) |
| **[Repo2Txt (`https://simplebasedomain.com`)](https://simplebasedomain.com)** | Browser-based GitHub repository and local folder converter allowing developers to select specific file trees and export consolidated prompts with live token estimates. | **$0** (100% Free) | **$0 forever**: Unlimited file-tree selection & prompt exports (no sign-up required) | **Indie / Solo Developer** (Undisclosed) |
| **[CodeWeaver](https://codeweaver.dev)** | Cloud and CLI codebase intelligence platform indexing repositories into semantic and structural context graphs for AI coding assistants. | **$0** (Open-source / CLI) | **$0 forever**: Unlimited local/CLI codebase indexing | **Indie / Open-Source** (Undisclosed) |
| **[files-to-prompt (Hosted Web Wrappers)](https://simonwillison.net)** | Browser-based utilities inspired by Simon Willison's CLI tool for concatenating uploaded directories and repositories into single LLM-ready text blocks. | **$0** (100% Free & Open Source, Apache-2.0) | **$0 forever**: Unlimited directory concatenation & XML/text export | **Indie / Open-Source** (Undisclosed) |
| **[OneFileLLM (Web & Colab Runners)](https://github.com)** | Hosted notebook and web wrappers aggregating GitHub repos, issues, pull requests, ArXiv papers, and web docs into a single LLM context file. | **$0** (100% Free & Open Source, MIT) | **$0 forever**: Unlimited aggregation via Colab/local Python runners (Colab compute limits apply) | **Indie / Open-Source** (Undisclosed) |

## 🛠️ Open-Source GitHub Projects

*(Sorted by GitHub stars, descending)*

- **[Context7 (`upstash/context7`)](https://github.com/upstash/context7)** [![GitHub stars](https://img.shields.io/github/stars/upstash/context7?style=social&color=white)](https://github.com/upstash/context7/stargazers)  
  MIT-licensed MCP server and documentation ingestion engine fetching up-to-date, version-specific library docs and code examples directly into AI coding prompts.

- **[Aider RepoMap (`Aider-AI/aider`)](https://github.com/Aider-AI/aider)** [![GitHub stars](https://img.shields.io/github/stars/Aider-AI/aider?style=social&color=white)](https://github.com/Aider-AI/aider/stargazers)  
  Apache-2.0 AI pair-programming tool featuring a pioneering Tree-sitter + PageRank repository map generator that compresses entire codebases into high-signal symbol/signature graphs.

- **[Gitleaks (`gitleaks/gitleaks`)](https://github.com/gitleaks/gitleaks)** [![GitHub stars](https://img.shields.io/github/stars/gitleaks/gitleaks?style=social&color=white)](https://github.com/gitleaks/gitleaks/stargazers)  
  MIT-licensed secret-scanning CLI used in codebase ingestion pipelines to detect and strip API keys, `.env` secrets, and credentials before sending code to external LLMs.

- **[Repomix (`yamadashy/repomix`)](https://github.com/yamadashy/repomix)** [![GitHub stars](https://img.shields.io/github/stars/yamadashy/repomix?style=social&color=white)](https://github.com/yamadashy/repomix/stargazers)  
  MIT-licensed TypeScript/Node.js CLI tool packing entire repositories into AI-friendly XML, Markdown, or plain-text files with Tree-sitter code compression, Secretlint checks, and MCP server support.

- **[Tree-sitter (`tree-sitter/tree-sitter`)](https://github.com/tree-sitter/tree-sitter)** [![GitHub stars](https://img.shields.io/github/stars/tree-sitter/tree-sitter?style=social&color=white)](https://github.com/tree-sitter/tree-sitter/stargazers)  
  MIT-licensed incremental parsing system powering AST-based code compression, function signature extraction, and structural chunking across LLM codebase ingestion tools.

- **[tiktoken (`openai/tiktoken`)](https://github.com/openai/tiktoken)** [![GitHub stars](https://img.shields.io/github/stars/openai/tiktoken?style=social&color=white)](https://github.com/openai/tiktoken/stargazers)  
  MIT-licensed fast BPE tokenizer by OpenAI embedded across open-source codebase ingestion pipelines to enforce exact context-window budgets.

- **[ast-grep (`ast-grep/ast-grep`)](https://github.com/ast-grep/ast-grep)** [![GitHub stars](https://img.shields.io/github/stars/ast-grep/ast-grep?style=social&color=white)](https://github.com/ast-grep/ast-grep/stargazers)  
  MIT-licensed structural code search and AST rewriting CLI written in Rust, ideal for extracting targeted code patterns and symbols for LLM context windows.

- **[Gitingest (`coderamp-labs/gitingest`)](https://github.com/coderamp-labs/gitingest)** [![GitHub stars](https://img.shields.io/github/stars/coderamp-labs/gitingest?style=social&color=white)](https://github.com/coderamp-labs/gitingest/stargazers)  
  MIT-licensed Python CLI, library, and self-hostable web app turning any Git repository or local directory into a structured file-tree summary and concatenated text digest.

- **[Code2Prompt (`mufeedvh/code2prompt`)](https://github.com/mufeedvh/code2prompt)** [![GitHub stars](https://img.shields.io/github/stars/mufeedvh/code2prompt?style=social&color=white)](https://github.com/mufeedvh/code2prompt/stargazers)  
  MIT-licensed blazingly fast Rust CLI and Python SDK converting codebases into structured LLM prompts using customizable Handlebars templates, Git diff inclusion, and `tiktoken` counting.

- **[files-to-prompt (`simonw/files-to-prompt`)](https://github.com/simonw/files-to-prompt)** [![GitHub stars](https://img.shields.io/github/stars/simonw/files-to-prompt?style=social&color=white)](https://github.com/simonw/files-to-prompt/stargazers)  
  Apache-2.0 Python CLI utility by Simon Willison concatenating directories of files into a single prompt with optional Claude-optimized XML tags (`--cxml`) and extension filtering.

- **[Yek (`bodo-run/yek`)](https://github.com/bodo-run/yek)** [![GitHub stars](https://img.shields.io/github/stars/bodo-run/yek?style=social&color=white)](https://github.com/bodo-run/yek/stargazers)  
  MIT-licensed ultra-fast Rust tool serializing text-based repositories and directories for LLM consumption using Git commit history to prioritize the most recently active files within token budgets.

- **[OneFileLLM (`jimmc414/OneFileLLM`)](https://github.com/jimmc414/OneFileLLM)** [![GitHub stars](https://img.shields.io/github/stars/jimmc414/OneFileLLM?style=social&color=white)](https://github.com/jimmc414/OneFileLLM/stargazers)  
  MIT-licensed Python command-line tool aggregating local repositories, GitHub PRs/issues, Jupyter notebooks, academic papers, and documentation URLs into one clipboard-ready file.

- **[Secretlint (`secretlint/secretlint`)](https://github.com/secretlint/secretlint)** [![GitHub stars](https://img.shields.io/github/stars/secretlint/secretlint?style=social&color=white)](https://github.com/secretlint/secretlint/stargazers)  
  MIT-licensed pluggable linting tool integrated into repository packers (like Repomix) to prevent accidental credential leaks in generated LLM prompts.

- **[KitOps (`kitops-ml/kitops`)](https://github.com/kitops-ml/kitops)** [![GitHub stars](https://img.shields.io/github/stars/kitops-ml/kitops?style=social&color=white)](https://github.com/kitops-ml/kitops/stargazers)  
  Apache-2.0 open-source packaging and serialization utility for AI/ML projects, source trees, and metadata for reproducible context injection.

- **[Probe (`buger/probe`)](https://github.com/buger/probe)** [![GitHub stars](https://img.shields.io/github/stars/buger/probe?style=social&color=white)](https://github.com/buger/probe/stargazers)  
  MIT-licensed AI-friendly, Tree-sitter + ripgrep code search tool written in Rust designed specifically for LLM coding agents.

- **[codebase-digest (`kamilstanuch/codebase-digest`)](https://github.com/kamilstanuch/codebase-digest)** [![GitHub stars](https://img.shields.io/github/stars/kamilstanuch/codebase-digest?style=social&color=white)](https://github.com/kamilstanuch/codebase-digest/stargazers)  
  MIT-licensed Python CLI generating structured Markdown codebase digests, file trees, and token metrics.

- **[llm-context (`cyberchitta/llm-context.py`)](https://github.com/cyberchitta/llm-context.py)** [![GitHub stars](https://img.shields.io/github/stars/cyberchitta/llm-context.py?style=social&color=white)](https://github.com/cyberchitta/llm-context.py/stargazers)  
  Apache-2.0 Python rule-based codebase context selection tool with AST outline mode and clipboard/MCP integration.

**🧩 Frameworks for building custom systems**: Combine **Repomix / Gitingest / Code2Prompt** (for repository serialization) with **Tree-sitter / ast-grep** (for AST signature compression), **Gitleaks / Secretlint** (for automatic credential scrubbing), and **tiktoken** for a safe, high-signal codebase ingestion pipeline.

## 🤝 How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-LLM-Codebase-Ingestion&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-LLM-Codebase-Ingestion&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-LLM-Codebase-Ingestion**! 🙏 If you found this curated list helpful:
- ⭐ **Star** this repository
- 🍴 **Fork** it to customize or contribute
- 📢 **Share** it with fellow AI engineers and developers
- ☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**
