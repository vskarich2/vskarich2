# Veljko Skarich

Software engineer, engineering manager, and startup cofounder/former CTO. I’m currently an independent AI researcher focused on **coding-agent evaluation, reproducible failure analysis, and agent orchestration**.

I cofounded Swarm (YC Fellowship W2016, acquired by Integral Ad Science). I’ve managed engineering teams and served as an engineering and technical lead on Twitter’s live sporting event experiences. Today, I build experiments and infrastructure for evaluating coding agents.

[Research website](https://vskarich2.github.io/) · [LinkedIn](https://www.linkedin.com/in/veljko-skarich-58a39927/) · [Previous GitHub account](https://github.com/vskarich)

## Engineering leadership and background

- **Startup founder:** CTO and cofounder of Swarm, a cybersecurity startup focused on detecting browser-based ad fraud. I owned the entire engineering stack, and my role also spanned product development, sales, and marketing. I built a real-time bot-detection system capable of handling 10,000 requests/second.
- **Team leadership:** Managed a ten-person data-processing infrastructure team at IAS and led a project to migrate part of its real-time ad-classification pipeline to AWS. Served as Director of Engineering at The AI Foundation, managing three backend engineers and leading the development of internal infrastructure for digital twins. Contributed to the internal measurement and evaluation system.
- **Twitter:** Senior software engineer; engineering and project lead for the NFL experience and technical lead for the World Cup web experience. Contributed to Twitter’s Ruby-to-Scala web migration. One of three original typeahead.js authors, with 16K+ GitHub stars; the [authorship record](https://github.com/twitter/typeahead.js#authors) links to my earlier account, [@vskarich](https://github.com/vskarich).
- **Stanford Online:** Facilitate XCS234 (Reinforcement Learning), XCS231n (Computer Vision), and XA329A (self-paced AI agents). Prepare concept and assignment presentations, hold office hours, and help learners resolve technical questions.
- **Stanford graduate coursework:** Ten graduate courses in AI, statistics, and mathematics through non-degree study, 2023–present.

## Software engineering strengths

- **Functional programming:** Scala and functional approaches to software design.
- **Clean code and maintainability:** Readable, modular code, clear interfaces, and testable components that are straightforward to debug and extend.
- **Real-time data processing:** Stream-processing pipelines, event ingestion, bot detection, and operational monitoring.
- **AWS infrastructure:** Extensive hands-on experience building and operating production infrastructure for real-time data processing, storage, monitoring, and alerts, including AWS Kinesis and S3.
- **Full-stack development:** Front-end JavaScript and browser interfaces, backend services, APIs, and data infrastructure.
- **Core languages:** Python, Scala, and JavaScript/Node.js.
- **Machine learning:** PyTorch for machine-learning experimentation.

## Research

### Poison Valleys

**Sole author** of [Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair](https://arxiv.org/abs/2610.21514), Interpreting Agent Behavior workshop, NeurIPS 2026.

I designed controlled Python experiments to test how incorrect bug explanations and repair plans affect patch correctness, using executable correctness tests and targeted failure diagnostics.

- Built a reproducible experiment runner with structured logging, bounded parallel execution, timeout handling, and resumable runs. Audit trails connect prompts, responses, patches, and test outcomes.
- Built agent orchestration with AGENTS.md guidance, structured planning, independent code reviews, and validated handoffs.

I also tested code-repair interventions using SWE-bench and Docker in preliminary work outside the published study.

### Multi-agent debate for explainable trading

**Coauthor**, Who Verifies the Agents? workshop, NeurIPS 2026. Built the financial-data pipeline and debate rules requiring evidence citations and explicit justification for accepting or rebutting critiques. Developed a Jensen–Shannon divergence intervention against premature agent convergence, producing statistically significant improvements in Sharpe and Sortino ratios across 35 simulated scenarios in the two-agent setting.

[Paper](https://arxiv.org/abs/2609.29701) · [Code — collaborative project](https://github.com/TheClassicTechno/cs372research)

### CausalT5K

**Acknowledged benchmark contributor** to [CausalT5K](https://github.com/eyuchang/CausalT5kBench), KDD 2026. I contributed environment-domain cases across Pearl’s causal hierarchy: association, intervention, and counterfactual reasoning. Contribution credited in the paper: 259 generated and 254 validated cases.

## Public code

- [LLM code-generation and reasoning experiments](https://github.com/vskarich2/llm-code-gen-reasoning-research) — Python experiment pipelines, prompt compilation, execution, and evaluation. See the [repository map](https://github.com/vskarich2/llm-code-gen-reasoning-research/blob/main/REPO_MAP.md) for orientation.
- [Agent debate](https://github.com/vskarich2/agent-debate) — an early multi-agent debate prototype.
- [Research website](https://github.com/vskarich2/vskarich2.github.io) — papers and project links.

These public repositories include research prototypes; the paper links above describe the published studies and their scope.

**Additional tools:** Java, Bash, Linux, Git, Docker, pytest, Redis, and Cassandra.

I’m interested in research engineering and short-term projects involving coding-agent evaluation, debugging, and reliable agent workflows.
