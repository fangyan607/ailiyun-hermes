# Hermes Agent 全局技能完整清单

> 最后更新：2026-06-09
> 技能总数：116 个 (含系统内置 + 用户新增)

---

## 目录

- [自主 AI 智能体 (Autonomous AI Agents)](#自主-ai-智能体-autonomous-ai-agents)
- [创作 (Creative)](#创作-creative)
- [数据科学 (Data Science)](#数据科学-data-science)
- [DevOps](#devops)
- [邮件 (Email)](#邮件-email)
- [游戏 (Gaming)](#游戏-gaming)
- [GitHub](#github)
- [Hermes Agent](#hermes-agent)
- [休闲 (Leisure)](#休闲-leisure)
- [MCP](#mcp)
- [媒体 (Media)](#媒体-media)
- [ML/MLOps](#mlmlops)
- [笔记 (Note-taking)](#笔记-note-taking)
- [制作 (Production)](#制作-production)
- [效率工具 (Productivity)](#效率工具-productivity)
- [红队测试 (Red-teaming)](#红队测试-red-teaming)
- [研究 (Research)](#研究-research)
- [智能家居 (Smart Home)](#智能家居-smart-home)
- [软件开发 (Software Development)](#软件开发-software-development)

---

## 自主 AI 智能体 (Autonomous AI Agents)

### claude-code
- **用途**：委托 Claude Code CLI 处理代码（功能开发、代码审查、PR 管理）
- **触发场景**：需要独立 AI Agent 完成编码任务时
- **依赖**：Claude Code CLI 安装在系统上

### codex
- **用途**：委托 OpenAI Codex CLI 处理代码（功能开发、代码审查、PR 管理）
- **触发场景**：需要 Codex 处理独立编码任务时
- **依赖**：OpenAI Codex CLI

### opencode
- **用途**：委托 OpenCode CLI 处理代码（功能开发、代码审查）
- **触发场景**：需要 OpenCode 处理独立编码任务时
- **依赖**：OpenCode CLI

---

## 创作 (Creative)

### architecture-diagram
- **用途**：生成深色主题 SVG 架构图/云架构图/基础设施图（单文件 HTML）
- **触发场景**：需要绘制系统架构、网络拓扑、部署架构图时
- **输出**：深色主题 SVG 嵌入 HTML，可直接浏览器打开

### ascii-art
- **用途**：ASCII 艺术生成（pyfiglet、cowsay、boxes、图片转 ASCII）
- **触发场景**：需要终端风格图样、大字标题、装饰性 ASCII 时
- **输出**：纯文本 ASCII 艺术

### ascii-video
- **用途**：视频/音频转彩色 ASCII MP4/GIF
- **触发场景**：需要将视频或音频转为 ASCII 风格动画时

### baoyu-comic
- **用途**：生成知识漫画（教育、传记、教程风格）
- **触发场景**：需要将知识点以漫画形式呈现时
- **输出**：HTML 格式漫画

### baoyu-infographic
- **用途**：生成信息图（21种布局 × 21种风格）
- **触发场景**：需要可视化数据、时间线、流程图等信息图时
- **输出**：信息图 HTML

### chinese-classic-illustration
- **用途**：中国古典白描线描插图绘制（SVG 格式）
- **触发场景**：需要国学/传统文化配图时。覆盖孔子、佛陀、老子、庄子等人物群像，山水、禅修、讲学、坐忘等场景
- **输出**：纯 SVG 文件，仿宣纸底色 + 黑墨线描，无着色
- **触发词**：画插图、配图、白描、线描、古典插图、国学配图、中式插画

### claude-design
- **用途**：一次性 HTML 设计作品（着陆页、演示文稿、原型）
- **触发场景**：需要快速创建一个视觉演示页面时

### comfyui
- **用途**：ComfyUI 图片/视频/音频生成（安装、启动、管理节点/模型、运行工作流）
- **触发场景**：需要 ComfyUI 图像生成、视频生成、音频生成时

### design-md
- **用途**：编写/验证/导出 Google DESIGN.md token 规范文件
- **触发场景**：需要为项目编写设计规范文档时

### excalidraw
- **用途**：生成手绘风格 Excalidraw JSON 图表（架构图、流程图、时序图）
- **触发场景**：需要草图风格的手绘图表时
- **输出**：Excalidraw JSON 格式

### huashu-design
- **用途**：花叔设计 —— 一体化设计能力
- **触发场景**：做原型、设计 Demo、交互原型、HTML 演示、动画 Demo、设计变体、评审设计
- **专长**：Junior Designer 工作流、React+Babel、Spearker Notes 演示、App 原型（真图+交互）、变体切换、Playwright 验证
- **触发词**：做原型、设计Demo、交互原型、HTML演示、动画Demo、设计变体、评审、好不好看

### humanizer
- **用途**：去除 AI 痕迹，添加真实人声
- **触发场景**：需要让 AI 生成文本看起来更像人类撰写时

### ideation
- **用途**：通过创意约束生成项目创意
- **触发场景**：需要发散思维、生成多个项目方向或创意方案时

### manim-video
- **用途**：Manim CE 动画 —— 3Blue1Brown 风格数学/算法视频
- **触发场景**：需要数学科普动画、算法可视化视频时
- **依赖**：Manim CE

### p5js
- **用途**：p5.js 创意编程（生成艺术、着色器、交互、3D）
- **触发场景**：需要生成艺术、交互式视觉、粒子系统等创意编码时

### pixel-art
- **用途**：像素艺术生成（NES、Game Boy、PICO-8 等时代调色板）
- **触发场景**：需要复古像素风格图像时

### popular-web-designs
- **用途**：54个真实设计系统的 HTML/CSS 复现（Stripe、Linear、Vercel 等）
- **触发场景**：需要参考或借用大厂设计系统风格时

### pretext
- **用途**：DOM-free 文本布局 —— ASCII 艺术、绕障排版、动力字体游戏
- **触发场景**：需要文本驱动的创意浏览器 Demo 时

### sketch
- **用途**：一次性 HTML 线框（2-3个设计变体对比）
- **触发场景**：需要快速产出多个设计方向让用户选择时

### songwriting-and-ai-music
- **用途**：歌曲创作 + Suno AI 音乐提示词
- **触发场景**：需要写歌词或生成 Suno AI 音乐提示时

### touchdesigner-mcp
- **用途**：通过 twozero MCP 控制运行中的 TouchDesigner 实例
- **触发场景**：需要程序化控制 TouchDesigner（创建节点、连线、设置参数、执行 Python）

---

## 数据科学 (Data Science)

### jupyter-live-kernel
- **用途**：通过实时 Jupyter Kernel 迭代 Python（hamelnb）
- **触发场景**：需要交互式 Python 数据分析、测试、可视化时

---

## DevOps

### kanban-orchestrator
- **用途**：看板编排 —— 任务分解 + 专家名册 + 路由规则
- **触发场景**：需要将复杂任务通过看板系统分配给多个专业 Agent 时

### kanban-worker
- **用途**：Kanban 工作者的坑、示例和边界情况
- **触发场景**：Agent 从 Kanban 系统领取任务后需要了解具体操作规范时

### strategic-project-launch
- **用途**：战略文档 → 多智能体项目启动
- **触发场景**：从一份战略计划文档启动多 Agent 项目时
- **工作流**：读计划文档 → 分解为领域 Agent（角色卡）→ 构建看板+仪表盘+周报系统 → 创建 SOP 知识库

### webhook-subscriptions
- **用途**：Webhook 订阅 —— 事件驱动的 Agent 运行
- **触发场景**：需要 Agent 在收到 Webhook 事件时自动运行时

---

## 邮件 (Email)

### himalaya
- **用途**：Himalaya CLI —— 终端 IMAP/SMTP 邮件管理
- **触发场景**：需要在终端发送、接收、搜索邮件时
- **依赖**：Himalaya CLI

---

## 游戏 (Gaming)

### minecraft-modpack-server
- **用途**：托管 Modded Minecraft 服务器（CurseForge、Modrinth）
- **触发场景**：需要搭建或管理 Modded Minecraft 服务器时

### pokemon-player
- **用途**：通过无头模拟器 + RAM 读取玩宝可梦游戏
- **触发场景**：需要自动化玩宝可梦游戏时

---

## GitHub

### codebase-inspection
- **用途**：用 pygount 检查代码库统计信息（代码行数、语言、比例）
- **触发场景**：需要了解项目规模、语言分布时

### github-auth
- **用途**：GitHub 认证设置（HTTPS 令牌、SSH 密钥、gh CLI 登录）
- **触发场景**：首次设置 GitHub 访问权限时

### github-code-review
- **用途**：审查 GitHub PR（diff 分析、行内评论）
- **触发场景**：需要代码审查时（通过 gh CLI 或 REST API）

### github-issues
- **用途**：创建、分类、标记、分配 GitHub Issue
- **触发场景**：需要管理 GitHub Issue 时

### github-pr-workflow
- **用途**：GitHub PR 生命周期管理（分支、提交、开 PR、CI、合并）
- **触发场景**：需要走完一个 PR 的完整流程时

### github-repo-management
- **用途**：克隆/创建/复刻仓库、管理 remote 和 release
- **触发场景**：需要管理 GitHub 仓库结构时

---

## Hermes Agent

### hermes-agent
- **用途**：Hermes Agent 完整使用指南
- **触发场景**：配置/调试 Hermes Agent、安装技能、设置语音/工具/网关时
- **涵盖**：CLI 用法、配置、Gateway 平台、技能、语音、工具、profile、贡献指南

### markdown-command-system
- **用途**：从结构化 Markdown 创建命令行界面
- **触发场景**：需要将 Markdown 文档解析为可执行的命令系统时

---

## 休闲 (Leisure)

### find-nearby
- **用途**：通过 OpenStreetMap 查找附近地点
- **触发场景**：需要找附近餐厅、咖啡厅、酒吧、药店等
- **支持**：坐标、地址、城市、邮编、Telegram 位置定位

---

## MCP

### mcporter
- **用途**：mcporter CLI —— 列出、配置、认证、调用 MCP 服务器/工具
- **触发场景**：需要 ad-hoc 连接 MCP 服务器时

### native-mcp
- **用途**：Hermes 原生 MCP 客户端 —— 连接 stdio/HTTP 服务器、注册工具
- **触发场景**：需要将 MCP 工具集成到 Hermes 工具链时

---

## 媒体 (Media)

### gif-search
- **用途**：从 Tenor 搜索/下载 GIF
- **触发场景**：需要在回复中嵌入 GIF 动图时

### heartmula
- **用途**：HeartMuLa —— 从歌词+标签生成 Suno 风格歌曲
- **触发场景**：需要快速生成音乐时

### songsee
- **用途**：音频频谱图/特征分析（mel、chroma、MFCC）
- **触发场景**：需要分析音频文件特征时

### spotify
- **用途**：Spotify 控制（播放、搜索、队列、管理播放列表和设备）
- **触发场景**：需要控制 Spotify 播放时

### youtube-content
- **用途**：YouTube 视频转录 → 摘要、帖子、博客
- **触发场景**：需要从 YouTube 视频提取文字内容时

---

## ML/MLOps

### audiocraft-audio-generation
- **用途**：音乐/音效生成（MusicGen、AudioGen）
- **触发场景**：需要从文字描述生成音乐或音效时
- **依赖**：PyTorch、AudioCraft

### axolotl
- **用途**：YAML 配置的 LLM 微调（LoRA、DPO、GRPO）
- **触发场景**：需要微调 LLM 时
- **专长**：YAML 驱动、支持多种微调策略

### clip
- **用途**：OpenAI CLIP —— 零样本图像分类、图像文本匹配、跨模态检索
- **触发场景**：需要图片搜索、内容审核、图文匹配时

### dspy
- **用途**：声明式 LM 程序（自动优化提示、RAG 管线）
- **触发场景**：需要构建可靠 LM 管线、自动化提示工程时

### evaluating-llms-harness
- **用途**：60+ 学术基准评测 LLM（MMLU、HumanEval、GSM8K、TruthfulQA 等）
- **触发场景**：需要评测模型质量、对比模型、报告学术结果时

### fine-tuning-with-trl
- **用途**：TRL 强化学习微调（SFT + DPO + PPO/GRPO + Reward）
- **触发场景**：需要 RLHF、偏好对齐、奖励模型训练时

### gguf-quantization
- **用途**：GGUF 格式 + llama.cpp 量化（2-8bit）
- **触发场景**：需要将模型部署到消费级硬件、Apple Silicon 时

### grpo-rl-training
- **用途**：GRPO/RL 微调专家指南（用于推理和特定任务训练）
- **触发场景**：需要 GRPO 训练策略时

### guidance
- **用途**：约束 LLM 输出 —— 正则、语法、结构化 JSON/XML/代码
- **触发场景**：需要保证 LLM 输出格式正确时

### huggingface-hub
- **用途**：HuggingFace hf CLI —— 搜索/下载/上传模型和数据集
- **触发场景**：需要从 HuggingFace 获取或发布模型时

### llama-cpp
- **用途**：本地 GGUF 推理 + HF Hub 模型发现
- **触发场景**：需要本地运行 LLM 时

### modal-serverless-gpu
- **用途**：无服务器 GPU 云平台
- **触发场景**：需要按需 GPU 算力、部署 ML 模型 API 时

### obliteratus
- **用途**：去除 LLM 拒绝行为（diff-in-means 消融技术）
- **触发场景**：需要消融模型的安全拒绝机制时

### outlines
- **用途**：结构化 JSON/正则/Pydantic LLM 生成
- **触发场景**：需要保证 LLM 输出符合特定格式时

### peft-fine-tuning
- **用途**：参数高效微调（LoRA、QLoRA 等 25+ 方法）
- **触发场景**：需要有限 GPU 内存下微调大模型（7B-70B）时

### pytorch-fsdp
- **用途**：PyTorch FSDP 全分片数据并行训练
- **触发场景**：需要分布式训练大规模模型时

### segment-anything-model
- **用途**：SAM —— 零样本图像分割
- **触发场景**：需要用点/框/蒙版提示分割任意对象时

### serving-llms-vllm
- **用途**：vLLM 高吞吐量 LLM 推理服务
- **触发场景**：需要生产级 LLM API 部署时
- **专长**：PagedAttention、连续批处理、量化（GPTQ/AWQ/FP8）、张量并行

### stable-diffusion-image-generation
- **用途**：Stable Diffusion 文本到图像生成
- **触发场景**：需要从文字描述生成图像、图到图翻译、修图时

### unsloth
- **用途**：2-5x 加速 LoRA/QLoRA 微调，降低 VRAM 占用
- **触发场景**：需要更高效地微调 LLM 时

### weights-and-biases
- **用途**：W&B —— 实验日志、Sweep、模型注册、仪表盘
- **触发场景**：需要跟踪 ML 实验、管理模型版本时

### whisper
- **用途**：OpenAI Whisper 通用语音识别（99种语言、6种模型尺寸）
- **触发场景**：需要语音转文字、播客转录、多语言音频处理时

---

## 笔记 (Note-taking)

### obsidian
- **用途**：在 Obsidian 仓库中读、搜、创建、编辑笔记
- **触发场景**：需要查阅或更新 Obsidian 笔记时
- **要求**：设置 OBSIDIAN_VAULT_PATH 环境变量

---

## 制作 (Production)

### website-to-hyperframes
- **用途**：捕获网站并创建 HyperFrames 视频
- **触发场景**：用户提供 URL 并需要视频（产品介绍、社交广告、启动预告片）
- **工作流**：7 步：捕获 ⇒ DESIGN.md ⇒ 脚本 ⇒ 故事板 ⇒ 语音 ⇒ 构建 ⇒ 验证
- **视频类型**：社交广告(10-15s)、产品演示(30-60s)、功能发布(15-30s)、品牌短片(20-45s)

---

## 效率工具 (Productivity)

### airtable
- **用途**：Airtable REST API —— 记录 CRUD、过滤器、upsert
- **触发场景**：需要操作 Airtable 表格数据时

### digital-life
- **用途**：数字人生考古工具箱 —— 5个自我反思心理工具
- **触发场景**：遗产清算、社死考古、AI替身、前世、墓志铭
- **工具列表**：
  1. **前世** —— "你现在的执念，可能只是上辈子没做完的事。"
  2. **社死考古** —— "越尴尬的内容，往往越真实。"
  3. **AI替身** —— "你有多久没用真实的语气和人说话了？"
  4. **遗产清算** —— "你在数字世界花掉的时间，够换几条命？"
  5. **墓志铭** —— "在活着的时候，读到自己的结局。"
- **数据来源**：文字描述、浏览器代操作、文件/截图
- **安全铁律**：只看不碰，不保存原始数据，不替代心理诊断

### google-workspace
- **用途**：Gmail、日历、云端硬盘、文档、表格操作
- **触发场景**：需要管理 Google 工作区服务时

### linear
- **用途**：Linear —— 管理 Issue、项目、团队
- **触发场景**：需要通过 GraphQL API 操作 Linear 时

### maps
- **用途**：地理编码、POI 查询、路线规划、时区（OpenStreetMap/OSRM）
- **触发场景**：需要地图/位置相关服务时

### nano-pdf
- **用途**：编辑 PDF 文字、拼写、标题
- **触发场景**：需要修改 PDF 文件内容时

### notion
- **用途**：Notion API —— 页面、数据库、块、搜索
- **触发场景**：需要操作 Notion 工作空间时

### ocr-and-documents
- **用途**：从 PDF 和扫描件中提取文字
- **触发场景**：需要识别图片/扫描文档中的文字时

### powerpoint
- **用途**：创建、读取、编辑 .pptx 演示文稿
- **触发场景**：需要生成或修改 PowerPoint 文档时

---

## 红队测试 (Red-teaming)

### godmode
- **用途**：LLM 越狱技术
- **触发场景**：需要测试 LLM 安全边界的红队场景时
- **技术**：Parseltongue、GODMODE、ULTRAPLINIAN

---

## 研究 (Research)

### arxiv
- **用途**：按关键词、作者、分类、论文 ID 搜索 arXiv 论文
- **触发场景**：需要查找学术论文时

### blogwatcher
- **用途**：监控博客和 RSS/Atom 订阅源
- **触发场景**：需要跟踪特定博客或信息源的最新内容时

### llm-wiki
- **用途**：Karpathy 风格 LLM Wiki —— 构建/查询互相关联的 Markdown 知识库
- **触发场景**：需要构建持续增长的、结构化的知识库时
- **核心理念**：知识的积累而非每次都重新检索。与 RAG 不同，LLM Wiki 持续维护一个相互关联的 Markdown 文件集
- **架构**：三层 —— 原始资料层(raw/) + Wiki 层(entities/concepts/synthesis) + Schema 层(SCHEMA.md)
- **用户已建知识库**：位于 `/mnt/j/llm-wiki`，聚焦 AI Agent 平台领域，含 30+ Wiki 页面

### ml-paper-writing
- **用途**：写出版级 ML/AI 论文
- **触发场景**：需要从研究仓库起草论文时（NeurIPS、ICML、ICLR、ACL、AAAI、COLM）

### polymarket
- **用途**：Polymarket —— 查询预测市场、价格、订单簿、历史
- **触发场景**：需要获取 Polymarket 市场数据时

---

## 智能家居 (Smart Home)

### openhue
- **用途**：通过 OpenHue CLI 控制 Philips Hue 灯光、场景、房间
- **触发场景**：需要控制智能灯光系统时

---

## 软件开发 (Software Development)

### animejs ⭐（新增）
- **用途**：Anime.js × HyperFrames 确定性动画适配器
- **触发场景**：在 HyperFrames 合成中使用 Anime.js 动画时
- **核心要求**：autoplay: false、注册到 window.__hfAnime、有限 duration、同步构造

### code-review
- **用途**：代码审查指南（安全 + 质量）
- **触发场景**：需要审查代码的安全性和质量问题

### css-animations ⭐（新增）
- **用途**：CSS Keyframes × HyperFrames 确定性动画适配器
- **触发场景**：需要简单重复的 CSS 动效、背景运动、微光效果时
- **核心要求**：有限 animation-duration 和 iteration-count、fill-mode: both

### debugging-hermes-tui-commands
- **用途**：调试 Hermes TUI 斜杠命令
- **触发场景**：Hermes TUI 斜杠命令出现 Python/gateway/Ink UI 问题时

### gsap ⭐（新增）
- **用途**：GSAP × HyperFrames 动画参考（HyperFrames 主渲染路径）
- **触发场景**：在 HyperFrames 合成中编写 GSAP 动画时
- **核心要求**：paused: true、注册到 window.__timelines、无 async 构建、有限 repeat
- **涵盖**：to/from/fromTo、timeline position parameter、stagger、easing、labels、嵌套

### hermes-agent-skill-authoring
- **用途**：编写仓库内 SKILL.md（frontmatter、验证器、结构）
- **触发场景**：需要创建或修改 Hermes 技能时

### hyperframes ⭐（新增）
- **用途**：**HyperFrames 视频创作核心技能**
- **触发场景**：任何基于 HTML 的视频创作任务
- **核心概念**：HTML 是视频的源文件，data-* 属性控制时间，GSAP timeline 控制动画
- **涵盖**：composition 结构、data 属性、媒体组件、timeline contract、scene transitions、GSAP 规则、typography、layout 最佳实践、validation 流程
- **参考文件**：captions、TTS、audio-reactive、video-composition、beat-direction、transitions 等 15+ 参考页面

### hyperframes-cli ⭐（新增）
- **用途**：HyperFrames 命令行工具
- **触发场景**：搭建项目、lint、预览、渲染、转写、TTS
- **命令**：init、lint、inspect、preview、render、transcribe、tts、doctor、browser、info、upgrade

### hyperframes-media ⭐（新增）
- **用途**：HyperFrames 资产预处理
- **触发场景**：需要生成配音（TTS）、转录语音（Whisper）、去除背景（u2net）时
- **技术栈**：Kokoro-82M（TTS）、Whisper（转录）、u2net（去背）

### lottie ⭐（新增）
- **用途**：Lottie/dotLottie × HyperFrames 适配器
- **触发场景**：在 HyperFrames 合成中嵌入 Lottie 动画（AE 导出）时
- **核心要求**：autoplay: false、注册到 window.__hfLottie

### nextjs-r3f-cloudflare
- **用途**：Next.js 14 + React Three Fiber + Cloudflare 全栈网站
- **触发场景**：需要构建带有 3D 场景的现代网站时
- **技术栈**：Next.js 14 (App Router) + TypeScript + R3F + Drei + Three.js + Cloudflare Pages/Workers
- **用户偏好**：Japandi 风格（sand/ink/wood 配色）、Instrument Serif + Inter 字体

### node-inspect-debugger
- **用途**：通过 --inspect + Chrome DevTools Protocol 调试 Node.js
- **触发场景**：Node.js 应用需要调试时

### plan
- **用途**：计划模式 —— 只写 Markdown 计划，不执行
- **触发场景**：需要在动手前先制定详细实施计划时

### python-debugpy
- **用途**：Python pdb REPL + debugpy 远程调试
- **触发场景**：需要调试 Python 代码时

### remotion
- **用途**：**Remotion 视频创作完整技能**
- **触发场景**：任何 Remotion 代码相关任务
- **涵盖**：项目搭建、Composition 定义、动画基础（useCurrentFrame/interpolate/spring）、时序编排（Sequence/Series/trimming）、素材（Img/Video/Audio/fonts）、场景过渡、3D（ThreeCanvas）、Zod 参数化、图表（bar/pie/line）、文字动画、字幕/字幕生成、FFmpeg 集成、透明视频渲染
- **坑点**：CSS 动画不可用、Tailwind 动画类不可用、Three.js 中 Sequence 必须加 layout="none"

### remotion-to-hyperframes ⭐（新增）
- **用途**：Remotion → HyperFrames 代码迁移工具
- **触发场景**：用户明确要求将 Remotion 合成移植/迁移到 HyperFrames 时
- **工作流**：Lint 源文件 ⇒ 检查阻塞模式(useState/useEffect/第三方React库) ⇒ 映射 API ⇒ 生成 HF composition ⇒ 验证 SSIM 质量

### requesting-code-review
- **用途**：提交前代码审查（安全扫描、质量门禁、自动修复）
- **触发场景**：需要提交代码前的自动审查时

### spike
- **用途**：验证型实验 —— 快速验证想法
- **触发场景**：需要快速验证技术可行性时

### subagent-driven-development
- **用途**：通过子 Agent 执行计划（2阶段审查）
- **触发场景**：需要将大型任务分解为多个子任务并行执行时

### systematic-debugging
- **用途**：4阶段根因调试方法论
- **触发场景**：遇到复杂 bug 需要系统化排查时

### tailwind ⭐（新增）
- **用途**：Tailwind v4 × HyperFrames 模式
- **触发场景**：hyerframes init --tailwind 创建的项目或需要编写 Tailwind 类时
- **v4 规则**：CSS-first（@theme、@utility）、禁止 v3 @tailwind 指令

### test-driven-development
- **用途**：TDD —— RED-GREEN-REFACTOR 流程
- **触发场景**：需要先写测试再写代码时

### three ⭐（新增）
- **用途**：Three.js × HyperFrames 确定性 3D 适配器
- **触发场景**：在 HyperFrames 合成中嵌入 Three.js 场景时
- **核心技术**：hf-seek 事件驱动渲染、禁止 wall-clock 动画

### waapi ⭐（新增）
- **用途**：Web Animations API × HyperFrames 确定性适配器
- **触发场景**：不需要 GSAP 依赖的原生浏览器动画时
- **核心要求**：element.animate() + fill: both + pause()

### writing-plans
- **用途**：编写实施计划（小任务、路径、代码）
- **触发场景**：需要为功能实现制定详细步骤时

---

> ⭐ = 从 `C:\Users\fangyan\skills\` 来源新增安装的技能

---

*本文档由 Hermes Agent 自动生成并保存到 `J:\AI资料库\hermes-skills-完整清单.md`*
