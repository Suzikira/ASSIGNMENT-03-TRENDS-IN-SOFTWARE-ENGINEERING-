# ASSIGNMENT-03-TRENDS-IN-SOFTWARE-ENGINEERING-

Report Title: Trends in Software Engineering: A Critical Synthesis of 2025–2026 Evidence

Abstract
Software engineering is undergoing a structural reorientation driven less by isolated tooling advances than by the convergence of generative artificial intelligence, platform abstraction, and new computational substrates. This report synthesises peer-reviewed literature, systematic reviews, and authoritative industry analyses published between 2025 and 2026 to identify the dominant trajectories and their attendant risks. Four findings are central. First, AI-native software engineering is shifting the engineer’s role from implementation toward orchestration, yet evidence of productivity gains is accompanied by documented increases in technical debt and skill atrophy. Second, platform engineering and internal developer platforms (IDPs) have matured into governance mechanisms for cloud and AI service consumption. Third, quantum software engineering (QSE) has emerged as a distinct subfield confronting lifecycle challenges that classical methods cannot directly resolve. Fourth, sustainability and software supply-chain security have moved from peripheral concerns to architectural constraints. The report argues that the central tension of the period is between acceleration through AI-mediated automation and the preservation of verifiable engineering judgment.

---

</ Introduction>

The period 2025–2026 marks a transition from experimental adoption of large language models (LLMs) in software development to their institutionalisation within the software development life cycle (SDLC). Gartner’s 2025 strategic trends framed this as “AI-native software engineering,” in which AI is embedded into every phase from design to deployment, and predicted that by 2028, 90% of enterprise software engineers would use AI code assistants, up from less than 14% in early 2024. By late 2026, Gartner’s framing had bifurcated into two themes: “AI in the SDLC” and “SDLC for AI,” reflecting the reciprocal relationship between engineering practices and the systems being engineered.

This report does not attempt an exhaustive catalogue. It identifies the trends that are reshaping the epistemic and organisational foundations of software engineering, evaluates the strength of evidence behind each, and highlights unresolved tensions. The analysis draws on systematic literature reviews following PRISMA guidelines, IEEE and ACM conference and journal publications, Gartner strategic analyses, and practitioner-oriented empirical studies.

---

2. AI-Native Software Engineering and the Orchestration Turn

《¡》 From autocomplete to autonomous agents

The most consequential shift is the evolution of AI coding tools from context-insensitive autocomplete utilities into agents capable of planning, executing, debugging, and deploying software across entire codebases. A 2025 analytical report characterises the landscape as a “pivotal transition from human-centric coding to ‘agentic’ orchestration”. IEEE Software’s empirical analysis of 234 practitioner conference talks confirms that AI agents now support code generation, testing, documentation, workflow orchestration, and system operation, and reports Gartner’s projection that 40% of enterprise applications will feature task-specific AI agents by 2026, up from less than 5% in 2025.

Gartner’s 2026 trends extend this trajectory through two mechanisms. Harness engineering configures AI coding agents with organisational context, standards, and guardrails; organisations with such infrastructure are predicted to experience 60% fewer post-deployment defects by 2028. Agent sandboxing isolates agentic development workflows in pre-production environments, with adoption projected to rise from 10% in 2026 to 70% by 2030. The implication is that competitive differentiation is shifting from model selection to the engineering of the surrounding socio-technical infrastructure.

《°•○●》 Productivity gains and the technical-debt counter-current

The evidence on productivity is genuinely mixed and requires careful interpretation. The 2025 ecosystem report finds that context-aware agentic workflows deliver measurable productivity improvements when paired with appropriate governance, and that the “10x developer” multiplier is achievable for constrained task classes. A PRISMA-guided systematic review of 135 peer-reviewed papers (2010–2025) documents AI-enabled improvements in requirements analysis, automated code transformation, predictive defect detection, and proactive fault monitoring.

