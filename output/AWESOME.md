<div align="center">

# Awesome AI & LLM Tools

A curated list of awesome AI and Large Language Model tools, frameworks, and resources

[![Last Updated](https://img.shields.io/badge/last_updated-2026--12--11-blue?style=flat-square)](#)
[![Repos](https://img.shields.io/badge/repos-78-green?style=flat-square)](#)
[![Awesome](https://awesome.re/badge-flat2.svg)](https://awesome.re)
[![Auto-Updated](https://img.shields.io/badge/auto--updated-daily-orange?style=flat-square)](#)

</div>

---

A curated collection of outstanding AI and Large Language Model (LLM) tools,
frameworks, libraries, and resources. Automatically updated daily by
[awesome-curator](https://github.com/Ahmed-Elshaarawy/awesome-curator).

> **Auto-generated** by [awesome-curator](https://github.com/Ahmed-Elshaarawy/awesome-curator) · Last run: `2026-12-11 22:39 UTC`

---

## Contents

- [LLM Frameworks & Libraries](#llm-frameworks-libraries)
- [AI Agents & Orchestration](#ai-agents-orchestration)
- [Vector Databases & Search](#vector-databases-search)
- [Fine-tuning & Training](#fine-tuning-training)
- [Evaluation & Benchmarking](#evaluation-benchmarking)
- [Deployment & Inference Serving](#deployment-inference-serving)
- [RAG & Prompt Engineering](#rag-prompt-engineering)
- [Multimodal & Vision-Language](#multimodal-vision-language)

---


## LLM Frameworks & Libraries

> Core frameworks and libraries for building applications with large language models

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**ECC**](https://github.com/affaan-m/ECC) | The agent harness performance optimization system. Skills, instincts, memory, security, and research-first development for Claude Code, Codex, Opencode, Cursor and beyond. | 321.3k ⭐ | JavaScript | 2026-12-11 |
| [**hermes-agent**](https://github.com/NousResearch/hermes-agent) | The agent that grows with you | 270.7k ⭐ | Python | 2026-12-11 |
| [**firecrawl**](https://github.com/firecrawl/firecrawl) | Firecrawl is the knowledge infrastructure to make your agents smarter. It connects your agents to the web, and to Alexandria, our library of everything else. | 219.4k ⭐ | TypeScript | 2026-12-11 |
| [**ponytail**](https://github.com/DietrichGebert/ponytail) | Makes your AI agent think like the laziest senior dev in the room. The best code is the code you never wrote. | 209.3k ⭐ | JavaScript | 2026-12-11 |
| [**markitdown**](https://github.com/microsoft/markitdown) | Python tool for converting files and office documents to Markdown. | 201.0k ⭐ | Python | 2026-12-11 |
| [**ollama**](https://github.com/ollama/ollama) | Get up and running with Inkling, Kimi, GLM, MiniMax, DeepSeek, gpt-oss, Qwen, Gemma and other models. | 190.0k ⭐ | Go | 2026-12-11 |
| [**AutoGPT**](https://github.com/Significant-Gravitas/AutoGPT) | AutoGPT gives you a team of AI experts for research, content, sales, and operations. Use the managed platform or self-host with your own infrastructure and model access. | 188.5k ⭐ | Python | 2026-12-11 |
| [**prompts.chat**](https://github.com/f/prompts.chat) | f.k.a. Awesome ChatGPT Prompts. Share, discover, and collect prompts from the community. Free and open source — self-host for your organization with complete privacy. | 179.9k ⭐ | MDX | 2026-12-11 |
| [**transformers**](https://github.com/huggingface/transformers) | 🤗 Transformers: the model-definition framework for state-of-the-art machine learning models in text, vision, audio, and multimodal models, for both inference and training. | 169.8k ⭐ | Python | 2026-12-11 |
| [**dify**](https://github.com/langgenius/dify) | Build Agentic workflows, RAG pipelines, with rich AI model and tool support on one collaborative workspace. Deploy on cloud, VPC, or self-hosted, so teams move from prototype to production without reb… | 162.9k ⭐ | Python | 2026-12-11 |
| [**open-webui**](https://github.com/open-webui/open-webui) | User-friendly AI Interface (Supports Ollama, OpenAI API, ...) | 160.8k ⭐ | Svelte | 2026-12-11 |
| [**graphify**](https://github.com/Graphify-Labs/graphify) | Turn any codebase, with its docs, SQL schemas, configs, and PDFs, into a queryable knowledge graph. A /graphify skill for Claude Code, Cursor, Codex, and Gemini CLI: local deterministic AST parsing, e… | 159.9k ⭐ | Python | 2026-12-11 |


## AI Agents & Orchestration

> Frameworks for building autonomous, multi-step AI agents and workflows

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**Agent-Reach**](https://github.com/Panniantong/Agent-Reach) | Give your AI agent eyes to see the entire internet. Read & search Twitter, Reddit, YouTube, GitHub, Bilibili, XiaoHongShu — one CLI, zero API fees. | 119.6k ⭐ | Python | 2026-12-11 |
| [**career-ops**](https://github.com/career-ops-hq/career-ops) | Open-source AI job search agent and job finder: scan job boards, score each job 1-5 against your CV before you apply, tailor an ATS-friendly resume and cover letter, get interview prep and an applicat… | 88.0k ⭐ | JavaScript | 2026-12-11 |
| [**ppt-master**](https://github.com/hugohe3/ppt-master) | AI turns documents or topics into real, native PowerPoint decks—with native shapes, transitions and animations, data-backed charts and tables on demand, audio narration from speaker notes, and support… | 84.0k ⭐ | Python | 2026-12-11 |
| [**ai-agents-for-beginners**](https://github.com/microsoft/ai-agents-for-beginners) | 18 Lessons to Get Started Building AI Agents | 82.8k ⭐ | Jupyter Notebook | 2026-12-11 |
| [**learn-claude-code**](https://github.com/shareAI-lab/learn-claude-code) | Bash is all you need -  A nano claude code–like 「agent harness」, built from 0 to 1 | 81.6k ⭐ | Python | 2026-12-11 |
| [**daily_stock_analysis**](https://github.com/ZhuLinsen/daily_stock_analysis) | LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行。  LLM-powered multi-market stock analysis system with multi-source market data, real-time news, decision dashboard, automated notifications, and cost-f… | 77.2k ⭐ | Python | 2026-12-11 |
| [**Front-End-Checklist**](https://github.com/thedaviddias/Front-End-Checklist) | 🗂 The essential checklist for modern web development, for humans and AI agents | 75.0k ⭐ | MDX | 2026-12-11 |
| [**ai-agent-book**](https://github.com/bojieli/ai-agent-book) | 《深入理解 AI Agent：设计原理与工程实践》（李博杰 著）开源主仓库：全书正文、编译版 PDF 与按章配套代码 | 61.3k ⭐ | Python | 2026-12-11 |
| [**nanobot**](https://github.com/HKUDS/nanobot) | Your lightweight open-source personal agent. | 50.7k ⭐ | Python | 2026-12-11 |
| [**CowAgent**](https://github.com/zhayujie/CowAgent) | Open-source personal AI assistant & Agent Harness. Plans tasks, runs tools and skills, self-evolves with memory and knowledge. Multi-agent, multi-model, multi-channel. Lightweight, extensible, one-lin… | 48.3k ⭐ | Python | 2026-12-11 |


## Vector Databases & Search

> Databases and libraries optimised for vector embeddings and semantic similarity search

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**generative-ai-for-beginners**](https://github.com/microsoft/generative-ai-for-beginners) | 21 Lessons, Get Started Building with Generative AI | 125.2k ⭐ | Jupyter Notebook | 2026-12-11 |
| [**claude-mem**](https://github.com/thedotmack/claude-mem) | Persistent Context Across Sessions for Every Agent –  Captures everything your agent does during sessions, compresses it with AI, and injects relevant context back into future sessions. Works with Cla… | 122.6k ⭐ | TypeScript | 2026-12-11 |
| [**supabase**](https://github.com/supabase/supabase) | The Postgres development platform. Supabase gives you a dedicated Postgres database to build your web, mobile, and AI applications. | 116.0k ⭐ | TypeScript | 2026-12-11 |
| [**ruflo**](https://github.com/ruvnet/ruflo) | 🌊 The original agent harness. Deploy intelligent multi-player swarms, coordinate autonomous workflows, and build conversational AI systems. Features adaptive memory, self-learning intelligence, federa… | 84.1k ⭐ | TypeScript | 2026-12-11 |
| [**redis**](https://github.com/redis/redis) | For developers, who are building real-time data-driven applications, Redis is the preferred, fastest, and most feature-rich cache, data structure server, and document and vector query engine. | 78.0k ⭐ | C | 2026-12-11 |
| [**anything-llm**](https://github.com/Mintplex-Labs/anything-llm) | Stop renting your intelligence. Own it with AnythingLLM. Everything you need for a powerful local-first agent experience | 69.1k ⭐ | JavaScript | 2026-12-11 |
| [**meilisearch**](https://github.com/meilisearch/meilisearch) | A lightning-fast search engine API bringing AI-powered hybrid search to your sites and applications. | 60.2k ⭐ | Rust | 2026-12-11 |
| [**serviette**](https://github.com/pathwaycom/serviette) | A no-code RAG server that keeps answers in sync with your documents. Works with 8 vector databases. Built on Pathway. | 58.6k ⭐ | Python | 2026-12-11 |
| [**llama_index**](https://github.com/run-llama/llama_index) | LlamaIndex is the document processing platform for AI | 53.2k ⭐ | Python | 2026-12-11 |
| [**milvus**](https://github.com/milvus-io/milvus) | Milvus is a high-performance, cloud-native vector database built for scalable vector ANN search | 46.9k ⭐ | Go | 2026-12-11 |


## Fine-tuning & Training

> Tools for fine-tuning, instruction-tuning, and training large language models

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**LLMs-from-scratch**](https://github.com/rasbt/LLMs-from-scratch) | Implement a ChatGPT-like LLM in PyTorch from scratch, step by step | 109.8k ⭐ | Jupyter Notebook | 2026-12-11 |
| [**unsloth**](https://github.com/unslothai/unsloth) | Local UI to run and train LLMs and diffusion models. Supports GGUF, MLX, Qwen4, DeepSeek-V4.1, MiniMax-H3, Gemma 4, FLUX and more. | 83.4k ⭐ | Python | 2026-12-11 |
| [**LlamaFactory**](https://github.com/hiyouga/LlamaFactory) | Unified Efficient Fine-Tuning of 100+ LLMs & VLMs (ACL 2024) | 76.5k ⭐ | Python | 2026-12-11 |
| [**annotated_deep_learning_paper_implementations**](https://github.com/labmlai/annotated_deep_learning_paper_implementations) | 🧑‍🏫 60+ Implementations/tutorials of deep learning papers with side-by-side notes 📝; including transformers (original, xl, switch, feedback, vit, ...), optimizers (adam, adabelief, sophia, ...), gans(… | 67.9k ⭐ | Python | 2026-12-11 |
| [**airllm**](https://github.com/lyogavin/airllm) | AirLLM 2.8T LLM inference with single 4GB GPU | 44.2k ⭐ | Jupyter Notebook | 2026-12-11 |
| [**self-llm**](https://github.com/datawhalechina/self-llm) | 《开源大模型食用指南》针对中国宝宝量身打造的基于Linux环境快速微调（全参数/Lora）、部署国内外开源大模型（LLM）/多模态大模型（MLLM）教程 | 33.0k ⭐ | Jupyter Notebook | 2026-12-11 |
| [**LLaVA**](https://github.com/haotian-liu/LLaVA) | [NeurIPS'23 Oral] Visual Instruction Tuning (LLaVA) built towards GPT-4V level capabilities and beyond. | 25.1k ⭐ | Python | 2026-12-11 |
| [**CosyVoice**](https://github.com/QwenAudio/CosyVoice) | Multi-lingual large voice generation model, providing inference, training and deployment full-stack ability. | 24.7k ⭐ | Python | 2026-12-11 |
| [**awesome-ai-engineering**](https://github.com/dipakkr/awesome-ai-engineering) | 🚀 A curated collection of AI engineering resources, roadmaps, tools, and projects covering LLMs, RAG, AI Agents, MCP, fine-tuning, evaluations, and production AI systems. | 22.7k ⭐ | — | 2026-12-11 |
| [**peft**](https://github.com/huggingface/peft) | 🤗 PEFT: State-of-the-art Parameter-Efficient Fine-Tuning. | 22.0k ⭐ | Python | 2026-12-11 |


## Evaluation & Benchmarking

> Frameworks for evaluating, benchmarking, and monitoring LLM quality and safety

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**litellm**](https://github.com/BerriAI/litellm) | The fastest, litest AI Gateway. Rust core with Python SDK. Call 100+ LLM APIs in OpenAI (or native) format with cost tracking, guardrails, load balancing, and logging [Bedrock, Azure, OpenAI, Anthropi… | 65.0k ⭐ | Python | 2026-12-11 |
| [**Made-With-ML**](https://github.com/GokuMohandas/Made-With-ML) | Learn how to develop, deploy and iterate on production-grade ML applications. | 50.4k ⭐ | Jupyter Notebook | 2026-12-11 |
| [**iFixAi**](https://github.com/ifixai-ai/iFixAi) | Independent Auditing of AI Agents. Run by human or the agent itself, to answer the most crucial question in the AI Agent Economy. Is the agent doing what is supposed to do? With iFixAi you can have th… | 47.5k ⭐ | Python | 2026-12-11 |
| [**langfuse**](https://github.com/langfuse/langfuse) | 🪢 Open source AI engineering platform: AI Gateway, agent observability, evals, and prompt/skill management, built on OpenTelemetry. One open platform for every AI call and every agent. Self-host or us… | 38.5k ⭐ | TypeScript | 2026-12-11 |
| [**composio**](https://github.com/ComposioHQ/composio) | Composio powers 1000+ toolkits, tool search, context management, authentication, and a sandboxed workbench to help you build AI agents that turn intent into action. | 31.6k ⭐ | TypeScript | 2026-12-11 |
| [**mlflow**](https://github.com/mlflow/mlflow) | The open source AI engineering platform for agents, LLMs, and ML models. MLflow enables teams of all sizes to debug, evaluate, monitor, and optimize production-quality AI applications while controllin… | 29.2k ⭐ | Python | 2026-12-11 |
| [**promptfoo**](https://github.com/promptfoo/promptfoo) | Test your prompts, agents, and RAGs. Red teaming/pentesting/vulnerability scanning for AI. Compare performance of GPT, Claude, Gemini, DeepSeek, and more. Simple declarative configs with command line… | 28.3k ⭐ | TypeScript | 2026-12-11 |
| [**llm-action**](https://github.com/liguodongiot/llm-action) | 本项目旨在分享大模型相关技术原理以及实战经验（大模型工程化、大模型应用落地） | 25.3k ⭐ | HTML | 2026-12-11 |


## Deployment & Inference Serving

> High-performance runtimes and platforms for serving LLMs in production

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**vllm**](https://github.com/vllm-project/vllm) | A high-throughput and memory-efficient inference and serving engine for LLMs | 98.7k ⭐ | Python | 2026-12-11 |
| [**gpt4all**](https://github.com/nomic-ai/gpt4all) | GPT4All: Run Local LLMs on Any Device. Open-source and available for commercial use. | 77.3k ⭐ | C++ | 2026-12-11 |
| [**ray**](https://github.com/ray-project/ray) | Ray is an AI compute engine. Ray consists of a core distributed runtime and a set of AI Libraries for accelerating ML workloads. | 44.5k ⭐ | Python | 2026-12-11 |
| [**gitleaks**](https://github.com/gitleaks/gitleaks) | Find secrets with Gitleaks 🔑 | 31.7k ⭐ | Go | 2026-12-11 |
| [**faster-whisper**](https://github.com/SYSTRAN/faster-whisper) | Faster Whisper transcription with CTranslate2 | 27.4k ⭐ | Python | 2026-12-11 |
| [**Qbot**](https://github.com/UFund-Me/Qbot) | [🔥updating ...] AI 自动量化交易机器人(完全本地部署) AI-powered Quantitative Investment Research Platform. 📃 online docs: https://ufund-me.github.io/Qbot   ✨ :news: qbot-mini: https://github.com/Charmve/iQuant | 18.9k ⭐ | Jupyter Notebook | 2026-12-11 |
| [**Chinese-LLaMA-Alpaca**](https://github.com/ymcui/Chinese-LLaMA-Alpaca) | 中文LLaMA&Alpaca大语言模型+本地CPU/GPU训练部署 (Chinese LLaMA & Alpaca LLMs) | 18.9k ⭐ | Python | 2026-12-11 |
| [**turbovec**](https://github.com/RyanCodrai/turbovec) | A vector index built on TurboQuant, written in Rust with Python bindings | 17.6k ⭐ | Rust | 2026-12-11 |
| [**openvino**](https://github.com/openvinotoolkit/openvino) | OpenVINO™ is an open source toolkit for optimizing and deploying AI inference | 13.8k ⭐ | C++ | 2026-12-11 |
| [**litgpt**](https://github.com/Lightning-AI/litgpt) | 20+ high-performance LLMs with recipes to pretrain, finetune and deploy at scale. | 13.8k ⭐ | Python | 2026-12-11 |


## RAG & Prompt Engineering

> Tools for retrieval-augmented generation, prompt engineering, and context management

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**langchain**](https://github.com/langchain-ai/langchain) | The agent engineering platform. | 150.7k ⭐ | Python | 2026-12-11 |
| [**awesome-llm-apps**](https://github.com/Shubhamsaboo/awesome-llm-apps) | 100+ AI Agents, Agent Skills and RAG Apps - Free and Open Source. | 147.7k ⭐ | Python | 2026-12-11 |
| [**caveman**](https://github.com/JuliusBrussee/caveman) | why use many token when few token do trick. Skill + local proxy for coding agents: shorter answers, smaller tool output, every original recoverable. | 126.2k ⭐ | Go | 2026-12-11 |
| [**ragflow**](https://github.com/infiniflow/ragflow) | RAGFlow is an agent-native database: a Retrieval-Augmented Generation (RAG) engine that grew into context infrastructure. | 95.5k ⭐ | Go | 2026-12-11 |
| [**PaddleOCR**](https://github.com/PaddlePaddle/PaddleOCR) | Turn any PDF or image document into structured data for your AI. A powerful, lightweight OCR toolkit that bridges the gap between images/PDFs and LLMs. Supports 100+ languages. | 94.2k ⭐ | Python | 2026-12-11 |
| [**hello-agents**](https://github.com/datawhalechina/hello-agents) | 📚 《从零开始构建智能体》——从零开始的智能体原理与实践教程 | 89.8k ⭐ | Python | 2026-12-11 |
| [**crawl4ai**](https://github.com/unclecode/crawl4ai) | Official Crawl4AI Cloud: a hosted web scraping, extraction, and search API for AI agents. Free API key, 1,000 credits a month, no card. Fully open source: this repo is the Apache-2.0 crawler that powe… | 88.9k ⭐ | Python | 2026-12-11 |
| [**headroom**](https://github.com/headroomlabs-ai/headroom) | Compress tool outputs, logs, files, and RAG chunks before they reach the LLM. 20% fewer tokens for coding agents, 60-95% fewer tokens for JSON, same answers. Library, proxy, MCP server. | 81.9k ⭐ | Python | 2026-12-11 |
| [**Prompt-Engineering-Guide**](https://github.com/dair-ai/Prompt-Engineering-Guide) | 🐙 Guides, papers, lessons, notebooks and resources for prompt engineering, context engineering, RAG, and AI Agents. | 80.7k ⭐ | MDX | 2026-12-11 |
| [**humanizer**](https://github.com/blader/humanizer) | Agent skill that removes signs of AI-generated writing from text | 79.6k ⭐ | Python | 2026-12-11 |


## Multimodal & Vision-Language

> Models and tools combining text, images, audio, and other modalities

| Repository | Description | Stars | Language | Updated |
|:-----------|:------------|------:|:--------:|:-------:|
| [**stable-diffusion-webui**](https://github.com/AUTOMATIC1111/stable-diffusion-webui) | Stable Diffusion web UI | 165.4k ⭐ | Python | 2026-12-11 |
| [**OpenMontage**](https://github.com/OpenMontageInc/OpenMontage) | World's first open-source, agentic video production system. 12 production pipelines, 100+ tools, 700+ agent skill and production-knowledge files. Turn your AI coding assistant into a full video produc… | 87.1k ⭐ | Python | 2026-12-11 |
| [**LocalAI**](https://github.com/mudler/LocalAI) | LocalAI is the open-source AI engine. Run any model - LLMs, vision, voice, image, video - on any hardware. No GPU required. | 50.8k ⭐ | Go | 2026-12-11 |
| [**sglang**](https://github.com/sgl-project/sglang) | SGLang is a high-performance serving framework for large language models and multimodal models. | 39.7k ⭐ | Python | 2026-12-11 |
| [**Open-Generative-AI**](https://github.com/Anil-matcha/Open-Generative-AI) | Uncensored AI Image & Video Generator — Free AI image & video generation studio with 800+ models (Flux, Midjourney, Kling, Sora, Veo). No content filters. Self-hosted, MIT licensed. | 38.6k ⭐ | JavaScript | 2026-12-11 |
| [**khoj**](https://github.com/khoj-ai/khoj) | Your AI second brain. Self-hostable. Get answers from the web or your docs. Build custom agents, schedule automations, do deep research. Turn any online or local LLM into your personal, autonomous AI… | 38.4k ⭐ | Python | 2026-12-11 |
| [**diffusers**](https://github.com/huggingface/diffusers) | 🤗 Diffusers: State-of-the-art diffusion models for image, video, and audio generation in PyTorch. | 35.1k ⭐ | Python | 2026-12-11 |
| [**guizang-ppt-skill**](https://github.com/op7418/guizang-ppt-skill) | AI-agent Skill for generating polished HTML slide decks: editorial magazine and Swiss layouts, image prompts, social covers, and a WebGL/low-power presentation runtime. | 31.2k ⭐ | HTML | 2026-12-11 |


---


## Contributing

Want to add a tool, fix a description, or add a new category?
See [CONTRIBUTING.md](CONTRIBUTING.md) — contributions are welcome!

## License

[MIT](LICENSE) — auto-generated content retains the respective repository's own license.

---

<sub>
Generated by <a href="https://github.com/Ahmed-Elshaarawy/awesome-curator">awesome-curator</a>
on 2026-12-11 at 22:39:40 UTC.
Powered by the GitHub API + PyGitHub + aiohttp + Jinja2.
</sub>
