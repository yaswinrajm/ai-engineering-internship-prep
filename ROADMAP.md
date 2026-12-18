# Six-Week AI Engineering Internship Roadmap

**Primary outcome:** a credible, demonstrable AI engineering portfolio backed by sound fundamentals, reproducible projects, and consistent interview preparation.

This is an execution plan, not a promise that every topic can be mastered in six weeks. Adjust the pace around college deadlines. Finish useful work rather than rushing through checkboxes.

## Weekly plan

### Week 1 — Baseline and AI foundations

- [ ] Start the [Oracle OCI AI Foundations learning path](https://learn.oracle.com/ols/learning-path/become-an-oci-ai-foundations-associate/146553/163544).
- [ ] Check the current official requirements, exam availability, and fees before booking anything.
- [ ] Review Python: data structures, functions, modules, exceptions, virtual environments, and typing.
- [ ] Review NumPy, pandas, plotting, train/validation/test splits, and basic statistics.
- [ ] Set up a repeatable local development workflow.
- [ ] Audit ChronoDB: current features, correctness, complexity, tests, and README accuracy.
- [ ] Solve DSA problems consistently and record patterns that caused difficulty.

**Deliverable:** a short baseline report and a clear, tested ChronoDB improvement list.

### Week 2 — Machine learning foundations

- [ ] Review supervised and unsupervised learning, leakage, overfitting, regularization, and cross-validation.
- [ ] Implement and evaluate baseline models with scikit-learn.
- [ ] Understand precision, recall, F1, ROC-AUC, PR-AUC, and confusion matrices.
- [ ] Add reproducible experiments and clear evaluation to one existing ML project.
- [ ] Continue Oracle learning and summarize concepts in your own words.

**Deliverable:** a reproducible ML experiment with a baseline, metrics, and limitations.

### Week 3 — Deep learning and LLM foundations

- [ ] Review neural networks, backpropagation, embeddings, attention, and transformers.
- [ ] Understand tokens, context windows, inference, and model limitations.
- [ ] Learn embedding models, vector similarity, chunking, and retrieval basics.
- [ ] Compare lexical search with dense retrieval on a small dataset.
- [ ] Continue DSA and revise SQL joins, aggregation, indexes, and query plans.

**Deliverable:** a small retrieval experiment with a documented evaluation set.

### Week 4 — Build an evaluated RAG application

- [ ] Build ingestion, chunking, embedding, indexing, retrieval, and answer generation.
- [ ] Add source references and sensible handling for unanswerable questions.
- [ ] Create a small, versioned evaluation dataset.
- [ ] Measure retrieval quality and answer quality; inspect failures manually.
- [ ] Add API tests, input validation, and structured logging.
- [ ] Document architecture and trade-offs.

**Deliverable:** a working RAG application with an evaluation report, not just a chatbot demo.

### Week 5 — MLOps, backend, and deployment

- [ ] Package the application with Docker.
- [ ] Add configuration and secrets handling through environment variables.
- [ ] Add linting, tests, and CI with GitHub Actions.
- [ ] Track model/data versions and experiment configuration.
- [ ] Deploy a small service if a suitable free or low-cost option is available.
- [ ] Record deployment limits, costs, and reproducible setup steps.

**Deliverable:** a tested, containerized service with an automated CI workflow.

### Week 6 — Portfolio quality and interview readiness

- [ ] Finish the highest-value fixes in ChronoDB, Predictive Carbon Coach, and Electoral AI.
- [ ] Ensure each priority repository has setup instructions, architecture, tests, screenshots or demo evidence, and known limitations.
- [ ] Prepare concise explanations of design decisions and technical trade-offs.
- [ ] Review core Python, SQL, ML, LLM, API, Docker, and cloud concepts.
- [ ] Continue DSA; revisit weak patterns rather than chasing problem counts.
- [ ] Check the current status of the Oracle learning/certification path and decide whether to take the exam based on readiness and cost.

**Deliverable:** three well-presented projects, one evaluated RAG project, and a clear interview revision sheet.

## Weekly time allocation

A realistic starting point on regular college days:

- **DSA:** 30 minutes
- **Learning:** 45 minutes
- **Project implementation:** 60 minutes

Use longer blocks on lighter academic days. During exams, reduce the schedule rather than abandoning it; keep a small DSA or revision habit alive.

## Priority order

1. Working, testable engineering skills.
2. One complete project with evaluation and deployment evidence.
3. Improving existing portfolio projects.
4. Interview fundamentals and DSA consistency.
5. Certifications that are relevant, affordable, and verifiable.

## Definition of done for a project

- [ ] A new person can follow the setup instructions.
- [ ] Core functionality works from a clean environment.
- [ ] Tests cover important behavior and failure cases.
- [ ] Results and metrics are reproducible.
- [ ] Architecture and design choices are explained.
- [ ] Limitations are stated honestly.
- [ ] A demo, screenshots, or sample outputs make the project easy to inspect.
