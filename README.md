学习大语言模型（LLM）是一条从“会用到会造”的进阶之路。建议你先明确目标，然后沿着下面这条路径走。

---

### 🎯 第一步：定目标，选路线
学习深度取决于你想达到的程度：

- **应用者（调用/组装）**：熟练使用API、提示工程、RAG、Agent框架。
- **开发者（微调/部署）**：掌握Transformer结构、微调（SFT、LoRA）、量化、推理优化。
- **研究者（预训练/改进）**：深入理解分布式训练、数据工程、强化学习对齐（RLHF/DPO）、模型评估。

大多数人从“应用”切入，逐步深入“开发”，最终触及“研究”。

---

### 🏗️ 第二步：打好地基
没有这些前置知识，直接啃LLM会很吃力。

- **编程能力**：Python（必须熟练），Linux命令行基本操作。
- **数学基础**：线性代数（矩阵运算、向量）、概率统计（分布、贝叶斯）、微积分（链式法则）。不要求纯证明，但概念要理解。
- **机器学习基础**：监督学习、过拟合/欠拟合、损失函数、梯度下降。
  - 推荐课程：吴恩达《机器学习》或《Machine Learning Specialization》。
- **深度学习基础**：神经网络、反向传播、CNN/RNN基础。
  - 推荐资源：李沐《动手学深度学习》，边学边写代码，非常扎实。



---

### Github Repo
- minimind、
- happy-llm、
- llm-course、
- LLMs-from-scratch

---

### 🧠 第三步：核心知识体系
有了基础，按顺序构建LLM的知识大厦。

#### 1. 自然语言处理（NLP）入门
- 理解词向量（Word2Vec, GloVe），序列模型（LSTM, GRU）的局限。
- 明白为什么需要注意力机制，以及自注意力是什么。
- 资源：CS224n（斯坦福NLP课程）的前几讲，或李沐的NLP相关视频。

#### 2. Transformer —— 一切的基础


- 把 **《Attention Is All You Need》** 论文读透，这是绝对的核心。
- 逐个搞懂：Self-Attention 计算、Multi-Head Attention、Positional Encoding、残差连接与层归一化。
- 动手：用 PyTorch 从零实现一个 mini-Transformer，并训练一个简单的翻译任务。
- 结合李沐的论文精读视频，效果很好。

#### 3. 主流模型谱系
- **Encoder-Only (BERT家族)**：理解“完形填空”式预训练，适合文本理解。
- **Decoder-Only (GPT家族)**：理解“下一个词预测”的生成式预训练，这是现代LLM的主流。重点看 GPT-2 / GPT-3 论文。
- **Encoder-Decoder (T5/BART)**：统一理解文本生成和转换。
- 搞懂**分词（Tokenization）**：BPE 算法，为什么会出现 tokens 数量问题。

#### 4. LLM 的三大支柱
- **预训练**：数据清洗、配比、缩放法则（Scaling Law）。了解混合精度训练、分布式并行（数据并行、模型并行、ZeRO优化）的概念。
- **指令微调（SFT）**：如何将“补全”模型转变为“助手”，数据如何构造。
- **人类对齐**：RLHF（基于PPO）、DPO（直接偏好优化）的原理和区别，奖励模型如何训练。

#### 5. 工程与应用技术
- **Prompt Engineering**：思维链（CoT）、Few-shot、结构化提示。
- **RAG（检索增强生成）**：向量数据库、文档切片、混合检索。动手用 LangChain / LlamaIndex 搭一个“知识库问答”。
- **Agent**：工具调用、规划（ReAct模式）。
- **模型量化与推理加速**：GPTQ, AWQ, GGUF 等格式，掌握 vLLM / llama.cpp / Ollama 的使用。
- **参数高效微调（PEFT）**：LoRA、QLoRA，让普通人都能微调7B模型。

---

### 🛠️ 第四步：动手，再动手
这是最重要的环节，光看不练等于没学。

- **阶段一：调用 API**
  用 Python 调 OpenAI / 开源模型 API，实现一个简单的聊天机器人或多轮对话系统。
- **阶段二：本地部署开源模型**
  - 用 **Ollama** 在本地拉取 Qwen、Llama 等模型，测试各种提示词。
  - 用 **vLLM** 搭建兼容 OpenAI API 的高性能推理服务。
- **阶段三：RAG 实战**
  - 选一个框架（如 LangChain、LlamaIndex），将你的本地文档（PDF、Markdown）做成可对话的知识库。
  - 重点体会切片策略、检索精度、Prompt 拼接。
- **阶段四：微调你的第一个模型**
  - 用 **LLaMA-Factory** 或 **Hugging Face TRL**，对 Qwen-7B 进行一次 LoRA 微调，比如训练它学习特定风格的回复。
  - 使用公开指令数据集（如 Alpaca），理解数据格式与训练脚本。
- **阶段五：复现迷你 LLM**
  - 跟着 Andrej Karpathy 的 **nanoGPT** 项目，从零用 PyTorch 训练一个极小的 GPT 模型。这能让你彻底吃透生成模型的训练循环和数据处理。

---

### 📚 优质资源清单
**课程类**
- 李沐《动手学深度学习》+ 论文精读系列（B站）：最佳中文入门。
- 吴恩达 DeepLearning.AI 的 LLM 短期课程（LangChain, RAG, Agents 等）。
- Stanford CS224n（NLP）和 CS25（Transformer专题）。

**书籍类**
- 《大规模语言模型：从理论到实践》（复旦张奇等）：适合有一定基础后系统梳理。
- 《Build a Large Language Model (From Scratch)》（Sebastian Raschka 著）：手把手教你预训练类GPT模型，强烈推荐。
- 《动手学深度学习》(d2l.ai) 的注意力机制和NLP章节。

**必读论文（按顺序）**
1. Attention Is All You Need（Transformer）
2. BERT: Pre-training of Deep Bidirectional Transformers
3. Language Models are Few-Shot Learners（GPT-3）
4. Training language models to follow instructions with human feedback（InstructGPT）
5. LLaMA: Open and Efficient Foundation Language Models
6. LoRA: Low-Rank Adaptation of Large Language Models
7. Direct Preference Optimization（DPO）

**博客与社区**
- **Lil’Log** (lilianweng.github.io)：高质量技术博客，澄清许多概念。
- **Jay Alammar** 的可视化博客：以图解方式理解Transformer、BERT。
- **Hugging Face Course**：从0教会你使用Transformers生态。
- 经常逛 Twitter (X) 上的 ML/AI 圈，以及国内的机器之心、量子位，但以论文和官方文档为准。

---

### 💡 一些真心建议
- **带着问题学**：不要试图背下所有概念，而是每学一个理论都写代码验证。
- **把 Hugging Face 当中心**：绝大多数学到的模型、数据集、训练方法都在这个生态里。
- **多读源代码**：transformers 库的 `modeling_llama.py`，vLLM 的核心调度逻辑，都是最好的学习材料。
- **别追热点忘了根基**：今天一个 Agent 框架，明天一个新论文，但 transformer 的细节、损失函数的计算才是亘古不变的根基。

按照这个路线，保持每天动手的习惯，6个月足以让你成为既懂理论又能落地的 LLM 工程师。加油！