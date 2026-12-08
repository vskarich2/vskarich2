# Veljko Skarich

Software engineer and AI researcher focused on **coding-agent evaluation, reproducible failure analysis, and agent orchestration**.

[Research website](https://vskarich2.github.io/) · [LinkedIn](https://www.linkedin.com/in/veljko-skarich-58a39927/) · [Earlier GitHub account](https://github.com/vskarich)

## Research

### Poison Valleys

**Sole author** of [Poison Valleys: Diagnosing Path-Dependent Failure in LLM Code Repair](https://arxiv.org/abs/2610.21514), Interpreting Agent Behavior workshop, NeurIPS 2026.

I designed controlled Python experiments to test how incorrect bug explanations and repair plans affect patch correctness. I built executable correctness tests and targeted failure diagnostics, along with:

- A standalone experiment runner with structured logging, bounded parallel processes, timeouts, process-group cleanup, durable records, and resumable execution.
- Agent orchestration with AGENTS.md guidance, structured planning, independent code reviews, and validated handoffs.
- Audit trails linking prompts, responses, patches, and test outcomes.

I also tested code-repair interventions using SWE-bench and Docker in preliminary work outside the published study.

### Multi-agent debate for explainable trading

**Coauthor** of [multi-agent trading research](https://arxiv.org/abs/2609.29701), Who Verifies the Agents? workshop, NeurIPS 2026. I built the financial-data pipeline and designed debate rules requiring evidence citations and explicit justification for accepting or rebutting critiques.

[Collaborative research repository](https://github.com/TheClassicTechno/cs372research)

I developed a Jensen–Shannon divergence intervention against premature agent convergence. In 35 simulated scenarios with two agents, it improved Sharpe by 0.14 (p = 0.028) and Sortino by 0.25 (p = 0.026).

### CausalT5K

**Acknowledged benchmark contributor** to [CausalT5K](https://github.com/eyuchang/CausalT5kBench), KDD 2026. I contributed environment-domain cases across Pearl’s causal hierarchy: association, intervention, and counterfactual reasoning. Credited with 259 generated and 254 validated cases; not a paper coauthor.

## Engineering background

- **Twitter:** Senior software engineer and one of the three original authors of [typeahead.js](https://github.com/twitter/typeahead.js#authors), the JavaScript autocomplete library with 16K+ stars. The authorship record links to my earlier account, [@vskarich](https://github.com/vskarich). Led the NFL experience and the World Cup web experience.
- **Swarm → Integral Ad Science:** Cofounded Swarm, acquired by IAS. Built a real-time bot-detection system handling 10,000 requests/second; later managed a ten-person data-processing infrastructure team at IAS and led an AWS migration project.
- **The AI Foundation:** Managed three backend engineers building infrastructure for digital twins and contributed to their internal measurement and evaluation system.
- **Stanford Online:** Facilitate XCS234 (Reinforcement Learning), XCS231n (Computer Vision), and XA329A (AI agents). Ten Stanford graduate courses in AI, statistics, and mathematics through non-degree study, 2023–present.
- **Y Combinator:** Winter 2016 Fellow.

## Public code

- [LLM code-generation and reasoning experiments](https://github.com/vskarich2/llm-code-gen-reasoning-research) — Python experiment pipelines, prompt compilation, execution, and evaluation. See the [repository map](https://github.com/vskarich2/llm-code-gen-reasoning-research/blob/main/REPO_MAP.md) for orientation.
- [Multi-agent trading research](https://github.com/TheClassicTechno/cs372research) — the collaborative CS372 research project, with a runnable debate demo.
- [Agent debate](https://github.com/vskarich2/agent-debate) — an early multi-agent debate prototype.
- [Research website](https://github.com/vskarich2/vskarich2.github.io) — papers and project links.

These public repositories include research prototypes; the paper links above describe the published studies and their scope.

**Tools:** Python, JavaScript/Node.js, Scala, Java, Bash, Linux, Git, Docker, pytest, AWS, Redis, and Cassandra.

I’m interested in research engineering and short-term projects involving coding-agent evaluation, debugging, and reliable agent workflows.