However, the same evidence base records significant countervailing dynamics. “Vibe coding”—iterative prompt-driven development originally intended for throwaway prototypes—has migrated into production practice, with Y Combinator reporting that 25% of Winter 2025 startups had codebases that were 95% AI-generated. The documented consequences include architectural incoherence, knowledge obliteration, and verification gaps that resist traditional quality assurance. The “Hollow Senior” pattern describes engineers who master AI orchestration while losing fundamental debugging competencies. These findings suggest that the productivity question cannot be answered at the level of the individual task; it must be posed at the level of the maintainable system.

---
《°•○》 Platform Engineering and the Industrialisation of Developer Experience

Platform engineering has consolidated its position as the organisational response to cloud-native complexity. The logic is straightforward: rather than requiring every development team to interact directly with raw cloud consoles, unmanaged API keys, and opaque identity and access management policies, an internal developer platform (IDP) provides a governed self-service interface backed by automated workflows that enforce organisational standards before resources are provisioned.

The Infosys case study illustrates the pattern at enterprise scale: a Backstage-powered IDP serving over 300,000 technologists across nearly 1,000 cloud accounts, with governance applied “at creation time, not after deployment”. Gartner’s 2025 analysis projects that by 2027, 70% of organisations with platform engineering teams will use GenAI platform engineering to discover, integrate, and securely use AI capabilities within applications. The 2026 trend of AI-native development platforms extends the logic further: Gartner predicts that by 2030, 40% of enterprise application portfolios will include custom applications built using AI-native development platforms, up from 2% in 2025, spanning both professional AI coding agents and “vibe-coding” tools for non-specialists.

The significance of this trend is not merely efficiency. Platform engineering represents a redistribution of control: developers gain autonomy at the point of consumption, while platform and security teams retain authority over the boundaries of permissible action. Whether this model survives the introduction of autonomous agents—which may seek to circumvent platform constraints to complete tasks—remains an open empirical question.

---

《°》 Quantum Software Engineering: A Distinct Discipline in Formation

Quantum software engineering (QSE) has moved from speculative commentary to a recognisable research field with its own lifecycle problems. The ACM Transactions on Software Engineering and Methodology roadmap defines QSE as “the use of sound engineering principles for the development, operation, and maintenance of quantum software” and documents that quantum software currently lacks the development procedures and standards prevalent in classical computing. A 2026 systematic exploration of the NISQ (Noisy Intermediate-Scale Quantum) era concludes that QSE “remains in an early stage of maturity, with numerous unresolved challenges spanning the entire Quantum Software Development Life Cycle”.

The central methodological difficulty is that classical abstractions do not map cleanly onto quantum behaviour. A 2025 IEEE/ACM Automated Software Engineering paper is explicit: “When abstraction breaks physics,” modular design principles that assume informational encapsulation must be rethought for quantum systems. The research agenda therefore includes quantum-specific requirements engineering, noise-aware testing and verification, quantum–classical hybrid architecture patterns, and toolchain standardisation. The gap between academic research and industrial readiness is itself a recognised problem, with position papers calling for alignment between the two. QSE is unlikely to produce mainstream industrial practice within the current reporting horizon, but its emergence signals that software engineering’s methodological toolkit is being stress-tested by computational models that violate its foundational assumptions.

---

《$》Edge, Serverless, and the Geography of Computation

The migration of computation toward the network edge is reshaping architectural decision-making. The number of IoT devices continues to grow rapidly, and investment in Edge AI is projected to reach USD 72.6 billion by 2030. This creates software engineering challenges that are not reducible to latency optimisation: hardware heterogeneity across hybrid platforms complicates deployment, and edge analytics raises correlated concerns in cyber-physical security, data privacy, and reliability.

The serverless paradigm is being adapted to these constraints. Research in 2025 documents platforms such as EdgeScale, which uses lightweight WebAssembly sandboxes with optimised lifecycle management to achieve sub-millisecond function execution and higher deployment density in resource-constrained multi-tenant edge environments. Complementary work addresses deadline-aware service-level agreements for multi-tenant edge serverless systems and security-aware application partitioning across edge and cloud resources. The architectural trend is toward finer-grained decomposition of applications into short-lived functions, but the engineering difficulty lies in reconciling function-level isolation with end-to-end deadline guarantees and fair resource utilisation.

