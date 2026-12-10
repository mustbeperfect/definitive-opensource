
<table align="center">
    <tr>
    <td>🌍 v0.8.5-beta</td>
    </tr>
</table>

<h1 align="center">[ SelfHosted ] </h1>
<p align="center">Filtered for selfhosted apps</p>

<p align="center"><code>Status: Active</code> - <code>Projects: 223</code></p>

> [!TIP]
> This list is EXCLUSIVELY for apps that you use directly such as desktop apps, selfhosted apps, and command line utilities. Developer facing tools like languages, frameworks, and libraries are excluded. 

> [!NOTE]
> This project is currently in the process of a complete architectural redesign and code rewrite. A lot of things have been iterated on and tacked on over the last year. I now have a good idea of how I want the list to function so I feel it's a good time for this. The 1.0 release of this project will likely come after this and the web client are complete.

##

<h4 align="center">
  <a href="https://github.com/mustbeperfect/definitive-opensource/blob/main/README.md">Main / All</a>
  <span> · </span>
  <a href="https://github.com/mustbeperfect/definitive-opensource/blob/main/resources/readmes/windows.md">Windows</a>
  <span> · </span>
  <a href="https://github.com/mustbeperfect/definitive-opensource/blob/main/resources/readmes/macos.md">MacOS</a>
  <span> · </span>
  <a href="https://github.com/mustbeperfect/definitive-opensource/blob/main/resources/readmes/linux.md">Linux</a>
  <span> · </span>
  <b>[ SelfHosted ]</b>
</h4>

##

**Our Goal -** There's plenty of awesome lists on GitHub, many focusing on open source specifically. However I've found them including many long-deprecated apps, cluttered with smaller projects on the verge of extinction, or missing a lot of modern open source projects. 

This list aims to serve as a single centralized location for the best of open source, characterized by a solid user base, solid set of contributors, visible long term growth, and overall product quality. 

<details>
  <summary><b>More Information</b></summary><br />
  Definitive-opensource aims to consolidate only the best open source projects. Our guidelines include strict minimum requirements and additional research for vetting. For a project to pass it's likely popular enough to survive far into the future, however we continously monitor projects on the list and remove anything that no longer fits the criteria. 
  <p>&nbsp;</p>
  It is a fundamental goal for this list to be as neutral as possible and simply present options, not persuade or redact, regardless of the maintainer's opinion. Projects that fit the criteria, which by passing will inherently be used by thousands to millions, are put on the list. This list is "curated" - not relative to opinion but statistics and facts.
  <p>&nbsp;</p>
  Although the list is called definitive, in this context it doesn't quite mean the implied dictionary definition of finality. This project can only survive and thrive through continuous contributions by the community, as this list is, in itself, open source. 
</details>

<details>
  <summary><b>How The List Works</b></summary><br />

  Definitive-opensource was initially a single markdown file that was edited directly. However, as the list scaled, this manual approach proved cumbersome and limited. Additionally, as popularity increased, we recieved many requests for README's of individual platforms - something that would be not be realistic to do manually.
  <p>&nbsp;</p>
  As of v0.6.2-beta, the project was fundamentally re-made. Categories and applications were put in categories.json and applications.json, respectively. Python scripts were made to generate one main list and more platform-specific lists. This was paired with GitHub actions to run the scripts when any changes were made. This opened up a world of possibilies, making refactoring the list format far easier whilst eliminating typos. 
  <p>&nbsp;</p>
  This list aims to stand in the middle ground between human input and automation. Mostly automated websites exist for finding open source projects, but statistics alone fails to encompass the complete picture. This list has scripts to automate markdown formatting, updating stats, and finding potentially abandoned projects. However, the actual processes of choosing which projects make it onto the list, which ones should be removed, and what tags to assign are controlled entirely by humans. 
</details>

<details>
  <summary><b>Project Status</b></summary><br />

```css
Active - Active Development
```
```
Incremental - Minor Updates
```
```
Maintenance - Critical Fixes
```
```
Idle - Temporarily Paused
```
```
Abandoned - Development Halted
```
</details>

## Tags

### Alerts
`🟡` `🟠` `🔴` `⭕` - Security incident **(Minor, Moderate, Major, Critical)**

`🚫` - Potentially abandoned

`🔒` - Closed development model

`🛑` - Development paused

`⏳` - Development slowed

`⚠️` - Restrictive license

`🏦` - Corporate influence

`💰` - Commercial

`🧪` - Experimental (Pre-Alpha)

`🚧` - Critically unstable/buggy

`❌` - On watch for removal

`🤖` - Excessive AI Usage

### Highlights
`💥` - Disruptive

`🌍` - Influential

`🌟` - Pioneering

`💡` - Innovative

<!--

### Awards (At 10k Stars)
`🏆` - Crown of open source

`🥈` - Second

`🥉` - Third

-->

### Platforms
`Cross` - Cross-platform (MacOS, Windows, Linux)

`Mobile` - Android and IOS

`Windows`, `MacOS`, `Linux`, `Android`, `IOS`, `SelfHost`, `Web (Cloud)`, `VSCode`, `JetBrains`, `Chromium`, `Firefox`,  `N/A`

### Properties
`CLI+` - CLI in addition to GUI

`TUI` - Terminal user interface

`Manual` - Installation with pip, npm, cargo, building from source

`Web UI` - For desktop apps with a web ui (selfhosted implies a web-ui)

`CLI`, `Plugin`, `Extension`

> [!NOTE]
> Cross, MacOS, Linux, and Windows tags, by default, imply that the app ships as a binary (EX: exe, dmg) unless they are accompanied by the `manual` tag that indicates another runtime or installation method. The same goes for `SelfHost`, which by default, implies the app can be installed via Docker.

## Table of Contents

<details>
  <summary><b>Alphabetical</b></summary> <br />

