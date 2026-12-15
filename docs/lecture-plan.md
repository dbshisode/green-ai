# From Applied AI to Green AI: Building Intelligent, Efficient and Sustainable AI Systems

*Energy-Efficient and Resource-Aware Intelligence in the Age of AI Agents*

Lecture plan for a 60 to 90 minute faculty development program session under the theme **From Digital Transformation to the AI Revolution**. The audience is mixed: some participants already work with AI, others are new to it.

## Contents

1. [Lecture flow](#1-lecture-flow)
2. [Start with Applied AI: AI is no longer just a chatbot](#2-start-with-applied-ai-ai-is-no-longer-just-a-chatbot)
3. [Introduce AI Agents: from answering to acting](#3-introduce-ai-agents-from-answering-to-acting)
4. [The hidden cost of intelligence](#4-the-hidden-cost-of-intelligence-what-does-ai-really-consume)
5. [Green AI: how do we make intelligence more efficient?](#5-green-ai-how-do-we-make-intelligence-more-efficient)
6. [Green Agentic AI: make agents resource-aware](#6-green-agentic-ai-make-agents-resource-aware)
7. [Measuring Green AI](#7-measuring-green-ai-how-do-we-know-whether-we-are-sustainable)
8. [AI for sustainability](#8-ai-for-sustainability-the-other-side-of-green-ai)
9. [What does this mean for universities and faculty?](#9-what-does-this-mean-for-universities-and-faculty)
10. [Practical demonstration](#10-practical-demonstration)
11. [Closing](#11-closing)

---

## 1. Lecture flow

1. **The AI Revolution: From Digital Transformation to Applied AI**
   How AI is changing organizations, industries, and education.
2. **Applied AI: Moving Beyond ChatGPT**
   Real-world AI applications, enterprise AI, document intelligence, and automation.
3. **The Rise of AI Agents**
   From AI assistants to autonomous agents, multi-agent systems, tools, and workflows.
4. **The Hidden Cost of Intelligence**
   Energy consumption, compute, water, hardware, and environmental impact.
5. **Green AI: Making AI Sustainable**
   Efficient models, resource-aware architectures, optimization, and sustainable AI engineering.
6. **Green Agentic AI: Intelligence with Responsibility**
   How to design agents that accomplish more with fewer resources.
7. **The Future: Sustainable AI Innovation**
   Implications for universities, researchers, students, and organizations.

## 2. Start with Applied AI: AI is no longer just a chatbot

Opening statement:

> We have moved from asking AI questions to building systems that use AI to solve real-world problems.

Four levels of applied AI:

| Level               | Example                                             |
|---------------------|-----------------------------------------------------|
| Generative AI       | Generate content, summarize documents, write code   |
| Predictive AI       | Forecast demand, predict outcomes, detect anomalies |
| Decision-support AI | Analyze information and recommend actions           |
| Operational AI      | Automate processes and execute business workflows   |

## 3. Introduce AI Agents: from answering to acting

Components of an agent:

- **Planner:** breaks down objectives.
- **Executor:** performs tasks.
- **Memory and retrieval:** provides context.
- **Tools:** interact with external systems.
- **Guardrails:** enforce constraints.
- **Orchestration:** coordinates agents.

Connection to Green AI:

> **Every additional agent, model call, reasoning loop, and tool invocation has a resource cost.**

A poorly designed agent can consume substantially more resources than a carefully designed workflow. This is the transition into sustainable AI.

## 4. The hidden cost of intelligence: what does AI really consume?

Ask the audience: *If AI can help us solve problems faster, what resources does it consume to deliver that intelligence?*

AI has a physical footprint, even though we interact with it through a screen. Four resource dimensions:

1. **Energy:** GPUs, CPUs, servers, storage, and networking consume electricity.
2. **Water:** Data-center cooling can require significant water, depending on the cooling technology and location.
3. **Hardware:** GPUs and specialized processors require materials, manufacturing, transportation, and eventual disposal.
4. **Computational resources:** Training, inference, repeated model calls, and inefficient workflows consume compute capacity.

A useful distinction:

- **Training:** resources consumed to develop and train a model.
- **Inference:** resources consumed every time someone uses the model.

Key message:

> AI sustainability isn't just about how much energy it takes to train a model. It is also about the cumulative cost of millions or billions of inference requests.

Three related but distinct concepts:

- **Green AI:** developing and using AI with computational and environmental efficiency as explicit objectives.
- **AI for Green:** using AI to improve energy efficiency, climate modeling, smart grids, agriculture, and environmental monitoring.
- **Sustainable AI:** considering the environmental, social, and economic consequences across the AI lifecycle.

## 5. Green AI: how do we make intelligence more efficient?

Guiding question: **Do we always need the biggest model to solve the problem?** It challenges a common assumption in AI development.

Six engineering strategies:

1. **Smaller and more efficient models.** Use small language models (SLMs), specialized models, and task-specific models when a large frontier model is unnecessary.
   *Example:* a simple document classification task may not need a massive reasoning model.
2. **Model optimization.** Quantization, pruning, distillation, and efficient architectures reduce memory, computation, and inference costs.
   *Example:* running a quantized model with lower memory requirements.
3. **Edge AI and local processing.** Run suitable models close to where data is generated rather than sending every request to a large cloud model.
   *Example:* real-time quality inspection with an edge computer-vision model.
4. **Intelligent model routing.** Select the right model for the complexity of the task.
   *Example:* a small model for classification, a larger model for complex reasoning, deterministic code for calculations.
5. **Efficient retrieval and caching.** Reuse answers where appropriate, retrieve relevant information instead of reprocessing large documents, and avoid redundant inference.
   *Example:* retrieval-augmented generation (RAG) rather than repeatedly sending entire knowledge bases to an LLM.
6. **Sustainable infrastructure.** Improve server utilization, cooling efficiency, workload scheduling, and the use of low-carbon electricity.
   *Example:* scheduling flexible workloads when cleaner electricity is available.

## 6. Green Agentic AI: make agents resource-aware

This section combines the two main subjects of the lecture. Traditional agentic AI discussions ask whether an agent can accomplish a task. Green agentic AI asks an additional question:

> **Can the agent accomplish the task with the least necessary resources while meeting quality and reliability requirements?**

Example: a user asks an agent to analyze 100 documents and prepare a report.

**Approach A: inefficient agent**

- Sends all 100 documents to a large LLM.
- Uses multiple reasoning loops.
- Repeatedly processes the same information.
- Uses several agents even for simple tasks.

**Approach B: resource-aware agent**

- Uses document metadata and filters first.
- Retrieves only relevant document sections.
- Uses a smaller model for extraction and classification.
- Escalates complex cases to a more capable model.
- Uses deterministic rules where possible.
- Stops when the objective and quality criteria are met.

The second architecture may achieve the same outcome with less computation.

### Six principles for resource-aware AI agents

| Principle               | Design approach                                 |
|-------------------------|-------------------------------------------------|
| Right-sized intelligence| Use the smallest capable model                  |
| Minimal reasoning       | Avoid unnecessary reasoning loops               |
| Selective orchestration | Don't create agents without a purpose           |
| Context efficiency      | Retrieve only relevant information              |
| Reuse                   | Cache and reuse results                         |
| Controlled execution    | Apply budgets, limits, and stopping conditions  |

### AI compute budget

Imagine every agent has:

- A maximum number of model calls.
- A maximum token budget.
- A maximum execution time.
- A maximum number of agent handoffs.
- Escalation rules for when additional resources are justified.

This makes resource consumption an architectural consideration rather than an afterthought.

## 7. Measuring Green AI: how do we know whether we are sustainable?

> **A faster or cheaper AI system is not automatically a greener AI system.**

Resource consumption must be measured alongside performance.

| Metric                      | What it tells us                                               |
|-----------------------------|----------------------------------------------------------------|
| Energy per task             | Electricity required to complete a task                        |
| Carbon per task             | Associated greenhouse gas emissions                            |
| Tokens per successful task  | Computational efficiency of the workflow                       |
| Model utilization           | How efficiently available compute is used                      |
| Water usage                 | Water associated with data-center operations                   |
| Quality per unit of compute | How much useful intelligence we get for the resources consumed |

A simple framing for the lecture:

> **AI Efficiency = Useful Work Completed ÷ Resources Consumed**

The goal isn't simply to minimize computation. It is to maximize useful outcomes for a given resource budget, without compromising quality, safety, or reliability.

A crucial distinction:

- **Efficiency:** doing the same work using fewer resources.
- **Sufficiency:** asking whether all that computation is necessary in the first place.
- **Sustainability:** considering the total impact of AI across its lifecycle.

**Discussion point, the rebound effect:** if efficiency makes AI dramatically cheaper, organizations may use it much more, potentially increasing total resource consumption.

## 8. AI for sustainability: the other side of Green AI

Green AI is not only about reducing AI's own footprint. The other dimension is: *how can AI help us solve environmental problems?*

- **Smart grids:** predicting energy demand and balancing renewable energy.
- **Precision agriculture:** reducing water, fertilizer, and pesticide consumption.
- **Climate modeling:** improving environmental predictions.
- **Smart buildings:** optimizing heating, cooling, and electricity.
- **Industrial optimization:** reducing waste and improving manufacturing efficiency.
- **Environmental monitoring:** detecting deforestation, pollution, and ecosystem changes.

Balanced message:

> We should build AI that consumes fewer resources, and we should use AI to help the world consume fewer resources.

## 9. What does this mean for universities and faculty?

Five opportunities for academic institutions:

1. **Green AI research:** efficient algorithms, smaller models, and sustainable computing.
2. **AI literacy:** teach students to use AI responsibly, not simply how to use AI tools.
3. **Resource-aware development:** include energy and computational efficiency in software and AI engineering courses.
4. **Responsible AI policies:** address privacy, bias, security, environmental impact, and accountability.
5. **Applied AI projects:** encourage practical AI solutions that solve real problems with measurable outcomes.

Question for the audience:

> If students are learning to build AI applications, should they also be expected to understand the computational and environmental cost of those applications?

## 10. Practical demonstration

Demonstrate the difference between conventional AI application design and resource-aware AI architecture. The runnable version is [`notebooks/green_ai_demo.ipynb`](../notebooks/green_ai_demo.ipynb); the [home page](../) has a one-click *Open in Colab* link.

**Scenario:** a university receives thousands of documents that need to be classified, summarized, and routed.

**Version 1: conventional AI implementation**

- Send documents to a large language model.
- Ask it to classify and summarize.
- Repeat for every document.

**Version 2: resource-aware implementation**

- Filter documents using metadata and deterministic rules.
- Use a lightweight model for straightforward classification.
- Use a larger model only for ambiguous documents.
- Retrieve relevant content instead of processing entire documents.
- Use an agent only when multiple steps or decisions are needed.
- Measure resource consumption and accuracy.

**Compare the outcomes:**

- Classification accuracy
- Processing time
- Model calls
- Tokens consumed
- Estimated energy and carbon footprint, measured with a suitable tool and methodology

This connects applied AI, agentic AI, and Green AI into one practical story. Don't claim a specific energy saving unless you actually measure it.

## 11. Closing

> **The future of AI should not be measured only by how intelligent our systems become, but also by how responsibly we build and operate them.**

1. Build smarter, not necessarily bigger.
2. Use the right model for the right problem.
3. Make AI agents resource-aware.
4. Measure intelligence alongside efficiency.
5. Design AI for sustainable human progress.

Final statement:

> We spent the last few decades transforming organizations through digital technology. We are now entering an era where we are transforming intelligence itself. But the next great challenge isn't just building more powerful AI. It is building AI that is accessible, affordable, responsible, and sustainable.