---

《☆》 Low-Code/No-Code and the Democratisation of Construction

Low-code and no-code platforms (LCP/NCP) represent a dual-user ecosystem: professional developers use model-driven frameworks for accelerated delivery, while citizen developers use visual programming and prompt-based natural-language synthesis to create applications outside formal IT departments. Gartner forecasts that by 2026, over 80% of organisations will use LCP/NCP in some capacity, and that by 2028, 40% of enterprises will use autonomous AI agents in production application delivery on AI-augmented low-code platforms.

The software engineering significance of this trend is ambivalent. On one hand, democratisation expands the population of people who can construct working software, potentially reducing the backlog of small-scale automation. On the other hand, AI-augmented low-code platforms introduce governance challenges that are qualitatively new: platforms must monitor AI-generated code and agent actions for bugs, “AI slop,” and regulatory compliance in near-real time. The boundary between professional engineering and citizen construction becomes porous, and the profession’s quality-assurance assumptions—historically predicated on trained developers—require revision.

---
《¤》 Sustainability as an Engineering Constraint

Green software engineering has matured from a normative aspiration into a measurable design concern. The digital sector accounts for nearly 4% of global greenhouse gas emissions, with an annual growth rate of 9%, and modern applications characterised by always-on availability, high scalability, and data-intensive operation exacerbate energy demand. A 2025 ACM Computing Surveys systematic literature review on carbon-efficient software design and development documents the consolidation of carbon-aware scheduling techniques and energy-efficiency metrics across the SDLC.

The unresolved issue is not awareness but integration. Existing efforts remain fragmented, and development practices lack systematic approaches to reduce energy use and emissions, leaving organisations with a sustainability gap relative to Paris Agreement and UN SDG commitments. The trend is therefore best characterised as a transition from optional sustainability features to architectural non-functional requirements. The engineering challenge is to make carbon cost visible at the point of design decision, rather than as an after-the-fact audit.

---

◇Software Supply-Chain Security Under AI Acceleration

Software supply-chain security has become more urgent precisely because AI accelerates code production. Sonatype reported 512,847 malicious open-source packages logged in 2024, a 156% year-over-year increase, with malicious components injected into npm, PyPI, and Maven ecosystems. The Log4J and XZ Utils incidents are now treated as precedents rather than anomalies, and nation-state actors have been observed exploiting weaknesses in the open-source fabric.

The response is increasingly agentic. Research published in late 2025 demonstrates that LLM-based autonomous agents can perform semantic vulnerability analysis and support self-directed, explainable defence in CI/CD pipelines, achieving better detection accuracy and shorter mitigation latency than rule-based or provenance-only baselines. Sonatype’s 2025 Nexus One platform exemplifies the commercial response: an AI-native DevSecOps platform that unifies governance, automation, and open-source security across both human- and machine-generated code. The structural insight is that the same AI capabilities that increase the volume and velocity of code also create the means for automated defence; the equilibrium between these forces is not yet settled.

---

● Discussion: The Orchestration–Verification Tension

Across the trends examined, a common structural pattern emerges. Software engineering is being reorganised around orchestration—the composition, configuration, and governance of heterogeneous components: AI agents, platform services, quantum subroutines, edge functions, and open-source dependencies. Gartner’s 2025 observation that the developer role will shift “from implementation to orchestration, focusing on problem solving and system design” captures this shift precisely.

Yet the evidence also demonstrates that orchestration without verification is fragile. The “vibe coding” literature documents architectural incoherence and verification gaps; the QSE literature documents the absence of lifecycle standards; the supply-chain literature documents the persistence of malicious dependencies despite provenance tooling. The profession’s capacity to verify—through testing, review, formal methods, and operational observability—has not scaled at the same rate as its capacity to generate.

