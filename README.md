# Veljko Skarich

Software engineer and AI researcher focused on **coding-agent evaluation, reproducible failure analysis, and agent orchestration**.

Former Twitter engineer and one of the three original authors of [typeahead.js](https://github.com/twitter/typeahead.js#authors). I now build experiments and infrastructure for evaluating coding agents.

[Research website](https://vskarich2.github.io/) · [LinkedIn](https://www.linkedin.com/in/veljko-skarich-58a39927/) · [Earlier GitHub account](https://github.com/vskarich)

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

## Engineering background

- **Twitter:** Senior software engineer and one of the three original authors of [typeahead.js](https://github.com/twitter/typeahead.js#authors), the JavaScript autocomplete library with 16K+ stars. The authorship record links to my earlier account, [@vskarich](https://github.com/vskarich). Led the NFL experience and the World Cup web experience.
- **Swarm → Integral Ad Science:** Cofounded Swarm, acquired by IAS. Built a real-time bot-detection system capable of handling 10,000 requests/second; later managed a ten-person data-processing infrastructure team at IAS and led a project to migrate part of the real-time ad-classification pipeline to AWS.
- **The AI Foundation:** Managed three backend engineers building infrastructure for digital twins and contributed to their internal measurement and evaluation system.
- **Stanford Online:** Facilitate XCS234 (Reinforcement Learning), XCS231n (Computer Vision), and XA329A (AI agents).
- **Stanford graduate coursework:** Ten courses in AI, statistics, and mathematics through non-degree study, 2023–present.
- **Y Combinator:** Winter 2016 Fellow.

## Public code

- [LLM code-generation and reasoning experiments](https://github.com/vskarich2/llm-code-gen-reasoning-research) — Python experiment pipelines, prompt compilation, execution, and evaluation. See the [repository map](https://github.com/vskarich2/llm-code-gen-reasoning-research/blob/main/REPO_MAP.md) for orientation.
- [Agent debate](https://github.com/vskarich2/agent-debate) — an early multi-agent debate prototype.
- [Research website](https://github.com/vskarich2/vskarich2.github.io) — papers and project links.

These public repositories include research prototypes; the paper links above describe the published studies and their scope.

**Tools:** Python, JavaScript/Node.js, Scala, Java, Bash, Linux, Git, Docker, pytest, AWS, Redis, and Cassandra.

I’m interested in research engineering and short-term projects involving coding-agent evaluation, debugging, and reliable agent workflows.