- [AD Blocker](#ad-blocker)
- [Agent](#agent)
- [AI Image GUI](#ai-image-gui)
- [AI Utilities](#ai-utilities)
- [All In One](#all-in-one)
- [Antivirus](#antivirus)
- [Archiving](#archiving)
- [Arr](#arr)
- [Assistant](#assistant)
- [Audio Player](#audio-player)
- [Authentication](#authentication)
- [Automation](#automation)
- [Autonomy](#autonomy)
- [Backup](#backup)
- [Bookmark Manager](#bookmark-manager)
- [Browser](#browser)
- [Calendar](#calendar)
- [Canvas](#canvas)
- [Code Assistant](#code-assistant)
- [Code Editor](#code-editor)
- [Collaboration](#collaboration)
- [Container Management](#container-management)
- [Containers](#containers)
- [Control](#control)
- [Dashboard](#dashboard)
- [Dev Tools](#dev-tools)
- [Diagrams](#diagrams)
- [Discord Client](#discord-client)
- [Document Editor](#document-editor)
- [Document Management](#document-management)
- [Document Modifier](#document-modifier)
- [Download Manager](#download-manager)
- [File Manager](#file-manager)
- [File Sharing](#file-sharing)
- [Finance](#finance)
- [Firewall](#firewall)
- [Game Launcher](#game-launcher)
- [Git Hosting](#git-hosting)
- [Graphics](#graphics)
- [Home Automation](#home-automation)
- [Home Server](#home-server)
- [Information Processing](#information-processing)
- [Journal](#journal)
- [LLM GUI](#llm-gui)
- [Mail](#mail)
- [Manager](#manager)
- [Mapping](#mapping)
- [Markdown Editor](#markdown-editor)
- [Media Downloader](#media-downloader)
- [Media Management](#media-management)
- [Miscellaneous](#miscellaneous)
- [Model Tools](#model-tools)
- [Network](#network)
- [Note Taking](#note-taking)
- [Office Suite](#office-suite)
- [Password Manager](#password-manager)
- [Project Management](#project-management)
- [Proofreading](#proofreading)
- [RAG](#rag)
- [Reading](#reading)
- [Research](#research)
- [RSS Manager](#rss-manager)
- [RSS Reader](#rss-reader)
- [Search Engine](#search-engine)
- [Server Management](#server-management)
- [Spreadsheet](#spreadsheet)
- [Storage](#storage)
- [Surveillance](#surveillance)
- [System Monitoring](#system-monitoring)
- [Task Management](#task-management)
- [Text Editor](#text-editor)
- [Time Management](#time-management)
- [Tools](#tools)
- [Transcription](#transcription)
- [Uncategorized](#uncategorized)
- [VPN](#vpn)
- [Wiki](#wiki)

</details>

<details open>
  <summary><b>Categorized</b></summary> <br />

- Artificial Intelligence (AI)
    - [Agent](#agent)
    - [AI Image GUI](#ai-image-gui)
    - [AI Utilities](#ai-utilities)
    - [All In One](#all-in-one)
    - [Assistant](#assistant)
    - [Information Processing](#information-processing)
    - [LLM GUI](#llm-gui)
    - [Manager](#manager)
    - [Model Tools](#model-tools)
    - [RAG](#rag)
    - [Research](#research)
- Communication
    - [Collaboration](#collaboration)
    - [Discord Client](#discord-client)
    - [Mail](#mail)
- Data
    - [Backup](#backup)
    - [Storage](#storage)
- Development
    - [Code Assistant](#code-assistant)
    - [Code Editor](#code-editor)
    - [Dev Tools](#dev-tools)
    - [Git Hosting](#git-hosting)
- Entertainment
    - [Game Launcher](#game-launcher)
- Information
    - [RSS Manager](#rss-manager)
    - [RSS Reader](#rss-reader)
- Internet
    - [Browser](#browser)
    - [Download Manager](#download-manager)
    - [Network](#network)
    - [Search Engine](#search-engine)
- Media
    - [Audio Player](#audio-player)
    - [Canvas](#canvas)
    - [Diagrams](#diagrams)
    - [Graphics](#graphics)
    - [Media Downloader](#media-downloader)
- Organization
    - [Bookmark Manager](#bookmark-manager)
    - [Document Management](#document-management)
- Productivity
    - [Calendar](#calendar)
    - [Document Modifier](#document-modifier)
    - [Finance](#finance)
    - [Project Management](#project-management)
    - [Task Management](#task-management)
    - [Time Management](#time-management)
- Security/Privacy
    - [AD Blocker](#ad-blocker)
    - [Antivirus](#antivirus)
    - [Authentication](#authentication)
    - [Firewall](#firewall)
    - [Password Manager](#password-manager)
    - [VPN](#vpn)
- Server
    - [Arr](#arr)
    - [Dashboard](#dashboard)
    - [Home Automation](#home-automation)
    - [Home Server](#home-server)
    - [Media Management](#media-management)
    - [Server Management](#server-management)
    - [Surveillance](#surveillance)
- STEM
    - [Autonomy](#autonomy)
    - [Control](#control)
- Text
    - [Document Editor](#document-editor)
    - [Journal](#journal)
    - [Markdown Editor](#markdown-editor)
    - [Note Taking](#note-taking)
    - [Office Suite](#office-suite)
    - [Proofreading](#proofreading)
    - [Reading](#reading)
    - [Spreadsheet](#spreadsheet)
    - [Text Editor](#text-editor)
    - [Wiki](#wiki)
- Utilities
    - [Archiving](#archiving)
    - [Automation](#automation)
    - [Container Management](#container-management)
    - [Containers](#containers)
    - [File Manager](#file-manager)
    - [File Sharing](#file-sharing)
    - [System Monitoring](#system-monitoring)
    - [Tools](#tools)
    - [Transcription](#transcription)
- Other
    - [Mapping](#mapping)
    - [Miscellaneous](#miscellaneous)
    - [Uncategorized](#uncategorized)
- [Removed Projects](#removed-projects)
- [FAQ](#faq)
- [Honorable Mentions of Closed-Source Software](#honorable-mentions-of-closed-source-software)
</details>

# Artificial Intelligence (AI) - [Go to top](#table-of-contents)

### Agent

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [AutoGPT](https://github.com/Significant-Gravitas/AutoGPT) | AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access. | `SelfHost` | **188.4k** |
| [Huginn](https://github.com/huginn/huginn) | Create agents that monitor and act on your behalf.  Your agents are standing by! | `SelfHost` | **50.8k** |
| [Telegraf](https://github.com/influxdata/telegraf) `CLI+` | Agent for collecting, processing, aggregating, and writing metrics, logs, and other arbitrary data. | `Cross` `SelfHost` | **17.9k** |
| [TEN](https://github.com/TEN-framework/ten-framework) | Open-source framework for conversational voice AI agents | `SelfHost` | **11.3k** |
| [WrenAI](https://github.com/Canner/WrenAI) | GenBI (Generative BI) for AI agents, an open-source, governed text-to-SQL through an open context layer that turns natural-language questions into trusted dashboards, charts, and SQL across 20+ data sources, such as BigQuery, Snowflake, PostgreSQL, ClickHouse, Amazon Redshift, Databricks and more. | `Web (Cloud)` `SelfHost` | **18.5k** |

### AI Image GUI

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Auto1111](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | Stable Diffusion web UI | `SelfHost` | **165.4k** |
| [ComfyUI](https://github.com/Comfy-Org/ComfyUI) | The most powerful and modular diffusion model GUI, api and backend with a graph/nodes interface. The fastest local inference engine in the world. | `SelfHost` | **150.8k** |
| [Fooocus](https://github.com/lllyasviel/Fooocus) | Focus on prompting and generating | `SelfHost` | **54.1k** |
| [InvokeAI](https://github.com/invoke-ai/InvokeAI) | Invoke is a leading creative engine that uses image and video generation models to empower professionals, artists, and enthusiasts to generate and create visual media using the latest AI-driven technologies. The solution offers an industry-leading application interface, and serves as the foundation for multiple commercial products. | `Cross` `SelfHost` | **29.3k** |
| [SD.Next](https://github.com/vladmandic/sdnext) | SD.Next: All-in-one WebUI for AI generative image and video creation, captioning and processing | `SelfHost` | **7.4k** |
| [WebUI Forge](https://github.com/lllyasviel/stable-diffusion-webui-forge) | Stable Diffusion WebUI Forge is a platform on top of Stable Diffusion WebUI (based on Gradio ) to make development easier, optimize resource management, speed up inference, and study experimental features. | `SelfHost` | **13.2k** |

### AI Utilities

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [mem0](https://github.com/mem0ai/mem0) `Manual` | The Memory Layer for AI Agents - Drop-in memory infrastructure for AI agents and apps. Context that persists. Built for production. | `SelfHost` | **70.3k** |

### All In One

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [ClaraVerse](https://github.com/claraverse-space/ClaraVerse) | Claraverse is a opesource privacy focused ecosystem to replace ChatGPT, Claude, N8N, ImageGen with your own hosted llm, keys and compute. With desktop, IOS, Android Apps. | `Cross` `SelfHost` | **3.9k** |
| [Khoj AI](https://github.com/khoj-ai/khoj) | Your AI second brain. Self-hostable. Get answers from the web or your docs. Build custom agents, schedule automations, do deep research. Turn any online or local LLM into your personal, autonomous AI (gpt, claude, gemini, llama, qwen, mistral). Get started - free. | `Web (Cloud)` `SelfHost` | **38.4k** |
| [LobeHub](https://github.com/lobehub/lobehub) | 🤯 LobeHub - Super-Agents on Your Team. Add super-agents to the chats your team already uses.They take on work by themselves and get better every week. | `Web (Cloud)` `SelfHost` | **86.6k** |

### Assistant

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Leon](https://github.com/leon-ai/leon) | 🧠 Leon is your open-source personal assistant. | `SelfHost` | **17.8k** |

### Information Processing

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Firecrawl](https://github.com/firecrawl/firecrawl) | Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else. | `Web (Cloud)` `SelfHost` | **218.8k** |
| [GPT crawler](https://github.com/BuilderIO/gpt-crawler) | Crawl a site to generate knowledge files to create your own custom GPT from a URL | `SelfHost` | **22.4k** |
| [Unstract](https://github.com/Zipstack/unstract) | LLM-Driven Extraction of Unstructured Data — Built for API Deployments & ETL Pipeline Workflows | `MacOS` `Linux` `SelfHost` | **7.5k** |

### LLM GUI

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [LibreChat](https://github.com/danny-avila/LibreChat) | The open-source, self-hosted AI platform. Unified access to OpenAI, Claude, Gemini, DeepSeek, local models & more. Features Agents, Subagents, MCP, Skills, Artifacts, Code Interpreter, Web Search, Memory, Projects, Scheduled Chats, Agent Channels, multimodal chat, Voice & Image Generation, and secure multi-user access. Every AI for Everyone. | `SelfHost` | **48.1k** |
| [Onyx](https://github.com/onyx-dot-app/onyx) | Open Source AI Platform - AI Chat with advanced features that works with every LLM | `SelfHost` | **33.7k** |
| [Open WebUI](https://github.com/open-webui/open-webui) | User-friendly AI Interface (Supports Ollama, OpenAI API, ...) | `SelfHost` | **160.7k** |
| [SillyTavern](https://github.com/SillyTavern/SillyTavern) | LLM Frontend for Power Users. | `SelfHost` | **36.6k** |
| [SurfSense](https://github.com/MODSetter/SurfSense) | Air-gapped, private AI for confidential documents. Open-source NotebookLM alternative that runs on your computer. Join our Discord: https://discord.gg/ejRNvftDp9 | `SelfHost` | **17.5k** |
| [TextGen](https://github.com/oobabooga/textgen) | Open-source desktop app for local LLMs. Text, vision, tool-calling, OpenAI/Anthropic-compatible API. 100% private. | `SelfHost` | **47.8k** |

### Manager

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [KoboldCpp](https://github.com/LostRuins/koboldcpp) | KoboldCpp - Run GGUF AI models locally with a KoboldAI UI. One File. Zero Install. | `Cross` `SelfHost` | **12.5k** |
| [Ollama](https://github.com/ollama/ollama) 🌍 `CLI` | Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models. | `Cross` `SelfHost` | **189.8k** |

### Model Tools

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [GPT-SoVITS-WebUI](https://github.com/RVC-Boss/GPT-SoVITS) `Manual` | 1 min voice data can also be used to train a good TTS model! (few shot voice cloning) | `Cross` `SelfHost` | **171** |
| [LLaMa-Factory](https://github.com/hiyouga/LlamaFactory) `CLI+` `Manual` | Unified Efficient Fine-Tuning of 100+ LLMs & VLMs (ACL 2024) | `SelfHost` | **76.5k** |
| [Opik](https://github.com/comet-ml/opik) | Debug, evaluate, and monitor your LLM applications, RAG systems, and agentic workflows with comprehensive tracing, automated evaluations, and production-ready dashboards. | `SelfHost` `Web (Cloud)` | **23.6k** |
| [Second Me](https://github.com/mindverse/Second-Me) | Train your AI self, amplify you, bridge the world | `SelfHost` `Web (Cloud)` | **15.7k** |

### RAG

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [AutoFlow](https://github.com/pingcap/autoflow) | pingcap/autoflow is a Graph RAG based and conversational knowledge base tool built with TiDB Serverless Vector Storage. Demo: https://tidb.ai | `SelfHost` | **3k** |
| [DocsGPT](https://github.com/arc53/DocsGPT) | Private AI platform for agents, assistants and enterprise search. Built-in Agent Builder, Deep research, Document analysis, Multi-model support, and API connectivity for agents. | `Cross` `SelfHost` | **18.4k** |
| [kotaemon](https://github.com/Cinnamon/kotaemon) | An open-source RAG-based tool for chatting with your documents. | `SelfHost` | **26k** |
| [R2R](https://github.com/SciPhi-AI/R2R) `CLI` | SoTA production-ready AI retrieval system. Agentic Retrieval-Augmented Generation (RAG) with a RESTful API. | `Web (Cloud)` `SelfHost` | **8.1k** |
| [RAGFlow](https://github.com/infiniflow/ragflow) | RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure. | `SelfHost` | **95.4k** |

### Research

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [GPT Researcher](https://github.com/assafelovic/gpt-researcher) `CLI+` | An autonomous agent that conducts deep research on any data using any LLM providers | `Cross` `SelfHost` | **31.1k** |

# Communication - [Go to top](#table-of-contents)

### Collaboration

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Mattermost](https://github.com/mattermost/mattermost) | Mattermost is an open source platform for secure collaboration across the entire software development lifecycle.. | `SelfHost` | **39.8k** |
| [Rocket.Chat](https://github.com/RocketChat/Rocket.Chat) | Interoperable by design. Governed by you. Open-source, secure platform for messaging, voice, video and governed AI, built for defense and government. | `SelfHost` `Web (Cloud)` | **46.6k** |
| [Zulip](https://github.com/zulip/zulip) | Zulip server and web application. Open-source team chat that helps teams stay productive and focused. | `SelfHost` `Web (Cloud)` | **26.4k** |

### Discord Client

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Spacebar](https://github.com/spacebarchat/spacebarchat) | 📬 Spacebar is a free open source selfhostable discord compatible communication platform | `SelfHost` | **6.7k** |

### Mail

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Inbox Zero](https://github.com/elie222/inbox-zero) | The world's best AI personal assistant for email. Open source app to help you reach inbox zero fast. | `Web (Cloud)` `SelfHost` | **13.3k** |

# Data - [Go to top](#table-of-contents)

### Backup

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Backrest](https://github.com/garethgeorge/backrest) | Backrest is a web UI and orchestrator for restic backup. | `Cross` `SelfHost` | **8.1k** |
| [Portabase](https://github.com/Portabase/portabase) | Portabase - Database backup & restore tool for PostgreSQL, MySQL, MsSQL, MariaDB, Firebird SQL, SQLite, MongoDB, Redis, Files and Docker Volume | `SelfHost` | **2k** |

### Storage

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Ceph](https://github.com/ceph/ceph) | Ceph is a distributed object, block, and file storage platform | `SelfHost` | **17.3k** |
| [Nextcloud](https://github.com/nextcloud/server) | ☁️ Nextcloud server, a safe home for all your data | `Cross` `Mobile` `SelfHost` | **37.8k** |
| [OpenCloud](https://github.com/opencloud-eu/opencloud) | 🌤️ OpenCloud is the open source platform for file management, sharing and collaboration. Simple and sovereign. | `Cross` `Mobile` `SelfHost` | **6.5k** |
| [ownCloud](https://github.com/owncloud/core) | :cloud: ownCloud web server core (Files, DAV, etc.) | `Cross` `Mobile` `SelfHost` | **8.9k** |
| [Seafile](https://github.com/haiwen/seafile) `CLI+` | Beyond file syncing and sharing, a new way to organize your files with extensible file properties and flexible views | `Cross` `Mobile` `SelfHost` | **15.5k** |

# Development - [Go to top](#table-of-contents)

### Code Assistant

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [MetaGPT](https://github.com/FoundationAgents/MetaGPT) | 🌟 The Multi-Agent Framework: First AI Software Company, Towards Natural Language Programming | `SelfHost` `Web (Cloud)` | **71.6k** |
| [OpenHands](https://github.com/OpenHands/OpenHands) | 🙌 OpenHands: AI-Driven Development | `Cross` `SelfHost` | **95.3k** |
| [TabbyML](https://github.com/TabbyML/tabby) | Self-hosted AI coding assistant | `SelfHost` `VSCode` `JetBrains` | **33.9k** |

### Code Editor

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [code-server](https://github.com/coder/code-server) | VS Code in the browser | `SelfHost` | **80.1k** |

### Dev Tools

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [act](https://github.com/nektos/act) | Run your GitHub Actions locally 🚀 | `SelfHost` | **72.9k** |
| [ByteStash](https://github.com/jordan-dalby/ByteStash) | A code snippet storage solution written in React & node.js | `SelfHost` | **2.6k** |

### Git Hosting

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Gitea](https://github.com/go-gitea/gitea) | Git with a cup of tea! Painless self-hosted all-in-one software development service, including Git hosting, code review, team collaboration, package registry and CI/CD | `SelfHost` | **59.6k** |
| [GitLab](https://github.com/gitlabhq/gitlabhq) | GitLab CE Mirror - Please open new issues in our issue tracker on GitLab.com | `SelfHost` `Web (Cloud)` | **24.6k** |
| [Gogs](https://github.com/gogs/gogs) | The painless way to host your own Git service | `SelfHost` | **48k** |

# Entertainment - [Go to top](#table-of-contents)

### Game Launcher

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Pelican Panel](https://github.com/pelican-dev/panel) | Pelican Panel is an open-source, web-based application designed for easy management of game servers. | `SelfHost` | **2.5k** |
| [RomM](https://github.com/rommapp/romm) | A beautiful, powerful, self-hosted ROM manager and player. | `SelfHost` | **14.6k** |

# Information - [Go to top](#table-of-contents)

### RSS Manager

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [FreshRSS](https://github.com/FreshRSS/FreshRSS) | A free, self-hostable news aggregator… | `SelfHost` | **16.8k** |
| [RSSHub](https://github.com/DIYgod/RSSHub) | 🧡 Everything is RSSible | `SelfHost` | **47.6k** |

### RSS Reader

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [NewsBlur](https://github.com/samuelclay/NewsBlur) | NewsBlur is a personal news reader that brings people together to talk about the world. A new sound of an old instrument. | `Web (Cloud)` `SelfHost` | **7.7k** |

# Internet - [Go to top](#table-of-contents)

### Browser

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Neko](https://github.com/m1k1o/neko) | A self hosted virtual browser that runs in docker and uses WebRTC. | `SelfHost` | **22.8k** |

### Download Manager

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [File Centipede](https://github.com/filecxx/FileCentipede) | Cross-platform internet upload/download manager for HTTP(S), FTP(S), SSH, magnet-link, BitTorrent, m3u8, mpd, ed2k, and online videos.  WebDAV client, FTP client, SSH client. | `SelfHost` | **11k** |

### Network

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Scanopy](https://github.com/scanopy/scanopy) | Network diagrams that update themselves | `SelfHost` `Web (Cloud)` `Cross` | **6.1k** |

### Search Engine

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Morphic](https://github.com/miurla/morphic) | An AI-powered search engine with a generative UI | `SelfHost` `Web (Cloud)` | **9.4k** |
| [Scira](https://github.com/zaidmukaddam/scira) | Scira (Formerly MiniPerplx) is a minimalistic AI-powered search engine that helps you find information on the internet and cites it too. Powered by Vercel AI SDK! | `SelfHost` `Web (Cloud)` | **12k** |
| [SearXNG](https://github.com/searxng/searxng) | SearXNG is a free internet metasearch engine which aggregates results from various search services and databases. Users are neither tracked nor profiled. | `SelfHost` | **40.4k** |
| [Vane](https://github.com/ItzCrazyKns/Vane) | Vane is an AI-powered answering engine. | `SelfHost` | **38.5k** |
| [YaCy](https://github.com/yacy/yacy_search_server) | Distributed Peer-to-Peer Web Search Engine and Intranet Search Appliance | `SelfHost` | **4.1k** |

# Media - [Go to top](#table-of-contents)

### Audio Player

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Feishin](https://github.com/jeffvli/feishin) | A modern self-hosted music player. | `Cross` `SelfHost` | **10.6k** |
| [gonic](https://github.com/sentriz/gonic) `Manual` | music streaming server / free-software subsonic server API implementation | `Cross` `SelfHost` | **2.7k** |
| [Navidrome](https://github.com/navidrome/navidrome) | 🎧 Your Personal Streaming Service | `Cross` `SelfHost` | **25.3k** |
| [Swing Music](https://github.com/swingmx/swingmusic) | Swing Music is a beautiful, self-hosted music player for your local audio files. Like a cooler Spotify ... but bring your own music. | `SelfHost` `Cross` `Android` | **2.1k** |

### Canvas

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Agora Flat](https://github.com/netless-io/flat) | Project flat is the Web, Windows and macOS client of Agora Flat open source classroom. | `Windows` `MacOS` `SelfHost` | **6.4k** |
| [Excalidraw](https://github.com/excalidraw/excalidraw) | Virtual whiteboard for sketching hand-drawn like diagrams | `SelfHost` `VSCode` | **137.2k** |

### Diagrams

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [drawDB](https://github.com/drawdb-io/drawdb) `Manual` | Free, simple, and intuitive online database diagram editor and SQL generator. | `Cross` `SelfHost` `Web (Cloud)` | **40.5k** |
| [Liam ERD](https://github.com/liam-hq/liam) `Manual` | Automatically generates beautiful and easy-to-read ER diagrams from your database. | `Web (Cloud)` `SelfHost` | **5.2k** |

### Graphics

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [PAINT BOARD](https://github.com/LHRUN/paint-board) | 🎨  A powerful multi-end drawing board that brings together a lot of creative brushes to experience a whole new range of drawing effects! | `SelfHost` | **2.7k** |

### Media Downloader

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [MeTube](https://github.com/alexta69/metube) | Self-hosted video downloader for YouTube and other sites (web UI for yt-dlp) | `SelfHost` | **15.4k** |
| [Pinchflat](https://github.com/kieraneglin/pinchflat) | Your next YouTube media manager | `SelfHost` | **5.5k** |

# Organization - [Go to top](#table-of-contents)

### Bookmark Manager

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Karakeep](https://github.com/karakeep-app/karakeep) | A self-hostable bookmark-everything app (links, notes and images) with AI-based automatic tagging and full text search | `SelfHost` | **31.2k** |
| [LinkAce](https://github.com/Kovah/LinkAce) | LinkAce is a self-hosted archive to collect links of your favorite websites. | `SelfHost` | **3.4k** |
| [linkding](https://github.com/sissbruecker/linkding) | Self-hosted bookmark manager that is designed be to be minimal, fast, and easy to set up using Docker. | `SelfHost` | **11.5k** |
| [Linkwarden](https://github.com/linkwarden/linkwarden) | ⚡️⚡️⚡️ Self-hosted collaborative bookmark manager to collect, read, annotate, and fully preserve what matters, all in one place. | `SelfHost` | **20.7k** |
| [Shiori](https://github.com/go-shiori/shiori) | Simple bookmark manager built with Go | `SelfHost` | **11.9k** |
| [wallabag](https://github.com/wallabag/wallabag) | wallabag is a self hostable application for saving web pages: Save and classify articles. Read them later. Freely. | `SelfHost` | **13.1k** |

### Document Management

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Docspell](https://github.com/eikek/docspell) `CLI+` | Assist in organizing your piles of documents, resulting from scanners, e-mails and other sources with miminal effort. | `SelfHost` `Android` | **2.4k** |
| [Paperless-ngx](https://github.com/paperless-ngx/paperless-ngx) | A community-supported supercharged document management system: scan, index and archive all your documents | `SelfHost` | **49.1k** |
| [Papra](https://github.com/papra-hq/papra) | The minimalistic document archiving platform. | `SelfHost` | **5.8k** |
| [TagSpaces](https://github.com/tagspaces/tagspaces) | TagSpaces is an offline, open source, document manager with tagging support | `SelfHost` | **5.4k** |

# Productivity - [Go to top](#table-of-contents)

### Calendar

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Cal](https://github.com/calcom/cal.diy) | Scheduling infrastructure for absolutely everyone. | `SelfHost` | **50.7k** |

### Document Modifier

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Documenso](https://github.com/documenso/documenso) | The Open Source DocuSign Alternative. | `SelfHost` `Web (Cloud)` | **16.1k** |
| [DocuSeal](https://github.com/docusealco/docuseal) | Open source DocuSign alternative. Create, fill, and sign digital documents ✍️ | `SelfHost` | **19.3k** |
| [OpenSign](https://github.com/OpenSignLabs/OpenSign) | 🔥 The free & Open Source DocuSign alternative | `SelfHost` `Web (Cloud)` | **7.4k** |
| [Stirling PDF](https://github.com/Stirling-Tools/Stirling-PDF) | #1 PDF Application on GitHub that lets you edit PDFs on any device anywhere | `MacOS` `Windows` `SelfHost` | **98.5k** |

### Finance

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Actual](https://github.com/actualbudget/actual) | A local-first personal finance app | `SelfHost` `Cross` | **30.8k** |
| [ezBookkeeping](https://github.com/mayswind/ezbookkeeping) | ezBookkeeping is an open source, powerful, self-hosted personal finance app that is easy to use. | `SelfHost` | **6.2k** |
| [Firefly III](https://github.com/firefly-iii/firefly-iii) | Firefly III: a personal finances manager | `SelfHost` | **25.5k** |
| [Ghostfolio](https://github.com/ghostfolio/ghostfolio) | Open Source Wealth Management Software. Angular + NestJS + Prisma + Nx + TypeScript 🤍 | `SelfHost` | **9.9k** |
| [Sure](https://github.com/we-promise/sure) | The personal finance app for everyone (by everyone) | `SelfHost` | **19.4k** |
| [Wallos](https://github.com/ellite/Wallos) | Wallos: Open-source, self-hostable personal subscription tracker. Visualize your recurring expenses, manage your budget, and save money. | `SelfHost` | **9k** |

### Project Management

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Focalboard](https://github.com/mattermost-community/focalboard) | Focalboard is an open source, self-hosted alternative to Trello, Notion, and Asana. | `Cross` `SelfHost` | **26.6k** |
| [Huly](https://github.com/hcengineering/platform) | Huly — All-in-One Project Management Platform (alternative to Linear, Jira, Slack, Notion, Motion) | `SelfHost` `Web (Cloud)` | **28.3k** |
| [Leantime](https://github.com/Leantime/leantime) | Leantime is a goals focused project management system for non-project managers. Building with ADHD, Autism, and dyslexia in mind. | `SelfHost` | **12.2k** |
| [OpenProject](https://github.com/opf/openproject) | OpenProject is the leading open source project management software for product, project and portfolio management. A powerful Jira alternative with agile planning, issue tracking, roadmaps, Gantt charts, time tracking, collaboration features, and more. Available on premises or in the cloud. ⭐ Star us on GitHub | `SelfHost` | **18.1k** |
| [Plane](https://github.com/makeplane/plane) | 🔥🔥🔥 Open-source Jira, Linear, Monday, and ClickUp alternative. Plane is a modern project management platform to manage tasks, sprints, docs, and triage. | `SelfHost` `Web (Cloud)` | **64.1k** |
| [Worklenz](https://github.com/Worklenz/worklenz) | All in one project management tool for efficient teams | `Web (Cloud)` `SelfHost` | **3.3k** |

### Task Management

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Planka](https://github.com/plankanban/planka) `CLI+` | Elegant open source project tracking. Self-hosted Kanban for teams — free Community edition, with PLANKA Pro for organisations. | `SelfHost` | **12.7k** |
| [Vikunja](https://github.com/go-vikunja/vikunja) | The task manager you actually own. | `Cross` `Mobile` `SelfHost` `Web (Cloud)` | **6.3k** |

### Time Management

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [solidtime](https://github.com/solidtime-io/solidtime) | Modern open-source time-tracking app | `SelfHost` `Web (Cloud)` | **9.2k** |

# Security/Privacy - [Go to top](#table-of-contents)

### AD Blocker

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [AdGuard](https://github.com/AdguardTeam/AdGuardHome) `CLI+` | Network-wide ads & trackers blocking DNS server | `SelfHost` `Chromium` `Firefox` | **39.2k** |
| [Blocky](https://github.com/0xERR0R/blocky) | Fast and lightweight DNS proxy as ad-blocker for local network with many features | `SelfHost` | **7.3k** |
| [Pi-hole](https://github.com/pi-hole/pi-hole) | A black hole for Internet advertisements | `SelfHost` | **62.7k** |

### Antivirus

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [ClamAV](https://github.com/Cisco-Talos/clamav) | ClamAV - Documentation is here: https://docs.clamav.net | `Cross` `SelfHost` | **7.8k** |

### Authentication

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [2FAuth](https://github.com/Bubka/2FAuth) | A Web app to manage your Two-Factor Authentication (2FA) accounts and generate their security codes | `SelfHost` | **4.4k** |
| [authelia](https://github.com/authelia/authelia) | The Single Sign-On Multi-Factor portal for web apps. OpenID Certified™ and Post-Quantum Cryptography Ready. | `SelfHost` | **29.9k** |
| [Zitadel](https://github.com/zitadel/zitadel) | ZITADEL - Identity infrastructure, simplified for you. | `SelfHost` `Web (Cloud)` | **15.8k** |

### Firewall

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [BunkerWeb](https://github.com/bunkerity/bunkerweb) | 🛡️ Open-source and cloud-native Web Application Firewall (WAF) | `SelfHost` | **11.4k** |
| [SafeLine](https://github.com/chaitin/SafeLine) | SafeLine is a self-hosted WAF(Web Application Firewall) / reverse proxy to protect your web apps from attacks and exploits. | `SelfHost` | **23.6k** |

### Password Manager

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Infiscal](https://github.com/Infisical/infisical) `Manual` `Web UI` | Infisical is the open-source platform for securing secrets, certificates, access, and AI Agents. | `Cross` `Web (Cloud)` `SelfHost` | **33.6k** |
| [Passbolt](https://github.com/passbolt/passbolt_api) `CLI+` | Passbolt Community Edition (CE) API. The JSON API for the open source password manager for teams! | `Cross` `SelfHost` `Chromium` `Firefox` | **6.3k** |
| [Vaultwarden](https://github.com/dani-garcia/vaultwarden) | Unofficial Bitwarden compatible server written in Rust, formerly known as bitwarden_rs | `SelfHost` | **72.4k** |

### VPN

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Gluetun](https://github.com/passteque/gluetun) `CLI` | VPN client in a thin Docker container for multiple VPN providers, written in Go, and using OpenVPN or Wireguard, DNS over TLS, with a few proxy servers built-in. | `SelfHost` | **16.4k** |
| [Headplane](https://github.com/tale/headplane) | A feature-complete Web UI for Headscale | `SelfHost` | **3.4k** |
| [headscale](https://github.com/juanfont/headscale) `CLI+` | An open source, self-hosted implementation of the Tailscale control server | `SelfHost` | **46.7k** |
| [Netmaker](https://github.com/gravitl/netmaker) | Netmaker is a WireGuard-powered Zero Trust networking platform for building fast, secure, and scalable virtual networks across clouds, devices, and infrastructure. | `SelfHost` `Web (Cloud)` | **11.9k** |
| [Tailscale](https://github.com/tailscale/tailscale) | The easiest, most secure way to use WireGuard and 2FA. | `SelfHost` | **40.7k** |
| [WireGuard Easy](https://github.com/wg-easy/wg-easy) | The easiest way to run WireGuard VPN + Web-based Admin UI. | `SelfHost` | **27.7k** |

# Server - [Go to top](#table-of-contents)

### Arr

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [autobrr](https://github.com/autobrr/autobrr) | Modern, easy to use download automation for torrents and usenet. | `Cross` `SelfHost` | **3.3k** |
| [Bazarr](https://github.com/morpheus65535/bazarr) | Bazarr is a companion application to Sonarr and Radarr. It manages and downloads subtitles based on your requirements. You define your preferences by TV show or movie and Bazarr takes care of everything for you. | `Cross` `SelfHost` | **4.5k** |
| [Lidarr](https://github.com/Lidarr/Lidarr) | Looks and smells like Sonarr but made for music. | `Cross` `SelfHost` | **5.9k** |
| [Prowlarr](https://github.com/Prowlarr/Prowlarr) | Prowlarr is an indexer manager/proxy built on the popular *arr .net/reactjs base stack to integrate with your various PVR apps, supporting management of both Torrent Trackers and Usenet Indexers. | `Cross` `SelfHost` | **7.8k** |
| [Radarr](https://github.com/Radarr/Radarr) | Movie organizer/manager for usenet and torrent users. | `Cross` `SelfHost` | **15k** |
| [seerr](https://github.com/seerr-team/seerr) | Open-source media request and discovery manager for Jellyfin, Plex, and Emby. | `SelfHost` | **13.5k** |
| [Sonarr](https://github.com/Sonarr/Sonarr) | Smart PVR for newsgroup and bittorrent users. | `Cross` `SelfHost` | **18k** |

### Dashboard

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [dashdot](https://github.com/MauriceNino/dashdot) | A simple, modern server dashboard, primarily used by smaller private servers | `SelfHost` | **3.8k** |
| [Dashy](https://github.com/Lissy93/dashy) | 🚀 A self-hostable personal dashboard built for you. Includes status-checking, widgets, themes, icon packs, a UI editor and tons more! | `SelfHost` | **27.2k** |
| [Glance](https://github.com/glanceapp/glance) | A self-hosted dashboard that puts all your feeds in one place | `SelfHost` | **38.6k** |
| [Heimdall](https://github.com/linuxserver/Heimdall) | An Application dashboard and launcher | `SelfHost` | **9.4k** |
| [homepage](https://github.com/gethomepage/homepage) | A highly customizable homepage (or startpage / application dashboard) with Docker and service API integrations. | `SelfHost` | **34k** |
| [Homer](https://github.com/bastienwirtz/homer) | A very simple static homepage for your server. | `SelfHost` | **11.8k** |

### Home Automation

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Domoticz](https://github.com/domoticz/domoticz) | Free open source home automation system for Linux, Windows, Raspberry Pi. Supports Z-Wave, Zigbee, MQTT, and 150+ devices. | `SelfHost` | **3.9k** |
| [ESPHome](https://github.com/esphome/esphome) | ESPHome is a system to control your ESP32, ESP8266, BK72xx, RP2040 by simple yet powerful configuration files and control them remotely through Home Automation systems. | `SelfHost` | **12.3k** |
| [evcc](https://github.com/evcc-io/evcc) | smart charging ☀️🚘 | `Cross` `SelfHost` | **7.7k** |
| [Gladys](https://github.com/GladysAssistant/Gladys) | A privacy-first, open-source home assistant | `SelfHost` | **3.3k** |
| [Home Assistant](https://github.com/home-assistant/core) | :house_with_garden: Open source home automation that puts local control and privacy first. | `Cross` `SelfHost` | **92.7k** |

### Home Server

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Cosmos](https://github.com/azukaar/Cosmos-Server) | ☁️ The Most Secure and Easy Selfhosted Home Server. Take control of your data and privacy without sacrificing security and stability  (Authentication, anti-DDOS, anti-bot) | `SelfHost` | **6.2k** |
| [Runtipi](https://github.com/runtipi/runtipi) | Runtipi is a homeserver for everyone! One command setup, one click installs for your favorites self-hosted apps. ✨ | `SelfHost` | **9.8k** |
| [Sandstorm](https://github.com/sandstorm-io/sandstorm) | Sandstorm is a self-hostable web productivity suite. It's implemented as a security-hardened web app package manager. | `SelfHost` | **7.1k** |

### Media Management

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [audiobookshelf](https://github.com/advplyr/audiobookshelf) | Self-hosted audiobook and podcast server | `IOS` `Android` `SelfHost` | **15.3k** |
| [Calibre-Web](https://github.com/janeczku/calibre-web) | :books: Web app for browsing, reading and downloading eBooks stored in a Calibre database | `SelfHost` | **18.7k** |
| [Calibre-Web Automated](https://github.com/crocodilestick/Calibre-Web-Automated) | Calibre-Web but Automated and with tons of New Features! Fully automate and simplify your eBook set up! | `SelfHost` | **6.7k** |
| [Grimmory](https://github.com/grimmory-tools/grimmory) | A self-hosted library for your ebooks, comics, and audiobooks | `SelfHost` | **4.9k** |
| [Immich](https://github.com/immich-app/immich) | High performance self-hosted photo and video management solution. | `SelfHost` | **121.2k** |
| [Jellyfin](https://github.com/jellyfin/jellyfin) | The Free Software Media System - Server Backend & API | `SelfHost` | **60.4k** |
| [Kavita](https://github.com/Kareadita/Kavita) | Kavita is a fast, feature rich, cross platform reading server. Built with the goal of being a full solution for all your reading needs. Setup your own server and share your reading collection with your friends and family. | `SelfHost` | **12.3k** |
| [Kodi](https://github.com/xbmc/xbmc) | Kodi is an award-winning free and open source home theater/media center software and entertainment hub for digital media. With its beautiful interface and powerful skinning engine, it's available for Android, BSD, Linux, macOS, iOS, tvOS and Windows. | `Cross` `SelfHost` | **21.6k** |
| [LibrePhotos](https://github.com/LibrePhotos/librephotos) | A self-hosted open source photo management service. | `SelfHost` | **8.2k** |
| [Librum](https://github.com/Librum-Reader/Librum) | The Librum client application | `SelfHost` | **5.3k** |
| [Lychee](https://github.com/LycheeOrg/Lychee) | A great looking and easy-to-use photo-management-system you can run on your server, to manage and share photos. | `SelfHost` | **4.3k** |
| [Manyfold](https://github.com/manyfold3d/manyfold) | A self-hosted digital asset manager for 3d print files. | `SelfHost` | **2.3k** |
| [Memories](https://github.com/pulsejet/memories) | Fast, modern and advanced photo management suite. Runs as a Nextcloud app. | `SelfHost` | **3.9k** |
| [PhotoPrism](https://github.com/photoprism/photoprism) | AI-Powered Photos App 🌈💎✨ | `SelfHost` | **40.5k** |
| [Piwigo](https://github.com/Piwigo/Piwigo) | Manage your photos with Piwigo, a full featured open source photo gallery application for the web. Star us on Github! More than 200 plugins and themes available. Join us and contribute! | `SelfHost` | **3.9k** |
| [Stash](https://github.com/stashapp/stash) | An organizer for your porn, written in Go.  Documentation:  https://docs.stashapp.cc | `SelfHost` | **13.5k** |
| [Tautulli](https://github.com/Tautulli/Tautulli) | A Python based monitoring and tracking tool for Plex Media Server. | `Cross` `SelfHost` | **6.7k** |
| [Tube Archivist](https://github.com/tubearchivist/tubearchivist) | Your self hosted YouTube media server | `SelfHost` | **8.6k** |

### Server Management

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [1Panel](https://github.com/1Panel-dev/1Panel) | 🔥 1Panel is a modern, open-source Linux server management panel and a lightweight AI management platform. 1Panel 是专门为 AI 服务器打造的管理面板。 | `SelfHost` | **37.6k** |

### Surveillance

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Frigate](https://github.com/blakeblackshear/frigate) | NVR with realtime local object detection for IP cameras | `SelfHost` | **38.4k** |
| [Scrypted](https://github.com/koush/scrypted) | Scrypted is a high performance video integration and automation platform | `SelfHost` | **6.1k** |
| [Viseron](https://github.com/roflcoopter/viseron) | Self-hosted, local only NVR and AI Computer Vision software.  With features such as object detection, motion detection, face recognition and more, it gives you the power to keep an eye on your home, office or any other place you want to monitor. | `SelfHost` | **3.8k** |
| [ZoneMinder](https://github.com/ZoneMinder/zoneminder) | ZoneMinder is a free, open source Closed-circuit television software application developed for Linux which supports IP, USB and Analog cameras. | `SelfHost` | **6k** |

# STEM - [Go to top](#table-of-contents)

### Autonomy

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Apollo](https://github.com/ApolloAuto/apollo) | An open autonomous driving platform | `SelfHost` | **26.9k** |
| [Autoware](https://github.com/autowarefoundation/autoware) | Autoware - the world's leading open-source software project for autonomous driving | `SelfHost` | **12.3k** |

### Control

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [WebODM](https://github.com/WebODM/WebODM) | User-friendly, commercial-grade software for processing aerial imagery. ✈️ Download it for free! | `SelfHost` | **4.3k** |

# Text - [Go to top](#table-of-contents)

### Document Editor

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Etherpad](https://github.com/ether/etherpad) | Etherpad: A modern really-real-time collaborative document editor. | `SelfHost` `Web (Cloud)` | **18.7k** |

### Journal

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Journiv](https://github.com/journiv/journiv-app) | Journiv - Self hosted private journaling app | `SelfHost` | **1.3k** |

### Markdown Editor

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [CodiMD](https://github.com/hackmdio/codimd) | CodiMD - Realtime collaborative markdown notes on all platforms. | `SelfHost` | **10.2k** |
| [HedgeDoc](https://github.com/hedgedoc/hedgedoc) | HedgeDoc - Ideas grow better together | `SelfHost` | **7.6k** |

### Note Taking

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Blinko](https://github.com/blinkospace/blinko) | An open-source, self-hosted personal AI note tool prioritizing privacy, built using TypeScript . | `SelfHost` | **11.3k** |
| [flatnotes](https://github.com/dullage/flatnotes) | A self-hosted, database-less note taking web app that utilises a flat folder of markdown files for storage. | `SelfHost` | **3.3k** |
| [Memos](https://github.com/usememos/memos) | Memos is an open-source, self-hosted note-taking app that brings your everyday thoughts together in a personal timeline. Your data stays yours, and you choose what to keep private or share. | `SelfHost` | **65k** |

### Office Suite

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [CryptPad](https://github.com/cryptpad/cryptpad) | Collaborative office suite, end-to-end encrypted and open-source. | `SelfHost` | **8.1k** |

### Proofreading

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [LanguageTool](https://github.com/languagetool-org/languagetool) | Style and Grammar Checker for 25+ Languages | `SelfHost` `Web (Cloud)` | **15.3k** |

### Reading

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Koodo Reader](https://github.com/koodo-reader/koodo-reader) | A modern ebook manager and reader with sync and backup capacities for Windows, macOS, Linux, Android, iOS and Web | `Cross` `Mobile` `SelfHost` `Web (Cloud)` | **29.1k** |

### Spreadsheet

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Grist](https://github.com/gristlabs/grist-core) | Grist is the evolution of spreadsheets. | `SelfHost` `Web (Cloud)` | **12.2k** |

### Text Editor

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Overleaf](https://github.com/overleaf/overleaf) | A web-based collaborative LaTeX editor | `SelfHost` | **18.4k** |

### Wiki

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [BookStack](https://github.com/BookStackApp/BookStack) | NOW MANAGED ON CODEBERG | `SelfHost` | **19.2k** |
| [DevDocs](https://github.com/freeCodeCamp/devdocs) | API Documentation Browser | `SelfHost` | **39.7k** |
| [Docmost](https://github.com/docmost/docmost) 💰 | Docmost is an open-source collaborative wiki and documentation software. It is an open-source alternative to Confluence and Notion. | `SelfHost` `Web (Cloud)` | **22.6k** |
| [MediaWiki](https://github.com/wikimedia/mediawiki) | 🌻 The collaborative editing software that runs Wikipedia. Mirror from https://gerrit.wikimedia.org/g/mediawiki/core. See https://mediawiki.org/wiki/Developer_access for contributing. | `SelfHost` | **5.3k** |
| [Wiki.js](https://github.com/requarks/wiki) | Wiki.js - Next Generation Open Source Wiki | `SelfHost` | **29.5k** |

# Utilities - [Go to top](#table-of-contents)

### Archiving

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) | 🗃 Open source self-hosted web archiving. Takes URLs/browser history/bookmarks/Pocket/Pinboard/etc., saves HTML, JS, PDFs, media, and more... | `SelfHost` | **29.2k** |

### Automation

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Cronicle](https://github.com/jhuckaby/Cronicle) `CLI+` | A simple, distributed task scheduler and runner with a web based UI. | `Cross` `SelfHost` | **5.9k** |
| [Healthchecks](https://github.com/healthchecks/healthchecks) | Open-source cron job and background task monitoring service, written in Python & Django | `SelfHost` `Web (Cloud)` | **10.6k** |
| [n8n](https://github.com/n8n-io/n8n) | Fair-code workflow automation platform with native AI capabilities. Combine visual building with custom code, self-host or cloud, 400+ integrations. | `Web (Cloud)` `SelfHost` | **213.7k** |
| [Node-RED](https://github.com/node-red/node-red) `Manual` | Low-code programming for event-driven applications | `SelfHost` | **24k** |

### Container Management

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [KubeSphere](https://github.com/kubesphere/kubesphere) | The container platform tailored for Kubernetes multi-cloud, datacenter, and edge management ⎈ 🖥 ☁️ | `SelfHost` | **17.1k** |
| [Portainer](https://github.com/portainer/portainer) | Making Docker and Kubernetes management easy. | `SelfHost` | **39k** |

### Containers

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Argo CD](https://github.com/argoproj/argo-cd) | Declarative Continuous Deployment for Kubernetes | `SelfHost` | **24.8k** |

### File Manager

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [FileGator](https://github.com/filegator/filegator) | Powerful Multi-User File Manager | `SelfHost` | **3.1k** |
| [Filestash](https://github.com/mickael-kerjean/filestash) | :file_folder: Universal File Management Platform (for humans and agents) | `SelfHost` | **15k** |

### File Sharing

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [SFTPGo](https://github.com/drakkan/sftpgo) | Full-featured and highly configurable SFTP, HTTP/S, FTP/S and WebDAV server - S3, Google Cloud Storage, Azure Blob | `SelfHost` | **12.9k** |
| [zipline](https://github.com/diced/zipline) | A ShareX/file upload server that is easy to use, packed with features, and with an easy setup! | `SelfHost` | **3.5k** |

### System Monitoring

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Glances](https://github.com/nicolargo/glances) `TUI` `Manual` | Glances an Eye on your system. A top/htop alternative for GNU/Linux, BSD, macOS and Windows operating systems. | `Cross` `SelfHost` | **34.1k** |

### Tools

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [ConvertX](https://github.com/C4illin/ConvertX) | 💾 Self-hosted online file converter. Supports 1000+ formats ⚙️ | `SelfHost` | **19.8k** |

### Transcription

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Speaches](https://github.com/speaches-ai/speaches) |  | `SelfHost` | **3.8k** |
| [WhisperLiveKit](https://github.com/QuentinFuxa/WhisperLiveKit) `Manual` | Real-time, local speech-to-text with streaming ASR, speaker diarization, translation, and OpenAI/Deepgram-compatible APIs. | `SelfHost` | **11.4k** |

# Other - [Go to top](#table-of-contents)

### Mapping

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Dawarich](https://github.com/Freika/dawarich) | Your favorite self-hostable alternative to Google Timeline (Google Location History) | `Mobile` `SelfHost` | **11.1k** |
| [Traccar](https://github.com/traccar/traccar) | Open source GPS tracking platform - self-hosted or managed, 200+ device protocols | `Web (Cloud)` `SelfHost` | **8.3k** |

### Miscellaneous

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [Device Activity Tracker](https://github.com/gommzystudio/device-activity-tracker) `Manual` | A phone number can reveal whether a device is active, in standby or offline (and more). This PoC demonstrates how delivery receipts + RTT timing leak sensitive device-activity patterns. (WhatsApp / Signal) | `SelfHost` | **5.3k** |
| [EOS](https://github.com/Akkudoktor-EOS/EOS) `Manual` | This repository features an Energy Optimization System (EOS) that optimizes energy distribution, usage for batteries, heat pumps& household devices. It includes predictive models for electricity prices (planned), load forecasting& dynamic optimization to maximize energy efficiency & minimize costs. Founder Dr. Andreas Schmitz (YouTube @akkudoktor) | `Cross` `SelfHost` | **1.7k** |
| [Grocy](https://github.com/grocy/grocy) | ERP Beyond Your Fridge - Grocy is a web-based self-hosted groceries & household management solution for your home | `Windows` `SelfHost` | **9.7k** |
| [Mealie](https://github.com/mealie-recipes/mealie) | Mealie is a self hosted recipe manager and meal planner with a RestAPI backend and a reactive frontend application built in Vue for a pleasant user experience for the whole family. Easily add recipes into your database by providing the url and mealie will automatically import the relevant data or add a family recipe with the UI editor | `SelfHost` | **14.1k** |
| [PeaNUT](https://github.com/Brandawg93/PeaNUT) | A tiny dashboard for Network UPS Tools | `SelfHost` | **1.8k** |
| [Ryot](https://github.com/IgnisDa/ryot) | Roll your own tracker! | `Web (Cloud)` `SelfHost` `Chromium` `Firefox` | **3.7k** |
| [TeslaMate](https://github.com/teslamate-org/teslamate) | A self-hosted data logger for your Tesla  🚘 [main maintainer=@JakobLichterfeld] | `SelfHost` | **9.4k** |

### Uncategorized

| Name | Description | Platform(s) | Stars |
| --- | --- | --- | --- |
| [HomeBox](https://github.com/sysadminsmedia/homebox) | A continuation of HomeBox the inventory and organization system built for the Home User | `SelfHost` | **8.1k** |
| [Label Studio](https://github.com/HumanSignal/label-studio) | Label Studio is a multi-type data labeling and annotation tool with standardized output format | `SelfHost` | **28.8k** |
| [Monica](https://github.com/monicahq/monica) | Personal CRM and backend for your agents. Remember everything about your friends, family and business relationships. | `SelfHost` | **26k** |
| [Pangolin](https://github.com/fosrl/pangolin) | Open-source reverse proxy and VPN replacement built on WireGuard®. Give users access to private apps, servers, and AI models from anywhere, by role, without opening ports. | `SelfHost` | **24.2k** |


## Removed Projects
Projects that were once on this list but removed, usually due to abandonment or going closed source.

<details>
  <summary><b>Archive</b></summary> <br />

  - [eqMac](https://github.com/bitgapp/eqMac) - `Closed Source`
  - [Hyper](https://github.com/vercel/hyper) - `Abandoned`
  - [DiffusionBee](https://github.com/divamgupta/diffusionbee-stable-diffusion-ui) - `Closed Source`
  - [Lunarvim](https://github.com/LunarVim/LunarVim) - `Abandoned`
  - [Motrix](https://github.com/agalwood/Motrix) - `Abandoned`
  - [StableSwarmUI](https://github.com/Stability-AI/StableSwarmUI) - `Abandoned`
  - [Whisky](https://github.com/Whisky-App/Whisky) - `Abandoned`
  - [SpaceVim](https://github.com/SpaceVim/SpaceVim) - `Abandoned`
  - [Readarr](https://github.com/Readarr/Readarr) - `Abandoned`
  - [Lenovo Legion Toolkit](https://github.com/BartoszCichecki/LenovoLegionToolkit) - `Abandoned`
  - [Cody](https://github.com/sourcegraph/cody-public-snapshot) - `Closed Source`
  - [Maybe](https://github.com/maybe-finance/maybe) - `Closed Source`
  - [Spyglass](https://github.com/spyglass-search/spyglass) - `Abandoned`
  - [myDrive](https://github.com/subnub/myDrive) - `Abandoned`
  - [VimWiki](https://github.com/vimwiki/vimwiki) - `Abandoned`
  - [Olive](https://github.com/olive-editor/olive) - `Abandoned`
  - [PairDrop](https://github.com/schlagmichdoch/PairDrop) - `Abandoned`
  - [HTTPie CLI](https://github.com/httpie/cli) - `Abandoned`
  - [fswatch](https://github.com/emcrisostomo/fswatch) - `Abandoned`
  - [AgentGPT](https://github.com/reworkd/agentgpt) - `Archived`
  - [h2oGPT](https://github.com/h2oai/h2ogpt) - `Archived`
  - [Overseerr](https://github.com/sct/overseerr) - `Archived`
  - [Reor](https://github.com/reorproject/reor) - `Archived`
  - [Jellyfin Desktop](https://github.com/jellyfin-archive/jellyfin-desktop-qt) - `Archived`
  - [Battery Toolkit](https://github.com/mhaeuser/Battery-Toolkit) - `Archived`
  - [Booklore](https://github.com/booklore-app/booklore) - `Deleted`
  - [Verba](https://github.com/weaviate/verba) - `Archived`
  - [Roo Code](https://github.com/RooCodeInc/Roo-Code) - `Archived`
  - [Void](https://github.com/voideditor/void) - `Archived`
  - [Refact](https://github.com/smallcloudai/refact) - `Archived`
  - [Maestral](https://github.com/samschott/maestral) - `Archived`
  - [File Browser](https://github.com/filebrowser/filebrowser) - `Archived`
  - [Airweave](https://github.com/airweave-ai/airweave) - `Archived`
  - [Papermerge DMS](https://github.com/ciur/papermerge) - `Archived`
  - [SpotiFlac](https://github.com/spotbye/SpotiFLAC) - `Deleted`
</details>


## Honorable Mentions of Closed-Source Software
Some proprietary software just deserve recognition.
- [Davinci Resolve](https://www.blackmagicdesign.com/products/davinciresolve) - Professional Editing, Color, Effects and Audio Post!
- [Obsidian](https://obsidian.md/) - The free and flexible app for your private thoughts. 
- [LM Studio](https://lmstudio.ai/) - Discover, download, and run local LLMs
- [JetBrains](https://www.jetbrains.com/) - A rich suite of tools that provide an exceptional developer experience
- [Raycast](https://www.raycast.com/) - A collection of powerful productivity tools all within an extendable launcher.

## FAQ
<details>
  <summary><b>Stars aren't a good metric to guage popularity/quality.</b></summary> <br />
The minimum star count of 1k has been a major point of contention. Admittedly, star counts don't always reflect project popularity and quality. Stars are biased towards developers because they are the ones with a GitHub account, thus leaving out the input of the end users. But no solution is going to be a one size fits all solution. It's critically important that as the list scales it doesn't devolve into a clutter trap, even if the price is some projects getting left out.
<p>&nbsp;</p>
Stars tend to be synonomous with community recognition, making it a good starting point for further vetting to check for contributors, future plans, and popularity. Most compotent software will have no trouble reaching the 1k star count. This requirement is also just the first step for further vetting.
<p>&nbsp;</p>
Artificial star counts (EX: buying stars) has also been brought up. This isn't that big of a problem, again, stars are just to quality a project for further vetting. We check community engagement, developer responsiveness and the project's statistics over time. A popular project should have lots of community activity, GitHub issues, pr's, etc. Evidence of foul play will disquality a project. 
</details>

## License
This project is released under the `MIT license`, hereby granting anyone to use, distribute, or modify this project for, but not limited to, commercial purposes. See the license tab for further information. 

<p>&nbsp;</p>

<p align="center">
<table>
<tbody>
<td align="center" width="2000px" height="100px">
<b><a href="#table-of-contents">Go To Top</a></b><br>
</td>
<td align="center" width="2000px" height="100px">
<b><a href="https://opensource.org/">Open Source Initiative</a></b><br>
</td>
</tbody>
</table>
</p>