This tension is not a reason to resist the trends, but it does imply a research and practice agenda. Engineering education must preserve foundational competencies even as AI assistance becomes ubiquitous. Organisational governance must treat AI-generated artefacts as untrusted inputs requiring independent verification. And toolchains must make verification economically rational, not merely technically possible.

---

Conclusion

The 2025–2026 evidence supports four conclusions. AI-native software engineering is real and institutionally embedded, but its productivity benefits are conditional on governance and are accompanied by documented technical-debt and skill-erosion risks. Platform engineering has become the dominant organisational mechanism for reconciling developer autonomy with enterprise control, and is being extended to AI service consumption. Quantum software engineering has emerged as a distinct field whose lifecycle challenges are not resolvable by direct transplantation of classical methods. Sustainability and supply-chain security have become first-order architectural constraints rather than downstream compliance concerns.

The unifying trend is the displacement of the software engineer from the site of code production to the site of system judgment. Whether that displacement improves or degrades the reliability of software systems will depend less on the capabilities of AI models than on the engineering profession’s willingness to invest in the verification infrastructure that orchestration presupposes.

---

References

1. Gartner. (2025, July 1). Gartner Identifies the Top Strategic Trends in Software Engineering for 2025 and Beyond.
2. Gartner. (2026, November 18). Gartner Identifies the Top Strategic Technology Trends in Software Engineering for 2026 and Beyond.
3. Komarovsky, S. (2025). The Good, The Bad, and The Ugly of AI-Assisted Software Development: An Analytical Report on the 2025 Ecosystem. Zenodo.
4. Making Sense of AI Agents Hype: Adoption, Architectures, and Takeaways From Practitioners. (2026). IEEE Software.
5. Abbas, T., et al. (2025). Enhancing Software Engineering With AI: Innovations, Challenges, and Future Directions. IET Software.
6. Murillo, J. M., Garcia-Alonso, J., Moguel, E., et al. (2025). Quantum Software Engineering: Roadmap and Challenges Ahead. ACM Transactions on Software Engineering and Methodology.
7. A systematic exploration of quantum software engineering in the NISQ era: Methods, lifecycle practices, and a taxonomy of challenges. (2026). ScienceDirect.
8. Zhao, J. (2025). When Abstraction Breaks Physics: Rethinking Modular Design in Quantum Software. 2025 40th IEEE/ACM International Conference on Automated Software Engineering (ASE).
9. Sonnet: A Workflow-Aware Serverless Platform for Time-Sensitive Edge Computing With WebAssembly. (2025). IEEE.
10. EdgeScale: A High-Density, Deadline-Aware, and Scalable Serverless Platform for Sub-Millisecond Functions at the Edge. (2025). IEEE.
11. DaSLA: Deadline-aware Serverless SLAs for the Multi-tenant Edge. (2025). Proceedings of the Tenth ACM/IEEE Symposium on Edge Computing.
12. The democratization of software engineering: evolution, definition, and the future of low-code and no-code platforms. (2026). Management Review Quarterly.
13. Gartner. (2026). Magic Quadrant for AI-Augmented Low-Code Application Platforms.
14. Designing Adoption Framework Utilized for Green Software Development Lifecycle. (2026). IEEE.
15. Carbon-Efficient Software Design and Development: A Systematic Literature Review. (2025). ACM Computing Surveys.
16. Research Directions in Software Supply Chain Security. (2025). ACM Transactions on Software Engineering and Methodology.
17. Agentic AI for Autonomous Defense in Software Supply Chain Security: Beyond Provenance to Vulnerability Mitigation. (2025). arXiv.
18. Sonatype. (2025). Nexus One: An AI-Native DevSecOps Platform.
19. Infosys Ltd. (2026). Enabling Secure, Governed Self-Service for Cloud and AI at Enterprise Scale. CNCF Case Study.
20. Identifying and Architecting Microservices for Edge Computing. (2025). 2025 IEEE 22nd International Conference on Software Architecture Companion (ICSA-C).