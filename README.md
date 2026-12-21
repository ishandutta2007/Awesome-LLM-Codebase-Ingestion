# Awesome-LLM-Codebase-Ingestion

# Top LLM Codebase Ingestion Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Repository-to-Prompt Packing, AST/Tree-Sitter Code Compression, Token Counting & Context Window Optimization*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms / hosted web utilities** and **open-source projects** for **LLM Codebase Ingestion**. These tools transform local directories, Git repositories, pull requests, and documentation trees into structured, token-efficient Markdown, XML, or plain-text prompts—featuring `.gitignore` filtering, tiktoken/LLM token counting, Tree-sitter AST skeleton compression, secret redaction, and MCP server integration.

**Examples** include `gitingest.com`, Repomix, Repo2Txt, RepoPrompt, CodeWeaver, `files-to-prompt`, Code2Prompt, `uithub`, OneFileLLM, and Context7 (the category leaders and popular developer utilities). 

**Open-source emphasis**: This section is heavily expanded with every major active project for CLI/Python/Rust repository packers (`gitingest`, `repomix`, `code2prompt`, `files-to-prompt`, `onefilellm`, `yek`, `repo2file`), Tree-sitter AST code map generators (`Aider RepoMap`, `tree-sitter`), and MCP codebase context servers — ideal for AI software engineers, prompt architects, and developers building coding agents.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Gitingest (`gitingest.com`)](https://gitingest.com)**  
  Instant web utility converting any public or private GitHub repository into a clean, prompt-friendly text digest by replacing `hub` with `ingest` in the URL.

- **[Repomix Web (`repomix.com`)](https://repomix.com)**  
  Hosted web interface and cloud companion for Repomix enabling browser-based repository packing into AI-optimized XML, Markdown, or JSON formats with token counts.

- **[Repo2Txt (`https://simplebasedomain.com`)](https://simplebasedomain.com)**  
  Browser-based GitHub repository and local folder converter allowing developers to select specific file trees and export consolidated prompts with live token estimates.

- **[RepoPrompt](https://repoprompt.com)**  
  Native macOS AI context engineering workspace combining interactive file-tree selection, visual diff application, code maps, and MCP server tools for frontier LLMs.

- **[CodeWeaver](https://codeweaver.dev)**  
  Cloud and CLI codebase intelligence platform indexing repositories into semantic and structural context graphs for AI coding assistants.

- **[files-to-prompt (Hosted Web Wrappers)](https://simonwillison.net)**  
  Browser-based utilities inspired by Simon Willison's CLI tool for concatenating uploaded directories and repositories into single LLM-ready text blocks.

- **[Code2Prompt Web](https://code2prompt.dev)**  
  Hosted web companion for the Rust-based Code2Prompt engine generating structured Handlebars-templated prompts from GitHub URLs.

- **[uithub (`uithub.com`)](https://uithub.com)**  
  URL-hack web service (`github.com` -> `uithub.com`) rendering entire GitHub repositories as clean, LLM-ready Markdown or JSON with file extension filters and max-token caps.

- **[OneFileLLM (Web & Colab Runners)](https://github.com)**  
  Hosted notebook and web wrappers aggregating GitHub repos, issues, pull requests, ArXiv papers, and web docs into a single LLM context file.

- **[Context7 (`context7.com` by Upstash)](https://context7.com)**  
  Hosted documentation and codebase ingestion API and MCP server injecting up-to-date, version-specific library docs and code examples directly into AI coding editors.

## Open-Source GitHub Projects

- **[Gitingest (`coderamp-labs/gitingest`)](https://github.com)**  
  MIT-licensed Python CLI, library, and self-hostable web app turning any Git repository or local directory into a structured file-tree summary and concatenated text digest.

- **[Repomix (`yamadashy/repomix`)](https://github.com)**  
  MIT-licensed TypeScript/Node.js CLI tool packing entire repositories into AI-friendly XML, Markdown, or plain-text files with Tree-sitter code compression, Secretlint checks, and MCP server support.

- **[Code2Prompt (`mufeedvh/code2prompt`)](https://github.com)**  
  MIT-licensed blazingly fast Rust CLI and Python SDK converting codebases into structured LLM prompts using customizable Handlebars templates, Git diff inclusion, and `tiktoken` counting.

- **[files-to-prompt (`simonw/files-to-prompt`)](https://github.com)**  
  Apache-2.0 Python CLI utility by Simon Willison concatenating directories of files into a single prompt with optional Claude-optimized XML tags (`--cxml`) and extension filtering.

- **[OneFileLLM (`jimmc414/OneFileLLM`)](https://github.com)**  
  MIT-licensed Python command-line tool aggregating local repositories, GitHub PRs/issues, Jupyter notebooks, academic papers, and documentation URLs into one clipboard-ready file.

- **[Yek (`bodo-run/yek`)](https://github.com)**  
  MIT-licensed ultra-fast Rust tool serializing text-based repositories and directories for LLM consumption using Git commit history to prioritize the most recently active files within token budgets.

- **[Aider RepoMap (`Aider-AI/aider`)](https://github.com)**  
  Apache-2.0 AI pair-programming tool featuring a pioneering Tree-sitter + PageRank repository map generator that compresses entire codebases into high-signal symbol/signature graphs.

- **[KitOps (`kitops-ml/kitops`) & RepoPack Tools](https://github.com)**  
  Open-source codebase serialization utilities packaging source trees, dependency manifests, and AST metadata for reproducible LLM context injection.

- **[Tree-sitter (`tree-sitter/tree-sitter`)](https://github.com)**  
  MIT-licensed incremental parsing system powering modern open-source codebase ingestion tools to strip function bodies while preserving class/method signatures and docstrings.

- **[CodeContext / MCP Filesystem & Git Servers (`modelcontextprotocol/servers`)](https://github.com)**  
  Official open-source Model Context Protocol (MCP) reference servers giving Claude, Cursor, and autonomous agents structured read/search access to local Git repositories.

- **[ChunkHound (`ofriw/chunkhound`)](https://github.com)**  
  Open-source local-first semantic and AST-aware codebase indexer using Tree-sitter and DuckDB/LanceDB to serve multi-hop code context to AI assistants via MCP.

- **[Sourcegraph Cody Context / Zoekt (`sourcegraph/zoekt`)](https://github.com)**  
  Apache-2.0 fast trigram-based code search engine written in Go used to index and retrieve relevant slices of massive monorepos for LLM context windows.

- **[gpt-repository-loader (`mpoon/gpt-repository-loader`)](https://github.com)**  
  MIT-licensed lightweight Python utility converting Git repositories into clean text files while respecting `.gptignore` and `.gitignore` rules.

- **[ai-digest (`khromov/ai-digest`)](https://github.com)**  
  MIT-licensed zero-config Node.js CLI aggregating codebases into a single Markdown file with automated binary exclusion, token estimation, and directory tree headers.

- **[Repo2File (`artkulak/repo2file`)](https://github.com)**  
  Open-source Python tool and web UI converting GitHub repositories and local projects into clean text files with smart filtering and token limit splitting.

- **[CodeCharta & ast-grep (`ast-grep/ast-grep`)](https://github.com)**  
  MIT-licensed Rust structural code search and AST matching CLI enabling surgical extraction of relevant functions, types, and API usages for LLM prompts.

- **[tiktoken (`openai/tiktoken`)](https://github.com)**  
  MIT-licensed fast BPE tokenizer by OpenAI embedded across open-source codebase ingestion pipelines to enforce exact context-window budgets.

### Additional Strong Open-Source Options

- **[dump-repo / codebase-digest (`kamilstanuch/codebase-digest`)](https://github.com)** for a Python CLI generating structured Markdown codebase digests, file trees, and token metrics.
- **[Context-Packer / llm-context (`cyberchitta/llm-context.py`)](https://github.com)** for smart Python rule-based codebase context selection with AST outline mode and clipboard/MCP integration.
- **[Probe (`buger/probe`)](https://github.com)** for an AI-friendly, Tree-sitter + ripgrep code search tool written in Rust designed specifically for LLM coding agents.
- **[Repopack / Git2GPT](https://github.com)** for lightweight shell and Python scripts bundling Git diffs, commit logs, and source files for code review prompts.
- **[Secretlint (`secretlint/secretlint`) & Gitleaks (`gitleaks/gitleaks`)](https://github.com)** for scanning packed repository digests to strip API keys, `.env` secrets, and credentials before sending code to external LLMs.

**Frameworks for building custom systems**: Combine **Repomix / Gitingest / Code2Prompt** (for repository serialization) with **Tree-sitter / ast-grep** (for AST signature compression), **Gitleaks / Secretlint** (for automatic credential scrubbing), and **tiktoken** for a safe, high-signal codebase ingestion pipeline.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
