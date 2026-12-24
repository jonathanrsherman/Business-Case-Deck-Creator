# MediGen RAG case study — presentation notes

Archived slide talking points from the original Tenex interview design. This is not deployed app code or evidence of production results. Full design is in the original [Figma presentation](https://www.figma.com/slides/QJKEnFOwD9TSi3MMzTK3N5/Tenex-Business-Case). Review confidentiality before publication.

**Title: MediGen | Evidence. Faster.**

- We’re proposing a Strategic Synthesis Engine that helps experts reach defensible answers faster.
- I’ll cover the value, the solution, and how we prove it before scaling.

**1. Case | Give experts their time back**

- Researchers and legal teams spend roughly 60% of their time reviewing 50,000 documents.
- The opportunity is to reduce evidence gathering and synthesis effort while preserving expert judgment.
- My recommendation: a capped $200K, 90-day program, with a supervised MVP by week six.

**2. Assumptions | What we must test**

- The document count and 60% figure come from the case. The remaining numbers are planning assumptions.
- I assume 100 users, 1,800 working hours annually, and a $100 fully loaded hourly cost.
- We target 30% less review effort, including verification, across 70% of review workload. That coverage combines eligibility and actual usage.
- Discovery validates those assumptions, data readiness, permissions, and whether existing tools suffice.

**3. ROI | Capacity first**

- Those assumptions release **22,680 hours annually**, worth approximately **$2.27M in capacity at steady usage**.
- Allowing for rollout, first-year benefit is $1.134M against $600K in assumed build and operating costs.
- **ROI equals benefit minus cost, divided by cost: 89%.**
- This becomes cash savings only through avoided hiring, overtime, or external spending.
- The lower-usage scenario loses $195K in year one, which is why we fund a pilot before expansion.

**4. Workflow | Hybrid-search RAG**

- Authenticate the user and enforce document permissions.
- Retrieve with keyword and vector search, rerank passages, and supply relevant evidence to the model.
- Generate a cited draft, check source support, and route it to an expert.
- Denied access or insufficient evidence triggers a hold or clarification.
- This is a controlled pipeline; a separate orchestration platform is optional.

**5. RAG architecture | How it works**

- Parse approved documents, check extraction, and preserve versions, permissions, and source locations.
- Create section-aware chunks and embeddings, then maintain a searchable index.
- At query time, retrieve authorized passages and assemble context for the LLM.
- The interface connects claims to source passages so users can verify them.
- Indexing does not train the underlying model. Provider retention and training terms require separate verification.

**6. Adoption | First 90 days**

- Days 1–14: baseline tasks, inspect data, and create expert-reviewed evaluation questions.
- By week six: launch with 15–20 users in one research team.
- Measure total task time, citation support, completeness, appropriate abstention, and security.
- Through day 90: fix failures, train users, monitor costs and quality, and establish support and rollback.
- Pilot success earns an expansion decision, not automatic production approval.

**7. Risks | Trust requires evidence**

- Protect PHI, personal information, research IP, and privileged material through classification and access controls.
- Test unsupported claims, missing evidence, stale documents, and malicious document instructions.
- Confirm HIPAA and GDPR applicability. Review SOC 2 scope; assess CMMC only where relevant contracts require it.
- Assess regulated-record requirements based on intended use.
- Keep audit traces and expert accountability.

**8. Recommendation | Fund the proof**

- Approve up to $200K, one accountable sponsor, and one approved repository.
- Expand if measured value, quality, and access controls justify it.
- Revise if gaps are fixable. Stop if the system is unsafe or lacks a credible value case.

**Bookend | Earn the scale**

- MVP by week six. Investment decision at day 90.
- Less time assembling evidence. More time judging it.