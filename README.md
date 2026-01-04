# Awesome AI Agents

A curated list of resources from UC Berkeley's LLM Agents MOOC courses. All resources listed here are directly from course materials, slides, and supplemental readings.

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> **AI Agents** are autonomous systems that can reason, plan, and act to accomplish goals. This list focuses on Large Language Model (LLM) based agents and their applications, curated from UC Berkeley's comprehensive MOOC courses.

---

## 📚 Table of Contents

- [Courses](#courses)
- [Papers](#papers)
- [Frameworks & Tools](#frameworks--tools)
- [Benchmarks & Evaluation](#benchmarks--evaluation)
- [Communities](#communities)

---

## Courses

### UC Berkeley Courses

#### 🎓 [LLM Agents MOOC Fall 2024](https://llmagents-learning.org/f24)

**Course**: Large Language Model Agents  
**Instructors**: Dawn Song (UC Berkeley), Xinyun Chen (Google DeepMind)

- **YouTube Playlist**: [Watch Lectures](https://www.youtube.com/playlist?list=PLS01nW3RtgopsNLeM936V4TNSsvvVglLc)
- **Topics**: Foundation of LLMs, Reasoning, Planning, Tool use, Agent infrastructure, Code generation, Robotics, Web automation
- **Guest Speakers**: Denny Zhou, Shunyu Yao, Chi Wang, Jerry Liu, Burak Gokturk, Omar Khattab, Graham Neubig, Nicolas Chapados, Yuandong Tian, Jim Fan, Percy Liang, Ben Mann

#### 🎓 [Advanced LLM Agents MOOC Spring 2025](https://llmagents-learning.org/sp25)

**Course**: Advanced Large Language Model Agents  
**Instructors**: Dawn Song (UC Berkeley), Xinyun Chen (Google DeepMind), Kaiyu Yang (Meta FAIR)

- **YouTube Playlist**: [Watch Lectures](https://www.youtube.com/playlist?list=PLS01nW3RtgorL3AW8REU9nGkzhvtn6Egn)
- **Topics**: Inference-time techniques, Post-training methods, Search and planning, Code generation & verification, Mathematics & theorem proving
- **Guest Speakers**: Jason Weston, Yu Su, Hanna Hajishirzi, Charles Sutton, Ruslan Salakhutdinov, Caiming Xiong, Thomas Hubert, Sean Welleck, Swarat Chaudhuri

#### 🎓 [Agentic AI MOOC Fall 2025](https://agenticai-learning.org/f25)

**Course**: Agentic AI  
**Instructors**: Dawn Song (UC Berkeley), Xinyun Chen (Meta)

- **YouTube Playlist**: [Watch Lectures](https://www.youtube.com/playlist?list=PLS01nW3RtgoqGkm4UeqNeZLccW-OGc1fJ)
- **Topics**: LLM foundations, Reasoning, Planning, Agentic frameworks, Code generation, Robotics, Web automation, Scientific discovery
- **Guest Speakers**: Yann Dubois, Yangqing Jia, Jiantao Jiao, Weizhu Chen, Noam Brown, Sida Wang, James Zou, Clay Bavor, Oriol Vinyals, Peter Stone

---

## Papers

All papers listed below are from course supplemental readings.

### Reasoning & Planning

#### Inference-Time Techniques

- [Large Language Models as Optimizers](https://arxiv.org/abs/2309.03409) - Using LLMs as optimizers
- [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798) - Limitations of self-correction
- [Teaching Large Language Models to Self-Debug](https://arxiv.org/abs/2304.05128) - Self-debugging techniques
- [Chain-of-Thought Reasoning Without Prompting](https://arxiv.org/abs/2402.10200) - Emergent reasoning
- [Premise Order Matters in Reasoning with Large Language Models](https://arxiv.org/abs/2402.08939) - Reasoning order effects
- [Chain-of-Thought Empowers Transformers to Solve Inherently Serial Problems](https://arxiv.org/abs/2402.12875) - Sequential reasoning

#### Post-Training & Alignment

- [Direct Preference Optimization: Your Language Model is Secretly a Reward Model](https://arxiv.org/abs/2305.18290) - DPO method
- [Iterative Reasoning Preference Optimization](https://arxiv.org/abs/2404.19733) - Iterative reasoning alignment
- [Chain-of-Verification Reduces Hallucination in Large Language Models](https://arxiv.org/abs/2309.11495) - Verification chains
- [Unpacking DPO and PPO: Disentangling Best Practices for Learning from Preference Feedback](https://arxiv.org/abs/2406.09279) - Preference learning

#### Memory & Planning

- [Grokked Transformers are Implicit Reasoners: A Mechanistic Journey to the Edge of Generalization](https://arxiv.org/abs/2405.15071) - Implicit reasoning
- [HippoRAG: Neurobiologically Inspired Long-Term Memory for Large Language Models](https://arxiv.org/abs/2405.14831) - Long-term memory
- [Is Your LLM Secretly a World Model of the Internet? Model-Based Planning for Web Agents](https://arxiv.org/abs/2411.06559) - World models for planning
- [Tree Search for Language Model Agents](https://jykoh.com/search-agents) - Tree search methods

### Agent Frameworks

- [ReAct: Synergizing Reasoning and Acting in Language Models](https://arxiv.org/abs/2210.03629) - Reasoning + Acting framework
- [AutoGen: Enabling Next-Gen LLM Applications via Multi-Agent Conversation](https://arxiv.org/abs/2308.08155) - Multi-agent framework
- [StateFlow: Enhancing LLM Task-Solving through State-Driven Workflows](https://arxiv.org/abs/2403.11322) - State-driven workflows
- [Compound AI Systems & DSPy Framework](https://dspy-docs.vercel.app/) - Composable AI systems

### Code Generation & Software Agents

- [SWE-agent: Agent-Computer Interfaces Enable Automated Software Engineering](https://arxiv.org/abs/2405.15793) - Software engineering agents
- [OpenHands: An Open Platform for AI Software Developers as Generalist Agents](https://arxiv.org/abs/2407.16741) - Generalist coding agents
- [Interactive Tools Substantially Assist LM Agents in Finding Security Vulnerabilities](https://arxiv.org/abs/2409.16165) - Security vulnerability detection
- [From Naptime to Big Sleep: Using Large Language Models To Catch Vulnerabilities In Real-World Code](https://googleprojectzero.blogspot.com/2024/10/from-naptime-to-big-sleep.html) - Vulnerability detection

### Web & Multimodal Agents

- [WebShop: Towards Scalable Real-World Web Interaction with Grounded Language Agents](https://arxiv.org/abs/2207.01206) - Web interaction agents
- [Mind2Web: Towards a Generalist Agent for the Web](https://arxiv.org/abs/2306.06070) - Generalist web agents
- [WebArena: A Realistic Web Environment for Building Autonomous Agents](https://arxiv.org/abs/2307.13854) - Web agent benchmark
- [VisualWebArena: Evaluating Multimodal Agents on Realistic Visual Web Tasks](https://jykoh.com/vwa) - Visual web agents
- [OSWORLD: Benchmarking Multimodal Agents for Open-Ended Tasks in Real Computer Environments](https://arxiv.org/pdf/2404.07972) - OS-level agents
- [AGUVIS: Unified Pure Vision Agents For Autonomous GUI Interaction](https://arxiv.org/pdf/2412.04454) - Vision-based GUI agents

### Enterprise & Workflow Agents

- [WorkArena: How Capable Are Web Agents at Solving Common Knowledge Work Tasks?](https://arxiv.org/abs/2403.07718) - Knowledge work agents
- [WorkArena++: Towards Compositional Planning and Reasoning-based Common Knowledge Work Tasks](https://arxiv.org/abs/2407.05291) - Compositional planning
- [TapeAgents: a Holistic Framework for Agent Development and Optimization](https://rdi.berkeley.edu/llm-agents-mooc/assets/tapeagents.pdf) - Agent optimization

### Mathematics & Theorem Proving

- [AlphaProof: when reinforcement learning meets formal mathematics](https://deepmind.google/discover/blog/ai-solves-imo-problems-at-silver-medal-level/) - IMO problem solving
- [LeanDojo: Theorem Proving with Retrieval-Augmented Language Models](https://arxiv.org/abs/2306.15626) - Theorem proving
- [Autoformalization with Large Language Models](https://arxiv.org/abs/2205.12615) - Autoformalization
- [Autoformalizing Euclidean Geometry](https://arxiv.org/abs/2405.17216) - Geometry formalization
- [Draft, Sketch, and Prove: Guiding Formal Theorem Provers with Informal Proofs](https://arxiv.org/abs/2210.12283) - Proof guidance
- [miniCTX: Neural Theorem Proving with Long-Contexts](https://www.arxiv.org/pdf/2408.03350) - Long-context theorem proving
- [Lean-STaR: Learning to Interleave Thinking and Proving](https://arxiv.org/abs/2407.10040) - Thinking and proving
- [ImProver: Agent-Based Automated Proof Optimization](https://arxiv.org/abs/2410.04753) - Proof optimization
- [An In-Context Learning Agent for Formal Theorem-Proving](https://arxiv.org/abs/2310.04353) - In-context theorem proving
- [Symbolic Regression with a Learned Concept Library](https://arxiv.org/abs/2409.09359) - Symbolic regression

### Robotics & Embodied Agents

- [Project GR00T: A Blueprint for Generalist Robotics](https://www.nvidia.com/en-us/robotics/groot-robot/) - Generalist robotics
- [Voyager: An Open-Ended Embodied Agent with Large Language Models](https://voyager.minedojo.org/) - Minecraft agent
- [Eureka: Human-Level Reward Design via Coding Large Language Models](https://eureka-research.github.io/) - Reward design
- [DrEureka: Language Model Guided Sim-To-Real Transfer](https://eureka-research.github.io/dr-eureka/) - Sim-to-real transfer
- [Outracing Champion Gran Turismo Drivers with Deep Reinforcement Learning](https://www.nature.com/articles/s41586-021-04357-7) - Racing agents
- [SLAC: Simulation-Pretrained Latent Action Space for Whole-Body Real-World RL](https://www.cs.utexas.edu/~pstone/Papers/bib2html/b2hd-jiaheng_hu_2025.html) - Whole-body RL

### Scientific Discovery

- [The Virtual Lab of AI agents designs new SARS-CoV-2 nanobodies](https://www.nature.com/articles/s41586-025-09442-9) - Scientific discovery agents
- [Paper2Agent: Reimagining Research Papers As Interactive and Reliable AI Agents](https://arxiv.org/abs/2509.06917) - Research paper agents
- [OpenScholar: Synthesizing Scientific Literature with Retrieval-augmented LMs](https://arxiv.org/abs/2411.14199) - Literature synthesis

### Safety & Security

- [Privtrans: Automatically Partitioning Programs for Privilege Separation](https://dawnsong.io/papers/privtrans.pdf) - Privilege separation
- [DataSentinel: A Game-Theoretic Detection of Prompt Injection Attacks](https://arxiv.org/abs/2504.11358) - Prompt injection detection
- [AgentPoison: Red-teaming LLM Agents via Poisoning Memory or Knowledge Bases](https://arxiv.org/abs/2407.12784) - Agent security
- [Progent: Programmable Privilege Control for LLM Agents](https://arxiv.org/html/2504.11703v1) - Privilege control
- [DecodingTrust: A Comprehensive Assessment of Trustworthiness in GPT Models](https://arxiv.org/abs/2306.11698) - Trustworthiness evaluation
- [Representation Engineering: A Top-Down Approach to AI Transparency](https://arxiv.org/abs/2310.01405) - AI transparency
- [Extracting Training Data from Large Language Models](https://www.usenix.org/system/files/sec21-carlini-extracting.pdf) - Data extraction
- [The Secret Sharer: Evaluating and Testing Unintended Memorization in Neural Networks](https://www.usenix.org/system/files/sec19-carlini.pdf) - Memorization testing

### Evaluation & Benchmarking

- [Survey on Evaluation of LLM-based Agents](https://arxiv.org/pdf/2503.16416) - Comprehensive evaluation survey
- [Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations](https://arxiv.org/pdf/2411.00640) - Statistical evaluation
- [τ2-Bench: Evaluating Conversational Agents in a Dual-Control Environment](https://arxiv.org/pdf/2506.07982) - Conversational agent evaluation
- [Introducing SWE-bench Verified](https://openai.com/index/introducing-swe-bench-verified/) - Verified code evaluation
- [BrowseComp: a benchmark for browsing agents](https://openai.com/index/browsecomp/) - Web browsing benchmark

### Neural & Symbolic Reasoning

- [Beyond A\*: Better Planning with Transformers via Search Dynamics Bootstrapping](https://arxiv.org/abs/2402.14083) - Planning with transformers
- [Dualformer: Controllable Fast and Slow Thinking by Learning with Randomized Reasoning Traces](https://arxiv.org/abs/2410.09918) - Fast and slow reasoning
- [Composing Global Optimizers to Reasoning Tasks via Algebraic Objects in Neural Nets](https://arxiv.org/abs/2410.01779) - Global optimization
- [SurCo: Learning Linear Surrogates For Combinatorial Nonlinear Optimization Problems](https://arxiv.org/abs/2210.12547) - Combinatorial optimization

### Multi-Agent Systems

- [Multi-Agent AI](https://www.youtube.com/watch?v=SrLcGdVOb9w) - Noam Brown (OpenAI) lecture
- [Multi-Agent Systems in the Era of LLMs](https://www.youtube.com/watch?v=ntjOxjZMaac) - Oriol Vinyals (Google DeepMind) lecture

---

## Frameworks & Tools

All frameworks and tools listed below were mentioned in the UC Berkeley courses.

### Agent Frameworks

- **[AutoGen](https://github.com/microsoft/autogen)** - Multi-agent conversation framework (Microsoft) - Featured in Fall 2024 Lecture 3
- **[DSPy](https://github.com/stanfordnlp/dspy)** - Programming—not prompting—language models - Featured in Fall 2024 Lecture 5
- **[LlamaIndex](https://www.llamaindex.ai/)** - Data framework for LLM applications - Featured in Fall 2024 Lecture 3 (Multimodal Knowledge Assistant)

### Code Generation & Verification

- **[SWE-agent](https://github.com/princeton-nlp/SWE-agent)** - Agent for automated software engineering - Paper in Fall 2024 Lecture 6
- **[OpenHands](https://github.com/xlang-ai/OpenHands)** - Open platform for AI software developers - Paper in Fall 2024 Lecture 6
- **[Lean](https://leanprover.github.io/)** - Theorem prover and programming language - Used in Spring 2025 mathematics lectures
- **[LeanDojo](https://github.com/lean-dojo/LeanDojo)** - Theorem proving with retrieval-augmented language models - Paper in Spring 2025 Lecture 9

### Enterprise & Workflow Tools

- **[WorkArena](https://github.com/ServiceNow/workarena)** - Benchmark for knowledge work agents - Paper in Fall 2024 Lecture 7
- **[TapeAgents](https://rdi.berkeley.edu/llm-agents-mooc/assets/tapeagents.pdf)** - Holistic framework for agent development and optimization - Paper in Fall 2024 Lecture 7

---

## Benchmarks & Evaluation

All benchmarks listed below were mentioned in the courses.

### Code Generation

- **SWE-bench** - Software engineering benchmark - Mentioned in Fall 2024 Lecture 6
- **SWE-bench Verified** - Verified code evaluation - Mentioned in Spring 2025

### Web Agents

- **WebArena** - Realistic web environment - Paper in Spring 2025 Lecture 6
- **VisualWebArena** - Visual web tasks - Mentioned in Spring 2025 Lecture 6
- **Mind2Web** - Generalist web agent benchmark - Paper in Spring 2025 Lecture 6
- **BrowseComp** - Browsing agent benchmark - Mentioned in Spring 2025

### Multimodal Agents

- **OSWORLD** - Open-ended OS tasks - Paper in Spring 2025 Lecture 7
- **AGUVIS** - GUI interaction tasks - Paper in Spring 2025 Lecture 7

### Conversational Agents

- **τ2-Bench** - Dual-control environment evaluation - Mentioned in Spring 2025

### Enterprise Workflows

- **WorkArena** - Knowledge work tasks - Paper in Fall 2024 Lecture 7

---

## Communities

- **[LLM Agents Discord](https://discord.gg/NWVpQ9rBvd)** - UC Berkeley LLM Agents community (Official course community)

---

## Contributing

Contributions welcome! However, please note that this list focuses exclusively on resources from UC Berkeley's LLM Agents MOOC courses. If you'd like to add resources, they must be:

1. From course slides or lectures
2. From course supplemental readings
3. Explicitly mentioned by instructors or guest speakers

---

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](https://creativecommons.org/publicdomain/zero/1.0/)

To the extent possible under law, the contributors have waived all copyright and related or neighboring rights to this work.

---

## Acknowledgments

This list is curated exclusively from the excellent UC Berkeley LLM Agents MOOC courses:

- Fall 2024: LLM Agents MOOC
- Spring 2025: Advanced LLM Agents MOOC
- Fall 2025: Agentic AI MOOC

All credit goes to the course instructors, guest speakers, and the UC Berkeley team for creating these comprehensive educational resources.

**Maintained by**: arvind  
**Last Updated**: January 2026

---

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=arvindcr4/awesome-agents&type=Date)](https://star-history.com/#arvindcr4/awesome-agents&Date)

---

<div align="center">

**If you find this list helpful, please consider giving it a ⭐️**

Made with ❤️ by the AI Agents community

</div>
